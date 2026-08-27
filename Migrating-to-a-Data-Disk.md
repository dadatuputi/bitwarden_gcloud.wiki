Moving the vault onto its own persistent disk. **Do this once.** Afterwards, upgrading Container-Optimized OS never touches your data — the disk detaches from the old instance and attaches to the new one, and [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS) is all you need.

A default install keeps everything on the boot disk, which is why replacing the OS means moving data. Separating them removes that problem permanently.

Everything runs in [Cloud Shell](https://shell.cloud.google.com/), which has `gcloud` installed and authenticated. Container-Optimized OS does not ship `gcloud`, so this cannot run on the instance itself.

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

# Part 2 — Prepare

## Step 4. Record your backup encryption key

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'grep BACKUP_ENCRYPTION_KEY ~/bitwarden_gcloud/.env'
```

**Copy the value somewhere outside this instance — a password manager entry, not a note on the box.**

The scripts take a backup and download it into your Cloud Shell session. That archive is encrypted with this key, and the `.env` holding the key is *inside* the archive. Without it recorded separately, the backup cannot be opened.

## Step 5. Download the scripts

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

# Part 3 — Move the vault

## Step 6. Start the migration

```
./migrate-to-data-disk.sh --instance $INSTANCE --zone $ZONE
```

## Step 7. Read the sizing decision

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

## Step 8. Confirm the plan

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

## Step 9. Wait through the steps

The script reclaims disk space, backs up and verifies the archive, creates and formats the disk, copies the deployment across, and writes the layout into instance metadata.

That last part matters: COS mounts `/etc` on tmpfs, so a `.mount` unit written to `/etc/systemd/system` disappears at the next reboot. The layout goes into cloud-init instead, which reapplies on every boot.

## Step 10. Approve the reboot

```
Reboot bitwarden now to prove the mount survives? [y/N]
```

Type `y`. **This is deliberate.** A mount that does not come back after a reboot produces a vault that starts against an empty directory, and it is far better to discover that now than during an upgrade.

The instance takes a couple of minutes to return. The script waits, then prints the mount and the running containers.

## Step 11. Confirm the vault works

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'df -h /mnt/disks/bwgc && docker ps --format "{{.Names}}\t{{.Status}}"'
```

Then open your vault in a browser and log in. Check that your entries and attachments are there.

## Step 12. Remove the old copy

Only after that login succeeds:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'rm -rf ~/bitwarden_gcloud'
```

---

# Done

Your vault now lives on `bwgc-data`, and the deployment runs from `/mnt/disks/bwgc/bitwarden_gcloud`.

From here on, changing COS milestone is [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS) — one script, no data migration.

---

# Reference

## Sizing

```
within 3 GB of filling the default size?
  no  -> use the default (15 GB)
  yes -> room to expand?
           yes -> expand to the ceiling, with a warning
           no  -> stop, and offer --force
```

The ceiling is what the free tier leaves beside the boot disk, so it moves on its own if a milestone ever needs more. With today's 10 GB boot disk that is 20 GB:

| Vault | Data disk | Result |
|---|---|---|
| up to 11 GB | 15 GB | 25 GB total, 5 GB spare |
| 12–17 GB | 20 GB | prompts first, no margin left |
| 18 GB or more | stops | `--force --disk-size <size>` to accept the charge |

## Free tier

The Always Free tier covers **30 GB of standard persistent disk** and one `e2-micro` in `us-west1`, `us-central1` or `us-east1`.

- Only `pd-standard` is free. `pd-balanced` and `pd-ssd` charge from the first gigabyte.
- Snapshots are never free.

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

## See also

- [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS)
- [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
- [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup)
