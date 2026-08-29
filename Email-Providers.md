Gmail now requires OAuth, which this stack cannot use. The relays below work with a plain username and password.

Mail is not optional: Vaultwarden sends invitations, password hints and new-device alerts with it, and the `backup` container uses it for failure notices and the weekly status check.

Fill these in `.env`:

```
SMTP_HOST=<your relay host>
SMTP_PORT=587
SMTP_SECURITY=starttls
SMTP_FROM=<the address mail is sent from>
SMTP_USERNAME=<your relay username>
SMTP_PASSWORD=<your relay password>
```

Test it once the stack is up, from the instance:

The check mails only when it finds a problem, so force one by asking for a
backup newer than any that exists:

```
docker exec -e CHECK_STATE_FILE=/tmp/check-test -e BACKUP_MAX_AGE_DAYS=0 backup ash /backup.sh check
```

Mail titled "action needed" means the settings work. `Status check passed` with
no mail means the check found nothing to report, not that mail failed.
`BACKUP_EMAIL_NOTIFY=true` must be set for anything to send.  

* [Mailgun](https://www.mailgun.com/pricing/) provides 100 emails daily with a custom domain
* [Mailersend](https://www.mailersend.com/pricing) allows 500 free emails monthly with a custom domain
* [The Google Workspace SMTP Relay](https://support.google.com/a/answer/2956491) is frequently discarded, but actually for the email volume of a password manager a good fit
* same goes for the [Office365 SMTP Relay](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365)

All four are great alternatives given that your IP is relatively static as long as you do not shutdown the server (reboots are fine). 
