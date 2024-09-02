The following is basic usage for creating a new Totara instance in `~/totara-sites`. You may need to adjust for older Totara versions.

Replace `<directory name>` with the name of new site. It needs to be URL-safe.
```
cd ~/totara-sites
git clone ssh://git@git.totaralearning.com:7999/learn/shared.git <directory name>
cd <directory name>
cp ~/docker-dev/config.php ./
~/docker-dev/tools/set_hosts.sh
```

Now edit config.php to select the database you wish to use, by commenting and uncommenting lines.

Then:
```
tdb create
tnpm ci
tnpm run tui-build
cd server
tnpm ci
tgrunt css
cd ..
tzsh php-8.1
```

In the zsh session, install the site:
```
install
```

Now visit http://<directory name>.totara81/ - happy developing!

If this page is inaccurate for `integration` branch due to minimum version updates or other issues, please update it.