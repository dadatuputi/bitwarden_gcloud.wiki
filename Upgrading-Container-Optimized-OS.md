A running Container-Optimized OS instance never moves to a newer COS milestone on its own. Patches arrive within the milestone it was created on, and when that milestone leaves support the instance stays where it is. Moving to a newer milestone means building a new instance and bringing the vault data across.

This page covers both halves of that: separating your data from the operating system once, so that every future upgrade is routine, and then performing the upgrade itself.

> **Scope and status.** The procedure below is written from the structure of a working `bitwarden_gcloud` deployment on COS milestone 109 and from Google's COS documentation. It has not been executed end to end on a production instance. Treat the verification steps as mandatory rather than optional, and do not delete anything until the new instance is serving.

## Do you need this?

Check the milestone your instance is on:

```
$ cat /etc/os-release | grep -E "VERSION|BUILD_ID"
VERSION=109
VERSION_ID=109
BUILD_ID=17800.570.50
```

Then compare against the milestones Google currently publishes:

```
$ gcloud compute images list --project cos-cloud --filter="family~cos.*lts" --format="table(family,name,creationTimestamp)"
```

COS LTS milestones carry roughly two years of support from release. If your milestone no longer appears in that list, or appears without recent images, you are no longer receiving security patches and this page applies.

![Checking available COS images in Cloud Shell](images/cos-upgrade-01-image-list.png)

<!-- Screenshot needed: the output of the gcloud compute images list command above, run in Cloud Shell, showing the currently published cos-*-lts families. Crop to the table. -->

## What the update timer does, and does not do

If you have installed `utilities/install-cos-update-reboot.sh`, a systemd timer checks daily for a staged update and reboots to apply it. That keeps you patched **within** your current milestone.

| | Handled by the timer | Needs this page |
|---|---|---|
| Security patch inside milestone 109 | Yes | No |
| Moving from milestone 109 to a newer one | No | Yes |
| Recovering from an unsupported milestone | No | Yes |

The two are complements, not alternatives. Install the timer regardless; it is what keeps you current between rebuilds.

## Two layouts

How much work an upgrade costs depends on where your vault data lives.

| | Data on the boot disk (default) | Data on its own disk |
|---|---|---|
| What an upgrade involves | Copy data off, build new instance, copy data back | Detach disk, build new instance, attach disk |
| Time exposed to mistakes | Longer — data is in flight | Shorter — data never moves |
| One-time setup cost | None | Part 1 below |
| Risk of losing data during upgrade | Higher | Lower |

A default `bitwarden_gcloud` install puts everything on the boot disk's stateful partition. You can confirm this:

```
$ df -h / /home /var/lib/docker
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       2.0G  1.2G  797M  60% /
/dev/sda1        26G  8.2G   18G  32% /home
/dev/sda1        26G  8.2G   18G  32% /var/lib/docker
```

`/dev/sda1` being the same device for `/home` and `/var/lib/docker` means your vault is on the boot disk. Part 1 changes that.

## Before you start

**Take a backup and verify it.** Not a scheduled one you assume ran — one you watched succeed.

```
$ docker exec backup ash /backup.sh local,rclone
INFO: Created backup at: /data/backups/bw_backup_YYYY-MM-DD-HHMMSS.tar.gz.aes256
INFO: Performing 'local' backup...   INFO: Backup to local completed
INFO: Performing 'rclone' backup...  INFO: Backup to rclone completed
```

Confirm the archive actually contains the database:

```
$ docker exec backup sh -c 'openssl enc -d -aes256 -salt -pbkdf2 \
    -pass pass:"$BACKUP_ENCRYPTION_KEY" \
    -in /data/backups/<backup-file> | tar tzf - | grep -v attachments/'
db.sqlite3
.env
data/rsa_key.der
...
```

Also record two things you will need and will not be able to recover afterwards: the contents of `.env`, and your instance's zone and machine type.

