## Aliases

The `shell` folder lets you add custom aliases and functions to your php containers.
Any file with the `.sh` extension will be sourced into your php container whenever you bash/sh into it.
This is useful for when you need to run complex commands often during development, such as initialising tests.

To get started, simply copy `aliases.sh.dist` to `aliases.sh` and define your aliases. There are a few predefined aliases which you can use to begin with:
* `install` (alias for: `php admin/cli/install_database.php`) - installs a fresh instance of Totara
* `upgrade` (alias for: `php admin/cli/upgrade.php`) - upgrades an existing site
* `cron` (alias for: `php admin/cli/cron.php`) - runs cron
* `purge` (alias for: `php admin/cli/purge_caches.php`) - purges the site caches
* `installunit` (alias for: `php admin/tool/phpunit/cli/init.php`) - initialises PHPUnit
* `unit` (alias for: `php test/phpunit/phpunit.php run`) - runs PHPUnit
* `installbehat` - runs a helper script for installing Behat (alias for `php shared_files/docker_dev_behat.php install`)
* `behat` - runs a helper script for running Behat (alias for `php shared_files/docker_dev_behat.php install`)
* `createcourse` (alias for: `admin/tool/generator/cli/maketestcourse.php`) - creates test course(s)
* `createuser` (alias for: `admin/tool/generator/cli/maketestuser.php`) - creates test user(s)

Note that the aliases listed above must be run inside the PHP docker containers at the root of your Totara site directory.

## Oh My Zsh

For the PHP containers, the Oh My Zsh extention is used on top of zsh.

Note that you will need to set your terminal's font to use one of the fonts from [this repo](https://github.com/romkatv/nerd-fonts) in order for some icons to correctly display.

Oh My Zsh is highly configurable - see `shell/.zshrc` for the current configuration and check out the [ohmyzsh](https://github.com/ohmyzsh/ohmyzsh) and [powerline10k](https://github.com/romkatv/powerlevel10k) docs for more ideas on what is possible.
