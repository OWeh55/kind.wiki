# Kind Configuration Options

Boolean  values  need  to  specified as true or false .  Specifying an boolean option with an empty value is
also interpreted as true.  
Each option is marked here with one of (B) for Boolean, (S) single value, (L) list.

`bank = path` (L)
Specify paths to directory containing vaults.  
A bank is a directory containing one or more vaults. kind supports multiple banks so that filesystem
mount-points can be managed more effectively.
When a vault is specified the banks will be searched in list order until the vault is found. This
way vaults can be moved between banks or added without having to update a master configuration.
