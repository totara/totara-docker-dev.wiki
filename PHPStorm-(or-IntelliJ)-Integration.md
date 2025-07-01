## Running PHPUnit Tests

1. If you are using IntelliJ IDEA, you'll need to install the _PHP_, _PHP Docker_ and _PHP Remote Interpreter_ plugins from the marketplace 
   (PHPStorm comes with these by default)
1. Install PHPUnit for your site as per [these instructions](PHPUnit).
1. Open settings
1. Go to **PHP** _(In IntelliJ this is found under **Languages & Frameworks**)_
1. Under **CLI Interpreter**, click the **...** button
1. Remove any existing interpreters in the list
1. Add an interpreter, selecting **From Docker, Vagrant, VM, WSL, Remote...**
1. Select **Docker Compose**
1. Under **Server**, click **New** and add a new Docker daemon using the relevant type for your OS then click **OK**
   * MacOS: **Rancher Desktop**, or if you don't have Rancher, **Docker Desktop**
   * Windows: **Docker for Windows**
   * Linux: **Unix socket**

<img width="800" alt="Add Docker daemon window" src="https://github.com/user-attachments/assets/fdc5026d-3489-4851-895c-020704db352a">

7. Add Configuration files, with the files being: (in the following order) `totara-docker-dev/docker-compose.yml`, and `totara-docker-dev/compose/php.yml` (where `totara-docker-dev` is the path of this docker-dev respository on your machine)

<img width="500" alt="Docker compose configuration window" src="https://github.com/user-attachments/assets/385bd470-240b-448f-bc53-f1f0b0ea8a47">

8.  Select a PHP container under **Service**, e.g. **php-8.3-debug**
9.  Click **OK**
10. Untick **Visible only for this project**
11.  Set **Lifecycle** to **Connect to existing container**
12.  Your CLI interpreter should look something like this:

<img width="850" alt="CLI Interpreters window" src="https://github.com/user-attachments/assets/c60f853f-3f90-4631-bc7f-5a5e7173581f">

13.   Click **OK**
14.   For **CLI Interpreter**, select the interpreter you just added and click **OK**
15.   Under **Path mappings**, add a mapping for your local totara code directory, where **Local Path** = your local sites folder (e.g. `/Users/mark/totara-sites`) and **Remote Path** = `/var/www/totara/src` (i.e. the `LOCAL_SRC`and `REMOTE_SRC` vars in your docker-dev `.env` file)

<img width="600" alt="Path mappings window" src="https://github.com/user-attachments/assets/4bbf0026-2b19-4c24-acfb-42bb708b0b18">

16. Go to **PHP > Test Frameworks**
17. Add a test framework, selecting **PHPUnit by Remote Interpreter**
18. Select the interpreter you added and click **Apply**
19. Set **Path to script** to be `/var/www/totara/src/SITENAME/test/phpunit/vendor/autoload.php`, where `SITENAME` is the name of your site's subdirectory (if you do not have multiple sites set up, this can be omitted). ***Note:*** For Totara 12 or older/Moodle, this will need to be `/var/www/totara/src/SITENAME/vendor/autoload.php`
20. Set **Default configuration file** under **Test Runner** to be `/var/www/totara/src/SITENAME/test/phpunit/phpunit.xml`, where `SITENAME` is the name of your site's subdirectory (if you do not have multiple sites set up, this can be ommitted). ***Note:*** For Totara 12/Moodle or older, this will need to be `/var/www/totara/src/SITENAME/phpunit.xml`
22. Click **OK**

<img width="850" alt="Test frameworks window" src="https://github.com/user-attachments/assets/7e04f8ba-0c30-4fd1-9d11-d58f2cf8690c">

You should now be able to run unit tests directly from within the IDE. If you set up XDebug as documented below, you will also be able to set breakpoints within in your tests too.

<img width="850" alt="PHPStorm Running tests" src="https://github.com/user-attachments/assets/c30728d1-bdb2-4a74-9951-1b869bbb5c76">

## Debugging via XDebug

1. _**Windows Note:**_ XDebug only works in Windows when viewing the Totara project using Jetbrains' Remote Development For WSL. XDebug will not work if you load the project using the Windows filesystem.
1. _**Ubuntu & Windows:**_ Set the `HOST_IP` variable in your docker-dev `.env` file to be `172.17.0.1`. _**Mac Users can skip this step**_
1. Open settings
1. Go to **PHP > Servers**
1. Add a server, with the name being `totaraXX.localhost` (where `XX` = the PHP version, e.g. `83`), the host being `totaraXX.debug.localhost`, the port being `80`, and the debugger being `Xdebug`. If you have multiple sites set up with subdomains, you can set the host to be `SITENAME.totaraXX.localhost`. Note: the name being `totaraXX` is important, it won't work if you use `SITENAME.totaraXX.localhost` or `SITENAME.totaraXX.debug.localhost`.
1. Tick **Shared** (next to **Name**) 
1. Tick **Use path mappings**, and set the absolute path on the server to be `/var/www/totara/src` (or `/var/www/totara/src/SITENAME` if you have multiple sites set up)

<img width="1000" alt="PHPStorm Servers configuration" src="https://github.com/user-attachments/assets/64366d87-f0c8-4036-9892-4f60b5ad09f5">

XDebug should now work and the IDE will listen and activate breakpoints when the **Start Listening for PHP Debug Connections** setting is enabled.

You can trigger your breakpoints when visiting `http://SITENAME.totaraXX.debug.localhost/` pages in your browser, or when running unit tests within the IDE (if you are using a `totaraXX.debug.localhost` host), or when running a PHP script while in a `php-X.X-debug` container.

## Viewing Your Databases

1. In the database tool pane, add a new database and select the DBMS you wish to view (e.g. **PostgreSQL** or **MySQL**) under **Data Source**

   <img width="350" alt="PHPStorm Add Database Source" src="https://github.com/user-attachments/assets/e884b68d-661a-491e-b2a3-cc027ac96980">

2. Set the **Host** to be `localhost`
3. Set the **Port**, **User** and **Password** values to be the same as what is listed in [this table](Database%20credentials)
4. Download Drivers if they are missing

<img width="700" alt="PHPStorm Database configuration" src="https://github.com/user-attachments/assets/0e527049-959e-4686-b542-edcefcbb22fd">

5. Under the **Schemas** tab, select the database schemas you want to be able to view (or select _All schemas__)
6. Click **OK**
7. Click **Refresh** in the Database panel

You should now be able to view tables and use the database console for the DBMS you added.

## Performance Improvements

### Faster Indexing
PHPStorm/IntelliJ can be slow when indexing Totara project files due to the sheer amount of code we have. It can be made quicker by excluding some directories that we don't need from indexing.

You can add non-important files and directories to the list of exclusions by copying the contents of [this file](static/PROJECT.xml) into your project's main .iml file,
which will be located at `.idea/PROJECTNAME.iml` (e.g `~/totara-sites/integration/.idea/integration.iml`)

This can make the indexing of your project up to 30-40% faster.

