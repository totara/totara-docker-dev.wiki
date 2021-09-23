## Running Unit Tests

1. Go to PHPStorm settings (`Ctrl+Alt+S`), and go to **PHP > Test Frameworks**
2. Add a test framework, selecting **PHPUnit by Remote Interpreter**
3. Click the **...** button
4. Add an interpreter, selecting **From Docker, Vagrant, VM, WSL, Remote...**
5. Select **Docker Compose**
6. Under **Server**, click **New** and add a new Docker daemon using **Unix socket**, then click **OK**

![Add Docker daemon window](images/phpstorm-docker-daemon.png)

7. Add Configuration files, with the files being: (in the following order) `docker-dev/docker-compose.yml`, and `docker-dev/compose/php.yml` (where `docker-dev` is the path of this docker-dev respository on your machine)

![Docker compose configuration window](images/phpstorm-docker-compose-configuration.png)

8.  Select a PHP service, e.g. **php-7.3-debug**
9.  Click **OK**
10. Untick **Visible only for this project**
11.  (Optional) Set **Lifecycle** to **Connect to existing container** - this means starting a test run will be slightly quicker, with the tradeoff being that you can only run one test suite at once
12.  Your CLI interpreter should look something like this:

![CLI Interpreters window](images/phpstorm-cli-interpreters.png)

12.   Click **OK**
13.   Select the interpreter you just added and click **OK**
14.   Under **Path mappings**, add a mapping for your local totara code directory, where **Local Path** = `LOCAL_SRC` and **Remote Path** = `REMOTE_SRC` from your docker-dev `.env` file

![Path mappings window](images/phpstorm-path-mappings.png)

15.    Set **Path to script** to be `/var/www/totara/src/SITENAME/test/phpunit/vendor/autoload.php`, where `SITENAME` is the name of your site's subdirectory (if you do not have multiple sites set up, this can be omitted). ***Note:*** For Totara 12 or older, this will need to be `/var/www/totara/src/SITENAME/vendor/autoload.php`
16.    Set **Default configuration file** under **Test Runner** to be `/var/www/totara/src/SITENAME/test/phpunit/phpunit.xml`, where `SITENAME` is the name of your site's subdirectory (if you do not have multiple sites set up, this can be ommitted). ***Note:*** For Totara 12 or older, this will need to be `/var/www/totara/src/SITENAME/phpunit.xml`

![Test franeworks window](images/phpstorm-test-frameworks.png)

You should now be able to run unit tests directly from within PHPStorm. If you set up XDebug as listed above, you can also set breakpoints within in your tests too.

![PHPStorm Running tests](images/phpstorm-running-tests.png)

## Debugging via XDebug

1. ***Important:*** If you are running Linux, make sure that the correct `HOST_IP` value is defined in your `.env` file that is located in the root of your docker-dev repo. You will likely need to set it to `172.17.0.1`, otherwise you will not be able to debug requests from the browser. See the `.env` file for more information.
2. Go to PHPStorm settings (`Ctrl+Alt+S`), and go to **PHP > Servers**
3. Add a server, with the name being `totaraXX`, the host being `totaraXX.debug`, the port being `80`, and the debugger being `Xdebug` (Where `XX` = the PHP version). If you have multiple sites set up with subdomains, you can set the host to be `SITENAME.totaraXX`
4. Tick **Use path mappings**, and set the absolute path on the server to be `/var/www/totara/src` (or `/var/www/totara/src/SITENAME` if you have multiple sites set up)

![PHPStorm Servers configuration](images/phpstorm-servers.png)

XDebug should now work and PHPStorm will listen and activate breakpoints when the **Start Listening for PHP Debug Connections** setting is enabled.

You can trigger your breakpoints when visiting `http://SITENAME.totaraXX.debug/` pages in your browser, or when running unit tests within PHPStorm (if you are using a `totaraXX.debug` host), or when running a PHP script while in a `php-X.X-debug` container.=

## Viewing Your Databases

1. In the database tool pane, add a new database and select the DBMS you wish to view (e.g. **PostgreSQL** or **MySQL**) under **Data Source**

![PHPStorm Add Database Source](images/phpstorm-add-database.png)

2. Set the **Host** to be `localhost`
3. Set the **Port**, **User** and **Password** values to be the same as what is listed in [this table](Database%20credentials)
4. Download Drivers if they are missing

![PHPStorm Database configuration](images/phpstorm-database.png)

5. Under the **Schemas** tab, select the database schemas you want to be able to view (or select _All schemas__)
6. Click **OK**
7. Click **Refresh** in the Database panel

You should now be able to view tables and use the database console for the DBMS you added.
