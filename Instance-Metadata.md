The scripts in this project write exactly one piece of instance metadata: a key named `user-data` holding a cloud-config document. Container-Optimized OS reads it on every boot and uses it to mount the data disk, bind the containers to that disk, and install the daily update-reboot timer. Nothing else in the deployment is stored in metadata.

This page explains what is in that document and why. The installation and upgrade pages tell you when to apply it; they do not repeat what follows.

## Why the configuration lives in metadata

Container-Optimized OS is an immutable image. `/etc` is a tmpfs overlay that is rebuilt from the image on every boot, so a systemd unit copied into `/etc/systemd/system` works until the machine restarts and then disappears. `/mnt/disks` is tmpfs as well, so even the mount point has to be recreated each time.

Instance metadata is the part of the machine that does persist, because it lives in GCE rather than on the disk. cloud-init reads `user-data` on every boot and reapplies whatever it declares. That is why the mount and the timer are written as a cloud-config rather than installed onto the filesystem.

Two consequences follow. Changing the running system by hand does not survive a reboot. And changing the metadata does not affect the running system until you reboot or rerun cloud-init.

## What the scripts write

`migrate-to-data-disk.sh` and `upgrade-cos.sh` generate the same document from the same helper, so both produce identical metadata for the same disk name, mount point and reboot time.

| Section | Runs | Contents |
|---|---|---|
| `bootcmd` | every boot, before the rest of cloud-init | `fsck` the data disk, create the mount point, mount it |
| `write_files` | every boot | two scripts under `/var/lib/bwgc`, two systemd units under `/etc/systemd/system` |
| `runcmd` | every boot | rebind the containers, reload systemd, enable the update-reboot timer |

Print the exact document for your own instance rather than reading it here:

```
./utilities/migrate-to-data-disk.sh --print-cloud-config
```

### bootcmd

```
fsck.ext4 -tvy /dev/disk/by-id/google-bwgc-data
mkdir -p /mnt/disks/bwgc
mount -t ext4 -o discard,defaults /dev/disk/by-id/google-bwgc-data /mnt/disks/bwgc
```

The disk is addressed by its device name under `/dev/disk/by-id/`, not by `/dev/sdX`, because kernel device order is not stable across boots. `mkdir` is not redundant: `/mnt/disks` is tmpfs and is empty again on every boot.

### write_files

Four files, rewritten every boot because the two under `/etc` would otherwise be lost:

- `/var/lib/bwgc/cos-update-reboot.sh` asks `update_engine_client` whether an OS update has been staged, and reboots only if one has.
- `/var/lib/bwgc/rebind-containers.sh` restarts every container so its bind mounts resolve to the data disk.
- `/etc/systemd/system/cos-update-reboot.service` runs the first script.
- `/etc/systemd/system/cos-update-reboot.timer` triggers the service daily.

Both units invoke their script through `/bin/sh` rather than executing it directly. `/var` is mounted `noexec` on Container-Optimized OS, so `ExecStart=/var/lib/bwgc/cos-update-reboot.sh` fails with `status=203/EXEC` even when the file is present and marked executable. Handing the path to an interpreter reads the file instead of executing it, which `noexec` permits.

### runcmd

```
sh /var/lib/bwgc/rebind-containers.sh
systemctl daemon-reload
systemctl enable --now cos-update-reboot.timer
```

`runcmd` is the first stage that runs after `write_files`, so the script it calls is guaranteed to exist by then.

## Why the containers are restarted on every boot

`docker.service` belongs to `cos-critical.target` and starts roughly twenty seconds before cloud-init mounts the data disk. Docker therefore creates the containers while the mount point is still an empty directory on the boot disk.

Docker materialises a missing bind-mount source as a directory. Two failure modes follow from that:

- Containers that bind a *file* — `backup` mounts `.env`, `proxy` mounts `caddy/Caddyfile` — fail to start, because a directory cannot be mounted onto a file. They exit 127 with `not a directory`.
- Containers that bind a *directory* start normally, but read the empty directory on the boot disk instead of the vault on the data disk. Nothing reports an error.

Restarting the Docker daemon does not correct this. Container-Optimized OS enables `live-restore`, so containers keep running across a daemon restart and keep the mount they already resolved. Restarting each container individually does correct it, because a container start re-resolves its bind sources. `rebind-containers.sh` does that once the mount is confirmed present, and includes containers that have already exited — those are the ones that failed on a file mount.

The cost is that the stack restarts once per boot, a few seconds after it first comes up.

## Reading the metadata on a running instance

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(metadata.items.user-data)'
```

Confirm cloud-init applied it:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'findmnt -no SOURCE,TARGET /mnt/disks/bwgc; systemctl is-enabled cos-update-reboot.timer'
```

Confirm the rebind ran:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo journalctl -b | grep rebind:'
```

A healthy boot logs one line naming the number of containers restarted.

## Changing it

Regenerate the document and apply it as a whole. Do not hand-edit the value in the console: the scripts assume they own the key, and the next run overwrites whatever is there.

```
./utilities/migrate-to-data-disk.sh --print-cloud-config > cloud-config.yaml
gcloud compute instances add-metadata $INSTANCE --zone $ZONE --metadata-from-file user-data=cloud-config.yaml
```

`add-metadata` replaces the whole `user-data` key rather than merging into it. Save the current value first if you have edits worth keeping:

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(metadata.items.user-data)' > user-data.backup
```

The new metadata takes effect at the next boot:

```
gcloud compute instances reset $INSTANCE --zone $ZONE
```

## Removing it

Removing the key leaves the instance without the data-disk mount. The containers then bind to empty directories on the boot disk, and the vault comes up without its database. Remove it only when you are also moving the deployment back onto the boot disk.

```
gcloud compute instances remove-metadata $INSTANCE --zone $ZONE --keys user-data
```

## What is not in metadata

Instance metadata is readable by anyone with `compute.instances.get` on the project, and by any process on the instance that can reach the metadata server. No secrets are written to it. `.env`, the backup encryption key, the admin token and the database all stay on the data disk. The cloud-config refers to the disk by name and never carries its contents.

`user-data` is also a different key from `startup-script`. A deployment that used a startup script for reboots still has that key, and it still runs. See [Automatic Restarts](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts) for removing it.
