Running PHPUnit from the command line is relatively simple.

Log into one of the PHP containers:
```bash
# must run the command from the root of your Totara repo
cd sitefolder
tbash php
```

Initiate the PHPUnit setup:
```bash
# See shell/default-aliases.sh for what this alias does
installunit
```

Run tests:
```bash
# See shell/default-aliases.sh for what this alias does
unit # Run all tests
unit relative/path/to/test.php # Run a single test file
unit server/totara/core # Run all tests in a directory
unit --group perform # Run tests tagged with a group
```

See [this page](PHPStorm%20Integration.md) for instructions on how to run PHPUnit directly within PHPStorm.