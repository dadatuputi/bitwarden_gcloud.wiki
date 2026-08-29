A running Container-Optimized OS instance never moves to a newer milestone. Patches arrive within the milestone it was built on, and when that milestone stops shipping builds the instance stops receiving them. Moving milestones means building a new instance.

`upgrade-cos.sh` does it. Run it in [Cloud Shell](https://shell.cloud.google.com/), which has `gcloud` installed and authenticated. Container-Optimized OS does not ship it.

> **Prerequisite.** Your vault must already be on its own persistent disk. If it is not, do [Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk) first: once, then never again. Check with:
>
> ```
> gcloud compute ssh $INSTANCE --zone $ZONE --command 'df -h /mnt/disks/bwgc'
> ```

Work through the verification steps rather than assuming success, and delete nothing until the vault serves from the new instance.

> **Just finished the migration?** Your session variables are set and the
> scripts are downloaded, so start at
> [Part 1](#part-1-confirm-you-need-this) to confirm the milestone, then
> [Part 2](#part-2-upgrade).

---

# Which page do you need?

Upgrading is a swap: the vault's disk detaches from the old instance and attaches to a new one. That only works if the vault is already on its own disk.

Check:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'df -h /mnt/disks/bwgc'
```

| Result | Go to |
|---|---|
| A filesystem is listed | **You are in the right place.** Continue below. |
| `No such file or directory` | [Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk) first: once, then never again. It ends by sending you back here. |

Instances built before this layout existed, or from the older Installation instructions, keep everything on the boot disk and need the migration once.

---

# Before you start

Work through [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup) first. It opens Cloud Shell, sets your project, exports `INSTANCE` and `ZONE`, records your backup encryption key, and downloads the scripts.

Everything below assumes those are done. If your Cloud Shell has timed out since, go back to the script directory and re-export the two variables:

```
cd ~/bwgc
export INSTANCE=bitwarden
export ZONE=us-central1-a
```

The script downloads your backup into `bwgc-backups/` beside wherever you run
it, so run it from `~/bwgc` and the paths on this page are correct.

---

# Part 1. Confirm you need this

## Step 1. Find what your instance is running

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

## Step 2. Check whether it is still current

Ask which family that image belongs to, and whether it has been superseded:

```
gcloud compute images describe $SRC_IMAGE --project cos-cloud --format='value(family,deprecated.state)'
```

```
cos-stable	DEPRECATED
```

A blank second field means the family is not deprecated at all, which is what a
live LTS milestone returns. `DEPRECATED` only means a newer build exists, which
is true of almost every image eventually. It is not the interesting answer.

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

If you got `NOT_FOUND`, you want to move either way, so you can stop here and carry on.

<details>
<summary>Telling the two <code>NOT_FOUND</code> cases apart (optional, slow)</summary>

Ask whether any image ever carried that family. This walks every image in
`cos-cloud` and takes about a minute:

```
gcloud compute images list --project cos-cloud --show-deprecated --format="value(family)" | grep -cx "cos-$MILESTONE-lts"
```

A non-zero count means the family existed and has since been withdrawn. Zero
means it never existed and you are on a beta or dev milestone.

</details>

## Step 3. See which milestones are available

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

# Part 2. Upgrade

## Step 4. Start the upgrade

```
./upgrade-cos.sh --instance $INSTANCE --zone $ZONE
```

## Step 5. Confirm the plan

```
=== Resolving the target milestone
newest live LTS family: cos-129-lts
data disk read from bitwarden: bwgc-data

=== Plan
  from        bitwarden   (COS milestone 109)
  to          bitwarden-129  (cos-129-lts, 10GB pd-standard)
  data disk   bwgc-data  ->  /mnt/disks/bwgc
  zone        us-central1-a

  bitwarden and its boot disk are DELETED before the replacement is built.
  bwgc-data is detached first and keeps your vault. There is no way back
  to the old milestone afterwards.
Proceed? [y/N]
```

Type `y`.

## Step 6. Note where your backup landed

```
backup pulled to /home/you/bwgc/bwgc-backups/bw_backup_....aes256
KEEP THIS until the new instance is confirmed working from a real client.
It is encrypted with BACKUP_ENCRYPTION_KEY from your .env. Without that key it
is useless -- record it now.
```

This is your rollback. If the script reported that it is NOT encrypted, the file in `bwgc-backups/` is a readable copy of your vault: keep it off shared machines and delete it once the new instance is confirmed. Otherwise it is encrypted with the key you recorded in [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup).

## Step 7. Stay at the keyboard

The script asks two questions on a normal run, and the second comes after your vault
is already offline.

| Prompt | When | What it means |
|---|---|---|
| `Proceed?` | immediately | The plan from Step 5. Already answered. |
| `Continue with no network tags?` | before anything is stopped, vault still serving | Your instance carries no `http-server` / `https-server` tags, so the replacement would serve only on localhost. Answer `n` and fix the tags first, unless you are on the tunnel path where no tags is correct. |
| `Delete ... now, before the replacement exists?` | after the stack is stopped and the data disk detached | Destroys the old instance so only one boot disk exists at a time. Your data is on the detached disk and in the backup from Step 6. |

Answering `n` at the delete prompt stops the run with the old instance shut down
and the data disk detached. Nothing is lost, but the vault stays offline and
re-running does not fix it, because the script cannot ssh into a stopped
instance. Put it back by hand:

```
gcloud compute instances attach-disk $INSTANCE --disk bwgc-data --device-name bwgc-data --zone $ZONE
gcloud compute instances start $INSTANCE --zone $ZONE
```

Confirm `df -h /mnt/disks/bwgc` and `docker ps`, then start again from Step 4
when you are ready.

Others appear depending on your deployment, including
`Continue without a local copy?` and `Continue and let the external IP change?`.
Read each one rather than assuming it is the delete prompt.

All read `[y/N]` and default to no, so each needs a typed `y`. The vault keeps
serving until immediately before the delete prompt, so answering `n` at the tags
or IP prompt costs nothing. From the delete prompt onward the vault is down and
the script waits indefinitely, so do not walk away there.

Then it runs. The script stops the stack, detaches the data disk, **deletes the old instance**, then creates the replacement with the disk attached from first boot.

Deleting first is deliberate: it keeps only one boot disk and one instance in existence, so neither the disk allowance nor the instance-hours allowance is drawn down twice. Your data is on the detached disk and in the backup you just downloaded.

Deleting an instance releases its external IP unless that address is reserved,
and a released address returns to Google's pool for someone else to receive. The
script therefore reserves the address before deleting, so the replacement comes
up on the same IP and your DNS record stays correct. It reports the address it
reserved.

`--no-reserve-ip` skips that. The replacement then gets a different address, and
any DNS record pointing at the old one is stale until you change it. The `ddns`
container repoints the record on its own only if you configured it with a
provider and credentials; an unconfigured `ddns` logs `no hosts to update` and
does nothing.

## Step 8. Confirm the new instance

The new instance has a new name. Point your variable at it:

```
export INSTANCE=${INSTANCE}-129
```

Use whatever milestone number the script reported.

---

# Part 3. Verify

## Step 9. Check the instance

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'grep -E "VERSION|BUILD_ID" /etc/os-release; docker --version; df -h /mnt/disks/bwgc; lsblk -o NAME,SIZE,TYPE | head -4'
```

You want the new milestone, a newer Docker, and the data disk mounted.

## Step 10. Check the containers

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker ps -a --format "{{.Names}}\t{{.Status}}"'
```

Every service `Up`, and `bitwarden` showing `healthy`.

## Step 11. Check fail2ban

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker exec fail2ban fail2ban-client status'
```

Jails should be listed. A count of `0` means fail2ban started but is protecting nothing.

## Step 12. Check backups work on the new host

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker exec backup ash /backup.sh local'
```

Success is a new file in the backups directory. Confirm it:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'ls -lt /mnt/disks/bwgc/bitwarden_gcloud/bitwarden/backups/ | head -3'
```

The newest `bw_backup_` entry should carry today's timestamp and a non-zero
size.

## Step 13. Check the vault from outside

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

## Step 14. Log in from a real client

Do this before deleting anything. A vault returning `200` is not the same as a vault with your data in it. Check entries and attachments.

## Step 15. Look for anything still billing

```
gcloud compute disks list --filter='-users:*'
gcloud compute addresses list --filter='status!=IN_USE'
```

Any disk listed is unattached and still counts against your 30 GB. Any address
listed is reserved but attached to nothing, which bills on its own. The upgrade
reserves your external IP in Step 7 so the replacement keeps it, and that
reservation outlives the instance. Delete what you do not need:

```
gcloud compute addresses delete NAME-FROM-THE-LISTING-ABOVE --region ${ZONE%-*}
```

Take the name from the listing above rather than constructing it. The script
names the reservation after the instance it *upgraded*, not the replacement, so
after Step 8 redefined `INSTANCE` it no longer matches: upgrading `bitwarden`
leaves `bitwarden-ip`, not `bitwarden-129-ip`. `${ZONE%-*}` is the zone without
its trailing letter, so `us-central1-a` becomes `us-central1`.

On a successful upgrade both listings are usually empty, because the address is
still attached to the new instance. Nothing to do is the normal outcome.

---

# Rollback

If the new milestone misbehaves, build another instance on the previous family.
This is not a way back to the instance you deleted. It is the same one-way swap
run again, and it deletes the current instance and its boot disk exactly as
before, with the same prompts and the same backup. Stay at the keyboard for
Step 7's prompts, and work through Steps 9 to 15 afterwards. Give the replacement an explicit name. By this point `$INSTANCE` is the
suffixed one, and without `--new-instance` you get names like
`bitwarden-129-125`:

```
./upgrade-cos.sh --instance $INSTANCE --zone $ZONE --new-instance bitwarden-rollback --image-family cos-125-lts
```

The data disk is never rewritten by the upgrade, so it carries your vault either
way.

---

## If the data disk itself is lost

This is the only path that needs the downloaded archive. Read it through before
starting.

Three things are worth knowing first, because none is obvious:

- **The restore writes `.env` to the wrong place for compose.** With
  `BACKUP_ENV=true` the archive carries your `.env`, and the restore drops it at
  `bitwarden/.env.restored`. Compose reads `.env` beside `docker-compose.yml`,
  so you copy it into place yourself, below.
- **Stopping the systemd units does not free the container names.**
  `bwgc.service` stops containers without removing them, so they keep their
  names and a new project cannot reuse them.
- **The restore refuses unless it can confirm vaultwarden is stopped.** It
  cannot reach the Docker daemon from inside the container, so it needs
  `RESTORE_FORCE=true`, which is only safe if vaultwarden really is stopped.
  The steps below keep it stopped.

### 1. Stop the old stack and free the container names

Only on a host that has been through the migration. `bwgc-supervise.timer`
recreates the stack from `/mnt/disks/bwgc` every five minutes using the same
container names, so stop it, then remove the containers:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo systemctl stop bwgc-supervise.timer bwgc.service'
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker rm -f proxy bitwarden backup fail2ban ddns countryblock cloudflared watchtower 2>/dev/null; true'
```

Removing them destroys nothing: the vault lives on the data disk, and on this
path that disk is already gone.

### 2. Send one archive up from Cloud Shell

Step 6 downloaded it beside the scripts, not onto the instance. Pick the one you
want rather than globbing. There is usually more than one:

```
ls -t ~/bwgc/bwgc-backups/
gcloud compute scp ~/bwgc/bwgc-backups/bw_backup_YYYY-MM-DD-HHMMSS.tar.gz.aes256 $INSTANCE:~/ --zone $ZONE
```

An unencrypted archive has no `.aes256` suffix. Use whichever name `ls` showed.
That directory also holds `instance-<name>.json`, a configuration dump the
upgrade saves. It is often the newest entry, and it is not a backup.

### 3. Restore into a directory of its own

Not `~/bitwarden_gcloud`. On any instance this wiki builds that is a symlink to
the data disk. Connect, and stay in that session for Steps 3 through 6. Step 7
sends you back to Cloud Shell:

```
gcloud compute ssh $INSTANCE --zone $ZONE
```

Then, on the instance:

```
git clone https://github.com/dadatuputi/bitwarden_gcloud.git ~/bwgc-restore
cd ~/bwgc-restore
mkdir -p bitwarden/backups
mv ~/bw_backup_* bitwarden/backups/
```

You need a `.env` before compose will start anything. Recover the real one from
the archive. Encrypted:

```
openssl enc -d -aes256 -salt -pbkdf2 -pass pass:'YOUR-KEY' \
  -in bitwarden/backups/bw_backup_YYYY-MM-DD-HHMMSS.tar.gz.aes256 | tar xzf - .env
```

Unencrypted:

```
tar xzf bitwarden/backups/bw_backup_YYYY-MM-DD-HHMMSS.tar.gz .env
```

If the archive has no `.env`, `BACKUP_ENV` was not `true` when it was taken.
Copy `.env.template` and fill it in; `DOMAIN` and `EMAIL` are the two whose
absence stops the stack from starting.

### 4. Run the restore, with the vault stopped

`--no-deps` matters. Without it, compose starts `bitwarden` alongside `backup`,
and the restore would overwrite the database while vaultwarden holds it open:

```
docker-compose up -d --no-deps backup
docker exec -it -e RESTORE_FORCE=true backup backup restore /data/backups/bw_backup_YYYY-MM-DD-HHMMSS.tar.gz.aes256
```

Drop the `.aes256` from that filename if your archive is unencrypted. Check the
result:

```
ls -l bitwarden/db.sqlite3 bitwarden/.env.restored
```

### 5. Put `.env` in place and bring the stack up

The restore left the archive's `.env` at `bitwarden/.env.restored`. That is the
real one, with your `DOMAIN`, `EMAIL` and tokens:

```
cp bitwarden/.env.restored .env
docker-compose up -d
```

Log in and confirm your entries and attachments.

### 6. Adopt the restored deployment

`~/bwgc-restore` is your vault now. Nothing below deletes it until Step 7 has
moved its contents onto a data disk.

Point the convenience path at it:

```
sudo rm -rf ~/bitwarden_gcloud && ln -s ~/bwgc-restore ~/bitwarden_gcloud
```

That acts on the symlink, not on what it pointed at. Then remove what the *old*
deployment left behind. Its network and cert volume outlive the directory that
is gone:

```
docker network rm bitwarden_gcloud_default 2>/dev/null
docker volume rm bitwarden_gcloud_caddycerts 2>/dev/null
```

### 7. Get back onto a data disk

You are running from the boot disk, which is what the migration exists to avoid.

Leave the instance shell first. The commands below are `gcloud`, and
Container-Optimized OS does not ship it. This is a Cloud Shell step, and
`INSTANCE` and `ZONE` only exist there:

```
exit
```

Create a replacement disk. Use **the name you used before**, which the migration
page's `--disk-name` documents and which defaults to `bwgc-data`. If the old disk
still exists, stop. Do not reattach it and do not reuse the name here. The
migration rsyncs `~/bitwarden_gcloud` onto the disk with `--delete`, and by this
point that path is a symlink to the restored copy, so pointing it at a disk that
still holds a vault replaces that vault with the restore. Attach the surviving
disk read-only somewhere else and look at it first:

```
gcloud compute instances attach-disk $INSTANCE --disk bwgc-data --device-name bwgc-data --zone $ZONE --mode ro
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo mkdir -p /mnt/check && sudo mount -o ro /dev/disk/by-id/google-bwgc-data /mnt/check && ls -l /mnt/check/bitwarden_gcloud/bitwarden/db.sqlite3'
```

If that database is newer than your archive you do not need this recovery: detach
it and run the upgrade against that disk instead. Create a new disk below only if
the old one is genuinely gone:

```
export DATA_DISK=bwgc-data
gcloud compute disks create $DATA_DISK --size 15GB --type pd-standard --zone $ZONE
gcloud compute instances attach-disk $INSTANCE --disk $DATA_DISK --device-name $DATA_DISK --zone $ZONE
```

Then run the migration again, passing that name:

```
./migrate-to-data-disk.sh --instance $INSTANCE --zone $ZONE --disk-name $DATA_DISK
```

It reads the deployment from `~/bitwarden_gcloud`, which now points at your
restored copy.

> If you reused the same disk name, the regenerated configuration is identical
> to what is already set and `gcloud` answers `No change requested; skipping
> update`. That is the correct outcome rather than a refusal. The metadata already
> named the right disk. A diff appears only when the name changed.
>
> **One prompt on this path is not optional.** Because the instance already has
> metadata naming the disk you lost, the script asks
> `Replace the user-data metadata? [y/N]` and shows a diff. **Answer `y`.**
> Declining aborts the run and leaves the instance still configured to mount the
> disk that is gone, so the next reboot comes up with no vault. This prompt does
> not appear on a first migration.

### 8. Clean up the restore directory

Only once Step 7 has finished and you have confirmed the vault works from
`/mnt/disks/bwgc`. `~/bwgc-restore` is now a stale copy, and leaving it there
blocks a future recovery, whose first command clones into that same path:

```
docker volume rm bwgc-restore_caddycerts 2>/dev/null
sudo rm -rf ~/bwgc-restore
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

The ceiling is what the allowance leaves beside **your** boot disk, which the
script reads from the instance rather than assuming. A deployment built from the
old instructions has a 30 GB boot disk and no free-tier room for a data disk at
all; the script prices the overage and asks, and this upgrade is what ends it by
rebuilding the boot disk at 10 GB. On a 10 GB boot disk the ceiling is 20 GB.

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
  --overlap             keep the old instance until the new one verifies.
                        Needs boot + boot + data inside 30 GB, so a data disk of
                        10 GB or less. The default this wiki creates is 15 GB,
                        which rules it out
  --keep-old            never delete the old instance
  --no-reserve-ip       let the external IP change instead of reserving it
  --disk-name NAME      the vault data disk. Read from the instance when not
                        given; pass it if you named the disk yourself during
                        the migration
  --mount PATH          where the data disk mounts, default /mnt/disks/bwgc
  --boot-disk-device-name NAME
                        device name for the new boot disk
  --reboot-time HH:MM   OS update reboot window, default 06:00
  --delete-first        destroy the old instance first. THIS IS THE DEFAULT.
  --yes                 skip prompts
```

`./upgrade-cos.sh --help` prints the same list.

## What the update timer does not do

If you installed the timer from `utilities/`, it reboots into staged updates and keeps you patched **within** your milestone. It cannot move you between milestones, and once a milestone stops shipping it correctly finds nothing, forever.

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'systemctl list-timers cos-update-reboot.timer --no-pager'
```

The two are complements. Keep the timer; use these scripts to change milestone.

## Limits

- Assumes one instance and no external load balancer. The external IP is preserved by reservation, so DNS pointed at it by hand keeps working. Confirm the address after the upgrade if you passed `--no-reserve-ip`.
- SSH host keys change with the instance; your client will warn on first connection.
- `diskSizeGb` states what an image requires, not what its partitions consume. On a 30 GB disk COS uses 4.15 GB for OS partitions. Step 9 prints the split on the new instance.

## See also

- [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
- [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup)
- `utilities/README-cos-updates.md`

