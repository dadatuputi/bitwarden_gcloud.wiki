Moving an existing Caddy deployment onto a Cloudflare Tunnel. Your vault data is not touched: this changes how traffic reaches the instance, nothing else.

Afterwards the instance opens no ports, holds no certificate, and has no DNS record of its own. Four containers stop running — `proxy`, `ddns`, `countryblock` and `fail2ban` — because a tunnel gives each of them nothing to do.

**You do not have to do this.** The Caddy path is fully supported and is not going away. Read [How your vault is reached](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation#how-your-vault-is-reached) first, in particular that Cloudflare terminates TLS at its edge on this path.

---

# Before you start

- A free Cloudflare account with your domain on it
- [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) installed on your own machine
- Your deployment already pulled from `master`, so it has `docker-compose.tunnel.yml`

Pulling that file changes nothing on its own. The tunnel is selected by one line in `.env`, and until you add it your deployment runs exactly as it does today.

---

# Step 1. Create the tunnel

On your own machine. The login is a browser step, once:

```
cloudflared tunnel login
cloudflared tunnel create bitwarden
cloudflared tunnel token bitwarden
```

Keep that token. It is the tunnel's credential.

---

# Step 2. Point the hostname at the tunnel

This replaces the A record your DDNS has been maintaining, with a CNAME Cloudflare manages:

```
cloudflared tunnel route dns bitwarden vault.example.com
```

Use the same hostname you are already serving on, so your clients need no changes.

---

# Step 3. Switch the deployment over

On the instance, in the deployment directory:

```
gcloud compute ssh $INSTANCE --zone $ZONE
cd ~/bitwarden_gcloud
```

Add two lines to `.env`:

```
COMPOSE_FILE=docker-compose.yml:docker-compose.tunnel.yml
TUNNEL_TOKEN=<the token from Step 1>
```

Check you are about to get what you expect — three services, not six:

```
. ~/.bwgc-compose.sh
docker-compose config --services
```

Then bring the stack across. `down` first, so the four services the tunnel retires are actually stopped rather than left running alongside it:

```
docker-compose down
docker-compose up -d
```

---

# Step 4. Confirm it works

```
docker-compose logs -f cloudflared
```

Connections to Cloudflare's edge mean the tunnel is up. Then load your vault in a browser and log in from a real client.

Confirm the instance itself is now unreachable, which is the point of the exercise:

```
curl -m 10 http://$(gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(networkInterfaces[0].accessConfigs[0].natIP)')/
```

That should time out. If it answers, the firewall rules are still in place — Step 5.

---

# Step 5. Remove what you no longer need

Only after the vault works through the tunnel.

The firewall rules, which now allow traffic that nothing serves:

```
gcloud compute firewall-rules delete bitwarden-http-ingress bitwarden-https-ingress
```

The ingress tags on the instance:

```
gcloud compute instances remove-tags $INSTANCE --zone $ZONE --tags http-server,https-server
```

If you reserved a static IP purely so DNS would keep working, it is no longer load-bearing. A reserved address that stops being attached still bills, so release it if you have one and nothing else uses it:

```
gcloud compute addresses list
gcloud compute addresses delete NAME --region ${ZONE%-*}
```

Leave the instance's ephemeral external address alone. The tunnel dials out, and outbound traffic needs it.

---

# What changed underneath

| | Before | After |
|---|---|---|
| TLS | Let's Encrypt, renewed on the instance by Caddy | Cloudflare's, at their edge |
| DNS | an A record, kept current by `ddns` | a CNAME, managed by Cloudflare |
| Inbound | ports 80 and 443 open to the internet | nothing |
| Failed-login bans | `fail2ban`, via iptables | Vaultwarden's own rate limiting |
| Country blocking | `countryblock`, via iptables | Cloudflare WAF, if you want it |

`EMAIL` is now unused — it was only ever Caddy's ACME contact. Your `SMTP_*` settings still matter: Vaultwarden sends invitations and password hints with them, and the backup container uses them for failure notices and the weekly status check.

## About fail2ban

Its bans were iptables rules. Traffic now arrives through the tunnel rather than the network stack, so those rules would match nothing — which is why the tunnel overlay stops the container rather than leaving it running and appearing to protect you.

What replaces it, in order of how much they actually do:

**Vaultwarden's own rate limiting**, which is already on and needs no configuration. It allows a burst of 10 login attempts and then about one a minute per IP, and 3 admin attempts then one per five minutes. The overlay sets `IP_HEADER=CF-Connecting-IP` so those limits count the real client rather than the tunnel container — without it every request would look like one address and your users would rate-limit each other.

**A Cloudflare rate limiting rule** on the login path, if you want burst protection at the edge. Be aware of what the free plan gives you: one rule, a 10-second counting window and a 10-second block. That stops a flood; it does nothing about a slow grind.

**Cloudflare Access** on `/admin`, which is the strongest option and the most work — it needs Zero Trust onboarding. No Bitwarden client ever touches `/admin`, so putting it behind Access costs you nothing at the client end.

What you genuinely lose is the long ban: five failures in six hours earning a multi-hour block. Vaultwarden's limiter is a leaky bucket that recovers, so a patient attacker at one attempt a minute is not stopped by it. Against a master password behind Bitwarden's key derivation that is not a meaningful threat, but it is a real difference and worth knowing.

---

# Going back

Remove the two lines from `.env`, then `docker-compose down && docker-compose up -d`. You will need the firewall rules and tags again, and a DNS record pointing at the instance. Nothing about your vault data depends on which path you are on.
