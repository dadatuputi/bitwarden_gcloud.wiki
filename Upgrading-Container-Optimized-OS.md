A running Container-Optimized OS instance never moves to a newer milestone. Patches arrive within the milestone it was built on, and when that milestone stops shipping builds the instance stops receiving them. Moving milestones means building a new instance.

Two scripts do it. Run both from [Cloud Shell](https://shell.cloud.google.com/) — they need `gcloud`, which COS does not ship.

```
utilities/migrate-to-data-disk.sh   once, ever: move the vault to its own disk
utilities/upgrade-cos.sh            every upgrade after that
```

Once the vault is on its own disk, an upgrade never touches your data — the disk detaches from the old instance and attaches to the new one.

> **Status.** Individual commands here are verified against a live COS 109 host. The end-to-end run has not been performed. Work through the verification section rather than assuming success, and delete nothing until the vault serves from the new instance.

## Are you on a supported milestone?

```
$ grep -E 'VERSION|BUILD_ID' /etc/os-release
VERSION=109
BUILD_ID=17800.570.50
```

Ask whether that milestone's image family still exists. Google withdraws the family pointer at end of support:

```
$ gcloud compute images describe-from-family cos-109-lts --project cos-cloud
ERROR: (gcloud.compute.images.describe-from-family) NOT_FOUND: The resource
'projects/cos-cloud/global/images/family/cos-109-lts' was not found
```

That error **is** the end-of-support signal. A supported milestone answers:

```
$ gcloud compute images describe-from-family cos-129-lts --project cos-cloud \
    --format='value(name,diskSizeGb)'
cos-129-19506-299-161	10
```

List everything currently published:

```
$ for m in 117 121 125 129 133 137; do
    printf '%-14s ' "cos-$m-lts"
    gcloud compute images describe-from-family "cos-$m-lts" --project cos-cloud \
      --format='value(name)' 2>/dev/null || echo 'not published'
  done
```

Do not read *image* deprecation to answer this. Every individual build is marked deprecated as a newer one supersedes it inside a perfectly healthy family, so an image listing reports live milestones as dead.

## What the update timer does not do

If you installed the timer from `utilities/`, it reboots into staged updates and keeps you patched **within** your milestone. It cannot move you between milestones, and once a milestone stops shipping it correctly finds nothing, forever.

```
$ systemctl list-timers cos-update-reboot.timer --no-pager
$ journalctl -u cos-update-reboot.service --no-pager | tail -5
cos-update-reboot: nothing staged, not rebooting
```

The two are complements. Keep the timer; use these scripts to change milestone.

## Before you start

**Record `BACKUP_ENCRYPTION_KEY` somewhere off the instance.**

```
$ grep BACKUP_ENCRYPTION_KEY .env
```

The scripts take a backup and pull it into your Cloud Shell session. That archive is encrypted with this key, and the `.env` holding the key is *inside* the archive. Without it separately recorded, the backup is inert.

**Get the repository into Cloud Shell:**

```
$ git clone https://github.com/dadatuputi/bitwarden_gcloud.git
$ cd bitwarden_gcloud
$ gcloud compute instances list
NAME       ZONE           MACHINE_TYPE  STATUS
bitwarden  us-central1-a  e2-micro      RUNNING
```

## Free tier arithmetic

The Always Free tier covers **30 GB of standard persistent disk**. Two things bill quietly:

- Only `pd-standard` is free. `pd-balanced` and `pd-ssd` charge from the first gigabyte. Both scripts pass `--type=pd-standard`.
- Snapshots are never free. Keeping "a snapshot of the last good image" is the one intuitive approach that generates a bill.
- The instance allowance is **by time, not by instance**. Two `e2-micro` instances running at once draw down the same pool at twice the rate, so `--overlap` costs instance-hours as well as disk. The default deletes first and avoids both.

Sizing:

| | |
|---|---|
| Boot disk | Whatever the image declares it needs — 10 GB for every milestone since 2019 |
| Data disk | 15 GB, expanded toward the ceiling if the vault is close to filling it |
| Steady state | 25 GB, leaving 5 GB spare |

`upgrade-cos.sh` deletes the old instance before creating its replacement, so a second boot disk never coexists with the first, and 25 GB is the peak.

It reads the requirement rather than assuming it:

```
$ gcloud compute images describe-from-family cos-129-lts --project cos-cloud \
    --format='value(diskSizeGb)'
10
```

If a future milestone ever declares more than 15 GB, boot plus data would exceed the free tier. The script stops rather than start billing quietly:

```
STOPPING: cos-141-lts requires a 16GB boot disk.

The data disk is 15GB and the free tier covers 30GB of pd-standard in total,
so a 16GB boot disk alongside it would bill.
```

That has never happened across 22 milestones and seven years, but it needs a decision rather than a default if it does.

## Part 1: move the vault to its own disk

Run once. Every later upgrade is Part 2 alone.

```
$ ./utilities/migrate-to-data-disk.sh --instance bitwarden --zone us-central1-a
```

It prints a plan and asks before proceeding:

```
=== Plan
  instance    bitwarden  (us-central1-a)
  deployment  /home/you/bitwarden_gcloud
  new disk    bwgc-data  auto  pd-standard
  mounted at  /mnt/disks/bwgc
  This will reboot the instance to prove the mount survives.
Proceed? [y/N]
```

What it does, in order:

1. **Reclaims space** — prunes unused images and clears the vault log. On a long-running host this is often several gigabytes.
2. **Backs up and verifies** — runs the real scheduled job, then confirms the archive decrypts and contains `db.sqlite3`.
3. **Sizes and creates the data disk.** The vault is measured, then:

```
within 3 GB of filling the default size?
  no  -> use the default (15 GB)
  yes -> room to expand?
           yes -> expand to the free tier ceiling, with a warning
           no  -> stop, and offer --force
```

The ceiling is whatever the allowance leaves beside the boot disk, so it moves on its own if a milestone ever needs more. With today's 10 GB boot disk that is 20 GB:

| Vault | Data disk | Result |
|---|---|---|
| up to 11 GB | 15 GB | 25 GB total, 5 GB spare |
| 12–17 GB | 20 GB | prompts — 30 GB total, **no margin left** |
| 18 GB or more | stops | `--force --disk-size <size>` to accept the charge |

```
Vault is 1 GB; data disk will be 15GB (boot 10 GB, free tier 30 GB).
```

The middle case warns before proceeding: 20 GB of data alongside a 10 GB boot disk is the entire allowance. A later milestone needing a bigger boot disk would no longer fit, and disks cannot be shrunk — moving to a smaller one means creating it and restoring onto it.

4. **Formats and copies** the deployment across.
5. **Writes the layout into instance metadata** as cloud-init. This matters: COS mounts `/etc` on tmpfs, so a `.mount` unit written to `/etc/systemd/system` disappears at the next reboot. cloud-init reapplies on every boot and is the mechanism Google documents.
6. **Reboots and verifies the mount returned** — deliberately, before you trust it.

Afterwards the old copy is still in place. Log into the vault from a real client, confirm your entries, then:

```
$ gcloud compute ssh bitwarden --zone us-central1-a --command 'rm -rf ~/bitwarden_gcloud'
```

## Part 2: upgrade the milestone

```
$ ./utilities/upgrade-cos.sh --instance bitwarden --zone us-central1-a
```

It resolves the newest live LTS family itself:

```
=== Resolving the target milestone
newest live LTS family: cos-129-lts

=== Plan
  from        bitwarden   (COS milestone 109)
  to          bitwarden-129  (cos-129-lts, 10GB pd-standard)
  data disk   bwgc-data  ->  /mnt/disks/bwgc
  zone        us-central1-a
Proceed? [y/N]
```

Then:

1. Backs up, verifies, and **pulls the archive into Cloud Shell** — `./bwgc-backups/`. Not every deployment has rclone configured, and this is run by hand, so a local copy is the one rollback that can be guaranteed.
2. Stops the stack, unmounts, detaches the data disk.
3. **Deletes the old instance**, then creates the replacement with the data disk attached from first boot, so cloud-init finds it.
4. Starts the stack and verifies.

Deleting first is deliberate. The boot disk holds nothing unique — the OS is read-only and Docker images re-pull for free — and it keeps only one boot disk in existence, leaving the rest of the allowance for data. `--overlap` keeps the old instance until the new one verifies, which only fits the free tier when the data disk is 10 GB or smaller.

No `--address` flag, and none needed: the `ddns` container repoints DNS when the stack starts.

## Verification

Work through all of it before deleting anything.

```
$ gcloud compute ssh bitwarden-129 --zone us-central1-a
$ grep -E 'VERSION|BUILD_ID' /etc/os-release      # the new milestone
$ docker --version                                # newer engine
$ df -h /mnt/disks/bwgc                           # data disk mounted
$ lsblk -o NAME,SIZE,TYPE | head -4               # boot disk split
$ docker ps -a --format '{{.Names}}\t{{.Status}}' # all Up, bitwarden healthy
$ docker exec fail2ban fail2ban-client status     # jails listed, not 0
$ docker exec backup ash /backup.sh local,rclone  # backups work on the new host
$ systemctl list-timers cos-update-reboot.timer --no-pager
```

Then from outside:

```
$ curl -sI https://YOUR_DOMAIN/api/version | head -1
HTTP/2 200
$ curl -sI https://YOUR_DOMAIN/admin | grep -i x-frame-options
x-frame-options: DENY
```

**Then log in from a real client and check your entries and attachments.** A vault returning 200 is not the same as a vault with your data in it.

## Rollback

The data disk is never rewritten by `upgrade-cos.sh`, so it carries your vault either way. Rolling back is the same swap against the previous family:

```
$ ./utilities/upgrade-cos.sh --instance bitwarden-129 --zone us-central1-a \
    --image-family cos-125-lts
```

If the data disk itself is ever lost, restore from the archive pulled into Cloud Shell. Write a minimal `.env` containing only the key you recorded, restore, and the real `.env` comes back from inside the archive:

```
$ echo 'BACKUP_ENCRYPTION_KEY=<the key you recorded>' > .env
$ mkdir -p bitwarden/backups
$ cp ~/bwgc-backups/bw_backup_*.aes256 bitwarden/backups/
$ docker-compose up -d backup
$ docker-compose stop bitwarden
$ docker exec -it backup backup restore /data/backups/bw_backup_<...>.aes256
$ docker-compose up -d
```

## Afterwards

Check for disks nothing is using — they bill against your 30 GB:

```
$ gcloud compute disks list --filter='-users:*'
```

## Options

```
migrate-to-data-disk.sh
  --instance NAME       required
  --zone ZONE           required
  --disk-name NAME      default bwgc-data
  --disk-size SIZE      override the automatic size (default 15GB)
  --force               size past the free tier and accept the charge
  --mount PATH          default /mnt/disks/bwgc
  --reboot-time HH:MM   OS update reboot window, default 06:00
  --print-cloud-config  print the generated cloud-config and exit
  --yes                 skip prompts

upgrade-cos.sh
  --instance NAME       required
  --zone ZONE           required
  --new-instance NAME   default NAME-<milestone>
  --image-family FAM    default: newest live cos-*-lts
  --boot-size SIZE      default 10GB, raised to the image minimum if higher
  --overlap             keep the old instance until the new one verifies
  --keep-old            never delete the old instance
  --yes                 skip prompts
```

## Limits

- The end-to-end rebuild has not been performed. Individual commands are verified against a live milestone 109 host.
- Assumes one instance, no external load balancer, and DNS handled by the `ddns` container. If you point DNS by hand, update it after the stack starts.
- SSH host keys change with the instance; your client will warn.
- `diskSizeGb` states what the image needs, not what its partitions consume. On a 30 GB disk COS uses 4.15 GB for OS partitions; the verification step prints the split on the new instance.

## See also

- [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
- [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup)
- `utilities/README-cos-updates.md`
