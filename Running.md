# Running kind
For the purpose of backup kind is typically started by cron. You may add something like 

`  30 20 * * * root /sbin/kind all`

to your /etc/crontab. This would backup and expire all vaults of the group all daily. If you use
backup sets you will typically run kind more often, e.g.

`  30 */2 * * * root /sbin/kind all`

kind can also be used manually. This is necessary for initialization of vaults or maintenance.

kind must be called with the name of an existing vault or vault group. Optionally you can use
switches to specify actions and control the output.

### Configuration switch
`-c <filename>`  
`--masterconfig=<filename>`  
You may specify the master configuration file here. This is only needed if it is not  
`/etc/kind/master.conf` or  
`/etc/kind.conf`

### Action switches
`-B --backup`  
Create new backup image in given vault.

`-E --expire`  
Expire images in given vault.

`-C --listconfig`  
Show the effective configuration for the given vault.

`-I --listimages`  
Show the data of available images in given vault.

If none of the above actions is specified, --backup and --expire is assumed.
`--listconfig` and `--listimages` cannot be combined with other actions.

`-D --dryrun`  
Dry run, no real backup

`-f --fullimage`  
Create a full image without links to previous images. This is necessary for the first
backup of a vault.

`-F <backupset>`  
`--forcebackup <backupset>`  
Ignore time period for the given backup set and create new image. Nevertheless this is an incremental backup
which requires an existing previous image.

## Output switches

`-v        --verbose`  
Be verbose

`-d        --debug`  
Be very verbose (for debugging)

`-q        --quiet`  
Be quiet - no messages

`-h        --help`  
Help !

