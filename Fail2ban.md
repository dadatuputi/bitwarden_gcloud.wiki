> **Caddy path only.** This container does not run on the Cloudflare Tunnel path, the alternative to the default Caddy path. On that path the settings on this page have no effect. See [Switching to a Cloudflare Tunnel](https://github.com/dadatuputi/bitwarden_gcloud/wiki/Switching-to-a-Cloudflare-Tunnel#fail2ban) for what replaces it.

`fail2ban` stops brute-force attempts at your vault. To configure how long a ban is and how many attempts will trigger a ban, edit `fail2ban/jail.d/jail.local`:

```conf
bantime = 6h <- how long to enforce the ip ban
maxretry = 5  <- number of times to retry until a ban occurs
```

This will work out of the box - no `fail2ban` configuration is needed unless you want e-mail alerts of bans.

If you want to enable e-mail alerts for bans, you must:

1.  Enter the SMTP settings in the `.env` file.
2.  In `fail2ban/jail.d/jail.local`:
    *   Uncomment and enter your `destemail` and `sender`.
    *   Uncomment the `action_mwl` action in the `[bitwarden]` and `[bitwarden-admin]` jails.
## Adding your own jails

Two constraints are worth knowing before you add a jail to `jail.local`.

### Jail initialization failures

fail2ban does not skip a jail it cannot initialize. It aborts the server. A single misconfigured jail leaves the `bitwarden` and `bitwarden-admin` jails inactive too, so the vault runs with no brute-force protection. The container reports `Restarting (255)` and the reason appears only in `docker logs fail2ban`. Check after any change:

```
docker exec fail2ban fail2ban-client status
```

```
Status
|- Number of jail:	2
`- Jail list:	bitwarden, bitwarden-admin
```

**`backend = systemd` does not work in this image.** The image is Alpine-based and ships no python `systemd` module, so a jail using that backend fails with:

```
ERROR  Backend 'systemd' failed to initialize due to No module named 'systemd'
ERROR  Failed to initialize any backend for Jail 'sshd'
```

Mounting the journal socket does not help; the missing piece is the python module, not the socket.

## Why there is no sshd jail

An `[sshd]` jail is the obvious addition and it cannot be made to work here. Beyond the backend problem above, Container-Optimized OS logs `sshd` to journald, so there is no log file for a polling backend to read either.

Protect SSH at the network edge instead. Restricting `tcp:22` to Identity-Aware Proxy's forwarding range (`35.235.240.0/20`) and connecting with `gcloud compute ssh INSTANCE --tunnel-through-iap` removes the port from the public internet entirely, so there is nothing left to brute-force. See the SSH access section of the repository README.
