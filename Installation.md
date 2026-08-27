Bitwarden self-hosted on Google Cloud's Always Free `e2-micro` instance.

> The result is free **unless** you exceed 1 GB of egress per month, or send egress to China or Australia. Choosing a region near you is the main thing that avoids that.

This was originally discussed [here](https://bradford.la/2020/self-host-bitwarden-on-google-cloud).

---

# Step 0. Prerequisites

- A Google Cloud account with billing enabled — the Always Free tier still requires it
- A domain name or DDNS account
  - Cloudflare is principally supported in this documentation
  - Any ddclient-compatible provider works: see [DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS)

> Already running on an f1-micro from before August 2021? See [f1-micro to e2-micro Migration](https://github.com/dadatuputi/bitwarden_gcloud/wiki/f1%E2%80%90micro-to-e2%E2%80%90micro-Migration) first.

---

# Step 1. Open Cloud Shell and set your project

Follow Steps 1 and 2 of [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup): open Cloud Shell and select your project.

Stop there and come back — the remaining steps on that page point at an existing instance, and you do not have one yet.

---

# Step 2. Choose your zone

The Always Free `e2-micro` exists only in `us-west1`, `us-central1` and
`us-east1`. An instance anywhere else is billed.

```
export ZONE=us-central1-a
export INSTANCE=bitwarden
```

Pick whichever of the three is nearest you. The
[Region Picker](https://cloud.withgoogle.com/region-picker/) helps, but the free
tier constrains the choice to those three.

> Running outside the free regions is supported and works identically — you are
> simply paying for the instance. Everything below is unchanged apart from the
> zone.

---

# Step 3. Choose a milestone

Container-Optimized OS ships in milestones. Pin to a **LTS** one: those get
about two years of security support. The rolling `cos-stable` family does not
pin anything, so an instance built from it lands on whatever milestone was
current that day and has no support window of its own.

```
gcloud compute images list --project cos-cloud --format="value(family)" | grep -E '^cos-[0-9]+-lts$' | sort -u -t- -k2 -n
```

```
cos-117-lts
cos-121-lts
cos-125-lts
cos-129-lts
```

Take the highest:

```
export COS_FAMILY=$(gcloud compute images list --project cos-cloud --format="value(family)" | grep -E '^cos-[0-9]+-lts$' | sort -t- -k2 -n | tail -1)
echo "$COS_FAMILY"
```

---

# Step 4. Prepare the disk layout

The vault goes on its own persistent disk, separate from the OS. That is what
makes future OS upgrades a disk reattach rather than a data migration — see
[Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS).

Container-Optimized OS mounts `/etc` on tmpfs, so a mount written to
`/etc/fstab` or `/etc/systemd/system` disappears at the next reboot. The mount
is declared in cloud-init instead, which reapplies on every boot.

Download the scripts — [Cloud Shell Setup, Step 5](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup#step-5-download-the-scripts) — then generate the configuration:

```
cd ~/bwgc
./migrate-to-data-disk.sh --print-cloud-config > cloud-config.yaml
```

Check it:

```
head -12 cloud-config.yaml
```

```
#cloud-config
bootcmd:
- fsck.ext4 -tvy /dev/disk/by-id/google-bwgc-data
- mkdir -p /mnt/disks/bwgc
- mount -t ext4 -o discard,defaults /dev/disk/by-id/google-bwgc-data /mnt/disks/bwgc
```

---

# Step 5. Create the disk and the instance

Create the data disk first, so it exists independently of any instance:

```
gcloud compute disks create bwgc-data --size 15GB --type pd-standard --zone $ZONE
```

Then the instance, attaching it:

```
gcloud compute instances create $INSTANCE --zone $ZONE --machine-type e2-micro --image-project cos-cloud --image-family $COS_FAMILY --boot-disk-size 10GB --boot-disk-type pd-standard --disk name=bwgc-data,device-name=bwgc-data,mode=rw,boot=no --metadata-from-file user-data=cloud-config.yaml --tags http-server,https-server --scopes compute-ro
```

What the less obvious flags do:

| Flag | Why |
|---|---|
| `--boot-disk-size 10GB` | The minimum COS declares. A clean deployment uses about 1 GB of it. |
| `--disk name=bwgc-data,...,boot=no` | Attaches the vault disk. Created separately, so deleting the instance never deletes it. |
| `device-name=bwgc-data` | Fixes the `/dev/disk/by-id/google-bwgc-data` path the mount relies on. |
| `--metadata-from-file user-data=` | cloud-init mounts the data disk on every boot. |
| `--scopes compute-ro` | Lets the instance check whether its own milestone is still supported. |

The `user-data` document does more than mount the disk: it starts the stack
once the mount exists and installs the supervisor and update-reboot timers.
See [Instance Metadata](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Instance-Metadata) for what it contains and why.

Boot and data together are 25 GB of the 30 GB free allowance, leaving 5 GB spare.

Confirm both exist:

```
gcloud compute instances list
gcloud compute disks list
```

---

# Step 6. Create firewall rules

Vaultwarden serves only over HTTPS, but port 80 is needed for Let's Encrypt
challenges:

```
gcloud compute firewall-rules create bitwarden-http-ingress --action allow --target-tags http-server --rules tcp:80
gcloud compute firewall-rules create bitwarden-https-ingress --action allow --target-tags https-server --rules tcp:443
```

---

# Step 7. Format the data disk

Connect to the instance:

```
gcloud compute ssh $INSTANCE --zone $ZONE
```

The disk is attached but blank. Format it once:

```
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/disk/by-id/google-bwgc-data
sudo mkdir -p /mnt/disks/bwgc
sudo mount -t ext4 -o discard,defaults /dev/disk/by-id/google-bwgc-data /mnt/disks/bwgc
sudo chown -R $(id -u):$(id -g) /mnt/disks/bwgc
```

Confirm:

```
df -h /mnt/disks/bwgc
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb         15G   24K   15G   1% /mnt/disks/bwgc
```

From here on cloud-init mounts it automatically at every boot; this format is
the only manual step.

---

# Step 8. Install the project onto the data disk

```
cd /mnt/disks/bwgc
git clone https://github.com/dadatuputi/bitwarden_gcloud.git
cd bitwarden_gcloud
```

Set up the `docker-compose` alias:

```
sh utilities/install-alias.sh
source ~/.bashrc
docker-compose version
```

```
Docker Compose version v2.36.1
```

---

# Step 9. Configure

```
cp .env.template .env
nano .env
```

The file is self-documenting. Four settings are required:

| Setting | Why |
|---|---|
| `DOMAIN` | The name the vault is served on. |
| `EMAIL` | Caddy's Let's Encrypt contact. The Caddyfile has `tls {$EMAIL}`, and Caddy cannot parse that line when it is empty, so the proxy will not start at all. |
| `BACKUP` | Turns backups on. The maintenance scripts back up before they move or replace anything and refuse to run without it. |
| `BACKUP_ENCRYPTION_KEY` | Encrypts those backups. Also required by the maintenance scripts. |

DDNS credentials go in `ddns/ddclient.conf`, not here.

- [Configure DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS) — required
- [Email Providers](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Email-Providers) — free SMTP relays
- [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup) — what `BACKUP` accepts

Restrict it, since it holds the admin token and backup encryption key:

```
chmod 600 .env
```

---

# Step 10. Start

```
docker-compose up -d
```

Watch Caddy negotiate a Let's Encrypt certificate:

```
docker-compose logs -f proxy
```

Then visit your `DOMAIN` in a browser. If something is wrong, the logs are the
place to look.

---

# Step 11. Turn on the things that tell you when something breaks

Two failures in this stack are silent by default: a backup that stops running,
and an OS milestone that leaves support. Both are checked weekly and e-mailed to
you, using the SMTP settings already in `.env`.

- [Configure Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup) — set `BACKUP_SCHEDULE` and `BACKUP_EMAIL_NOTIFY=true`, and the same job reports when a backup has not run or the milestone is withdrawn

Install the OS update timer, which reboots into staged updates within your
milestone:

```
./utilities/install-cos-update-reboot.sh
```

That prints a cloud-config and the command to apply it. See
[Automatic Restarts](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts).

---

# Optional configuration

- [Fail2ban](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Fail2ban)
- [Country-wide blocking](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Countryblock)

---

# Troubleshooting

```
docker ps
```

Shows what is running, or which container has failed.

```
docker-compose logs <container name>
```

Recent logs for one container, or all of them if you omit the name.

If the vault will not start after a reboot, check the data disk mounted:

```
df -h /mnt/disks/bwgc
```

An empty or missing mount means cloud-init did not run. Confirm the metadata is
still attached:

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(metadata.items.user-data)' | head -5
```

---

# Notes

For a pure Cloudflare approach, see [this issue](https://github.com/dadatuputi/bitwarden_gcloud/issues/5).
