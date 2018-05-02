# Kind Configuration Options

Boolean values must be specified as true or false.  Specifying an Boolean option with an empty value is
also interpreted as true.
Each option is marked here with one of (B) for Boolean, (S) single value, (L) list.

`bank = path` (L)  
Specify paths to directory containing vaults. This must be specified in the master config file.  
A bank is a directory on the backup server containing one or more vaults. kind supports multiple banks so that file system mount-points can be managed more effectively. When moving vault directories between different banks, no further action is required.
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
Rules for expiration. See [Expire Rules](ExpireRules) for more details.

`setRule = backup set` (L)  
Definition of a backup set, which is another way to describe images and their lifetime. 
See [Backup Set](BackupSets) for more details.

`imageName = name_of_images` (S)  
Name for the image (subdirectory of vault). The name must not contain the '-' sign. 
The image name will be complemented by the image time like image-2016-03-09-20. Default value
is "image".

`longImageName = true` (B)  
Normally Image time is added to the image name as YEAR-MONTH-DAY-hour. 
If longImageName is true the values for minute and second are added. This allows to backup
more often than one time per hour.

`ignorePermissions = true` (B)  
Ignore file permissions.  If this is set to true file permissions will not be checked or preserved.
See rsync for more details.

`remoteShell = command` (S)
Remote shell utility. This can be used to specify the location of ssh and/or to provide additional options 
like in "remoteShell = ssh -p 2223" to use ssh on an alternative port number.  
This remote shell command will be used not only as the default rsync transport but also for loading
user exclude file and find excludes.

`rsyncOption = option` (L)
Specify additional options for the rsync command. This allows to use rsync features that are not directly supported by kind.

`group_??? = vault` (L)
Specifies  groups  of vaults. If kind is called with a parameter as vault name like in "kind xyz", it
first looks for a vaultgroup of this name. For this purpose a configuration option "group_xyz" is
searched and the given list of vaults is then handled. All images created this way have the same
image time.

Next: [Backup Modes](BackupModes)


