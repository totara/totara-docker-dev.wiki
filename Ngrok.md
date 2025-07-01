__[Ngrok](https://ngrok.com/)__ (pronounced _en-grok_) is a useful tool for making your local Totara site accessible publicly on the web.
This is especially handy when testing intergrations with Totara, such as the mobile app, or external services such as Microsoft Teams, LinkedIn Learning, or even if you simply want to make your site available for someone else to look at.

## Requirements

To use Ngrok, you'll need to do the following:
1. [Sign up for an Ngrok account](https://dashboard.ngrok.com/signup)
1. [Follow the installation instructions](https://dashboard.ngrok.com/get-started/setup/)
1. Ensure your site is using the template [config.php](https://github.com/totara/totara-docker-dev/blob/master/config.php) that comes with docker-dev
1. Ensure your hosts are up to date by running the `set_hosts.sh` script (located in `~/totara-docker-dev/tools/set_hosts.sh` or wherever you cloned docker-dev)

## Usage

Once ngrok is set up, you can use the ```tngrok``` command to use it with Totara.

For example, if you want to make your `integration` site publicly accessible using PHP 8.3, you would run
`tngrok integration.totara83.localhost`

You would then see this (or similar) in your terminal:
```bash
ngrok                                                                                                                                                                                 (Ctrl+C to quit)

Session Status                online
Account                       Totara Learning (Plan: Basic)
Update                        update available (version 3.23.3, Ctrl-U to update)
Version                       3.20.0
Region                        Australia (au)
Web Interface                 http://127.0.0.1:4040
Forwarding                    https://bf28638efeac.ngrok-free.app -> https://localhost:8443

Connections                   ttl     opn     rt1     rt5     p50     p90
                              0       0       0.00    0.00    0.00    0.00
```

Now you can access the site using the url shown in "Forwarding", in this example `https://bf28638efeac.ngrok-free.app`. The url is accessible publicly so make sure you shutdown ngrok if you don't use it anymore (Ctrl-C).

## Permanent URL

If your ngrok account is on a pro subscription, you can also specify what you want the URL to be, instead of getting a random one every time.
This is especially helpful when setting up complex integrations (such as with Microsoft Teams) that you don't want to have to set up again every time you restart ngrok.

**Example command:**
```bash
tngrok yoursite.totara83.localhost --url=my-public-totara-site-8adjw3avz2.ngrok.app
```
Which will give you a publicly accessible URL at `https://my-public-totara-site-8adjw3avz2.ngrok.app`.

_**Note:**_ It's recommended to add random characters at the end of your permanent ngrok URL (in this example `8adjw3avz2`) to make it harder to guess your site URL.

## XDebug & Ngrok

XDebug and Ngrok work together out of the box! This means that you can debug any external connections coming into your Totara site from an external source, such as an OAuth2 authentication request coming from an external integration for example.

As long as you have XDebug [integrated with PHPStorm](https://github.com/totara/totara-docker-dev/wiki/PHPStorm%20Integration#debugging-via-xdebug)/your IDE of choice, you can simply specify a `.debug` URL for your host like this:

```bash
tngrok yoursite.totara83.debug.localhost
```

And just make sure you are listening for connections in your IDE. Simple really!



