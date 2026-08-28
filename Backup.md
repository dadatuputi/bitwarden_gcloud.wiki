There is rudimentary support for backups provided by default and configured for the most part in the `.env` file. Look for the Bitwarden Backup Options section.

When a `BACKUP` method is enabled in `.env`, backup will run on a regular interval (daily at midnight by default) and keep 30 days (default) of backups in the `bitwarden/backups` directory. The script will back up the following resources (based on [this documentation](https://github.com/dani-garcia/vaultwarden/wiki/Backing-up-your-vault)):

- `db.sqlite3` - encrypted database
- `bitwarden/attachments` - attachments directory
- `bitwarden/sends` - sends directory
- `config.json` - file with configuration settings (if it exists)
- `rsa_key*` - keys for logged in users
- `.env` - only if BACKUP_ENV is `true`. Recommend encrypting the backup in this case. 

There are three backup methods:

1. `local` - backup to the local directory only on the designated interval. You may want to use this if you have your own backup method in mind to synchronize bitwarden/backups
2. `email` - email the latest backup
3. `rclone` - synchronize the entire backup directory to a cloud storage service. This is the most powerful method but requires the most initial setup time

You may set any combination of these separated by a comma, for example: `BACKUP=email,rclone`

# Bitwarden Local Backups

This is the simplest method and will maintain a directory of backups and optionally email you when the job is complete.

# Bitwarden Email Backups

This backup method uses the SMTP settings provided to Bitwarden, so ensure that those variables are populated with correct values. The email default values provide a daily gzipped backup to your e-mail. This backs up the attachments and sends folders, so it could get quite large and may not be suitable for users who use attachments and sends.

# Bitwarden Rclone Backups

This method is more powerful and a better option for users with large backups. To configure rclone, either provide a working configuration file at bitwarden/rclone.conf or create one using the following command from your instance shell while bitwarden is running:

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

To decrypt an encrypted backup (.aes256), first decrypt using openssl:

`openssl enc -d -aes256 -salt -pbkdf2 -pass pass:<password> -in $FILE.tar.gz.aes256 -out $FILE.tar.gz`

> **Lost the whole data disk?** Restoring a backup is only part of it — you also
> need a deployment to restore into and a disk to put it on. See
> [If the data disk itself is lost](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS#if-the-data-disk-itself-is-lost).

# Backup Restore

Restore overwrites `bitwarden/db.sqlite3` in place. **Stop the vault first** —
restoring while vaultwarden holds the database open risks losing writes or
corrupting it.

```
docker-compose stop bitwarden
docker exec -it backup backup restore /data/backups/<backup filename>
docker-compose start bitwarden
```

For example:

```
docker exec -it backup backup restore /data/backups/bw_backup_2025-05-16-120259.tar.gz.aes256
```

The `backup` container does not mount the Docker socket, so it cannot stop the
vault for you. It checks: if it cannot reach the Docker daemon to confirm the
container is stopped, it refuses to run rather than overwriting a live database,
and nothing is changed. If you have already stopped it from the host, set
`RESTORE_FORCE=true` to proceed.

---

# Knowing when something has quietly stopped

Two failures here produce no signal at all. A backup that stops running raises
no error, because cron discards script output. And an operating system
milestone that leaves support keeps working while receiving no security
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

When something is wrong it says so, and e-mails the same text:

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