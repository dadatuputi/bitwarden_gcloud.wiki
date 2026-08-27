Container-Optimized OS stages security updates but does not reboot to apply them. A systemd timer checks once a day and reboots only when an update is actually staged. Containers come back on their own: every service in `docker-compose.yml` sets `restart: always` or `restart: on-failure`.

# Install

Run from [Cloud Shell](https://shell.cloud.google.com/), not on the instance.

```
cd ~/bwgc
./install-cos-update-reboot.sh
```

This prints a cloud-config and the `gcloud` command to apply it. It installs
nothing itself, and that is deliberate: Container-Optimized OS mounts `/etc` on
tmpfs, so a unit written to `/etc/systemd/system` works until the first reboot
and then disappears. An update-and-reboot timer that does not survive a reboot
is worse than none, because it looks installed.

cloud-init reapplies on every boot, which is the mechanism Google documents for
this.

Apply what it printed:

```
gcloud compute instances add-metadata $INSTANCE --zone $ZONE --metadata-from-file user-data=/tmp/cloud-config.yaml
gcloud compute instances reset $INSTANCE --zone $ZONE
```

> If you already have `user-data` metadata — you do, if you followed
> [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation)
> or [Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk) —
> the generated file already contains both the disk mount and the timer.
> Replacing the metadata is correct. Save the current value first if you have
> hand-edited it:
>
> ```
> gcloud compute instances describe $INSTANCE --zone $ZONE --format="value(metadata.items.filter(\"key:user-data\").extract(value))" > user-data.backup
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

# What this does not cover

This applies updates **within your current milestone only**. Container-Optimized
OS does not move a running instance between milestones, so a host on milestone
109 stays on 109 no matter how reliably this timer runs, and once a milestone
stops shipping builds the timer correctly finds nothing forever.

Changing milestone is [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS).

The two are complements. Install the timer regardless; it is what keeps you
current between rebuilds.

# The older script

`utilities/reboot-on-update.sh` blocks on `update_engine_client
--block_until_reboot_is_needed` and then calls `shutdown -r`. Instances
configured through GCE `startup-script` metadata still run it at every boot.

It works. It is worth replacing anyway:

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

Remove the `user-data` metadata key, or regenerate the cloud-config without the
timer, then reboot. The host simply stops rebooting itself. No container or
vault data is affected.
