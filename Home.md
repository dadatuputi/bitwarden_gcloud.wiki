Bitwarden, self-hosted on a Google Cloud Always Free `e2-micro`. About an hour to set up, then free to run on the default Caddy path if you keep egress under 1 GB a month and away from China and Australia. The Cloudflare Tunnel path is an alternative that costs a little every month.

> **Older images stop on 30 June 2027.** The `:master` tags of `bwgc_backup`,
> `bwgc_caddy` and `bwgc_countryblock`, and the whole `bwgc_vaultwarden`
> image, get no builds or security updates after that date. If your
> `docker-compose.yml` names either, follow
> [Updating Your Deployment](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Updating-Your-Deployment)
> before then to move to the maintained `:1` images.

**Start at [Installation](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation).** It walks the whole build and tells you when to detour to the pages below.

- Read before you start
  - [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup), which Installation Step 1 sends you to
  - [Email Providers](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Email-Providers), a prerequisite rather than an option
  - [Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup), required in Step 9
  - [DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS), required on the Caddy path and configured in Step 9
- Tuning, once your vault is up
  - [Countryblock](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Countryblock) (Caddy path)
  - [Fail2ban](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Fail2ban) (Caddy path)
  - [Automatic Restarts](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts)
- Maintenance
  - [Updating Your Deployment](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Updating-Your-Deployment)
  - [Operations](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Operations)
  - [Switching to a Cloudflare Tunnel](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Switching-to-a-Cloudflare-Tunnel), not free, and how to go back
  - [Instance Metadata](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Instance-Metadata)
  - [Migrating to a Data Disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Migrating-to-a-Data-Disk)
  - [Upgrading Container-Optimized OS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS)
  - [Recovering a lost data disk](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Upgrading-Container-Optimized-OS#if-the-data-disk-itself-is-lost)
  - [f1-micro to e2-micro Migration](https://github.com/dadatuputi/bitwarden_gcloud/wiki/f1%E2%80%90micro-to-e2%E2%80%90micro-Migration)
