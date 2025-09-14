## Running PHPUnit Tests

_Todo_

## Debugging via XDebug

1. Install the [PHP Debug](https://marketplace.visualstudio.com/items?itemName=xdebug.php-debug) extension
1. Open 'launch.json' from the Run and Debug sidebar panel
   <br><img width="404" height="278" alt="image" src="https://github.com/user-attachments/assets/99c65615-7560-47b8-8161-94d5871ed6c6" />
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
   <br><img width="520" height="331" alt="image" src="https://github.com/user-attachments/assets/5f05fc9d-3983-4604-ba21-0da910c983f6" />

Now whenever you want to debug a PHP script, simply add breakpoints wherever you wish, and then ensure you start listening for the debugger within the Run and Debug sidebar.

<img width="391" height="279" alt="image" src="https://github.com/user-attachments/assets/1fb8460b-df2d-4118-9e1b-0a4234b3c61a" />

## Viewing Your Databases

_Todo_

## Performance Improvements

_Todo_