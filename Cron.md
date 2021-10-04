The site cron task can be manually run by logging into a php container and running:

```bash
cron # Alias for php admin/cli/cron.php
```

You can also use the cron containers to run the cron automatically using crontab. Just create your own crontab files within the `cron.d` folder and start a cron container like:

```bash
# in the background
tup php-7.3-cron

# in the foreground
tdocker up php-7.3-cron

# access the logs anytime with
tdocker logs -f php-7.3-cron

# stop a daemonized cron container
tstop php-7.3-cron
```
