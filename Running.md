# Running kind
For the purpose of backup kind is typically started by cron. You may add something like 

30 20 * * * root /sbin/kind all

to your /etc/crontab. This would backup and expire all vaults of the group all.

kind can also be used manually. This is necessary for initialization of vaults or maintenance.

kind must be called with the name of an existing vault or vault group. Optionally you can use
switches to specify actions and control the output.

### Configuration
`-c <filename>`  
`--masterconfig=<filename>`  
You may specify the master configuration file here. This is only needed if it is not  
`/etc/kind/master.conf` or  
`/ffp/etc/kind/master.conf`

### Actions
-B --