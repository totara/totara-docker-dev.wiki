## Requirements

### Linux
_**Note:** For Ubuntu/Debian users, you can use [this easy script to install everything in one go](Installing-Docker-on-Ubuntu-or-Debian)._
1. [Docker Engine](https://docs.docker.com/engine/install/)
1. [Docker Compose](https://docs.docker.com/compose/install/)

### MacOS
1. [Docker Desktop](https://www.docker.com/products/docker-desktop/) plus [Mutagen](./Mutagen) (install extension for better performance)
1. Alternatively: [Rancher Desktop](https://www.docker.com/products/docker-desktop/) plus [Mutagen](./Mutagen) (use classic approach)

*If you are on a newer Mac with M1 or M2 chip check out: [Apple Silicon support](Apple-Silicon-support)

### Windows
Recommended: WSL2

Alternatively: [Docker Desktop](https://www.docker.com/products/docker-desktop/) + [Mutagen](./Mutagen) (install extension for better performance)

## Installation
_**Note:**_ On Windows, these next steps will need to be done within your WSL2 Ubuntu terminal/filesystem
1. Clone this repo (e.g. to ~/docker-dev)
1. Create a directory that you can clone your Totara sites into (`mkdir ~/totara-sites`)
1. Clone the [Totara source code](https://help.totaralearning.com/display/TH14/Installing+Totara#InstallingTotara-InstallingTotara) (For Totara employees, see our [BitBucket repository](https://git.totaralearning.com/projects/LEARN/repos/integration)) into your site folder and give it a name (e.g. `cd ~/totara-sites && git clone REPO_URL totara13`)
1. In the docker folder copy the `.env.dist` file to `.env` (`cp .env.dist .env`)
1. Within the copied `.env`, set `LOCAL_SRC` to be the full path to your local Totara site folder (e.g. `LOCAL_SRC=/home/USERNAME/totara-sites`)
1. Copy the `config.php` file from this repo into your Totara site repo folder (or alternatively create a `config.php` based upon `config.example.php`/`config.php.dist` in the site root)
1. Add the `bin/` folder to your paths (e.g. `PATH=$PATH:/path/to/docker-dev/bin`)
1. _**Windows Only:**_ In an elevated Windows command prompt, run `icacls C:\Windows\System32\drivers\etc\hosts /grant Users:W` (required for the next step)
1. Run the `tools/set_hosts.sh` script from this repo to add all the required host entries to your `/etc/hosts` file
1. Configure your terminal to use an [extended font pack](https://github.com/romkatv/nerd-fonts/raw/master/patched-fonts/SourceCodePro/Regular/complete/Sauce%20Code%20Pro%20Nerd%20Font%20Complete.ttf) (full font list available [here](https://github.com/romkatv/nerd-fonts))
1. _**MacOS Only:**_ Set up [Mutagen](./Mutagen) to improve performance (recommended) 

## Usage

**See the [Usage page](./Usage) for usage documentation.**
