## Mailcatcher container

The setup comes with mailcatcher support. Mailcatcher allows you to view all emails triggered by your Totara sites.
Go to __[http://localhost:8080](http://localhost:8080)__ to view the mailcatcher GUI.

Make sure that your config.php contains the following line:

```
// Redirects any emails sent by the server
$CFG->smtphosts = 'mailcatcher:25';
```

## MailDev (alternative)

You can also use an alternative tool called [MailDev](https://github.com/maildev/maildev?tab=readme-ov-file#maildev).

Just create a new file `custom/maildev.yml` with the following contents:

```
services:
  mailcatcher:
    image: maildev/maildev
    container_name: totara_mailcatcher
    ports:
      - "1080:1080"
    environment:
      TZ: ${TIME_ZONE}
    networks:
      - totara
```

And change the `config.php` entry to be:

```
// Redirects any emails sent by the server
$CFG->smtphosts = 'mailcatcher:1025';
```

Now access the MailDev instance with http://localhost:1080
