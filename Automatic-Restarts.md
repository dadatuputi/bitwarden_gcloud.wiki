Container-Optimized OS stages security updates but does not reboot to apply them. A systemd timer checks once a day and reboots only when an update is actually staged.

The containers come back afterwards, but what brings them back depends on the deployment. Without a data disk, Docker's own restart policy does it. On a deployment migrated to a data disk, `BWGC_RESTART_POLICY=no` keeps Docker from starting the stack before the disk is mounted, and `bwgc.service` starts it instead. See [Instance Metadata](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Instance-Metadata#who-starts-the-containers).

# Install

> **Check before installing.** Deployments built with the current
> [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
> page already have this timer: it is part of the `user-data` attached when the
> instance was created. Confirm first:
>
> ```
> gcloud compute ssh $INSTANCE --zone $ZONE --command 'systemctl list-timers cos-update-reboot.timer --no-pager'
> ```
>
> A next run time means you have it and the rest of this page is reference only.

Set `INSTANCE` and `ZONE` and download the scripts first, in
[Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup),
Steps 3 and 5. Everything on this page runs there, not on the instance.

```
cd ~/bwgc
./install-cos-update-reboot.sh
```

The cloud-config also mounts the vault data disk and starts the stack from it,
so it is only for a deployment already on one. A deployment still in the home
directory gets the timer from
[Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk)
instead.

This prints a cloud-config and the `gcloud` command to apply it. It installs
nothing onto the instance itself: the timer is declared in instance metadata so
that it survives a reboot, which a unit written to `/etc/systemd/system` does
not. See [Instance Metadata](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Instance-Metadata) for what that document contains and why.

Apply what it printed:

The script writes the cloud-config to a temporary file and prints its path. Use
the path it printed, not a fixed one:

```
gcloud compute instances add-metadata $INSTANCE --zone $ZONE --metadata-from-file user-data=<the path the script printed>
```

The new metadata takes effect at the next boot. Reboot from inside the guest:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sync; sudo systemctl reboot'
```

The connection drops and the command exits non-zero. That is the reboot working.

Releases up to v3.1.0 of the script print a `stop` then `start` pair instead.
Follow this page rather than that output: stopping the instance releases its
ephemeral external address.
Do not use `gcloud compute instances reset` either, which is a power cycle that
can truncate a file written seconds earlier.

> If you already have `user-data` metadata (you do, if you followed
> [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
> or [Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk)),
> the generated file already contains both the disk mount and the timer.
> Replacing the metadata is correct. Save the current value first if you have
> hand-edited it:
>
> ```
> gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(metadata.items.user-data)' > user-data.backup
> ```

# Verify

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'systemctl list-timers cos-update-reboot.timer --no-pager'
```

Force one check without waiting for the schedule:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo systemctl start cos-update-reboot.service && journalctl -u cos-update-reboot.service --no-pager | tail -5'
```

```
cos-update-reboot: CURRENT_OP=UPDATE_STATUS_IDLE NEW_VERSION=0.0.0
cos-update-reboot: nothing staged, not rebooting
```

With nothing staged that is the expected result. A real end-to-end test needs a
genuinely staged update, which cannot be forced.

# Changing the reboot window

The default is 06:00 in the host timezone. To change it, regenerate with a
different time and reapply:

```
BWGC_REBOOT_TIME=03:00 ./install-cos-update-reboot.sh
```

The time must be `HH:MM` in 24-hour form. Releases up to v3.1.0 accept anything,
and a value such as `03:00:00` writes a timer that never runs.

# What this does not cover

This applies updates **within your current milestone only**. Container-Optimized
OS does not move a running instance between milestones, so a host on milestone
109 stays on 109 no matter how reliably this timer runs, and once a milestone
stops shipping builds the timer correctly finds nothing forever.

Changing milestone is [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS).

Install the timer regardless. It is what keeps you
current between rebuilds.

# The older script

`utilities/reboot-on-update.sh` blocks on `update_engine_client
--block_until_reboot_is_needed` and then calls `shutdown -r`. Instances
configured through GCE `startup-script` metadata still run it at every boot.

Four reasons to replace it:

- It holds a blocking process for the life of the boot, so its state is
  invisible unless you look for it in `ps`.
- The reboot window is computed once at boot, so a machine up for a year
  reboots against a stale calculation.
- It cannot be tested without waiting for a real update.
- `startup-script` and `user-data` are separate metadata keys, so a deployment
  can end up with one configuring reboots and the other configuring mounts.

`migrate-to-data-disk.sh` removes the `startup-script` key when it runs. To
remove it by hand:

```
gcloud compute instances remove-metadata $INSTANCE --zone $ZONE --keys startup-script
```

# Removal

There is no supported way to generate this document without the timer. To stop
the reboots without touching the metadata, disable the unit:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo systemctl disable --now cos-update-reboot.timer'
```

cloud-init re-enables it on the next boot, so this holds until then. Applying
staged updates afterwards needs a manual reboot.

Do not delete the `user-data` key on a deployment with a data disk. The same
document carries the disk mount and `bwgc.service`, and with
`BWGC_RESTART_POLICY=no` in `.env` Docker starts nothing either, so removing it
leaves the next boot with no mounted vault and nothing to start the stack. The
data on the disk is untouched, but the vault does not come back until the
metadata is restored.
