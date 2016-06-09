# Configuration of kind

kind reads its configuration files in the order
- master config file
- vault config file

The master config file is `/etc/kind/master.conf` if not specified by the [command line switch](Running) `--masterconfig`. It contains configurations for all vaults on the server, at least the path to the bank[s],
where the vaults are stored.