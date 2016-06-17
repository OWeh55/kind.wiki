## Backup Sets  
Backup sets are another way to describe lifetime of images. It is  possible 
to define a number of backup sets, e.g. as "daily", "weekly" and "monthly". 
A backup set has a value for the time between to backups and a value 
for the time to keep the images.

Example:  
`       #          name      rate     keep    `  
`       setRule =  daily:   1 day:   1 week   `  
`       setRule += weekly:  1 week:  1 months `  
`       setRule += monthly: 1 month: 1 year   `  

