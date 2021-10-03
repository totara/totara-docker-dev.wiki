## Requirements
* [Totara source code](https://help.totaralearning.com/display/IN/Code+repositories)
* [Docker](https://docs.docker.com/engine/install/)
* [Docker-compose](https://docs.docker.com/compose/install) (included in Docker for Mac/Windows)
* At least 3.25GB of RAM for MSSQL

__Recommended for macOS / Windows machines:__
* [Mutagen](./Mutagen) v0.10.0+ (significantly improves performance)

## Installation
1. (Optional, recommended for MacOS/Windows) Install [Mutagen](./Mutagen)
1. Create a directory that you can clone your Totara sites into (e.g. ```~/totara-sites```)
1. Copy the ```.env.dist``` file to ```.env``` and set ```LOCAL_SRC``` to the path to your local Totara site folder (e.g. ```LOCAL_SRC=~/totara-sites```)
1. Clone the Totara source code into your site folder and give it a name (e.g. ```cd ~/totara-sites && git clone REPO_URL totara13```)
1. Copy the ```config.php``` file from this repo into your Totara site repo folder (or alternatively create a `config.php` based upon `config.example.php`/`config.php.dist` in the site root)
1. Run the `tools/set_hosts.sh` script to add all the required host entries to your `/etc/hosts` file
1. Add the ```bin/``` folder to your paths (e.g. ```PATH=$PATH:/path/to/docker-dev/bin```)
1. Configure your terminal to use an [extended font pack](https://github.com/romkatv/nerd-fonts)

## Usage

**See the [Usage page](./Usage) for usage documentation.**
