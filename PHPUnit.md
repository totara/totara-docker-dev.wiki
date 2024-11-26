Running PHPUnit from the command line is relatively simple.

Log into one of the PHP containers:
```bash
# must run the command from the root of your Totara repo
cd sitefolder
tzsh php-7.4 # or any other php container
```

Initiate the PHPUnit setup:
```bash
# See shell/default-aliases.sh for what this alias does
installunit
```

Run tests:
```bash
# Run all tests (can take hours!)
unit

# Run a single test file (the path must be relative to the site root or the full path)
unit path/to/test.php

# Run all tests in a directory
unit server/totara/core

# Run tests tagged with a group
unit --group perform 
```

See [this page](./PHPStorm%20Integration#running-unit-tests) for instructions on how to run PHPUnit directly within PHPStorm.