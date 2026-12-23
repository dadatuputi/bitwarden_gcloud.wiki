Bitwarden self-hosted on Google Cloud's Always Free `e2-micro` instance.

> The result is free on the Caddy path, the default, **unless** you exceed 1 GB of egress per month or send egress to China or Australia, the two destinations Google's free tier excludes. Choosing a region near you is the main thing that avoids the first; the `countryblock` container blocks the second by default (Hong Kong too, as a precaution). The Cloudflare Tunnel path is **not** free: Google bills everything the vault sends to Cloudflare's edge with no free allowance, about $0.10 to $0.20 a month for one user. See [How your vault is reached](#how-your-vault-is-reached).

This was originally discussed [here](https://bradford.la/2020/self-host-bitwarden-on-google-cloud).

---

# Step 0. Prerequisites

- A Google Cloud account with billing enabled. The Always Free tier still requires it
- A domain name
- An account with a DNS provider that ddclient supports, and its API
  credentials. You create an A record by hand in Step 9 and DDNS keeps it
  updated. See [DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS).
  This is for the Caddy path, the default.
- On the tunnel path instead: a free Cloudflare account with that domain on
  it, and
  [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)
  installed on your own machine. Read the cost note under
  [How your vault is reached](#how-your-vault-is-reached) before choosing it.
- An SMTP relay, so the vault can send invitations and password hints and the
  backup can tell you when it fails. See
  [Email Providers](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Email-Providers)

> Already running on an f1-micro from before August 2021? See [f1-micro to e2-micro Migration](https://github.com/dadatuputi/bitwarden_gcloud/wiki/f1%E2%80%90micro-to-e2%E2%80%90micro-Migration) first.

---

# How your vault is reached

Two ways, and the choice changes four of the steps below. Pick before you start.

Caddy, the default, means the instance answers for your hostname itself. It
has to be reachable from the internet, hold its own certificate, and keep a
DNS record pointed at it. This is the path that runs for free.

A tunnel means the instance dials out to Cloudflare, and Cloudflare answers for
your hostname. Nothing on the internet reaches the instance directly. It is
simpler to expose and costs a little every month.

What that means for you:

| | Caddy (default) | Tunnel |
|---|---|---|
| Monthly cost on the free tier | none: egress goes to your clients inside the 1 GB allowance, and `countryblock` keeps the two non-free destinations off the bill | small but not zero: everything the vault sends is billed as carrier-peering egress, about $0.10 to $0.20 a month observed for one user |
| Software on your own machine | none | `cloudflared`, installed once |
| Account you must hold | your DNS provider | Cloudflare |
| Largest file you can store in the vault | no limit | 100 MB |
| When Google gives the instance a new address | the vault is unreachable until DDNS updates the record | nothing happens |
| Who can read your traffic in transit | nobody but you | Cloudflare, at its edge |
| Containers on a 1 GB instance | 7 | 4 |

In technical terms:

| | Caddy | Tunnel |
|---|---|---|
| Open ports | 80 and 443 | none |
| Firewall rules | two | none |
| Certificate | Let's Encrypt, on the instance | Cloudflare's |
| DNS | an A record you keep updated | a CNAME the tunnel creates |
| Who terminates TLS | you | Cloudflare |
| Extra containers | `proxy`, `ddns`, `countryblock`, `fail2ban` | `cloudflared` |

On the tunnel path Cloudflare decrypts your traffic at its edge. Bitwarden
encrypts vault contents on your device before sending them, so what Cloudflare
can see is metadata and authentication traffic, not your passwords.

## What the free tier includes for network traffic

From Google's [free tier page](https://cloud.google.com/free/docs/free-cloud-features#compute)
and [network pricing](https://cloud.google.com/network-connectivity/pricing),
checked September 2026. Google changes both, so check them before you rely on
a number here.

- 1 GB per month of outbound data transfer from North American regions to
  every destination except China and Australia. Those two are billed from the
  first byte, which is what `countryblock` exists to prevent on the Caddy path.
- The allowance is per billing account, not per project or per instance.
- Data transfer to networks Google reaches by Direct or Carrier Peering is a
  separate SKU, "Network Data Transfer Out via Carrier Peering Network", with
  no free allowance. Cloudflare's edge is such a network. On the tunnel path
  every byte the vault sends goes there. On the Caddy path responses go to your
  clients' ISPs as ordinary internet egress, inside the allowance.
- The same charge applies on the Caddy path if your DNS record is proxied
  through Cloudflare (the orange cloud). Keep the record DNS-only. See
  [DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS#cloudflare).
- Inbound data transfer is free, and so is data transfer to Google services.

Observed on one deployment with one user, September 2026: 1.37 GiB on that
SKU, $0.11, which is about $0.08 per GiB, while every other line on the bill
netted to zero. To check your own: Billing, Reports, group by SKU, and look
for "Carrier Peering".

Steps 1 to 4, 7, 8 and 11 are the same either way. Step 0's prerequisites differ, and say which is which. Steps 5, 6, 9 and 10 differ,
and say so where they do.

Running on the tunnel and want the free path? See
[Going back to Caddy](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Switching-to-a-Cloudflare-Tunnel#going-back-to-caddy).
Running on Caddy and want the tunnel anyway? See
[Switching to a Cloudflare Tunnel](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Switching-to-a-Cloudflare-Tunnel).

---

# Step 1. Open Cloud Shell and set your project

Follow Steps 1 and 2 of [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup): open Cloud Shell and select your project.

Stop there and come back. The remaining steps on that page point at an existing instance, and you do not have one yet.

---

# Step 2. Choose your zone

The Always Free `e2-micro` exists only in `us-west1`, `us-central1` and
`us-east1`. An instance anywhere else is billed.

```
export ZONE=us-central1-a
export INSTANCE=bitwarden
```

Pick whichever of the three is nearest you. The
[Region Picker](https://cloud.withgoogle.com/region-picker/) helps, but the free
tier constrains the choice to those three.

> Running outside the free regions is supported and works identically. You are
> simply paying for the instance. Everything below is unchanged apart from the
> zone.

---

# Step 3. Choose a milestone

Container-Optimized OS ships in milestones. Pin to a **LTS** one: those get
about two years of security support. The rolling `cos-stable` family does not
pin anything, so an instance built from it lands on whatever milestone was
current that day and has no support window of its own.

```
gcloud compute images list --project cos-cloud --format="value(family)" | grep -E '^cos-[0-9]+-lts$' | sort -u -t- -k2 -n
```

```
cos-117-lts
cos-121-lts
cos-125-lts
cos-129-lts
```

Take the highest:

```
export COS_FAMILY=$(gcloud compute images list --project cos-cloud --format="value(family)" | grep -E '^cos-[0-9]+-lts$' | sort -t- -k2 -n | tail -1)
echo "$COS_FAMILY"
```

---

# Step 4. Prepare the disk layout

The vault goes on its own persistent disk, separate from the OS. That is what
makes future OS upgrades a disk reattach rather than a data migration. See
[Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS).

Container-Optimized OS mounts `/etc` on tmpfs, so a mount written to
`/etc/fstab` or `/etc/systemd/system` disappears at the next reboot. The mount
is declared in cloud-init instead, which reapplies on every boot.

Download the scripts ([Cloud Shell Setup, Step 5](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup#step-5-download-the-scripts)), then generate the configuration:

```
cd ~/bwgc
./migrate-to-data-disk.sh --print-cloud-config > cloud-config.yaml
```

Check it:

```
grep -A5 '^bootcmd:' cloud-config.yaml
```

```
bootcmd:
# Mount the vault data disk. mkdir is required every boot: /mnt/disks is tmpfs
# and does not persist either.
- fsck.ext4 -tvy /dev/disk/by-id/google-bwgc-data
- mkdir -p /mnt/disks/bwgc
- mount -t ext4 -o discard,defaults /dev/disk/by-id/google-bwgc-data /mnt/disks/bwgc
```

---

# Step 5. Create the disk and the instance

Create the data disk first, so it exists independently of any instance:

```
gcloud compute disks create bwgc-data --size 15GB --type pd-standard --zone $ZONE
```

Then the instance, attaching it. This is the Caddy path, the default; the
tags at the end are what open 80 and 443:

```
gcloud compute instances create $INSTANCE --zone $ZONE --machine-type e2-micro --image-project cos-cloud --image-family $COS_FAMILY --boot-disk-size 10GB --boot-disk-type pd-standard --disk name=bwgc-data,device-name=bwgc-data,mode=rw,boot=no --metadata-from-file user-data=cloud-config.yaml --metadata cos-update-strategy=update_enabled --scopes compute-ro --tags http-server,https-server
```

On the tunnel path, leave the tags off. Nothing needs to reach the instance:

```
gcloud compute instances create $INSTANCE --zone $ZONE --machine-type e2-micro --image-project cos-cloud --image-family $COS_FAMILY --boot-disk-size 10GB --boot-disk-type pd-standard --disk name=bwgc-data,device-name=bwgc-data,mode=rw,boot=no --metadata-from-file user-data=cloud-config.yaml --metadata cos-update-strategy=update_enabled --scopes compute-ro
```

What the less obvious flags do:

| Flag | Why |
|---|---|
| `--boot-disk-size 10GB` | The minimum COS declares. A clean deployment uses about 1 GB of it. |
| `--disk name=bwgc-data,...,boot=no` | Attaches the vault disk. Created separately, so deleting the instance never deletes it. |
| `device-name=bwgc-data` | Fixes the `/dev/disk/by-id/google-bwgc-data` path the mount relies on. |
| `--metadata-from-file user-data=` | cloud-init mounts the data disk on every boot. |
| `--metadata cos-update-strategy=update_enabled` | Turns on COS's own updates, off by default since milestone 117. Without it, updates still arrive on a deployment that has the reboot timer, because the timer starts the update engine, but not on one without the timer. |
| `--tags http-server,https-server` | **Caddy path only**, the first command above. Adding the tags is what opens 80 and 443, not creating the rules in Step 6: a default GCP project already carries `default-allow-http` and `default-allow-https`, which target exactly these tags from anywhere. |
| `--scopes compute-ro` | Lets the instance check whether its own milestone is still supported. |

The `user-data` document does more than mount the disk: it starts the stack
once the mount exists and installs the supervisor and update-reboot timers.
See [Instance Metadata](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Instance-Metadata) for what it contains and why.

Boot and data together are 25 GB of the 30 GB free allowance, leaving 5 GB spare.

Confirm both exist:

```
gcloud compute instances list
gcloud compute disks list
```

---

# Step 6. Create firewall rules

> **Tunnel path only: skip this step.** The tunnel dials out to Cloudflare, so
> nothing needs to reach the instance and no rule should exist. Go to Step 7.

Vaultwarden serves only over HTTPS, but port 80 is needed for Let's Encrypt
challenges.

A default Google Cloud project already allows 80 and 443 to these tags. Check
before creating anything:

```
gcloud compute firewall-rules list --filter="name~'default-allow-http'"
```

Both rules listed means your project has them and you can go to Step 7. If
neither is listed, create both below. If only one is listed, create only the one
that is missing: `bitwarden-http-ingress` replaces `default-allow-http`, and
`bitwarden-https-ingress` replaces `default-allow-https`.

```
gcloud compute firewall-rules create bitwarden-http-ingress --action allow --target-tags http-server --rules tcp:80 --source-ranges 0.0.0.0/0
gcloud compute firewall-rules create bitwarden-https-ingress --action allow --target-tags https-server --rules tcp:443 --source-ranges 0.0.0.0/0
```

Confirm with `gcloud compute firewall-rules list --filter='name~bitwarden'`.

---

# Step 7. Format the data disk

Connect to the instance:

```
gcloud compute ssh $INSTANCE --zone $ZONE
```

> **This erases the disk, and `-F` does not ask.** Run it only on a disk you
> just created in Step 5. If you are repeating this page after a failure, your
> data disk may already hold your vault: deleting an instance never deletes it.
> Check first:
>
> ```
> sudo blkid /dev/disk/by-id/google-bwgc-data
> ```
>
> No output means the disk is blank and you can format it.
>
> Output naming a filesystem means your vault is already on that disk, and
> cloud-init mounted it at boot. Run nothing in this step. Confirm with
> `df -h /mnt/disks/bwgc`, then restore the two things that live on the instance
> rather than on the disk, and go to Step 10:
>
> ```
> ln -sfn /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud
> cd /mnt/disks/bwgc/bitwarden_gcloud
> sh utilities/install-alias.sh
> source ~/.bashrc
> ```
>
> Do not run Steps 8 or 9. `git clone` fails on the existing directory, and
> `cp .env.template .env` overwrites the `.env` on the disk.

The disk is attached but blank. Format it once:

```
sudo mkfs.ext4 -m 0 -F -E lazy_itable_init=0,lazy_journal_init=0,discard /dev/disk/by-id/google-bwgc-data
sudo mkdir -p /mnt/disks/bwgc
sudo mount -t ext4 -o discard,defaults /dev/disk/by-id/google-bwgc-data /mnt/disks/bwgc
sudo chown -R $(id -u):$(id -g) /mnt/disks/bwgc
```

Confirm:

```
df -h /mnt/disks/bwgc
```

```
Filesystem      Size  Used Avail Use% Mounted on
/dev/sdb         15G   24K   15G   1% /mnt/disks/bwgc
```

From here on cloud-init mounts it automatically at every boot; this format is
the only manual step.

---

# Step 8. Install the project onto the data disk

The deployment lives at `/mnt/disks/bwgc/bitwarden_gcloud`, which is the path every other page uses. The symlink below is a convenience in your own home directory. After the next boot the cloud-config links it into every other home too, and into a new one at its first login.

```
cd /mnt/disks/bwgc
git clone https://github.com/dadatuputi/bitwarden_gcloud.git
ln -sfn /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud
cd /mnt/disks/bwgc/bitwarden_gcloud
```

Check out the newest release. `master` can carry changes that are not yet released:

```
git checkout -q "$(git tag -l 'v*' --sort=-v:refname | head -1)" && git describe --tags
```

git reports a detached HEAD. That is expected: the deployment sits on a release, and [Updating Your Deployment](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Updating-Your-Deployment) moves it to the next one.

Set up the `docker-compose` alias:

```
sh utilities/install-alias.sh
source ~/.bashrc
docker-compose version
```

```
Docker Compose version v2.36.1
```

The exact version will differ. Compose comes from the `docker:cli` image, which
moves. Any version printing here means the shim works.

Create `.env` now, before you leave this step:

```
cp .env.template .env && chmod 600 .env
```

`.env` holds your admin token and your SMTP and backup credentials, so keep it
readable by its owner only. The stack also tightens it before every start.

`bwgc-supervise.timer` starts the stack within five minutes of the clone. If
`.env` does not exist when it fires, Docker creates the missing bind source as a
directory, and the next step's editor then reports a directory rather than a
file.

---

# Step 9. Configure

```
nano .env
```

The file is self-documenting, but note that several of these ship commented
out, so you are uncommenting and filling in, not just filling in. These are
required on **both** paths:

| Setting | Why |
|---|---|
| `DOMAIN` | The hostname the vault is served on. |
| `BACKUP` | Turns backups on. `local` is enough. The maintenance scripts back up before they move or replace anything. |
| `BACKUP_ENCRYPTION_KEY` | Encrypts those backups. Optional, but without it the archive is a plain `tar.gz`. See [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup). |
| `SMTP_*` | Vaultwarden sends invitations, password hints and new-device alerts; the backup container sends failure notices and the weekly status check. See [Email Providers](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Email-Providers). |
| `SIGNUPS_ALLOWED` | Ships `true` so you can create your own account. Anyone who reaches your hostname can also create one, so you close it in Step 11 once yours exists. |
| `BWGC_RESTART_POLICY` | Set it to `no`, uncommenting the last line of the file. Your vault is on a data disk, and Docker starts containers about twenty seconds before cloud-init mounts it. `no` keeps the daemon out of startup and lets `bwgc.service` start the stack once the disk is there. Leave it unset only if you have no data disk. |

## Caddy path

Create the DNS record first. Caddy cannot get a certificate until your hostname
resolves to the instance, and every failed challenge counts against Let's
Encrypt's rate limit.

Get the instance's external address, from Cloud Shell:

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(networkInterfaces[0].accessConfigs[0].natIP)'
```

In your DNS provider, create an A record for the hostname you put in `DOMAIN`,
pointing at that address. Confirm it resolves before Step 10:

```
dig +short vault.example.com
```

Then go back to the instance for the rest of this step:

```
gcloud compute ssh $INSTANCE --zone $ZONE
cd /mnt/disks/bwgc/bitwarden_gcloud
```

That address is ephemeral. Google issues a new one whenever the instance is
fully shut down, and the vault stays unreachable until the record catches up.
DDNS is what updates the record for you, which is why it is required on this
path and not optional.

One more required setting:

| Setting | Why |
|---|---|
| `EMAIL` | Caddy's Let's Encrypt contact. The Caddyfile has `tls {$EMAIL}`, and Caddy cannot parse that line when it is empty, so the proxy will not start at all, with an error naming the Caddyfile rather than this setting. |

DDNS credentials go in `ddns/ddclient.conf`, not here.

- [Configure DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS), required on this path

## Tunnel path

Create the tunnel and read out its token.

Run these four **on your own machine**, not in Cloud Shell and not on the
instance: `cloudflared tunnel login` opens a browser. You will need
[cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/)
installed. The login is a browser step, once, like `gcloud auth login`. The
token the last command prints is what you carry back. Copy it, and paste it
into `.env` on the instance:

```
cloudflared tunnel login
cloudflared tunnel create bitwarden
cloudflared tunnel route dns bitwarden vault.example.com
cloudflared tunnel token bitwarden
```

Replace `vault.example.com` with your own hostname. It must be character for
character the same as `DOMAIN` in `.env`: the tunnel routes that hostname and
Vaultwarden expects to be served on it. If they differ, `cloudflared` connects,
the logs look healthy, and the vault does not load.

`tunnel route dns` creates the CNAME for you. There is no DNS record to manage
by hand and no DDNS. Put the token, and the line that selects the tunnel, in
`.env`:

```
COMPOSE_FILE=docker-compose.yml:docker-compose.tunnel.yml
TUNNEL_TOKEN=<the token printed above>
```

`COMPOSE_FILE` is what switches the stack over. Without it you get the Caddy
stack, whatever else is set.

## Both paths

On the instance, in the deployment directory. Restrict the file. It holds your backup encryption key, your SMTP password, and
on the tunnel path the tunnel token as well:

```
chmod 600 .env
```

---

# Step 10. Start

```
docker-compose up -d
```

If this fails with `Conflict. The container name "/bitwarden" is already in use`, or any other container in your stack,,
cloud-init got there first. It starts the stack itself once a deployment
exists, and on a fast run you can arrive during that. Run the same command again
and it completes.

Check you got the stack you meant. On the Caddy path this lists seven services;
on the tunnel path, four:

```
docker-compose config --services
```

## Caddy path

Watch Caddy negotiate a Let's Encrypt certificate:

```
docker-compose logs -f proxy
```

Wait for a line naming your hostname and reporting a certificate obtained. Until
then Caddy is still negotiating and the site will not load.

If the log repeats challenge failures instead, your A record has not propagated
yet. Check it from Cloud Shell with `dig +short vault.example.com` before you
restart anything: every failed challenge counts against Let's Encrypt's rate
limit, so do not loop on it.

Then visit your `DOMAIN` in a browser.

## Tunnel path

Watch `cloudflared` register with Cloudflare:

```
docker-compose logs -f cloudflared
```

Connections to Cloudflare's edge mean it is up. Then visit your `DOMAIN`. The
certificate is Cloudflare's, so there is nothing to negotiate and nothing to
wait for.

Confirm from outside that the instance itself is unreachable.

Run this back in Cloud Shell, not on the instance. It needs `gcloud`, which
Container-Optimized OS does not ship, and `$INSTANCE` and `$ZONE`, which only
exist in your Cloud Shell session. `exit` first if you are still connected:

```
curl -m 10 http://$(gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(networkInterfaces[0].accessConfigs[0].natIP)')/
```

That should time out, or report `Connection refused`. Either means nothing is
listening.

If it returns a page or any HTTP status, the instance is serving directly, which
it should not be on this path. Check its tags:

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(tags.items)'
```

Remove them if they are listed:

```
gcloud compute instances remove-tags $INSTANCE --zone $ZONE --tags http-server,https-server
```

Then re-run the `curl` above. It should fail to connect.

---

# Step 11. Close registration and confirm your alerts

Your vault is now reachable by anyone who knows the hostname, and
`SIGNUPS_ALLOWED` ships `true` so that you could create your own account.

Create your account now, in a browser at your `DOMAIN`. Then close registration
so nobody else can. On the instance, in the deployment directory:

```
nano .env          # set SIGNUPS_ALLOWED=false
docker-compose up -d
```

Confirm it took effect by loading your `DOMAIN` in a private window: the create
account option should be gone. You can still invite people from inside the
vault.

## Failure alerts

Run the checks below back in Cloud Shell, not on the instance. `exit` first if
you are still connected.

Two failures in this stack are silent by default: a backup that stops running,
and an OS milestone that leaves support. Both are checked weekly and e-mailed to
you, using the SMTP settings already in `.env`.

- [Configure Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup), covering how the backup runs and what it contains

`.env.template` already ships `BACKUP_SCHEDULE=0 0 * * *` and
`BACKUP_EMAIL_NOTIFY=true` uncommented, so this is a confirmation rather than a
change. Check both, along with `BACKUP_EMAIL_TO`, in the `.env` you wrote in
Step 9. The same job reports when a backup has not run and when your OS
milestone leaves support.

The OS update timer, which reboots into staged updates within your milestone, is
already installed: it is part of the `user-data` you attached in Step 5.
Confirm rather than install:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'systemctl list-timers cos-update-reboot.timer --no-pager'
```

You should see a next run time.

`utilities/install-cos-update-reboot.sh` exists for adding the timer to a
deployment on a data disk that was built before this page attached it. That script prints a cloud-config
and the command to apply it, and it runs from Cloud Shell, never on the
instance, where nothing it writes would survive a reboot.

See
[Automatic Restarts](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts).

---

# Optional configuration

- [Fail2ban](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Fail2ban) (Caddy path)
- [Country-wide blocking](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Countryblock) (Caddy path; runs by default, and is part of what keeps the path free)

---

# Troubleshooting

```
docker ps
```

Shows what is running, or which container has failed.

```
docker-compose logs <container name>
```

Recent logs for one container, or all of them if you omit the name.

If the vault will not start after a reboot, check the data disk mounted:

```
df -h /mnt/disks/bwgc
```

`bwgc.service` showing `failed` on a brand new instance is normal. It starts the
stack from the data disk, and until Step 8 there is nothing there to start. The
supervise timer brings the stack up once the deployment exists.

An empty or missing mount means cloud-init did not run. Confirm the metadata is
still attached:

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(metadata.items.user-data)' | head -5
```

---

# Notes

For a pure Cloudflare approach, see [this issue](https://github.com/dadatuputi/bitwarden_gcloud/issues/5).
