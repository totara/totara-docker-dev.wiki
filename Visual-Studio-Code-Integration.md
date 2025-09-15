## Running PHPUnit Tests

_Todo_

## Debugging via XDebug

1. Install the [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) extension
1. Open 'launch.json' from the Run and Debug sidebar panel
   <br><img width="auto" height="200" alt="image" src="https://github.com/user-attachments/assets/99c65615-7560-47b8-8161-94d5871ed6c6" />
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

<img width="auto" height="200" alt="image" src="https://github.com/user-attachments/assets/1fb8460b-df2d-4118-9e1b-0a4234b3c61a" />

## Viewing Your Databases

1. Install a database viewer extension such as [DBCode](https://marketplace.visualstudio.com/items?itemName=DBCode.dbcode)
1. Add a new connection for the database you wish
   <br><img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/b7708d33-9302-4115-8326-0ce660929ad1" />
1. Set the **Port**, **User** and **Password** values to be the same as what is listed in [this table](Database%20credentials)
   <br><img width="auto" height="500" alt="image" src="https://github.com/user-attachments/assets/5c68967e-a240-4505-91f2-aaf916cbacc7" />

You should now be able to view the tables for the DBMS you added.

## Performance Improvements

_Todo_