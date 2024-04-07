## In Order to get rid of 

`gpg: WARNING: unsafe permissions on homedir '/home/cholli/.gnupg'`

use
```sh
chown -R $(whoami) ~/.gnupg/
chmod 600 ~/.gnupg/*
chmod 700 ~/.gnupg
```