###  EXPIRE RULES
Expire rules are a list of rules used to determine an expiration time for an image.

The last rule that matches will apply so list order is significant. This allows rules 
to be set in master configuration and rules in vault configuration files will 
override rules set in the master configuration file.

Expire time is determined at time of creation. Image time is compared to a pattern 
defined in expire rules and if the image time matches, the rule is applied giving 
a lifetime of the image.

Values for the image time pattern are hour, day of week, day of month and month. 
Each of these may be a single value, a range or a '\*', where '\*' means "any value".
Values for weekday or month  may  be  given  as word  like  "monday"  or  "july".
Ranges are given as 2-7, possibly extended by an offset like /2. 
`2-15/3` means values 2, 5, 8, 11, 14. Time periods for expiring may be given in 
seconds or multiple of minute, hour, day, week, month(=30 days) or year(=365 days).

Examples:  
`                      #hour DayOfWeek DayOfMonth Month     EXPIRE `  
`       expireRule =    20-5    *        1          1   5 years    `  
`       expireRule +=   *       sunday   *          *   1 month    `  
`       expireRule +=   *       *        */7        *   1 year     `  
`       expireRule +=   10      *        *          *   1 days     `   
