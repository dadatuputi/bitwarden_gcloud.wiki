> **This path is not free.** Google bills traffic that leaves the instance for Cloudflare's edge on a separate SKU, "Network Data Transfer Out via Carrier Peering Network", which has no free-tier allowance. Every byte the vault sends on the tunnel path (client syncs, web vault assets, `cloudflared` keepalives) goes that way. On one deployment with one user this was 1.37 GiB and $0.11 in a month, about $0.08 per GiB, while every other line on the bill netted to zero. Small, but not the zero the Caddy path gives you, and it grows with clients and traffic. See [What the free tier includes for network traffic](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation#what-the-free-tier-includes-for-network-traffic). Already on the tunnel and want the free path back? [Going back to Caddy](#going-back-to-caddy).

Moving an existing Caddy deployment onto a Cloudflare Tunnel. Your vault data is not touched. This changes how traffic reaches the instance, and nothing else.

Afterwards the instance opens no ports, holds no certificate, and has no DNS record of its own. Four containers stop running: `proxy`, `ddns`, `countryblock` and `fail2ban`. A tunnel gives each of them nothing to do.

Your vault is unreachable from the moment you stop the stack in Step 2 until DNS moves in Step 4, plus however long resolvers hold the old A record. Budget fifteen minutes. Do not start this while someone else is mid-session.

