Bitwarden installation optimized for Google Cloud's 'always free' e2-micro compute instance

> _Note: if you follow these instructions the end product is a self-hosted instance of Bitwarden running in the cloud and will be free **unless** you exceed the 1GB egress per month or have egress to China or Australia. I talk about best practices to help avoid China/AUS egress, but there's a chance you can get charges from that so please keep that in mind. Keep in mind that you can use a different server region corresponding to your own location.

This is a quick-start guide. This project was originally discussed [here](https://bradford.la/2020/self-host-bitwarden-on-google-cloud).

---

# Step 0: Pre-requisites

Before you start, ensure you have the following:

- A Google Cloud account
- A domain name or DDNS account
  - Cloudflare is principally supported in this documentation
  - Any ddclient-compatible dns provider is supported: see [DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS)

> Note: If you are using a f1-micro instance (before August 2021), see [here](https://github.com/dadatuputi/bitwarden_gcloud/wiki/f1%E2%80%90micro-to-e2%E2%80%90micro-Migration) for instructions to migrate to e2-micro

---

# Step 1: Set up Google Cloud for your region

Google Cloud offers an '[always free](https://cloud.google.com/free/)' `e2-micro` tier of their Compute Engine with one virtual core and ~600 MB of RAM (about 150 MB free depending on which OS you installed). [Vaultwarden](https://github.com/dani-garcia/vaultwarden) runs well under these constraints; it's written in Rust and an ideal candidate for a micro instance. 

Go to [Google Compute Engine](https://cloud.google.com/compute) and open a Cloud Shell. You may also create the instance manually following [the constraints of the free tier](https://cloud.google.com/free/docs/gcp-free-tier). In the Cloud Shell enter the following command to build the properly spec'd machine depending on your region. The [Google Cloud Region Picker](https://cloud.withgoogle.com/region-picker/) should help you to find the server most adapt to your situation. The instructions below cover a good balance between access speed and cost in your area.

## US and Americas
(see Europe and Asia below)

```bash
$ gcloud compute instances create bitwarden \
    --machine-type e2-micro \
    --zone us-central1-a \
    --image-project cos-cloud \
    --image-family cos-stable \
    --boot-disk-size=30GB \
    --tags http-server,https-server \
    --scopes compute-ro
```

## Europe

```bash
$ gcloud compute instances create bitwarden \
    --machine-type e2-micro \
    --zone europe-west3-a \
    --image-project cos-cloud \
    --image-family cos-stable \
    --boot-disk-size=30GB \
    --tags http-server,https-server \
    --scopes compute-ro
```

## Asia

```bash
$ gcloud compute instances create bitwarden \
    --machine-type e2-micro \
    --zone asia-southeast1-a \
    --image-project cos-cloud \
    --image-family cos-stable \
    --boot-disk-size=30GB \
    --tags http-server,https-server \
    --scopes compute-ro
```

You may change the zone to be closer to you or customize the name (`bitwarden`), but most of the other values should remain the same. 

Next, create firewall rules to allow traffic to your VM. Bitwarden only serves encrypted traffic over HTTPS, but port 80 is needed for the Let's Encrypt challenges served by Caddy:
```bash
$ gcloud compute firewall-rules create bitwarden-http-ingress --action allow --target-tags http-server --rules tcp:80
$ gcloud compute firewall-rules create bitwarden-https-ingress --action allow --target-tags https-server --rules tcp:443
```

# Step 2: Pull and Configure Project

---
Enter a shell on the new instance and clone this repo:

```bash
$ git clone https://github.com/dadatuputi/bitwarden_gcloud.git
$ cd bitwarden_gcloud
```

Set up the docker-compose alias by using the included script:

```bash
$ sh utilities/install-alias.sh
$ source ~/.bashrc
$ docker-compose version
Docker Compose version v2.23.0
```

## Configure Environmental Variables with `.env`

Copy the provided `.env.template` to `.env` using the command `copy .env.template .env`. This file is self-documented and requires certain values such as a domain name, Cloudflare API tokens, email etc.

If you visit the section [Email Providers](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Email-Providers) you can find some suggestions for free email smtp relays.

## Required Configuration Options

- [Configure DDNS](https://github.com/dadatuputi/bitwarden_gcloud/wiki/DDNS)

## Optional Configuration Options

- [Configure Backup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Backup)
- [Configure `fail2ban` (_optional_)](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Fail2ban)
- [Configure Country-wide Blocking (_optional_)](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Countryblock)
- [Configure Automatic Rebooting After Updates (_optional_)](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Automatic-Restarts)

# Step 3: Start Services

To start up for the first time, use `docker-compose`:

```bash
$ docker-compose up
```

You should see the caddy service attempt to use ACME to auto-negotiate a Let’s Encrypt SSL cert. After some time, it should complete its negotiation and issue you a certificate. 

Confirm that you can now use your browser to visit your personal Vaultwarden instance at wherever your `DOMAIN` env var is set. If you have issues, look at the log that `docker-compose` is logging to the console. 

---

# Troubleshooting

If you run into issues, such as containers not starting, the following commands will be helpful:

- `docker ps` - this will show what containers are running, or if one of them has failed
- `docker-compose logs <container name>` - this will show the recent logs for the container name (or all containers if you omit the name) and is very useful in troubleshooting

---

# Notes
For a pure Cloudflare approach, see [this issue](https://github.com/dadatuputi/bitwarden_gcloud/issues/5).

