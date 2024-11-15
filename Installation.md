# Installation instructions

## For Mac OS / Linux

### Install Docker (only Linux)

1. Follow the instructions to [install Docker and Docker Compose](../Installing-Docker-on-Ubuntu-or-Debian-(also-WSL-on-Windows))
1. Log out of the terminal and log back in to make sure the Docker setup has been fully applied.
1. Try running `docker run hello-world`. If the installation of Docker was all successful Docker should pull the image and run it. 
1. Test whether `docker compose help` works.

### Install Rancher Desktop (only for Mac OS)

1. Install **[Rancher Desktop](https://rancherdesktop.io/)** (do **not** install **Docker Desktop** otherwise it will create conflicts)
1. You won’t need Kubernetes so you can disable it during installation
1. After the installation open the Preferences in Rancher, go to “Virtual Machine” and increase the Hardware limits, if possible at least 8 CPUs and 12 - 16 GB RAM
1. Open a terminal and run `ln -s ~/.rd/bin/docker /usr/local/bin/docker` (if you get a permissions error try again prefixed with `sudo`. This command ensures mutagen which we’ll install next works without issues.
1. Open a terminal and try running `docker run hello-world`. If the installation of Rancher was all successful Docker should pull the image and run it. 

### Install Mutagen (Only for Mac OS)
Mutagen is a synchronisation tool and enables the set up to perform at much higher levels than with regular Docker volume mounts (they are really slow on Mac OS).

1. Install **[Homebrew](https://brew.sh/)**.
1. Open your terminal and install mutagen using homebrew: `brew install havoc-io/mutagen/mutagen`
1. Register the mutagen daemon so it starts automatically: `mutagen daemon register`
1. Start the daemon with: `mutagen daemon start`
1. Run the command `mutagen sync list` to test whether it’s working. You should see an empty list of synchronisation options.

### Clone Totara code repository
**Clone** the [Totara source code](https://totara.help/docs/installing-totara#getting-the-code) (For Totara employees, please use internal 
 GIT repository) into your site folder and give it a name (e.g. `cd ~/totara-sites && git clone REPO_URL integration`)

### Set up docker-dev
1. If you have not created an **SSH key** yet, use [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to create one (make sure you use a strong password for your private key).
1. Go to [GitHub - totara/totara-docker-dev](https://github.com/totara/totara-docker-dev) and log into your Github account
1. Add your **public SSH key** to your **Github** account
1. Open a terminal
1. **Clone** the repository: `git clone git@github.com:totara/totara-docker-dev.git ~/totara-docker-dev`
1. In your `~/totara-docker-dev` directory copy the `.env.dist` file to `.env`: `cp .env.dist .env`
1. Edit the file (e.g. `nano .env`) and change the following lines:
1. Set `LOCAL_SRC` to your totara-sites folder, e.g. `/Users/USERNAME/totara-sites`
1. **Only for Mac OS:** Set (or add if not exists) this line to enable the use of mutagen: `USE_MUTAGEN=1`
1. Add the `~/totara-docker-dev/bin` folder to your PATH environment variable, e.g. by adding the following to your `~/.bashrc` or `~/.zshrc` file: `export PATH="$HOME/totara-docker-dev/bin:$PATH"`
1. Copy the file template config.php from your totara-docker-dev folder to your Totara codebase, `cp ~/totara-docker-dev/config.php ~/totara-sites/integration`
1. Run the `tools/set_hosts.sh` script to add all required host entries to your `/etc/hosts` file: `sh ~/totata-docker-dev/tools/set_hosts.sh` (you will have to enter your password)
1. **Only for Mac OS:** If you are using a Mac with Apple Silicon (M1/2/3/4 chip) follow the steps on [Apple Silicon support](../Apple-Silicon-support) to create a custom docker-compose file `~/totara-docker-dev/custom/arm.yml`
1. Run the following command to test whether everything is working: `tup php-8.3 pgsql13`
1. Now make sure the mutagen file synchronisation is running with `mutagen sync monitor totara`. It might take a while for the initial synchronisation to finish. You should see the status "Watching for changes" which marks a successful sync.
1. If PHP is not installed (check with php -v) then install it as it’s needed for some of our helper scripts:
1. Mac OS Install via Homebrew ([see also](https://medium.com/@ahmedazier/the-ultimate-guide-to-installing-php-on-macbook-pro-m1-21ff9173eb3d)): `brew install php` and verify with `php -v`
1. Linux: `sudo apt-get update && sudo apt-get install php-cli`, verify with `php -v`.
1. Download and install the extended font "Hack Nerd Font" to render additional icons in the container shells: [Download site](https://www.nerdfonts.com/font-downloads) or on Mac OS via `brew install font-hack-nerd-font`
1. Set “Hack Nerd Font” as font for your terminal (in iTerm2 go to Settings → Profiles → Text)

## Windows

### Preparations

1. Install and set up **WSL2** following the instructions on Microsoft's website: https://docs.microsoft.com/en-us/windows/wsl/install (Ubuntu is the recommended choice)
1. Either open the start menu, search and open “Ubuntu” (if you have used this as your distro) or open Windows Terminal (the app called "windows terminal", you may have to install it) and open a terminal to your Linux distro. From this point, all commands will be run inside the terminal.
1. Follow the instructions to [install Docker and Docker Compose](../Installing-Docker-on-Ubuntu-or-Debian-(also-WSL-on-Windows))
1. Log out of the terminal and log back in to make sure the Docker setup has been fully applied.
1. Try running `docker run hello-world`. If the installation of Docker was all successful Docker should pull the image and run it. 
1. Test whether `docker compose help` works.

### Clone Totara code repository
**Clone** the [Totara source code](https://totara.help/docs/installing-totara#getting-the-code) (For Totara employees, please use internal 
 GIT repository) into your site folder and give it a name (e.g. `cd ~/totara-sites && git clone REPO_URL integration`)

### Set up docker-dev

1. Run the following from **within your Ubuntu distro**
1. If you have not created an **SSH key** yet, use [these instructions](https://docs.github.com/en/authentication/connecting-to-github-with-ssh/generating-a-new-ssh-key-and-adding-it-to-the-ssh-agent) to create one (make sure you use a strong password for your private key).
1. Go to https://github.com/totara/totara-docker-dev and log into your Github account
1. Add your **public SSH key** to your **Github** account
1. **Clone** the repository: `git clone git@github.com:totara/totara-docker-dev.git ~/totara-docker-dev`
1. In your `~/totara-docker-dev` directory copy the `.env.dist` file to `.env`: `cp .env.dist .env`
1. Edit the file (e.g. `nano .env`) and change `LOCAL_SRC` to your totara-sites folder, e.g. `/Users/USERNAME/totara-sites`
1. Add the `~/totara-docker-dev/bin` folder to your PATH environment variable, e.g. by adding the following to your `~/.bashrc` or `~/.zshrc` file: `export PATH="$HOME/totara-docker-dev/bin:$PATH"`
1. Copy the file template config.php from your totara-docker-dev folder to your Totara codebase, 
`cp ~/totara-docker-dev/config.php ~/totara-sites/integration`
1. Run the following command to test whether everything is working: `tup php-8.3 pgsql13`
1. All containers should **successfully** start up without any warnings and errors.
1. If **PHP** is not installed (check with `php -v`) then install it as it’s needed for some of our helper scripts. Install via: `sudo apt-get update && sudo apt-get install php-cli`, verify with `php -v`.

### Complete your setup

1. Download and install the [extended font](https://github.com/source-foundry/Hack-windows-installer/releases/latest) to render additional icons in the container shells.
1. Set “_**Hack Nerd Font**_” as font for your terminal (in iTerm2 go to Settings → Profiles → Text)
1. Update the **hosts** file ([howto](https://www.wikihow.com/Edit-the-Hosts-File-on-Windows)) and add the following to it. Note that you have to edit this file should you check out more sites in parallel (otherwise those are not reachable via sitename.totara83) or you need more PHP versions to be available (5.6 or earlier, or newly added ones).
```
127.0.0.1 totara74
127.0.0.1 totara80
127.0.0.1 totara81
127.0.0.1 totara82
127.0.0.1 totara83
127.0.0.1 integration.totara74
127.0.0.1 integration.totara80
127.0.0.1 integration.totara81
127.0.0.1 integration.totara82
127.0.0.1 integration.totara83
```

### Set up your IDE

1. If you are using **VS Code** as your IDE make sure you have the WSL extension installed. Check out [its documentation](https://code.visualstudio.com/docs/remote/wsl#_from-vs-code) for more information on how to use it
1. If you are using **PHPStorm** check out [its documentation](https://www.jetbrains.com/help/phpstorm/how-to-use-wsl-development-environment-in-product.html#wsl-general) for more information on how to use it with WSL.

## For all platforms

### Install a Totara instance

1. **Windows:** The following commands need to be run from within WSL.
1. Build the front end assets.
```
cd ~/totara-sites/integration
# the following will build the assets for our TUI framework
tnpm ci && tnpm run tui-build-dev
cd server
# the following will build the legacy assets
tnpm ci && tgrunt css
cd ..
# log into your PHP container
tzsh php-8.3
# purge the cache, this is an alias for 'php server/admin/cli/purge_caches.php'
purge
# exit the container, or Control-d
exit
```
1. From within your `~/totara-sites/integration` directory run `tdb create` to create a database.
1. Now log into your container again with `tzsh php-8.3`
1. Install the site using the alias `install` (which is an alias for `php server/admin/cli/install_database.php` with sensible defaults).
1. The installation will output the progress on screen showing all the components being installed. This creates all the required tables in the database.
1. Once this is finished open **[http://integration.totara83/](http://integration.totara83/)** in your browser.
1. If you can see the login page and can log in with the user admin (password: _admin_) then you’re all set 