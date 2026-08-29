Moving the vault onto its own persistent disk. **Do this once.** Afterwards, upgrading Container-Optimized OS never touches your data. The disk detaches from the old instance and attaches to the new one, and [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS) is all you need.

A default install keeps everything on the boot disk, which is why replacing the OS means moving data. Separating them removes that problem permanently.

Everything runs in [Cloud Shell](https://shell.cloud.google.com/), which has `gcloud` installed and authenticated. Container-Optimized OS does not ship `gcloud`, so this cannot run on the instance itself.

---

# Before you start

Work through [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup) first. It opens Cloud Shell, sets your project, exports `INSTANCE` and `ZONE`, records your backup encryption key, and downloads the scripts.

## Confirm gcloud reaches your deployment

A pre-migration deployment sits in a home directory, and `gcloud compute ssh`
takes the login name from your local machine rather than from your Google
account. Connecting from a different machine than the one that installed lands
in a different home, where `~/bitwarden_gcloud` does not exist:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'whoami; ls -d ~/bitwarden_gcloud 2>/dev/null || ls -d /home/*/bitwarden_gcloud 2>/dev/null'
```

The path printed must be under the home of the user `whoami` reports. If it
names a different user, run this page and the script from the machine that
installed, or the commands below will not find the deployment.

---

The migration also needs backups switched on, because it takes and verifies one
before it moves anything. `BACKUP_ENCRYPTION_KEY` ships commented out, and
`BACKUP` ships as `local`. A deployment whose `.env` predates that default, or
that cleared `BACKUP`, has the container present but exited. Check:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker ps --format "{{.Names}}" | grep -qx backup && echo running || echo NOT running'
```

One setting is required, and two more decide what the backup is worth to you:

| Setting | Required | What it changes |
|---|---|---|
| `BACKUP` | **yes**, `local` is enough | Names a method, not a boolean. Without it there is no backup container and no backup. The [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup) page covers `email` and `rclone`. |
| `BACKUP_ENCRYPTION_KEY` | no | Set, the archive and the copy downloaded to Cloud Shell are encrypted with it, so record it somewhere else or they cannot be opened. Unset, both are plain `tar.gz` holding your vault: still a working backup, but treat the files as secrets. Set it before bringing the stack up. |
| `BACKUP_ENV` | no | Ships `true`, so `.env` is inside the archive and a restore brings your settings back. Because `.env` holds your admin token and SMTP password, pair it with `BACKUP_ENCRYPTION_KEY` or the archive is a plain `tar.gz` containing both. Set to `false` and the archive holds the database only. |

Only the first stops the script. It prints which of the other two you have
before it takes the backup, so you can decide then.

Set what you want on the instance and bring the stack up:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd ~/bitwarden_gcloud && grep -q "^BACKUP=" .env || echo "BACKUP=local" >> .env'
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd ~/bitwarden_gcloud && sed -i "s/^BACKUP_ENV=.*/BACKUP_ENV=true/" .env; grep -q "^BACKUP_ENV=" .env || echo "BACKUP_ENV=true" >> .env'
```

Order matters. The backup container reads these values when it is created, so
anything added after the stack is up does not reach it, and you get a plaintext
archive while the scripts report it as encrypted.

To encrypt the backup, set a key of your own now. Run this only after replacing
the value: the archive is encrypted with whatever string you put here, and
anything printed in this wiki is known to everyone who has read it.

```
export MY_BACKUP_KEY='pick-a-long-random-string'
gcloud compute ssh $INSTANCE --zone $ZONE --command "cd ~/bitwarden_gcloud && grep -q '^BACKUP_ENCRYPTION_KEY=.' .env || echo 'BACKUP_ENCRYPTION_KEY=$MY_BACKUP_KEY' >> .env"
```

Record that string somewhere you can still reach when this vault is gone, and
not in this vault. Skip this entirely for an unencrypted backup, which is
supported.

Only now bring the stack up, so the backup container is created with everything
set:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command '. ~/.bwgc-compose.sh; cd ~/bitwarden_gcloud && docker-compose up -d'
```

The script checks these before it changes anything. It stops only when there is
no backup container, and reports the other two so you can decide.

Everything below assumes those are done. If your Cloud Shell has timed out since, go back to the script directory and re-export the two variables:

```
cd ~/bwgc
export INSTANCE=bitwarden
export ZONE=us-central1-a
```

The script downloads your backup into `bwgc-backups/` beside wherever you run
it, so run it from `~/bwgc` and the paths on this page are correct.

---

# Move the vault

## Step 1. Start the migration

```
./migrate-to-data-disk.sh --instance $INSTANCE --zone $ZONE
```

## Step 2. Confirm the plan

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

The run takes 10 to 20 minutes and your vault is offline for most of it. Along
the way the script:

- takes a backup through the `backup` container, verifies the archive contains
  `db.sqlite3`, and downloads it into `bwgc-backups/` beside the script, printing
  the path and size. Keep that file until you have logged in at Step 6.
- formats the new disk as ext4. It will not reformat a disk that already carries
  a filesystem.
- deletes every Docker image not currently in use, then re-pulls the one it needs
- empties `bitwarden/bitwarden.log`
- stops the whole stack for the copy, and leaves it stopped until the reboot
- adds `BWGC_RESTART_POLICY=no` to your `.env` on the data disk, so the stack is
  started by `bwgc.service` after the disk mounts rather than by the Docker
  daemon before it
- replaces the instance's `user-data` metadata, and removes any `startup-script`
  metadata. If you set a startup script of your own, save it first.

## Step 3. Read the sizing decision

This comes *after* you approved the plan, not before: the script takes its
backup first, then measures the vault and picks a disk size.

On a deployment built from the old instructions, which has a 30 GB boot disk, the
warning and its prompt come first, and the summary line lands after you have
answered:

```
NOTE: this instance has a 30 GB boot disk, so a 15 GB data disk
puts you at 45 GB against a 30 GB free allowance.
...
Continue with a 15 GB data disk? [y/N] y
Vault is 1 GB; data disk will be 15GB (boot 30 GB, free tier 30 GB).
```

On a 10 GB boot disk there is no warning and you see only the summary:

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

Two different outcomes hide behind "does not fit", and they behave differently:

- **Your vault is too big for any free-tier data disk.** The script stops.
  `--force --disk-size <size>` proceeds and accepts the charge.
- **Your boot disk alone already fills the allowance**, which is the case on a
  deployment built from the old instructions. The script prices the overage and
  asks. See [Sizing](#sizing) below.

## Step 4. Stay at the keyboard

Do not walk away here. The script stops and asks before anything irreversible,
and it will sit at a prompt indefinitely.

Every prompt defaults to no. They all read `[y/N]`, in both scripts, so pressing
Enter aborts the run rather than continuing. To go on you have to type `y`.

Aborting at `Proceed?` is harmless. Nothing has been changed yet.

After that, what an abort costs depends on which prompt you are at.

| Abort at | State it leaves |
|---|---|
| `Proceed?` | Nothing changed. |
| `Continue with a NN GB data disk?` or `Use a NN GB data disk?` | Vault running, backup already downloaded, no disk created. Re-run when you have decided. |
| `Replace the user-data metadata?` | Vault stopped, copy already on the disk. Re-run and the script offers to finish the interrupted migration. |
| `Reboot ... to prove the mount survives?` | Vault stopped, everything else done. Re-running will not help. Reboot by hand, below. | By the time the script asks
`Reboot ... to prove the mount survives?` it has already stopped the stack,
copied your vault to the data disk, written `BWGC_RESTART_POLICY=no` and
replaced the instance metadata. Aborting there leaves the vault **stopped**, and
re-running will not help: the script sees the mount, the deployment and the
metadata, reports `The migration is complete`, and exits.

If that happens, reboot the instance yourself. Everything is in place and the
reboot is all that is left:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo systemctl reboot'
```

Wait about a minute, then pick up at Step 6.

Aborting at `Replace the user-data metadata?` is recoverable: re-run the script
and it offers to finish the interrupted migration. Declining it while re-running
after a lost data disk is the one genuinely bad answer, because it leaves the
instance configured to mount a disk that is gone. See
[Recovering a lost data disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS#if-the-data-disk-itself-is-lost).

Which prompts you see depends on your deployment, so this is not an exhaustive
list. On a normal run expect:

- `Proceed?`, the plan from Step 2
- `Continue with a NN GB data disk?`, only when your boot disk is large enough
  that the total exceeds the free tier, which it is on a deployment built from
  the old instructions. See Step 3.
- `Reboot ... to prove the mount survives?`, Step 5 below
- `Remove the old copy and create the symlink?`, Step 7 below, offered here

The script prints its own `Step N/7` headings. They do not line up with this
page's steps: script Steps 1/7 to 5/7 run between your answer to `Proceed?` and
the reboot prompt.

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
and check. Check which answer you gave rather than trying to remember:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'ls -ld ~/bitwarden_gcloud; mountpoint /mnt/disks/bwgc'
```

A line starting `lrwxrwxrwx` and ending `-> /mnt/disks/bwgc/bitwarden_gcloud`,
plus `is a mountpoint`, means this step is already done and there is nothing
more to do here.

A line starting `drwx` means the old copy is still in place. Run the command
below only if `/mnt/disks/bwgc` reported as a mountpoint: without it you would
be deleting your only copy. This deletes the copy in your home directory and puts a symlink in its
place, so `~/bitwarden_gcloud` keeps working. `sudo` is needed because the
containers write as root:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo rm -rf ~/bitwarden_gcloud && ln -s /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud'
```

---

# Done

Your vault now lives on its own disk, and the deployment runs from `/mnt/disks/bwgc/bitwarden_gcloud`. The plan the script printed names the disk it used.

Next: [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS). Your Cloud Shell session is already set up, so start at Part 1 there.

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

The ceiling is whatever the free tier leaves beside **your** boot disk, which
the script reads from the instance rather than assuming.

That distinction matters here more than anywhere else on this page. The old
installation instructions created a **30 GB** boot disk, which is the whole free
allowance on its own, so most deployments arriving at this page have no room for
a data disk inside the tier at all. The script says so and asks:

```
NOTE: this instance has a 30 GB boot disk, so a 15 GB data disk
puts you at 45 GB against a 30 GB free allowance.

Persistent disks cannot be shrunk, so the boot disk stays this size until the
instance is replaced. The COS upgrade does replace it, and builds the new one at
10 GB, which brings you back inside the allowance. Until then the overage is
about $0.60 a month at $0.04 per GB.
Continue with a 15 GB data disk? [y/N]
```

This is the normal outcome of migrating a deployment built from the old
instructions, not a fault. The overage lasts until you run the COS upgrade,
which rebuilds the boot disk at 10 GB and leaves you at 25 GB of 30 GB.

On a 10 GB boot disk the ceiling is 20 GB and the sizing goes:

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

