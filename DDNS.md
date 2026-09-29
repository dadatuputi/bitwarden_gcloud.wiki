# Configuring DDNS

> **Caddy path only.** On the Cloudflare Tunnel path there is no A record to update: `cloudflared tunnel route dns` creates a CNAME that Cloudflare manages, and the `ddns` container does not run.

_DDNS is required on the Caddy path. You can set the DNS record by hand instead, but the address changes every time the instance is fully shut down, and the vault stays unreachable until the record catches up. Keep in mind that your machine will change IP every time it's fully shut down. Furthermore, LetsEncrypt has a problem with some DDNS providers, so having a real DNS provider like Cloudflare, etc, may be necessary._

Dynamic DNS is supported using [ddclient](https://github.com/ddclient/ddclient) through the [ddclient docker container](https://github.com/linuxserver/docker-ddclient). The ddclient container provides a configuration file at `ddns/ddclient.conf` that you must edit to work with your particular DNS provider. Their [GitHub repo here](https://github.com/ddclient/ddclient) contains documentation on configuring ddclient and the ddclient.conf file.

> Note: `ddclient.conf` is created automatically in the `ddns/` directory by the ddns container when it is run the first time, and any changes made to this configuration file will automatically be read in by the ddns container, no need to stop and start the container; you will see this shown in the logs.

## `use=...`

DDNS first tries to get your external IP address. There are many approaches to this, but the most straightforward way is to just get it from Google directly. Use this `use` value to query from Google for any provider (credit to [@dollis](https://github.com/dollis) in [#87](https://github.com/dadatuputi/bitwarden_gcloud/issues/87)):

```
use=cmd  cmd='curl -s -H "Metadata-Flavor:Google" http://metadata/computeMetadata/v1/instance/network-interfaces/0/access-configs/0/external-ip'
```

Some DDNS provider settings below include a `use` value, but they are commented out and can be used as backup if necessary in the future. 

# DDNS Providers

## Cloudflare
Edit `ddns/ddclient.conf` and add the following lines:

```
use=cmd  cmd='curl -s -H "Metadata-Flavor:Google" http://metadata/computeMetadata/v1/instance/network-interfaces/0/access-configs/0/external-ip'
protocol=cloudflare
zone=<your cloudflare site / base URL / e.g. example.com>
ttl=0
login=<your e-mail>
password=<GLOBAL API KEY FOUND UNDER [MY PROFILE]-> [API TOKENS] IN CLOUDFLARE>
<your bitwarden site subdomain / e.g. bw.example.com>
```

[Newer commits](https://github.com/ddclient/ddclient/commit/18cc3a99e9e8bf8cb6b5b557becd5d0988f080b6#diff-bbaf0dd5285f4a352ef8f0e395bf6ad3) to `ddclient` support API tokens which are a better choice than a global key.

**Keep the record DNS-only (the grey cloud).** Proxying it (the orange cloud) sends every response through Cloudflare's edge, which Google bills as carrier-peering egress with no free allowance: the same charge that makes the tunnel path not free. See [What the free tier includes for network traffic](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation#what-the-free-tier-includes-for-network-traffic). If you proxy anyway, two more things change:

Note: if you use Cloudflare's proxying functionality, you need to change the `Caddyfile` to reflect [their header configuration](https://developers.cloudflare.com/support/troubleshooting/restoring-visitor-ips/restoring-original-visitor-ips/):

```
header_up X-Real-IP {http.request.header.Cf-Connecting-Ip}
```

where the last `Ip` is *not* all uppercase due to [the way Caddy works](https://caddy.community/t/forward-auth-copy-headers-value-not-replaced/16998/4).

Note 2: if you use Cloudflare's proxying functionality, you will also need to ensure you are using the "full" SSL/TLS encryption. Using the default mode will cause a redirection loop between Cady and Cloudflare. To edit this value you can follow the next steps:
1. Click on your cloudflare domain
2. On the left panel, go to SSL/TLS
3. Switch the SSL/TLS encryption mode to "Full".

## duckdns.org

- Create free account [duckdns.org](https://www.duckdns.org/)
- Add `sub-domain`
- Replace `<sub-domain>` in the following files with created `sub-domain`
- Replace `<token>` in the following files with the account `token`

### .env

```envrc
## GLOBAL VARIABLES ###

# The fully-qualified domain name for Bitwarden - what address do you want Bitwarden accessible?
# Do not include the protocol (http/https), that is added when needed in docker-compose.yml
# Used for caddy proxy and ddns with Cloudflare
DOMAIN=<sub-domain>.duckdns.org

## DDNS VARIABLES ###

# These variables are only necessary if you are using DDNS / comment them out if you don't use ddns
# Enter user id (use `id -u` to determine your user id)
# PUID=
# Enter group id (use `id -g` to determine your group id)
# PGID=
```

### ddclient.conf

- NOTE: might need to `sudo chown -R <user>:<user> ddns` first

```conf
daemon=300
syslog=yes
verbose=yes
pid=/var/run/ddclient/ddclient.pid
ssl=yes
#use=web

##
## Duckdns (http://www.duckdns.org/)
##
#

login=<sub-domain>
server=www.duckdns.org
password=<token>
protocol=duckdns
<sub-domain>.duckdns.org
```

## Namecheap DynamicDNS

### Provider configuration
Set up a dynamic DNS record. This can be found when you go to manage your domain, then click through to the menu "Advanced DNS"  
![image](https://user-images.githubusercontent.com/36272822/236703287-e30071dc-934b-4df1-97f1-41470c27071e.png)

You can then create a dynamic record at the bottom of the screen:  
![image](https://user-images.githubusercontent.com/36272822/236703356-9a113305-6d18-4dd3-9bc9-8649a81d19c0.png)

Whatever you enter into the "Host" field will become `<your_subdomain>`.

### .env
Make sure to set up `DOMAIN=<your_subdomian>.<your_domain>.<your_tld>`

### ddclient.conf
You can then set up ddclient.conf to use namecheap dynamic DNS.

```conf
# ddclient.conf
#use=web, web=dynamicdns.park-your-domain.com/getip
protocol=namecheap,                             \
server=dynamicdns.park-your-domain.com          \
login=<your_domain>,                            \
password=<password_provided>                    \
<subdomain>
```
Namecheap's support article for ddclient configuration: https://www.namecheap.com/support/knowledgebase/article.aspx/583/11/how-do-i-configure-ddclient/