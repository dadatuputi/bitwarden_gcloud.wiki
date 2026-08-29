The `backup` container takes a scheduled archive of your vault and can keep it on the instance, mail it to you, or sync it to cloud storage. It is configured in `.env`, under Bitwarden Backup Options.

`.env.template` ships `BACKUP=local`, which keeps archives on the instance. Clearing it stops backups entirely.

When a `BACKUP` method is enabled in `.env`, backup will run on a regular interval (daily at midnight by default) and keep 30 days (default) of backups in the `bitwarden/backups` directory (`/data/backups` seen from inside the `backup` container, which is the form `docker exec` commands use). The script will back up the following resources (based on [this documentation](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault)):

- `db.sqlite3` - encrypted database
- `bitwarden/attachments` - attachments directory
- `bitwarden/sends` - sends directory
- `config.json` - file with configuration settings (if it exists)
- `rsa_key*` - keys for logged in users
- `.env` - included when `BACKUP_ENV=true`, which `.env.template` ships. Your `.env` holds the admin token, the SMTP password and, on the tunnel path, the tunnel token. With `BACKUP_ENV=true` and no `BACKUP_ENCRYPTION_KEY` the archive is a plain `tar.gz` containing all of them. Set a key, or set `BACKUP_ENV=false` and write `.env` by hand after a restore.

There are three backup methods:

1. `local` - keep the archive on the instance, in `bitwarden/backups`
2. `email` - mail the latest archive to you
3. `rclone` - sync the whole backup directory to a cloud storage service. The most setup, and the only one that survives losing the project

`local` on its own keeps every copy on the same disk as the vault it is protecting. That covers a corrupted database or a bad upgrade. It does not cover losing the disk. For that you need `email` or `rclone`, or your own copy of `bitwarden/backups` somewhere else.

You may set any combination of these separated by a comma, for example: `BACKUP=email,rclone`

# Bitwarden Local Backups

This is the simplest method and will maintain a directory of backups and optionally email you when the job is complete.

# Bitwarden Email Backups

This backup method uses the SMTP settings provided to Bitwarden, so ensure that those variables are populated with correct values. The email default values provide a daily gzipped backup to your e-mail. This backs up the attachments and sends folders, so it could get quite large and may not be suitable for users who use attachments and sends.

# Bitwarden Rclone Backups

This method is more powerful and a better option for users with large backups. To configure rclone, either provide a working configuration file at `bitwarden/rclone/rclone.conf` or create one using the following command from your instance shell while bitwarden is running:

`sudo docker exec -it backup ash -c 'rclone config --config $BACKUP_RCLONE_CONF'`

