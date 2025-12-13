As of 2025 Email are becoming more and more complicated to configure with Gmail as Oauth is requiered, other options are worth to be pointed out.  

* [Mailgun](https://www.mailgun.com/pricing/) provides 100 emails daily with a custom domain
* [Mailersend](https://www.mailersend.com/pricing) allows 500 free emails monthly with a custom domain
* [The Google Workspace SMTP Relay](https://support.google.com/a/answer/2956491) is frequently discarded, but actually for the email volume of a password manager a good fit
* same goes for the [Office365 SMTP Relay](https://learn.microsoft.com/en-us/exchange/mail-flow-best-practices/how-to-set-up-a-multifunction-device-or-application-to-send-email-using-microsoft-365-or-office-365)

All four are great alternatives given that your IP is relatively static as long as you do not shutdown the server (reboots are fine). 
