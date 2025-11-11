## Running PHPUnit Tests

1. If you are using IntelliJ IDEA, you'll need to install the _PHP_, _PHP Docker_ and _PHP Remote Interpreter_ plugins from the marketplace 
   (PHPStorm comes with these by default)
2. Install PHPUnit for your site as per [these instructions](PHPUnit).
3. Open settings
4. Go to **PHP** _(In IntelliJ this is found under **Languages & Frameworks**)_
5. Under **CLI Interpreter**, click the **...** button
6. Remove any existing interpreters in the list
7. Add an interpreter, selecting **From Docker, Vagrant, VM, WSL, Remote...**
8. Select **Docker Compose**
9. _**MacOS Only:**_ Under **Server**, click **New** and add a new Docker daemon for Rancher Desktop

<img width="auto" height="550" alt="Add Docker daemon window" src="https://github.com/user-attachments/assets/fdc5026d-3489-4851-895c-020704db352a">

10. Add Configuration files, with the files being: (in the following order) `totara-docker-dev/docker-compose.yml`, and `totara-docker-dev/compose/php.yml` (where `totara-docker-dev` is the path of this docker-dev respository on your machine)

<img width="auto" height="250" alt="Docker compose configuration window" src="https://github.com/user-attachments/assets/385bd470-240b-448f-bc53-f1f0b0ea8a47">

11.  Select a PHP container under **Service**, e.g. **php-8.3-debug**
12.  Click **OK**
13. Untick **Visible only for this project**
14.  Set **Lifecycle** to **Connect to existing container**
15.  Your CLI interpreter should look something like this:

<img width="auto" height="550" alt="CLI Interpreters window" src="https://github.com/user-attachments/assets/c60f853f-3f90-4631-bc7f-5a5e7173581f">

16.   Click **OK**
17.   For **CLI Interpreter**, select the interpreter you just added and click **OK**
18.   Under **Path mappings**, add a mapping for your local totara code directory, where **Local Path** = your local sites folder (e.g. `/Users/mark/totara-sites`) and **Remote Path** = `/var/www/totara/src` (i.e. the `LOCAL_SRC`and `REMOTE_SRC` vars in your docker-dev `.env` file)

<img width="auto" height="300" alt="Path mappings window" src="https://github.com/user-attachments/assets/4bbf0026-2b19-4c24-acfb-42bb708b0b18">

19. Go to **PHP > Test Frameworks**
20. Add a test framework, selecting **PHPUnit by Remote Interpreter**
21. Select the interpreter you added and click **Apply**
22. Set **Path to script** to be `/var/www/totara/src/SITENAME/test/phpunit/vendor/autoload.php`, where `SITENAME` is the name of your site's subdirectory (if you do not have multiple sites set up, this can be omitted). ***Note:*** For Totara 12 or older/Moodle, this will need to be `/var/www/totara/src/SITENAME/vendor/autoload.php`
23. Set **Default configuration file** under **Test Runner** to be `/var/www/totara/src/SITENAME/test/phpunit/phpunit.xml`, where `SITENAME` is the name of your site's subdirectory (if you do not have multiple sites set up, this can be ommitted). ***Note:*** For Totara 12/Moodle or older, this will need to be `/var/www/totara/src/SITENAME/phpunit.xml`
24. Click **OK**

<img width="auto" height="550" alt="Test frameworks window" src="https://github.com/user-attachments/assets/7e04f8ba-0c30-4fd1-9d11-d58f2cf8690c">

You should now be able to run unit tests directly from within the IDE. If you set up XDebug as documented below, you will also be able to set breakpoints within in your tests too.

<img width="850" alt="PHPStorm Running tests" src="https://github.com/user-attachments/assets/c30728d1-bdb2-4a74-9951-1b869bbb5c76">

## Debugging via XDebug

1. _**Windows Note:**_ XDebug only works in Windows when viewing the Totara project using Jetbrains' Remote Development For WSL. XDebug will not work if you load the project using the Windows filesystem.
2. _**Ubuntu & Windows:**_ Set the `HOST_IP` variable in your docker-dev `.env` file to be `172.17.0.1`. _**Mac Users can skip this step**_
3. Open settings
4. Go to **PHP > Servers**
5. Add a server, with the name being `totaraXX` (where `XX` = the PHP version, e.g. `83`), the host being `totaraXX.debug.localhost`, the port being `80`, and the debugger being `Xdebug`. If you have multiple sites set up with subdomains, you can set the host to be `SITENAME.totaraXX.debug.localhost`. Note: the _name_ being `totaraXX` is important, it won't work if you use `SITENAME.totaraXX.localhost` or `SITENAME.totaraXX.debug.localhost`.
6. Tick **Shared** (next to **Name**) 
7. Tick **Use path mappings**, and set the absolute path on the server to be `/var/www/totara/src` (or `/var/www/totara/src/SITENAME` if you have multiple sites set up)

<img width="auto" height="550" alt="PHPStorm Servers configuration" src="https://github.com/user-attachments/assets/64366d87-f0c8-4036-9892-4f60b5ad09f5">

XDebug should now work and the IDE will listen and activate breakpoints when the **Start Listening for PHP Debug Connections** setting is enabled.

You can trigger your breakpoints when:
* Visiting `http://SITENAME.totaraXX.debug.localhost/` pages in your browser
* When running unit tests within the IDE (if you are using a `totaraXX.debug.localhost` host)
* When running Behat scenarios while in a `php-X.X-debug` container
* When running a PHP script while in a `php-X.X-debug` container

## Collecting Code Coverage

1. Follow the steps above to set up PHPUnit within PHPStorm/IntelliJ
2. Go to **Run > Edit Configurations**

<img width="auto" height="300" alt="image" src="https://github.com/user-attachments/assets/c96c8536-cc50-4d0d-84c0-6f753759923d" />

3. Go to **Edit configuration templates**
4. Select **PHPUnit**
5. Set **Preferred Coverage Engine** to **PCov**

<img width="auto" height="400" alt="image" src="https://github.com/user-attachments/assets/76e18d3e-fb7e-4854-800d-314d8acaf1fe" />

You should now be able to run tests and view the coverage reports for them in the Coverage panel.

Note you will need to set coverage paths via `set_coverage` via a command within the PHP container first.

<img width="1200" height="auto" alt="image" src="https://github.com/user-attachments/assets/9b045f4b-c9c3-4079-ab7c-34b2292f6d6e" />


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

