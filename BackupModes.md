Kind has two methods to organize the backups. These methods control when to backup a new snapshot and how long to retire the snapshots. 

### Directly cron based backup:
Every time kind is started (by cron or others) it creates a new snapshot of the client path. The time the snapshot is retained depends on the time of backup. E. g. the daily backup may expire after one week, the backup on sunday is retained one month and the backup on the 16th every month is kept one year. 
A possible set of rules is (in config file format)

`# hour day_of_week day_of_month month time_period`  
`expireRule =* * * * 1 week`  
`expireRule+=* sunday * * 4 week`  
`expireRule+=* * 16 * 1 year`  

Please note, that a failed backup is not repeated.  
See also: [Expire Rules](ExpireRules)

### Backup sets
It is possible to define backup sets, which describe, how often a snapshot is created, and how long this snapshot is retained. A possible set of backup sets is (in config file format)

`setRule=daily:1 day:1 week`  
`# "daily" makes snapshots with an offset of 1 day and keeps these for 1 week`  
`setRule+=weekly:1 week:1 month`  
`# "weekly" makes snapshots with an offset of 1 week and keeps these for 1 month`  
`setRule+=monthly:1 month:1 year`  
`# "monthly" makes snapshots with an offset of 1 month and keeps these for 1 year`  

Please note, that the snapshots are not done on an fixed time and date, but with given offset. kind may be started
often, but it creates a snapshot, if necesarry. A failed backup will be tried again the next run of kind.  
See also: [Backup Sets](BackupSets)