Follow the instructions at [Rclone Remote Setup](https://rclone.org/remote_setup/). Rclone will guide you through the configuration steps. You may need to download rclone on a host with a gui to authenticate with some cloud providers, however rclone does not require installation so that process is easier than it sounds.

## Troubleshooting Rclone Creation

> If you have error `failed to create temp file for new config`:
>
> Check if `BACKUP_RCLONE_CONF` in `.env` is using the old location (`/data/rclone.conf`). If so, update `.env` with
>
> ```bash
> sed -i 's|BACKUP_RCLONE_CONF=/data/rclone.conf|BACKUP_RCLONE_CONF=/data/rclone/rclone.conf|g' .env
> ```
>
> and move `rclone.conf`:
>
> ```bash
> mkdir -p bitwarden/rclone && sudo mv bitwarden/rclone.conf bitwarden/rclone/rclone.conf
> ```
>
> If, after those troubleshooting steps, there is still an issue reading or writing the new `rclone.conf` location, consider checking the folder permissions. It's also possible to set up a symlink between the previous configuration location and the new configuration location. See [https://github.com/dadatuputi/bwgc_backup/issues/2] for more details or questions.

# Testing Backup

Your backup should run at the next cron job, however you may test it from the instance shell with the following command, replacing `<local,email,rclone>` with the backup method you would like to test or any combination, comma separated (no space):

`sudo docker exec -it backup ash /backup.sh <local,email,rclone>`

Look at the log files if you run into issues, and ensure that the appropriate environmental variables are set correctly.

## Encryption

Set `BACKUP_ENCRYPTION_KEY` in `.env` and every archive is encrypted with it and
gets an `.aes256` suffix. Leave it unset and the archive is a plain `tar.gz`.
Both are supported.

Record the key somewhere you can still reach when this vault is gone, and not in
this vault. An archive encrypted with a key you have lost is not a backup.

`backup restore` decrypts on its own. To open an archive by hand, from the
instance:

```
docker exec backup sh -c 'openssl enc -d -aes256 -salt -pbkdf2 -pass env:BACKUP_ENCRYPTION_KEY -in /data/backups/<filename>.tar.gz.aes256 -out /data/backups/decrypted.tar.gz'
```

> **Lost the whole data disk?** Restoring a backup is only part of it. You also
> need a deployment to restore into and a disk to put it on. See
> [If the data disk itself is lost](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS#if-the-data-disk-itself-is-lost).

# Backup Restore

Restore overwrites `bitwarden/db.sqlite3` in place. **Stop the vault first.**
restoring while vaultwarden holds the database open risks losing writes or
corrupting it.

`RESTORE_FORCE=true` is required on every restore. The `backup` container does
not mount the Docker socket, so it cannot confirm vaultwarden is stopped, and it
refuses rather than overwrite a live database. Passing the variable is how you
assert that you stopped it yourself.

Connect to the instance first, with `INSTANCE` and `ZONE` set as in
[Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup):

```
gcloud compute ssh $INSTANCE --zone $ZONE
```

Then, from the deployment directory:

```
cd "$(ls -d /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud 2>/dev/null | head -1)"
. ~/.bwgc-compose.sh
sudo systemctl stop bwgc-supervise.timer 2>/dev/null
ls -t bitwarden/backups/
```

The restore writes an archive of the current state into `bitwarden/backups/`
before it changes anything, so picking the wrong file is recoverable. With
`BACKUP_ENV=true` it also writes the archive's `.env` to `bitwarden/.env.restored`
rather than over your live one.

Pick a filename from that listing, then:

```
docker-compose stop bitwarden
docker exec -it -e RESTORE_FORCE=true backup backup restore /data/backups/<filename>
docker-compose start bitwarden
sudo systemctl start bwgc-supervise.timer 2>/dev/null
```

The `systemctl` lines apply only if you have migrated to a data disk. Without
one those units do not exist and the commands report `Unit not loaded`, which is
expected.

Confirm it worked before you trust it:

```
ls -l bitwarden/db.sqlite3
docker-compose logs --tail 20 bitwarden
```

Then log in from a real client and check an entry you know, plus one attachment.
A restore that starts the container is not yet a restore that recovered your
vault.

---

# Status checks

The weekly check covers two failures that are otherwise silent. Cron discards
script output, so a backup that stops running raises no error. An operating
system milestone that leaves support keeps working while receiving no security
patches.

The `backup` container checks both once a week and e-mails you through the SMTP
settings you configured above. Run it by hand to see what it reports:

```
docker exec backup ash /backup.sh check
```

```
INFO: Newest backup is within 8 days: bw_backup_YYYY-MM-DD-HHMMSS.tar.gz.aes256
INFO: Status check passed: OS milestone supported, backups current.
```

The failure message, sent by e-mail and printed by the command above:

```
Container-Optimized OS milestone 109 is no longer supported.

The image family cos-109-lts has been withdrawn, so this host receives no
further security patches for the OS, the kernel, containerd or Docker.
```

Set `BACKUP_EMAIL_NOTIFY=true` in `.env` or nothing is sent. Two optional
settings control the rest:

| Setting | Default | |
|---|---|---|
| `CHECK_SCHEDULE` | `0 6 * * 1` | Cron expression, or `disabled` to turn it off |
| `BACKUP_MAX_AGE_DAYS` | `8` | Alert when the newest backup is older than this |

A standing problem is reported once rather than every week, and again if it
recurs after clearing.

Acting on an end-of-support alert is
[Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS).