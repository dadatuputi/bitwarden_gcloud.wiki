# duckdns.org

- Create free account [duckdns.org](https://www.duckdns.org/)
- Add `sub-domain`
- Replace `<sub-domain>` in the following files with created `sub-domain`
- Replace `<token>` in the following files with created the account `token`

## .env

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

## ddclient.conf

- NOTE: might need to `sudo chown -R <user>:<user> ddns` first

```conf
daemon=300
syslog=yes
verbose=yes
pid=/var/run/ddclient/ddclient.pid
ssl=yes
use=web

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