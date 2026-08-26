A running Container-Optimized OS instance never moves to a newer COS milestone. Patches arrive within the milestone it was built on, and when that milestone stops shipping builds the instance stops receiving them. Moving to a newer milestone means building a new instance.

That sounds heavy. It is not. Everything that must survive is about **16 MB** — the database, attachments, sends, the RSA keys and `.env` — and the `backup` container already packages exactly that into one encrypted file. So this is a restore, not a data migration.

> **Scope and status.** Written against a working deployment on milestone 109 and Google's COS documentation. Individual commands have been verified on a live host; the end-to-end rebuild has not been performed. Treat the verification section as mandatory, and delete nothing until the new instance is serving.

## Do you need this?

Check what your instance is running:

```
$ grep -E "VERSION|BUILD_ID" /etc/os-release
VERSION=109
BUILD_ID=17800.570.50
```

Then compare against the milestones Google still publishes:

```
$ gcloud compute images list --project cos-cloud --filter="family~cos.*lts" \
    --format="table(family,name,creationTimestamp)"
```

![Checking available COS images](images/cos-upgrade-01-image-list.png)

<!-- Screenshot needed: output of the gcloud compute images list command in Cloud Shell, showing the currently published cos-*-lts families. Crop to the table. -->

LTS milestones are supported for about two years. If your milestone's newest build is many months old, it has stopped shipping and this page applies. Milestone 109's last build was `cos-109-17800-570-50`, dated September 2025.

## What the update timer does, and does not do

`utilities/install-cos-update-reboot.sh` installs a timer that reboots into staged updates. That keeps you patched **within** your milestone.

| | Timer handles it | Needs this page |
|---|---|---|
| Security patch inside your milestone | Yes | No |
| Moving to a newer milestone | No | Yes |
| A milestone that has stopped shipping builds | No | Yes |

They are complements. Install the timer regardless; it is what keeps you current between rebuilds. But once a milestone goes quiet, the timer correctly finds nothing, forever.

## Why this is a rebuild rather than a resize

Two Google Cloud constraints make the obvious shortcuts impossible:

- A running instance cannot change COS milestone. The OS image is the boot disk.
- **Persistent disks cannot be made smaller.** Google's documentation is explicit: "You can't reduce the size of a disk." Creating a disk from a snapshot does not help either — the new disk must be at least as large as the source.

So you cannot shrink your current disk to make room beside it. You build a smaller new instance and restore into it.

## Free tier arithmetic

The Always Free tier gives one `e2-micro`, 1 GB of egress per month, and **30 GB of standard persistent disk**. Two things quietly generate charges:

- **Only `pd-standard` is free.** `pd-balanced` and `pd-ssd` bill from the first gigabyte. Always pass `--type=pd-standard`.
- **Snapshots are never free.** They carry monthly storage charges for as long as they exist, so keeping "a snapshot of the last good image" is precisely the approach that produces a bill. A detached disk is the free way to hold a rollback, because it counts against the same 30 GB.

The default install uses a 30 GB boot disk, which consumes the entire allowance and leaves no room beside it. A clean deployment uses about **1.2 GB**. Choosing a smaller disk on the way through is what makes every future upgrade free and overlappable.

COS reserves roughly 4.2 GB for its dual root partitions, OEM and ESP, regardless of disk size:

| Boot disk | Usable stateful | Disks that fit in 30 GB | Overlap during an upgrade |
|---|---|---|---|
| **10 GB** | ~5.8 GB | **3** | Full — old, new, and a retained rollback |
| 15 GB | ~10.8 GB | 2 | Old and new, no retained rollback |
| 30 GB (current default) | ~25.8 GB | 1 | None — the backup is your only rollback |

**10 GB is the recommendation.** At ~1.2 GB of real usage that is about 20% full, and it is the only size where the old instance, the new instance, and a retained rollback disk all fit inside the free tier at once.

Your first upgrade is the exception: you are on a 30 GB disk today and cannot shrink it, so the old and new instances cannot coexist for free. Options are covered at step 4.

## Step 1: slim down

Do this before backing up. It is what makes a 10 GB target obviously safe, and it is worth doing even if you are not upgrading yet.