**Reserve your IP address before you begin.** An ephemeral external IP is released when the instance is deleted, and you will not get it back. Promote it to static first:

```
$ gcloud compute addresses create bitwarden-ip --addresses=<CURRENT_IP> --region=<REGION>
```

![Reserving the external IP as static](images/cos-upgrade-02-reserve-ip.png)

<!-- Screenshot needed: VPC network → IP addresses in the Cloud Console, showing the instance's external address with Type changed from Ephemeral to Static. Highlight the Type column. -->

## Part 1: move the vault onto its own disk

Do this once. Afterwards every OS upgrade is Part 2 alone.

### 1. Create and attach a persistent disk

```
$ gcloud compute disks create bitwarden-data --size=10GB --type=pd-balanced --zone=<ZONE>
$ gcloud compute instances attach-disk <INSTANCE> --disk=bitwarden-data --zone=<ZONE>
```

10 GB is generous for a vault with attachments; the free tier allows 30 GB of standard persistent disk in total across your project, so size this against what the boot disk already uses.

![Attaching the new persistent disk](images/cos-upgrade-03-attach-disk.png)

<!-- Screenshot needed: Compute Engine → VM instances → your instance → Edit, showing the Additional disks section with bitwarden-data attached. Crop to the disk list. -->

### 2. Format and mount it

Find the device, format it once, and mount it:

```
$ lsblk
$ sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/sdb
$ sudo mkdir -p /mnt/disks/bitwarden-data
$ sudo mount -o discard,defaults /dev/sdb /mnt/disks/bitwarden-data
$ sudo chown -R $(whoami):$(whoami) /mnt/disks/bitwarden-data
```

Confirm before going further. `mkfs` on the wrong device destroys the boot disk:

```
$ lsblk -f
$ df -h /mnt/disks/bitwarden-data
```

### 3. Make the mount survive reboot

This is the COS-specific step and the one most likely to catch you out. COS does not persist `/etc/fstab` across updates, so the mount must be declared as a systemd unit on the stateful partition, or supplied through cloud-init in instance metadata.

A `.mount` unit's filename must match its mount point exactly, with characters
escaped systemd's way. Do not hand-write it. Let systemd generate the name:

```
$ UNIT=$(systemd-escape -p --suffix=mount /mnt/disks/bitwarden-data)
$ echo "$UNIT"
mnt-disks-bitwarden\x2ddata.mount
```

Then write the unit under that name:

```
$ sudo tee "/etc/systemd/system/$UNIT" >/dev/null <<'EOF'
[Unit]
Description=Mount the bitwarden data disk
Before=docker.service

[Mount]
What=/dev/disk/by-id/google-bitwarden-data
Where=/mnt/disks/bitwarden-data
Type=ext4
Options=discard,defaults

[Install]
WantedBy=local-fs.target
EOF
$ sudo systemctl daemon-reload
$ sudo systemctl enable --now "$UNIT"
```

Use `/dev/disk/by-id/google-<disk-name>` rather than `/dev/sdb`. Device letters are assigned in attach order and will change.

**Verify by rebooting before you move any data:**

```
$ sudo reboot
# after it comes back
$ df -h /mnt/disks/bitwarden-data
$ systemctl status "$UNIT"
```

If the mount is not present after a reboot, stop and fix that first. Moving data onto a disk that does not mount at boot produces a vault that fails to start.

### 4. Move the deployment

```
$ cd ~/bitwarden_gcloud
$ docker-compose down
$ cp -a ~/bitwarden_gcloud /mnt/disks/bitwarden-data/bitwarden_gcloud
$ cd /mnt/disks/bitwarden-data/bitwarden_gcloud
$ docker-compose up -d
```

Verify the stack is healthy and serving before deleting the original:

```
$ docker ps --format "{{.Names}}\t{{.Status}}"
$ curl -sI https://<YOUR_DOMAIN>/api/version
```

