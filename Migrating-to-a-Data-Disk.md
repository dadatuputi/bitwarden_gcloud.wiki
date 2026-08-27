Moving the vault onto its own persistent disk. **Do this once.** Afterwards, upgrading Container-Optimized OS never touches your data — the disk detaches from the old instance and attaches to the new one, and [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS) is all you need.

A default install keeps everything on the boot disk, which is why replacing the OS means moving data. Separating them removes that problem permanently.

Everything runs in [Cloud Shell](https://shell.cloud.google.com/), which has `gcloud` installed and authenticated. Container-Optimized OS does not ship `gcloud`, so this cannot run on the instance itself.

---

# Before you start

Work through [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup) first. It opens Cloud Shell, sets your project, exports `INSTANCE` and `ZONE`, records your backup encryption key, and downloads the scripts.

The migration also needs backups switched on, because it takes and verifies one
before it moves anything. `BACKUP` and `BACKUP_ENCRYPTION_KEY` both ship
commented out, so a deployment that never enabled backups has the container
present but exited. Check:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker ps --format "{{.Names}}" | grep -qx backup && echo running || echo NOT running'
```

If it is not running, set both in `~/bitwarden_gcloud/.env` on the instance and
bring the stack up before continuing. `BACKUP` names a method rather than taking
a boolean — `local` is enough for the migration, and the
[Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup) page covers
`email` and `rclone`:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd ~/bitwarden_gcloud && grep -q "^BACKUP=" .env || echo "BACKUP=local" >> .env'
gcloud compute ssh $INSTANCE --zone $ZONE --command '. ~/.bwgc-compose.sh; cd ~/bitwarden_gcloud && docker-compose up -d'
``` The script checks this before it
changes anything and stops if either is missing.

Everything below assumes those are done. If your Cloud Shell has timed out since, re-export the two variables:

```
export INSTANCE=bitwarden
export ZONE=us-central1-a
```

---

# Move the vault

## Step 1. Start the migration

```
./migrate-to-data-disk.sh --instance $INSTANCE --zone $ZONE
```

## Step 2. Read the sizing decision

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

## Step 3. Confirm the plan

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

## Step 4. Stay at the keyboard

Do not walk away here. The script asks four questions in total, and this step
covers two of them. Its own numbering (`Step N/7`) is not this page's: script
steps 1/7 to 5/7 all happen inside this one.

| Prompt | Default | What it means |
|---|---|---|
| `Proceed?` | **no** | The plan in Step 3. Already answered. |
| `Replace the user-data metadata?` | **yes** | Records the disk layout on the instance. Say yes. It is printed after the whole cloud-config, twice, so scroll. |
| `Reboot ... to prove the mount survives?` | **no** | Step 5 below. |
| `Remove the old copy and create the symlink?` | **yes** | Step 7 below, offered here. Saying yes does it now. |

The two that default to yes take a bare Enter. A script that appears to have
stopped is usually sitting on one of them.


The script reclaims disk space, backs up and verifies the archive, creates and formats the disk, copies the deployment across, and writes the layout into instance metadata. See [Instance Metadata](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Instance-Metadata) for what that metadata contains and why the instance needs it.

Reclaiming covers three things that accumulate quietly: unused images, the Docker build cache, and the vault log. `vaultwarden` has no log rotation, so on an older deployment that file is often the largest single item. One host gave back 756 MB of build cache and 596 MB of log:

```
--- before ---
TYPE            TOTAL     ACTIVE    SIZE      RECLAIMABLE
Images          7         6         794MB     183.2MB (23%)
Build Cache     91        0         756.4MB   756.4MB
--- after ---
Images          7         6         794MB     183.2MB (23%)
Build Cache     0         0         0B        0B
```

The build cache only rebuilds if you build images locally, which this project does not do by default.

That last part matters: COS mounts `/etc` on tmpfs, so a `.mount` unit written to `/etc/systemd/system` disappears at the next reboot. The layout goes into cloud-init instead, which reapplies on every boot.

## Step 5. Approve the reboot

```
Reboot bitwarden now to prove the mount survives? [y/N]
```

Type `y`. **This is deliberate.** A mount that does not come back after a reboot produces a vault that starts against an empty directory, and it is far better to discover that now than during an upgrade.

The instance takes a couple of minutes to return. The script waits, then prints the mount and the running containers.

## Step 6. Confirm the vault works

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'df -h /mnt/disks/bwgc && docker ps --format "{{.Names}}\t{{.Status}}"'
```

Then open your vault in a browser and log in. Check that your entries and attachments are there.

## Step 7. Remove the old copy

The script already offered this at the end of its run, before you could log in
and check. If you said yes there, it is done — `~/bitwarden_gcloud` is now a
symlink and there is nothing to do here.

If you said no, and only now that the login in Step 6 has succeeded, run it
yourself. This deletes the copy in your home directory and puts a symlink in its
place, so `~/bitwarden_gcloud` keeps working. `sudo` is needed because the
containers write as root:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo rm -rf ~/bitwarden_gcloud && ln -s /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud'
```

---

# Done

Your vault now lives on `bwgc-data`, and the deployment runs from `/mnt/disks/bwgc/bitwarden_gcloud`.

**Next:** [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS). Your Cloud Shell session is already set up, so start at Part 1 there.

From now on, changing milestone is one script and no data migration.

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