You do not have to do this at all. Caddy is the default and the recommended path, and the one that runs for free. Read [How your vault is reached](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation#how-your-vault-is-reached) first, in particular the cost above and that on the tunnel path Cloudflare terminates TLS at its edge.

---

# Before you start

You need three things.

## A Cloud Shell session

With `INSTANCE` and `ZONE` exported. Every `gcloud` command on this page runs there. If you do not have one, or it has timed out, work through [Cloud Shell Setup](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Cloud-Shell-Setup) and come back. Check with:

```
echo "$INSTANCE $ZONE"
```

Two values means you are set up. A blank line means re-run Step 3 of that page.

## A Cloudflare account and cloudflared

A free account with your domain on it, and [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) installed on your own machine. Cloud Shell does not have `cloudflared`, so Steps 1 and 4 run on your own machine and you carry the token across. You can install it into Cloud Shell instead if you would rather stay in one place.

## The tunnel overlay file

Your deployment pulled from `master`, so it has `docker-compose.tunnel.yml`:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd /mnt/disks/bwgc/bitwarden_gcloud && git pull && ls docker-compose.tunnel.yml'
```

Pulling that file changes nothing on its own. The tunnel is selected by one line in `.env`, and until you add it your deployment runs exactly as it does today.

---

# Step 1. Create the tunnel

On your own machine. The login is a browser step, once:

```
cloudflared tunnel login
cloudflared tunnel create bitwarden
cloudflared tunnel token bitwarden
```

Keep that token. It is the tunnel's credential, and Step 3 needs it. Have it in hand before you go on, because the vault is down from Step 2 until Step 4.

---

# Step 2. Stop the current stack

Order matters here. Stop the stack before you change `.env`, not after.

Step 3 adds one line to `.env` that tells compose to read a second file, `docker-compose.tunnel.yml`, which switches off `proxy`, `ddns`, `countryblock` and `fail2ban`. From that moment compose no longer knows those four containers exist, so `docker-compose down` will not stop them. Get it backwards and you are left with four running containers you believe are gone.

Connect, and go to the deployment. It is on the data disk if you have migrated, and in your home directory if you have not:

```
gcloud compute ssh $INSTANCE --zone $ZONE
cd /mnt/disks/bwgc/bitwarden_gcloud
pwd -P
test -f /etc/systemd/system/bwgc-supervise.timer && echo "supervisor present" || echo "no supervisor"
```

Branch on that last line. The deployment path is the same either way and tells you nothing about whether the supervisor is installed.

If it printed `supervisor present`, stop the supervisor first. `bwgc-supervise.timer` runs `compose up -d` every five minutes, so without this it puts the whole stack back while you are part way through:

```
sudo systemctl stop bwgc-supervise.timer bwgc.service
```

If it printed `no supervisor`, skip that command. Those units do not exist on your deployment, and Docker's own restart policy brings containers back instead, which `docker-compose down` also stops.

Now stop everything, while `.env` still describes the stack you are running:

```
. ~/.bwgc-compose.sh
docker-compose down
docker ps
```

`. ~/.bwgc-compose.sh` is what defines `docker-compose`. Container-Optimized OS ships no compose binary. If that file is missing, run `sh utilities/install-alias.sh` from the deployment directory.

`docker ps` should list no containers. If containers reappear on their own a few minutes later, the supervisor is still running.

---

# Step 3. Switch compose over and start the tunnel

Still on the instance. Add two lines to `.env`:

```
COMPOSE_FILE=docker-compose.yml:docker-compose.tunnel.yml
TUNNEL_TOKEN=<the token from Step 1>
```

Check you are about to get what you expect, three services rather than six:

```
docker-compose config --services
```

Then bring it up:

```
docker-compose up -d
docker ps
```

Three containers: `bitwarden`, `backup`, `cloudflared`. Four if you opted into `watchtower`.

Confirm the tunnel has registered with Cloudflare before you move DNS:

```
docker-compose logs --tail 30 cloudflared
```

Lines about registered connections mean the tunnel is up. Your hostname still points at the instance at this stage, so the vault is still down. Step 4 is what brings it back.

If `docker ps` lists any of `proxy`, `ddns`, `countryblock` or `fail2ban`, they were running when `up -d` ran. Stop them directly, since compose can no longer see them:

```
docker rm -f proxy ddns countryblock fail2ban
docker ps
```

Do not remove `COMPOSE_FILE` to get compose to stop them. `down` would then read the base file set, which has no `cloudflared` in it, and leave the tunnel running.

---

# Step 4. Point the hostname at the tunnel

On your own machine, where `cloudflared` is installed. This replaces the A record your DDNS has been maintaining with a CNAME Cloudflare manages:

```
cloudflared tunnel route dns --overwrite-dns bitwarden vault.example.com
```

Replace `vault.example.com` with your own hostname. It must be character for character the same as `DOMAIN` in `.env`: the tunnel routes that hostname and Vaultwarden expects to be served on it.

`--overwrite-dns` is required. You already have an A record at that name, and without the flag the command refuses rather than replacing it.

---

# Step 5. Confirm it works

Load your vault in a browser and log in from a real client. That is the check that matters.

Then confirm the instance itself is no longer serving. Leave the instance first: this needs `gcloud`, which the instance does not have, and `$INSTANCE` and `$ZONE`, which are empty there.

```
exit
```

Back in Cloud Shell:

```
curl -m 10 http://$(gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(networkInterfaces[0].accessConfigs[0].natIP)')/
```

That should fail to connect. Both `Connection refused` and a timeout mean nothing is listening, and which one you get depends on whether the ingress tags are still in place.

If it returns a page, a redirect, or any HTTP status, Caddy is still running. Run `docker ps` before changing anything else: any of `proxy`, `ddns`, `countryblock` or `fail2ban` still listed means the Caddy services survived, and you should go back to Step 3. Do not remove the ingress tags to make the symptom go away, because that hides it and leaves four containers running.

---

# Step 6. Remove what you no longer need

Only after the vault works through the tunnel.

If your install created its own ingress rules, they now allow traffic that
nothing serves. Delete them:

```
gcloud compute firewall-rules delete bitwarden-http-ingress bitwarden-https-ingress
```

Most projects never had these: Installation Step 6 uses the `default-allow-http`
and `default-allow-https` rules a default project already carries.
`The resource was not found` means yours is one of those and there is nothing to
delete. Leave the two `default-allow-*` rules alone. They target the
`http-server` and `https-server` tags, and removing those tags below is what
closes the port.

The ingress tags on the instance:

```
gcloud compute instances remove-tags $INSTANCE --zone $ZONE --tags http-server,https-server
```

If you reserved a static IP purely so DNS would keep working, it is no longer
load-bearing, and a reserved address bills whether or not anything uses it.

Releasing it means detaching it first, which gives the instance a new ephemeral
address. The tunnel dials out, so the address changing does not matter now:

```
gcloud compute addresses list
gcloud compute instances delete-access-config $INSTANCE --zone $ZONE --access-config-name "external-nat"
gcloud compute instances add-access-config $INSTANCE --zone $ZONE --access-config-name "external-nat"
gcloud compute addresses delete <the NAME column from the list above> --region ${ZONE%-*}
```

Do not remove the external address altogether. The tunnel needs outbound
traffic. Keep the reservation instead if you might go back to Caddy, where DNS
points at the instance.

Finally, start the supervisor again if you stopped it in Step 2. This runs against the instance from Cloud Shell:

```
gcloud compute ssh $INSTANCE --zone $ZONE --command 'sudo systemctl start bwgc-supervise.timer; systemctl is-active bwgc-supervise.timer'
```

A reboot would re-enable it anyway, since cloud-init does that on every boot, but there is no reason to go unsupervised until then.

---

# What changed underneath

| | Before | After |
|---|---|---|
| TLS | Let's Encrypt or ZeroSSL, obtained on the instance by Caddy | Cloudflare's, at their edge |
| DNS | an A record, kept current by `ddns` | a CNAME, managed by Cloudflare |
| Inbound | ports 80 and 443 open to the internet | nothing |
| Failed-login bans | `fail2ban`, via iptables | Vaultwarden's own rate limiting |
| Country blocking | `countryblock`, via iptables | Cloudflare WAF, if you want it |

`EMAIL` does nothing on the tunnel path, but leave it in `.env`. Caddy still needs it, the Caddyfile fails to parse when it is empty, and clearing it now would stop `proxy` from starting if you ever go back. Your `SMTP_*` settings still matter: Vaultwarden sends invitations and password hints with them, and the backup container uses them for failure notices and the weekly status check.

## fail2ban

fail2ban's bans were iptables rules. No attacker packet now reaches this host's network stack, so the tunnel overlay stops the container rather than leaving it running and enforcing nothing.

Vaultwarden's own rate limiting still applies and needs no configuration. It allows a burst of 10 login attempts and then about one a minute per IP, and 3 admin attempts then one per five minutes. The overlay sets `IP_HEADER=CF-Connecting-IP` so those limits count the real client rather than the tunnel container. Without it every request would look like one address and your users would rate-limit each other.

What you lose is the long ban: five failures in six hours earning a multi-hour block. Vaultwarden's limiter is a leaky bucket that recovers, so an attacker at one attempt a minute is not stopped by it. Against a master password behind Bitwarden's key derivation that is not a meaningful threat, but it is a real difference.

Two optional additions at the Cloudflare edge, neither required. Follow Cloudflare's own documentation for both:

- A [rate limiting rule](https://developers.cloudflare.com/waf/rate-limiting-rules/) on `/identity/connect/token`, the login endpoint. The free plan gives one rule, a 10 second counting window and a 10 second block, which stops a flood and does nothing about a slow grind.
- [Cloudflare Access](https://developers.cloudflare.com/cloudflare-one/policies/access/) on `/admin`. No Bitwarden client ever touches `/admin`, so putting it behind Access costs you nothing at the client end.

---

# Going back to Caddy

Undoing everything above: the tunnel stops, Caddy runs again, and your vault is served from the instance as it was before.

The same two rules from Steps 2 and 3 apply here, and in the same order: stop the supervisor first, then stop the stack, and only then remove the lines from `.env`. Remove them first and `down` reads the base file set, finds no `cloudflared` in it, and leaves the tunnel running, still serving the hostname you believe you have just closed.

Delete the tunnel CNAME in the Cloudflare dashboard before you start, so `ddns` can put an A record back at that name. The vault is unreachable from that deletion until Caddy holds a certificate. Budget thirty minutes.

Connect to the instance. Step 6 left you in Cloud Shell:

```
gcloud compute ssh $INSTANCE --zone $ZONE
cd /mnt/disks/bwgc/bitwarden_gcloud
sudo systemctl stop bwgc-supervise.timer bwgc.service
. ~/.bwgc-compose.sh
docker-compose down
docker ps
```

Skip the `systemctl` line if the check in Step 2 printed `no supervisor`.

`docker ps` should list nothing. Now take the two tunnel lines back out of
`.env`. The instance has no friendly editor, so do it with `sed`:

```
sed -i '/^COMPOSE_FILE=/d; /^TUNNEL_TOKEN=/d' .env
grep -cE '^(COMPOSE_FILE|TUNNEL_TOKEN)=' .env
```

That should print `0`. Confirm `EMAIL` is still set while you are here, because
Caddy cannot parse an empty `tls` line and will not start at all:

```
grep '^EMAIL=' .env
```

Restore the ingress path before you bring Caddy up. Caddy cannot get a certificate until port 80 is reachable, and every failed challenge counts against Let's Encrypt's rate limit.

Leave the instance and run these in Cloud Shell, which is where `gcloud`, `$INSTANCE` and `$ZONE` are:

```
exit
```


```
gcloud compute instances add-tags $INSTANCE --zone $ZONE --tags http-server,https-server
```

The tags are what open the ports. A default Google Cloud project already carries
`default-allow-http` and `default-allow-https` targeting exactly those tags, so
check before creating anything:

```
gcloud compute firewall-rules list --filter="targetTags:(http-server OR https-server)" --format='value(name)'
```

If that lists rules, you are done and can go on. If it lists nothing, create
replacements, in the same form Installation Step 6 uses:

```
gcloud compute firewall-rules create bitwarden-http-ingress --action allow --target-tags http-server --rules tcp:80 --source-ranges 0.0.0.0/0
gcloud compute firewall-rules create bitwarden-https-ingress --action allow --target-tags https-server --rules tcp:443 --source-ranges 0.0.0.0/0
```

Confirm the hostname resolves to the instance before you start Caddy. `ddns`
recreates the A record you deleted, which takes a few minutes, and if you
released a static IP in Step 6 the address is a new one:

```
gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(networkInterfaces[0].accessConfigs[0].natIP)'
dig +short vault.example.com
```

The two must match. Do not bring Caddy up until they do: every failed challenge
counts against Let's Encrypt's rate limit, so do not loop on it.

Then reconnect and bring Caddy up:

```
gcloud compute ssh $INSTANCE --zone $ZONE
cd /mnt/disks/bwgc/bitwarden_gcloud
. ~/.bwgc-compose.sh
docker-compose up -d
docker ps
```

Six containers, including `proxy`, and no `cloudflared` left at all. If it is still listed, the supervisor ran `up -d` between your `down` and your edit to `.env`, so it started the tunnel stack again. Confirm `systemctl is-active bwgc-supervise.timer` reports `inactive` before going on. Remove it directly, since compose can no longer see it:

```
docker rm -f cloudflared
```

Confirm Caddy gets its certificate, which is the step that most often fails here:

```
docker-compose logs -f proxy
```

Then load your vault in a browser. Once it works, start the supervisor again, if you stopped it above:

```
sudo systemctl start bwgc-supervise.timer
```

You no longer need the tunnel itself. Delete it on your own machine, where
`cloudflared` is installed, once you are confident you are staying on Caddy:

```
cloudflared tunnel delete bitwarden
```

A tunnel cannot be deleted while it still has active connections. Removing the
`cloudflared` container drops them, but Cloudflare takes a minute or two to
register that, so if this reports active connections, wait and run it again.
`cloudflared tunnel delete -f bitwarden` deletes it regardless.

Nothing about your vault data depends on which path you are on.
