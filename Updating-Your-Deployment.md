Adopting repository changes on a running vault: pull the code, reapply the instance metadata, reboot.

This is not the OS upgrade. [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS) replaces the operating system. This page updates the project's own files on an instance that stays where it is.

# Before you start

A Cloud Shell session with `INSTANCE` and `ZONE` exported, from [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup).

Run everything from the login that owns the deployment. `git` refuses to operate on a repository owned by another user, reporting `detected dubious ownership`. Check:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'stat -c "%U" /mnt/disks/bwgc/bitwarden_gcloud; whoami'
```

Two matching names means you are the owner. Two different names means the deployment was installed from another machine: connect from that one, or connect as that user with `gcloud compute ssh USER@$INSTANCE`.

# Step 1. See what you have

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd /mnt/disks/bwgc/bitwarden_gcloud && git fetch -q origin && git rev-parse --abbrev-ref HEAD && git rev-list --count HEAD..origin/master && git status --porcelain'
```

Three things to read: the branch, how many commits behind `origin/master`, and any local modifications.

Local modifications are common on a deployment that was hardened by hand before the changes landed upstream. Compare them against what `master` already carries before keeping them:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd /mnt/disks/bwgc/bitwarden_gcloud && git diff'
```

# Step 2. Take a backup

The update rewrites `docker-compose.yml` and the utility scripts. It does not touch your vault, but take one anyway:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'docker exec backup ash /backup.sh local'
gcloud compute ssh $INSTANCE --zone $ZONE --command 'ls -lt /mnt/disks/bwgc/bitwarden_gcloud/bitwarden/backups/ | head -3'
```

The newest entry should carry today's timestamp.

# Step 3. Stop the supervisor

`bwgc-supervise.timer` runs `compose up -d` every five minutes and would start containers against half-updated files:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo systemctl stop bwgc-supervise.timer'
```

Skip this if `systemctl list-unit-files bwgc-supervise.timer` reports nothing: deployments without a data disk do not have it.

# Step 4. Pull

Discard local changes that `master` now carries, then switch to `master` and pull:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd /mnt/disks/bwgc/bitwarden_gcloud && git checkout -- docker-compose.yml && git checkout master && git pull --ff-only origin master && git rev-parse --short HEAD'
```

Keep a local change instead by committing it first, and expect to resolve a conflict.

Your `.env` is not tracked and is never touched by a pull.

# Step 5. Reapply the instance metadata

The cloud-config carries the disk mount, the startup units and the timers. Regenerate it so the instance picks up any changes to those, then apply it. From `~/bwgc` in Cloud Shell:

```
./migrate-to-data-disk.sh --print-cloud-config > cloud-config.yaml
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(metadata.items.user-data)' > user-data.backup
gcloud compute instances add-metadata $INSTANCE --zone $ZONE --metadata-from-file user-data=cloud-config.yaml
```

`--disk-name` if your disk is not `bwgc-data`. `add-metadata` replaces the whole key rather than merging, which is why the backup above is worth taking.

# Step 6. Reboot

Metadata takes effect at the next boot. Reboot from inside the guest: `gcloud compute instances reset` is a power cycle that can truncate a file written seconds earlier, and stopping the instance releases its external address.

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sync; sudo systemctl reboot'
```

The connection drops and the command exits non-zero. That is the reboot working. Give it three to five minutes.

# Step 7. Verify

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'df -h /mnt/disks/bwgc; systemctl is-active bwgc.service bwgc-supervise.timer; docker ps --format "{{.Names}}\t{{.Status}}"'
```

The disk mounted, both units active, and every container `Up`. Then load your vault in a browser and log in from a real client.

If `docker ps` is short, the stack is still coming up. `sudo journalctl -u bwgc.service -b` shows what happened.

# Rolling back

The metadata:

```
gcloud compute instances add-metadata $INSTANCE --zone $ZONE --metadata-from-file user-data=user-data.backup
```

The code:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd /mnt/disks/bwgc/bitwarden_gcloud && git checkout <the commit Step 1 printed>'
```

Then reboot as in Step 6. Your vault data is on the data disk and is not affected by either.