```
$ docker image prune -a
$ docker system df
```

On a long-running deployment most images are stale. One host reclaimed 2.6 GB here, with 33 images present and only 6 in use.

Then clear the vault log. `vaultwarden` has no rotation, and older deployments ran at `info`, which logs a request/response pair for every HTTP call:

```
$ ls -lh bitwarden/bitwarden.log
$ docker-compose stop bitwarden
$ : > bitwarden/bitwarden.log
$ docker-compose start bitwarden
```

One host had 595 MB across 5.8 million lines, with entries going back to 2020. Recent versions of this repository default `LOG_LEVEL` to `warn`, which prevents recurrence; clearing the file handles the history.

Local backups do not need to move either. If `rclone` is configured they are already offsite.

## Step 2: back up, and verify it

**Record your `BACKUP_ENCRYPTION_KEY` now, from `.env`, somewhere outside this instance.** You will need it before you can restore, and it is inside the encrypted archive. Losing it means losing the backup.

```
$ grep BACKUP_ENCRYPTION_KEY .env
$ docker exec backup ash /backup.sh local,rclone
INFO: Created backup at: /data/backups/bw_backup_YYYY-MM-DD-HHMMSS.tar.gz.aes256
INFO: Performing 'local' backup...   INFO: Backup to local completed
INFO: Performing 'rclone' backup...  INFO: Backup to rclone completed
```

A backup you have not opened is a hypothesis. Confirm the archive decrypts and holds the database:

```
$ docker exec backup sh -c 'openssl enc -d -aes256 -salt -pbkdf2 \
    -pass pass:"$BACKUP_ENCRYPTION_KEY" \
    -in /data/backups/<backup-file> | tar tzf - | grep -v attachments/'
db.sqlite3
.env
data/rsa_key.der
...
```

Then get the file off the instance. Keep at least two copies — the rclone remote and your own machine:

```
$ gcloud compute scp <INSTANCE>:~/bitwarden_gcloud/bitwarden/backups/<backup-file> . --zone=<ZONE>
```

Two copies of a 14 MB file is a stronger rollback than one 30 GB disk you cannot afford to keep.

## Step 3: create the new instance

```
$ gcloud compute instances create bitwarden-new \
    --zone=<ZONE> \
    --machine-type=e2-micro \
    --image-family=cos-<CURRENT_LTS>-lts \
    --image-project=cos-cloud \
    --boot-disk-size=10GB \
    --boot-disk-type=pd-standard
```

As of August 2026 the current LTS is **129** (Docker 27.5.1, containerd 2.2.6, kernel 6.12.x). Confirm against the image list from the top of this page rather than trusting that number to stay current.

Note there is no `--address` flag. You do not need a reserved IP: the `ddns` container updates your DNS record when the stack starts. That is the single biggest simplification available here, and it is already part of this deployment.

![Creating the replacement instance](images/cos-upgrade-02-create-instance.png)

<!-- Screenshot needed: Compute Engine > Create instance with the Boot disk section expanded, showing the Container-Optimized OS image, 10 GB size, and Standard persistent disk type. Highlight the disk type field. -->

## Step 4: handling the free tier during the first upgrade

Because your existing disk is 30 GB and cannot shrink, the old and new instances cannot both exist inside the free tier. Pick one:

**Accept a fraction of a cent.** Run both for the hour or two the upgrade takes. Standard persistent disk is $0.040/GB/month, prorated, so 10 GB over for two hours is roughly $0.0001. The old instance stays available as an instant rollback the whole time.

**Or delete first, for provably zero.** Delete the old instance before creating the new one, with your verified backup held in two places as the rollback. Nothing overlaps and nothing bills. This is the stricter choice and it depends entirely on step 2 having been done properly.

Every subsequent upgrade avoids the question entirely: once you are on a 10 GB disk, three disks fit inside 30 GB.

## Step 5: restore

On the new instance, clone the repository and install the helpers:

```
$ git clone https://github.com/dadatuputi/bitwarden_gcloud.git
$ cd bitwarden_gcloud
$ ./utilities/install-alias.sh
$ ./utilities/install-cos-update-reboot.sh
```

