A running Container-Optimized OS instance never moves to a newer milestone. Patches arrive within the milestone it was built on, and when that milestone stops shipping builds the instance stops receiving them. Moving milestones means building a new instance.

This page walks through it. Two scripts do the work:

| Script | When |
|---|---|
| `migrate-to-data-disk.sh` | Once, ever. Moves the vault onto its own disk. |
| `upgrade-cos.sh` | Every upgrade after that. |

Both live in `utilities/` in the repository; Step 5 downloads them.

Once the vault is on its own disk, upgrading never touches your data — the disk detaches from the old instance and attaches to the new one.

Everything runs in [Cloud Shell](https://shell.cloud.google.com/), which has `gcloud` already installed and authenticated. COS does not ship `gcloud`, so these cannot run on the instance itself.

Work through the verification steps rather than assuming success, and delete nothing until the vault serves from the new instance.

---

# Part 1 — Set up your session

## Step 1. Open Cloud Shell

Go to [shell.cloud.google.com](https://shell.cloud.google.com/) and wait for the prompt.

## Step 2. Set your project

A fresh Cloud Shell has no project selected, and every `gcloud compute` command
needs one. List what you have access to:

```
gcloud projects list
```

```
PROJECT_ID              NAME                 PROJECT_NUMBER
my-vault-project        My Vault Project     123456789012
```

Set it, substituting your own `PROJECT_ID`:

```
gcloud config set project my-vault-project
```

Confirm:

```
gcloud config get-value project
```

Without this, the next command fails with
`The required property [project] is not currently set`.

## Step 3. Set your instance name and zone

Find them:

```
gcloud compute instances list
```

You will see something like:

```
NAME       ZONE           MACHINE_TYPE  STATUS
bitwarden  us-central1-a  e2-micro      RUNNING
```

Set these once. Every later command uses them, so nothing below needs editing:

```
export INSTANCE=bitwarden
export ZONE=us-central1-a
```

Replace the two values with what the previous command showed.

---

# Part 2 — Do you need this?

## Step 4. Find what your instance is running

```
export MILESTONE=$(gcloud compute ssh $INSTANCE --zone $ZONE --command 'grep ^VERSION_ID= /etc/os-release' 2>/dev/null | cut -d= -f2 | tr -d '\r')
export SRC_IMAGE=$(gcloud compute ssh $INSTANCE --zone $ZONE --command 'curl -s -H "Metadata-Flavor: Google" http://metadata.google.internal/computeMetadata/v1/instance/image' 2>/dev/null | sed 's|.*/||' | tr -d '\r')
echo "milestone $MILESTONE, built from $SRC_IMAGE"
```

```
milestone 109, built from cos-stable-109-17800-0-51
```

If either comes back empty the SSH connection failed rather than the parsing:

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(status)'
```

## Step 5. Check whether it is still current

Ask which family that image belongs to, and whether it has been superseded:

```
gcloud compute images describe $SRC_IMAGE --project cos-cloud --format='value(family,deprecated.state)'
```

```
cos-stable	DEPRECATED
```

`DEPRECATED` here only means a newer build exists, which is true of almost every image eventually. It is not the interesting answer.

The question that matters is whether your **milestone** is still supported. Milestone-pinned families are always named `-lts`; the rolling channels (`cos-stable`, `cos-beta`, `cos-dev`) carry no milestone number, so an instance built from one still sits on whichever milestone that image came from.

```
gcloud compute images describe-from-family cos-$MILESTONE-lts --project cos-cloud --format='value(name)'
```

Three possible outcomes:

| Result | Meaning |
|---|---|
| An image name | That milestone is still supported. Upgrading is optional. |
| `NOT_FOUND` **and** the milestone once had an LTS family | Support has ended. This page applies. |
| `NOT_FOUND` **and** it never had one | You are on a beta or dev milestone. Move to an LTS one. |

Tell the last two apart by asking whether any image ever carried that family:

```
gcloud compute images list --project cos-cloud --show-deprecated --format="value(family)" | grep -cx "cos-$MILESTONE-lts"
```

A non-zero count means the family existed and has since been withdrawn — the second row. Zero means it never existed — the third. Either way you want to move.

## Step 6. See which milestones are available

```
gcloud compute images list --project cos-cloud --format="value(family)" | grep -E '^cos-[0-9]+-lts$' | sort -u -t- -k2 -n
```

```
cos-117-lts
cos-121-lts
cos-125-lts
cos-129-lts
```

The highest one listed is where you are going. The scripts pick it automatically; this is only so you know what to expect.

This works because `gcloud compute images list` omits deprecated images unless asked, so a family only appears while at least one of its images is current. Do not add `--show-deprecated` to answer this question: every individual build is marked deprecated once a newer one replaces it inside a perfectly healthy family, so the full listing reports live milestones as dead.

---

# Part 3 — Prepare

## Step 7. Record your backup encryption key

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'grep BACKUP_ENCRYPTION_KEY ~/bitwarden_gcloud/.env'
```

**Copy the value somewhere outside this instance — a password manager entry, not a note on the box.**

The scripts take a backup and download it into your Cloud Shell session. That archive is encrypted with this key, and the `.env` holding the key is *inside* the archive. Without it recorded separately, the backup cannot be opened.

## Step 8. Download the scripts

Three files: the two scripts and the shared library they both source. They must
sit in the same directory.

```
mkdir -p ~/bwgc && cd ~/bwgc
for f in lib-bwgc-cloudinit.sh migrate-to-data-disk.sh upgrade-cos.sh; do curl -fsSLO "https://raw.githubusercontent.com/dadatuputi/bitwarden_gcloud/master/utilities/$f"; done
chmod +x migrate-to-data-disk.sh upgrade-cos.sh
```

Check you have all three:

```
ls -l ~/bwgc
```

```
-rw-r--r-- 1 you you  2837 lib-bwgc-cloudinit.sh
-rwxr-xr-x 1 you you 10114 migrate-to-data-disk.sh
-rwxr-xr-x 1 you you 12863 upgrade-cos.sh
```

These delete instances and create disks. Read them before running them:

```
less migrate-to-data-disk.sh
```

---

# Part 4 — Move the vault onto its own disk

Run this once. Every future upgrade is Part 4 alone.

## Step 9. Start the migration

```
./migrate-to-data-disk.sh --instance $INSTANCE --zone $ZONE
```

## Step 10. Read the sizing decision

The script measures your vault and picks a disk size:

```
Vault is 1 GB; data disk will be 15GB (boot 10 GB, free tier 30 GB).
```

If your vault is close to filling the default, it offers to expand and warns you why that matters:

```
Vault is 13 GB, within 3 GB of filling a 15 GB disk.
Expanding the data disk to 20 GB.

WARNING: 20 GB of data plus a 10 GB boot disk is the whole 30 GB free tier
allowance, with nothing spare.
```

If nothing fits inside the free tier, it stops and tells you how to override.

## Step 11. Confirm the plan

```
=== Plan
  instance    bitwarden  (us-central1-a)
  deployment  /home/you/bitwarden_gcloud
  new disk    bwgc-data  15GB  pd-standard
  mounted at  /mnt/disks/bwgc
  This will reboot the instance to prove the mount survives.
Proceed? [y/N]
```

Type `y`.

## Step 12. Wait through the steps

The script reclaims disk space, backs up and verifies the archive, creates and formats the disk, copies the deployment across, and writes the layout into instance metadata.

That last part matters: COS mounts `/etc` on tmpfs, so a `.mount` unit written to `/etc/systemd/system` disappears at the next reboot. The layout goes into cloud-init instead, which reapplies on every boot.

## Step 13. Approve the reboot

```
Reboot bitwarden now to prove the mount survives? [y/N]
```

Type `y`. **This is deliberate.** A mount that does not come back after a reboot produces a vault that starts against an empty directory, and it is far better to discover that now than during an upgrade.

The instance takes a couple of minutes to return. The script waits, then prints the mount and the running containers.

## Step 14. Confirm the vault works

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'df -h /mnt/disks/bwgc && docker ps --format "{{.Names}}\t{{.Status}}"'
```

Then open your vault in a browser and log in. Check that your entries and attachments are there.

## Step 15. Remove the old copy

Only after that login succeeds:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'rm -rf ~/bitwarden_gcloud'
```

---

# Part 5 — Upgrade the milestone

## Step 16. Start the upgrade

```
./upgrade-cos.sh --instance $INSTANCE --zone $ZONE
```

## Step 17. Confirm the plan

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

Type `y`.

## Step 18. Note where your backup landed

```
backup pulled to /home/you/bitwarden_gcloud/bwgc-backups/bw_backup_....aes256
KEEP THIS until the new instance is confirmed working from a real client.
```

This is your rollback. It is encrypted with the key from Step 4.

## Step 19. Let it run

The script stops the stack, detaches the data disk, **deletes the old instance**, then creates the replacement with the disk attached from first boot.

Deleting first is deliberate: it keeps only one boot disk and one instance in existence, so neither the disk allowance nor the instance-hours allowance is drawn down twice. Your data is on the detached disk and in the backup you just downloaded.

There is no DNS step. The `ddns` container repoints your record when the stack starts.

## Step 20. Confirm the new instance

The new instance has a new name. Point your variable at it:

```
export INSTANCE=${INSTANCE}-129
```

Use whatever milestone number the script reported.

---

# Part 6 — Verify

## Step 21. Check the instance

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'grep -E "VERSION|BUILD_ID" /etc/os-release; docker --version; df -h /mnt/disks/bwgc; lsblk -o NAME,SIZE,TYPE | head -4'
```

You want the new milestone, a newer Docker, and the data disk mounted.

## Step 22. Check the containers

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker ps -a --format "{{.Names}}\t{{.Status}}"'
```

Every service `Up`, and `bitwarden` showing `healthy`.

## Step 23. Check fail2ban

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker exec fail2ban fail2ban-client status'
```

Jails should be listed. A count of `0` means fail2ban started but is protecting nothing.

## Step 24. Check backups work on the new host

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker exec backup ash /backup.sh local,rclone'
```

## Step 25. Check the vault from outside

Read the domain out of the vault's own configuration rather than typing it:

```
export DOMAIN=$(gcloud compute ssh $INSTANCE --zone $ZONE --command 'grep -E "^DOMAIN=" /mnt/disks/bwgc/bitwarden_gcloud/.env' 2>/dev/null | cut -d= -f2 | tr -d '\r"'"'"'')
echo "domain $DOMAIN"
```

```
domain vault.example.com
```

Check the vault answers:

```
curl -sI https://$DOMAIN/api/version | head -1
```

```
HTTP/2 200
```

And that the security headers reach subpaths, not just the root:

```
curl -sI https://$DOMAIN/admin | grep -i x-frame-options
```

```
x-frame-options: DENY
```

## Step 26. Log in from a real client

**Do this before deleting anything.** A vault returning `200` is not the same as a vault with your data in it. Check entries and attachments.

## Step 27. Look for anything still billing

```
gcloud compute disks list --filter='-users:*'
```

Anything listed is unattached and still counts against your 30 GB. Delete what you do not need.

---

# Rollback

The data disk is never rewritten by the upgrade, so it carries your vault either way.

**If the new milestone misbehaves**, run the same swap against the previous family:

```
./upgrade-cos.sh --instance $INSTANCE --zone $ZONE --image-family cos-125-lts
```

**If the data disk itself is lost**, restore from the archive downloaded in Step 18. On a fresh deployment, write a minimal `.env` containing only the key from Step 4 — the real `.env` comes back from inside the archive:

```
echo 'BACKUP_ENCRYPTION_KEY=paste-your-key-here' > .env
mkdir -p bitwarden/backups
cp ~/bwgc-backups/bw_backup_*.aes256 bitwarden/backups/
docker-compose up -d backup
docker-compose stop bitwarden
docker exec -it backup backup restore /data/backups/bw_backup_YYYY-MM-DD-HHMMSS.tar.gz.aes256
docker-compose up -d
```

---

# Reference

## Free tier

The Always Free tier covers **30 GB of standard persistent disk** and one `e2-micro` in `us-west1`, `us-central1` or `us-east1`.

- Only `pd-standard` is free. `pd-balanced` and `pd-ssd` charge from the first gigabyte. Both scripts pass `--type=pd-standard`.
- Snapshots are never free. Keeping "a snapshot of the last good image" is the one intuitive approach that generates a bill.
- The instance allowance is **by time, not by instance**. Two `e2-micro` instances running at once draw the same pool down at twice the rate, so `--overlap` costs instance-hours as well as disk. The default deletes first and avoids both.

## Sizing

```
within 3 GB of filling the default size?
  no  -> use the default (15 GB)
  yes -> room to expand?
           yes -> expand to the ceiling, with a warning
           no  -> stop, and offer --force
```

The ceiling is what the allowance leaves beside the boot disk, and the boot disk size comes from the image. With today's 10 GB minimum that is 20 GB, and it moves on its own if a milestone ever needs more.

| Vault | Data disk | Result |
|---|---|---|
| up to 11 GB | 15 GB | 25 GB total, 5 GB spare |
| 12–17 GB | 20 GB | prompts first, no margin left |
| 18 GB or more | stops | `--force --disk-size <size>` to accept the charge |

Google has declared a 10 GB minimum for every COS milestone since 2019, across 22 milestones. The scripts read it rather than assume it.

## Options

```
migrate-to-data-disk.sh
  --instance NAME       required
  --zone ZONE           required
  --disk-name NAME      default bwgc-data
  --disk-size SIZE      override the automatic size
  --mount PATH          default /mnt/disks/bwgc
  --reboot-time HH:MM   OS update reboot window, default 06:00
  --print-cloud-config  print the generated cloud-config and exit
  --yes                 skip prompts
  --force               size past the free tier and accept the charge
```

```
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

## What the update timer does not do

If you installed the timer from `utilities/`, it reboots into staged updates and keeps you patched **within** your milestone. It cannot move you between milestones, and once a milestone stops shipping it correctly finds nothing, forever.

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'systemctl list-timers cos-update-reboot.timer --no-pager'
```

The two are complements. Keep the timer; use these scripts to change milestone.

## Limits

- Assumes one instance, no external load balancer, and DNS handled by the `ddns` container. If you point DNS by hand, update it after the stack starts.
- SSH host keys change with the instance; your client will warn on first connection.
- `diskSizeGb` states what an image requires, not what its partitions consume. On a 30 GB disk COS uses 4.15 GB for OS partitions. Step 21 prints the split on the new instance.

## See also

- [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
- [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup)
- `utilities/README-cos-updates.md`
