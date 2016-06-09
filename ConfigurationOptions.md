# Kind Configuration Options

Boolean  values  need  to  specified as true or false .  Specifying an boolean option with an empty value is
also interpreted as true.  
Each option is marked here with one of (B) for Boolean, (S) single value, (L) list.

`bank = path` (L)  
Specify paths to directory containing vaults. This must be specified in the master config file.  
A bank is a directory on the backup server containing one or more vaults. kind supports multiple banks so that file system mount-points can be managed more effectively.
When a vault is specified the banks will be searched in list order until the vault is found. This
way vaults can be moved between banks or added without having to update a master configuration.

`host = hostname` (S)  
Host to back up from using ssh. This is typically vault specific.

`server = hostname` (S)  
Host running rsync as server to backup from. This is typically vault specific.

`user = username` (S)  
User name for login on client. This user must be able to read all files to back up.

`path = path` (S)
Path on client from which to back up. If you do not use absolute path names starting with '/', the 
login directory (home) of the user is the starting point.

`expireFailedImage = time period` (S)  
Time period an failed image is kept. Time periods can be specified as 
multiple of sec, min, hour, day, week, month and year

`expireRule = expire-rule` (L)  
Rules for expiration. See (Expire Rules)[ExpireRules] for more details.

setRule = backup set
              This defines a backup set, which is another way to describe images and their lifetime.

              See BACKUP SETS for more details.


