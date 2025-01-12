## MailDev

The setup comes with [MailDev](https://github.com/maildev/maildev?tab=readme-ov-file#maildev) support. MailDev allows you to view all emails triggered by your Totara sites.

Go to __[http://localhost:1080](http://localhost:1080)__ to view the MailDev GUI.

Make sure that your config.php contains the following line:

```
// Redirects any emails sent by the server
$CFG->smtphosts = 'maildev:1025';
```
