# Configuration files

kind reads its configuration files in the order
- master config file
- vault config file

The master config file is `/etc/kind/master.conf` of `/etc/kind.con` if not specified by the [command line switch](Running) `--masterconfig`. It contains configurations for all vaults on the server, at least the path to the bank[s],
where the vaults are stored.
The vault config file is `<bank>/<vault>/kind/vault.conf` or `<bank>/<vault>/vault.conf`. It specifies the vault specific settings, most important
the host and path to backup. Settings in the vault config file may overwrite settings of the master config file.

The file format is simple. Each line contains one value for one option.

`option=value`  
Using '=' as delimiter will set the option to this value and overwrite previous values.

`option+=value`  
Using  '+='  as delimiter will add the specified value to the existing values. This is useful for
option containing a list. If additional values for the same key are required, the key value can be omitted in the subsequent lines.  
`            option=value1`  
`                 +=value2`  
`                 +=value3`  
`                 .`  
`                 .`  
`                 .`  
`                 +=valueN`  

Each value must be provided on its own line.  Any leading and trailing whitespace is discarded for keys  and
values.  Blank lines and lines starting with '#' are ignored.

General hint: All keys (options) are words in singular and are writen in camelCase.

Next: [Kind configuration options](ConfigurationOptions)