Keep `~/bitwarden_gcloud` until you have logged into the vault from a client and confirmed your data is intact. Then remove it.

## Part 2: upgrading the operating system

With data on its own disk, an upgrade is a disk move rather than a data migration.

### 1. Stop the stack cleanly

```
$ cd /mnt/disks/bitwarden-data/bitwarden_gcloud
$ docker-compose down
```

### 2. Detach the data disk

```
$ gcloud compute instances detach-disk <OLD_INSTANCE> --disk=bitwarden-data --zone=<ZONE>
```

### 3. Create the new instance

Use the current LTS family so the instance tracks the newest image in that milestone:

```
$ gcloud compute instances create bitwarden-new \
    --zone=<ZONE> \
    --machine-type=e2-micro \
    --image-family=cos-<CURRENT_LTS>-lts \
    --image-project=cos-cloud \
    --boot-disk-size=30GB \
    --address=<RESERVED_STATIC_IP>
```

![Creating the replacement instance](images/cos-upgrade-04-create-instance.png)

<!-- Screenshot needed: Compute Engine → Create instance, with the Boot disk section expanded showing the selected Container-Optimized OS image and its milestone. Highlight the image name. -->

### 4. Attach the data disk and restore access

```
$ gcloud compute instances attach-disk bitwarden-new --disk=bitwarden-data --zone=<ZONE>
```

Then on the new instance, recreate the mount unit from Part 1 step 3, reinstall the compose alias, and start the stack:

```
$ ./utilities/install-alias.sh
$ ./utilities/install-cos-update-reboot.sh
$ cd /mnt/disks/bitwarden-data/bitwarden_gcloud && docker-compose up -d
```

Note that the firewall rules and the reserved IP belong to the project rather than the instance, so they carry over. SSH host keys do not — your client will warn about a changed host key, which is expected here.

## Verification

Work through all of these before deleting the old instance.

```
$ docker ps -a --format "{{.Names}}\t{{.Status}}"      # every service Up, bitwarden healthy
$ curl -sI https://<YOUR_DOMAIN>/api/version           # 200
$ curl -sI https://<YOUR_DOMAIN>/admin | grep -i x-frame-options   # DENY
$ docker exec fail2ban fail2ban-client status          # jails listed
$ docker exec backup ash /backup.sh local,rclone       # backup succeeds on the new host
$ cat /etc/os-release | grep VERSION                   # the new milestone
$ systemctl list-timers cos-update-reboot.timer --no-pager
```

Then log into the vault from a real client and confirm your entries and attachments are present. A vault that serves HTTP 200 is not the same as a vault with your data in it.

![Verifying the new instance is serving](images/cos-upgrade-05-verify.png)

<!-- Screenshot needed: a browser showing the vault login page served from the new instance, with the padlock and certificate visible. Redact the domain if you prefer. -->

## Rollback

Until you delete the old instance, rollback is cheap:

1. Stop the new instance
2. Detach the data disk from it
3. Reattach the disk to the old instance
4. Start the old instance and bring the stack up
5. Reassign the static IP to the old instance

This is the reason the old instance is deleted last, and only after a client login has confirmed the data.

## After the upgrade

Delete the old instance and its boot disk once you are satisfied. Boot disks are not always removed with the instance, so check:

```
$ gcloud compute disks list --filter="-users:*"
```

Anything listed there is unattached and still billing.

## Known limits

- The mount unit in Part 1 step 3 has not been verified across a COS milestone upgrade. Confirm it survives on the new instance before relying on it.
- This page assumes a single-instance deployment with no external load balancer. If you have put the vault behind a load balancer, the IP and certificate handling differ.
- Machine type is unchanged by this procedure. If you also want to change it, do so when creating the new instance in Part 2 step 3.

## See also

- [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
- [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup)
- `utilities/README-cos-updates.md` in the repository, for the in-milestone update timer
