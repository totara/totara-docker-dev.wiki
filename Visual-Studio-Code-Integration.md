## Running PHPUnit Tests

1. Install the [PHPUnit](https://marketplace.visualstudio.com/items?itemName=emallin.phpunit) extension
1. Add the following to your `settings.json`:
   
   MacOS:
   ```json
   "phpunit.command": "tphp debug",
   "phpunit.phpunit": "phpunit",
   ```
   WSL: Must specify the full path to `tphp` - replace `/home/me/totara-docker-dev` with the actual path to your docker-dev repo
   ```json
   "phpunit.command": "/home/me/totara-docker-dev/bin/tphp debug",
   "phpunit.phpunit": "phpunit",
   ```

You should now be able to run PHPUnit tests by clicking on "Run test" above test methods or classes in any test file.

## Debugging via XDebug

_**Note: For now, this only works with MacOS. If you find a way to get this working on WSL, please update these steps!**_

1. Install the [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) extension
1. Open 'launch.json' from the Run and Debug sidebar panel
   <br><img width="auto" height="180" alt="image" src="https://github.com/user-attachments/assets/cabcbf7c-1bc8-435c-9bca-da6f21e45aa2" />
1. Add the following to `configurations`:
   ```json
   {
       "name": "Listen for Xdebug",
       "type": "php",
       "request": "launch",
       "port": 9003,
       "pathMappings": {
           "/var/www/totara/src": "${workspaceFolder}/.." 
       }
   }
   ```
   So your `launch.json` looks like this: 
   <br><img width="auto" height="250" alt="image" src="https://github.com/user-attachments/assets/5f05fc9d-3983-4604-ba21-0da910c983f6" />

Now whenever you want to debug a PHP script, simply add breakpoints wherever you wish, and then ensure you start listening for the debugger within the Run and Debug sidebar.

<img width="auto" height="180" alt="image" src="https://github.com/user-attachments/assets/ceec860d-0977-468f-b4d1-457139d2b31c" />

## Viewing Your Databases

1. Install a database viewer extension such as [DBCode](https://marketplace.visualstudio.com/items?itemName=DBCode.dbcode)
1. Add a new connection for the database you wish
   <br><img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/b7708d33-9302-4115-8326-0ce660929ad1" />
1. Set the **Port**, **User** and **Password** values to be the same as what is listed in [this table](Database%20credentials)
   <br><img width="auto" height="500" alt="image" src="https://github.com/user-attachments/assets/5c68967e-a240-4505-91f2-aaf916cbacc7" />

You should now be able to view the tables for the DBMS you added.

## Performance Improvements

### SonarQube

By default, SonarQube/SonarLint allocates a lot of memory which isn't really necessary. Adding the following to your VS Code `settings.json` can reduce memory consumption by up to 3GB:
```
"sonarlint.ls.vmargs": "-Xmx512m"
```

