Docker-dev can be used on Windows by using [WSL2](https://docs.microsoft.com/en-us/windows/wsl/install). Note that it isn't possible to run the commands/scripts provided using PowerShell, but you can run them just fine from within the Ubuntu WSL terminal like you would on Linux/Windows.

You will need to modify the `/etc/wsl.conf` file from within WSL and change the `generateHosts` entry to be
```conf
[network]
generateHosts = false
```
If this is not done, then Ubuntu's `/etc/hosts` file will be overwritten every time you reboot.