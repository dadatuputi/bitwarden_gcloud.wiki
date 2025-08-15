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