Now the part people get stuck on. The archive is encrypted with `BACKUP_ENCRYPTION_KEY`, and the `.env` holding that key is *inside* the archive. Break the loop by writing a minimal `.env` containing only the key you recorded in step 2:

```
$ echo 'BACKUP_ENCRYPTION_KEY=<the key you recorded>' > .env
```

Copy the backup file into place, bring up the backup container alone, and restore:

```
$ mkdir -p bitwarden/backups
$ gcloud compute scp <backup-file> bitwarden-new:~/bitwarden_gcloud/bitwarden/backups/ --zone=<ZONE>
$ docker-compose up -d backup
$ docker exec -it backup backup restore /data/backups/<backup-file>
```

The restore delivers the real `.env`, complete with your domain, SMTP settings and admin token. Then start everything:

```
$ docker-compose up -d
```

## Step 6: verification

Work through all of these before deleting anything.

```
$ docker ps -a --format "{{.Names}}\t{{.Status}}"          # all Up, bitwarden healthy
$ curl -sI https://<YOUR_DOMAIN>/api/version               # 200
$ curl -sI https://<YOUR_DOMAIN>/admin | grep -i x-frame   # DENY
$ docker exec fail2ban fail2ban-client status              # jails listed, not 0
$ docker exec backup ash /backup.sh local,rclone           # backup works on the new host
$ grep -E "VERSION|BUILD_ID" /etc/os-release               # the new milestone
$ systemctl list-timers cos-update-reboot.timer --no-pager
```

![Verifying the new instance is serving](images/cos-upgrade-03-verify.png)

<!-- Screenshot needed: browser showing the vault login page served from the new instance, padlock and certificate visible. Redact the domain if preferred. -->

Then **log in from a real client** and confirm your entries and attachments are there. A vault returning HTTP 200 is not the same as a vault containing your data.

## Step 7: retire the old instance

Only after a successful client login.

```
$ gcloud compute instances delete <OLD_INSTANCE> --zone=<ZONE>
```

![Deleting the old instance](images/cos-upgrade-04-delete-old.png)

<!-- Screenshot needed: the Compute Engine delete-instance confirmation dialog, showing the boot disk deletion checkbox. Highlight that checkbox. -->

Check the confirmation carefully. Boot disks are not always removed with their instance, and an orphaned disk keeps billing against your 30 GB:

```
$ gcloud compute disks list --filter="-users:*"
```

Anything listed there is unattached. From here on you are on a 10 GB disk, and the next upgrade can keep the previous disk as a rollback within the free tier.

## Rollback

Before you delete the old instance, rollback is to start it again and let `ddns` repoint DNS.

Afterwards, rollback is the backup: create an instance from the old milestone and run step 5 against the archive you kept. This is the reason step 2 insists on two copies and on verifying the archive opens.

## Known limits

- The end-to-end rebuild has not been performed; individual commands have been verified on a live milestone 109 host.
- Assumes a single instance with no external load balancer, and DNS handled by the `ddns` container. If you point DNS manually, update it at step 5 rather than relying on automatic propagation.
- SSH host keys change with the instance. Your client will warn; that is expected.
- Machine type is unchanged. Change it at step 3 if you also want to.

## Appendix: keeping vault data on a separate disk

An alternative is to hold the vault on its own persistent disk, so an upgrade becomes a detach and reattach with no restore at all.

For most deployments this is not worth it. It optimises an operation performed roughly once every two years, at the cost of permanent setup complexity — a `systemd` `.mount` unit generated with `systemd-escape`, an extra disk against the 30 GB allowance, and a reboot test before it can be trusted. Moving 16 MB via a backup you should be testing anyway is simpler and exercises your restore path.

It earns its place if you rebuild frequently, or if your attachments have grown to where a restore is slow. Mount the disk under `/mnt/disks/`, which also gives you an `exec`-capable persistent path — useful on COS, where `/home`, `/var` and `/tmp` are all mounted `noexec`.

## See also

- [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
- [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup)
- `utilities/README-cos-updates.md`, for the in-milestone update timer
