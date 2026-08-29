Moving an existing Caddy deployment onto a Cloudflare Tunnel. Your vault data is not touched: this changes how traffic reaches the instance, nothing else.

Afterwards the instance opens no ports, holds no certificate, and has no DNS record of its own. Four containers stop running — `proxy`, `ddns`, `countryblock` and `fail2ban` — because a tunnel gives each of them nothing to do.

**You do not have to do this.** The Caddy path is fully supported and is not going away. Read [How your vault is reached](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Installation#how-your-vault-is-reached) first, in particular that Cloudflare terminates TLS at its edge on this path.

---

# Before you start

- A free Cloudflare account with your domain on it
- [cloudflared](https://developers.cloudflare.com/cloudflare-one/connections/connect-networks/downloads/) installed on your own machine
- Your deployment already pulled from `master`, so it has `docker-compose.tunnel.yml`:

  ```
  gcloud compute ssh $INSTANCE --zone $ZONE --command 'cd "$(ls -d /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud 2>/dev/null | head -1)" && git pull && ls docker-compose.tunnel.yml'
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

Keep that token. It is the tunnel's credential.

---

# Step 2. Point the hostname at the tunnel

This replaces the A record your DDNS has been maintaining, with a CNAME Cloudflare manages:

```
cloudflared tunnel route dns bitwarden vault.example.com
```

Use the same hostname you are already serving on, so your clients need no changes.

---

# Step 3. Stop the current stack first

Order matters here, and getting it backwards leaves four containers running that
you will think are stopped. Compose only stops what the file set it is reading
selects, so `down` has to run **before** `.env` names the tunnel overlay —
afterwards, those four services are deselected and `down` skips them.

Connect, and go to the deployment. It is on the data disk if you have migrated,
and in your home directory if you have not:

```
gcloud compute ssh $INSTANCE --zone $ZONE
cd "$(ls -d /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud 2>/dev/null | head -1)"
pwd
```

First stop the supervisor. `bwgc-supervise.timer` runs `compose up -d` every
five minutes, so without this it puts the whole stack back while you are part
way through — and you will be looking at the token on your other machine when it
happens:

```
sudo systemctl stop bwgc-supervise.timer bwgc.service
```

Now stop everything, while `.env` still describes the stack you are running:

```
. ~/.bwgc-compose.sh
docker-compose down
```

Confirm nothing is left:

```
docker ps
```

That should list no containers. If containers reappear on their own a few
minutes later, the timer is still running — stop it and repeat.

---

# Step 4. Switch it over

Only now add two lines to `.env`:

```
COMPOSE_FILE=docker-compose.yml:docker-compose.tunnel.yml
TUNNEL_TOKEN=<the token from Step 1>
```

Check you are about to get what you expect — three services, not six:

```
docker-compose config --services
```

Then bring it up:

```
docker-compose up -d
docker ps
```

Three containers: `bitwarden`, `backup`, `cloudflared`.

If you see six or seven, the Caddy services were running when `up -d` ran —
either `down` came after the edit, or the supervisor restarted them in between.
To recover, stop them directly rather than through compose, which can no longer
see them:

```
docker rm -f proxy ddns countryblock fail2ban
docker ps
```

Three again. Do not remove `COMPOSE_FILE` to get compose to stop them: `down`
would then read the base file set, which has no `cloudflared` in it, and leave
the tunnel running.

---

# Step 5. Confirm it works

```
docker-compose logs -f cloudflared
```

Connections to Cloudflare's edge mean the tunnel is up. Then load your vault in a
browser and log in from a real client.

Now confirm the instance itself is unreachable, which is the point of the
exercise. **Leave the instance first** — this needs `gcloud`, which the instance
does not have, and `$INSTANCE` and `$ZONE`, which are empty there:

```
exit
curl -m 10 http://$(gcloud compute instances describe $INSTANCE --zone $ZONE --format='value(networkInterfaces[0].accessConfigs[0].natIP)')/
```

That should time out. If it answers instead, `docker ps` will show more than
three containers: Caddy is still running and still holding port 80. Go back to
Step 4.

Removing the ingress tags also makes the symptom disappear, which is why it is
worth checking the container count first — otherwise it is easy to conclude the
tags were the cause and leave four containers running. With only the three
tunnel containers, nothing listens on 80 at all and the tags cannot make the
address answer on their own.

---

# Step 6. Remove what you no longer need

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

Finally, start the supervisor again — you stopped it in Step 3, and it is what
restarts a container that stops on its own:

```
sudo systemctl start bwgc-supervise.timer
systemctl is-active bwgc-supervise.timer
```

A reboot would re-enable it anyway, since cloud-init does that on every boot,
but there is no reason to go unsupervised until then.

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

# Going back to Caddy

Undoing everything above: the tunnel stops, Caddy runs again, and your vault is
served from the instance as it was before.

The same two rules as Steps 3 and 4 apply, in reverse. Stop the supervisor
first, or it restarts the tunnel stack while you are working — Step 6 started it
again, and it fires every five minutes. Then stop the stack **before** you
remove the lines from `.env`, or `down` reads the base file set, finds no
`cloudflared` in it, and leaves the tunnel running, still serving the hostname
you believe you have just closed:

```
cd "$(ls -d /mnt/disks/bwgc/bitwarden_gcloud ~/bitwarden_gcloud 2>/dev/null | head -1)"
sudo systemctl stop bwgc-supervise.timer bwgc.service
. ~/.bwgc-compose.sh
docker-compose down
docker ps
```

`docker ps` should list nothing. Then remove `COMPOSE_FILE` and `TUNNEL_TOKEN`
from `.env` and bring the Caddy stack back:

```
docker-compose up -d
docker ps
```

Six containers, including `proxy`, and no `cloudflared` in `docker ps -a` at all.
If it is still listed, the supervisor restarted the tunnel stack before you ran
`down`. Remove it directly, since compose can no longer see it:

```
docker rm -f cloudflared
```

Then start the supervisor again, so a container that stops on its own comes
back:

```
sudo systemctl start bwgc-supervise.timer
systemctl is-active bwgc-supervise.timer
```

You will also need the firewall rules and the ingress tags again, and a DNS
record pointing at the instance, since the CNAME now points at a tunnel you are
no longer running.

Nothing about your vault data depends on which path you are on.
