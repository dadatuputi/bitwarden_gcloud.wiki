Every `gcloud` command in this wiki runs from Google Cloud Shell, which has it installed and authenticated. Container-Optimized OS does not ship `gcloud`, so none of them can run on the instance.

This page is the setup those tasks share. Work through it once per session, then go back to whichever page sent you here.

| Task | Needs |
|---|---|
| [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation) | Steps 1–2 and 5 |
| [Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk) | All of it |
| [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS) | All of it |
| [Automatic Restarts](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts) | Steps 1–3 and 5 |

---

# Where the deployment lives

`/mnt/disks/bwgc/bitwarden_gcloud`, on every deployment built or migrated by this
wiki. Commands on these pages use that path, and it is the same for everyone.

A `~/bitwarden_gcloud` symlink also points at it. `gcloud compute ssh` takes the
login name from your local machine rather than from your Google account, so
connecting from a laptop whose user is `alice` and from Cloud Shell as
`alice.example` lands in two different home directories on the same instance.

Instances carrying the current cloud-config create that symlink in every home
present at boot, and in any other home the first time someone logs in
interactively. A login that has never opened a shell, on a home created after
the last boot, has neither until it does. Commands on these pages use the
absolute path, so this only matters if you type `~/bitwarden_gcloud` yourself.

Check which one you are:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'whoami; ls -d /home/*/bitwarden_gcloud 2>/dev/null'
```

Deployments that predate the data disk are at `~/bitwarden_gcloud` instead, and
[Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk)
moves them.

---

# Step 1. Open Cloud Shell

Go to [shell.cloud.google.com](https://shell.cloud.google.com/) and wait for the prompt.

Cloud Shell's home directory persists between sessions, so anything you download here is still around next time.

---

# Step 2. Set your project

A fresh Cloud Shell has no project selected, and every `gcloud compute` command needs one:

```
gcloud projects list
```

```
PROJECT_ID              NAME                 PROJECT_NUMBER   ...
my-vault-project        My Vault Project     123456789012     ...
```

`gcloud` adds columns between releases, so yours may show more than these. Only
`PROJECT_ID` matters here.

Set it, substituting your own `PROJECT_ID`:

```
gcloud config set project my-vault-project
```

Confirm:

```
gcloud config get-value project
```

Without this, the next command fails with `The required property [project] is not currently set`.

> **Installing for the first time?** Stop here and go back to
> [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation). You have no instance yet.

---

# Step 3. Point at your instance

```
gcloud compute instances list
```

```
NAME       ZONE           MACHINE_TYPE  ...  STATUS
bitwarden  us-central1-a  e2-micro       ...  RUNNING
```

Set these once. Every command on the maintenance pages uses them, so nothing there needs editing:

```
export INSTANCE=bitwarden
export ZONE=us-central1-a
```

Replace the two values with what the previous command showed.

---

# Step 4. Record your backup encryption key

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo grep "^BACKUP_ENCRYPTION_KEY=" /mnt/disks/bwgc/bitwarden_gcloud/.env'
```

Copy the value somewhere you can still reach when this vault is gone, and not into this vault.

If that prints nothing, no key is set, which is a supported configuration: the
maintenance scripts will take an unencrypted backup and tell you so. To set
one, put it in `.env` and bring the stack up.

Install the `docker-compose` helper first. Container-Optimized OS ships no
compose binary, and a deployment built before this helper existed has an alias
instead, which `ssh --command` cannot use. This is safe to run more than once:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd /mnt/disks/bwgc/bitwarden_gcloud && sh utilities/install-alias.sh'
```

Then:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command '. ~/.bwgc-compose.sh; cd /mnt/disks/bwgc/bitwarden_gcloud && docker-compose up -d'
```

The `. ~/.bwgc-compose.sh` prefix is not optional over ssh.
[Running compose commands yourself](#running-compose-commands-yourself) explains
why.

The maintenance scripts take a backup and download it into this Cloud Shell
session. What you get depends on two settings, and neither stops the scripts
from running. They print both facts before taking the backup, so you always
know what you are holding:

| Setting | What it changes |
|---|---|
| `BACKUP_ENCRYPTION_KEY` | The archive is encrypted with it and cannot be opened without it, which is why you record it here. Unset, the archive is a plain `tar.gz` with no `.aes256` suffix: still a usable backup, nothing to record, but treat the file as a secret. |
| `BACKUP_ENV` | `true`, which `.env.template` ships, puts your `.env` inside the archive so a restore can recover your settings. `false` leaves the archive holding your vault data only. |

The command looks in both possible locations, because the deployment moves from your home directory to the data disk during migration.

---

# Step 5. Download the scripts

Four files: the two maintenance scripts, the shared library they source, and the timer installer that [Automatic Restarts](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts) uses. They must sit in the same directory.

```
mkdir -p ~/bwgc && cd ~/bwgc
for f in lib-bwgc-cloudinit.sh migrate-to-data-disk.sh upgrade-cos.sh install-cos-update-reboot.sh; do curl -fsSLO "https://raw.githubusercontent.com/dadatuputi/bitwarden_gcloud/master/utilities/$f"; done
chmod +x migrate-to-data-disk.sh upgrade-cos.sh install-cos-update-reboot.sh
```

Check you have all four:

```
ls ~/bwgc
```

```
install-cos-update-reboot.sh
lib-bwgc-cloudinit.sh
migrate-to-data-disk.sh
upgrade-cos.sh
```

All four must be there. `curl -f` writes nothing when a file is missing, so a
short listing means the download failed rather than that a file is empty.

These delete instances and create disks. Read them before running them:

```
less migrate-to-data-disk.sh
```

---

# Running compose commands yourself

Container-Optimized OS ships no `docker-compose` binary, so the project installs
a shell function instead. Where you run it changes how you reach it.

Logged in interactively, it is already there:

```
gcloud compute ssh $INSTANCE --zone $ZONE
cd /mnt/disks/bwgc/bitwarden_gcloud
docker-compose ps
```

Sent as a one-liner, nothing is sourced for you, so source it in the command:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command '. ~/.bwgc-compose.sh; cd /mnt/disks/bwgc/bitwarden_gcloud && docker-compose ps'
```

Leaving out the `.` prefix gives `docker-compose: command not found`. This is not
a broken install. `gcloud compute ssh --command` runs a non-interactive shell,
which reads no startup files at all, and Container-Optimized OS has nowhere to
put a `docker-compose` executable that would help: every directory on `PATH` is
on the read-only root, and `/home` and `/var` are both mounted `noexec`.

If the file is missing, reinstall it. It lives on the instance rather than the
data disk, so anything that rebuilds the home directory loses it. The upgrade
puts it back on the replacement itself, so this is for repairs rather than part
of the documented upgrade path:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd /mnt/disks/bwgc/bitwarden_gcloud && sh utilities/install-alias.sh'
```

---

# Done

Go back to the page that sent you here:

- [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)

- [Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk)
- [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS)
- [Automatic Restarts](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts)

Your session variables (`INSTANCE`, `ZONE`) last as long as this Cloud Shell tab. If it times out, re-run Step 3.
