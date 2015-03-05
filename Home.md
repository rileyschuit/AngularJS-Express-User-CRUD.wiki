### Initial goals:  
1.  Multiple user access.  
* 1.1: Model:  
* * User: email.  OAuth options; G, FB, Twitter.  TODO: AD option?  node-passport options?  
1.2: Private list of managed servers per user.  
* 1.2: Model:  
* * IP: string (v4, v6)  
* * Admin Name(user that created it): string  
* * Admin email: string  
* * Tag (to sort or categorize it)  
1.2: Controller:  
* * ssh to ip -> tmsh create sys ucs $HOSTNAME.$DATE -> scp file -> Update view  
* * ssh to ip -> qkview -> scp file -> upload to iHealth api -> pull findings into db and update view, if critical hit, email finding to Admin  
1.3:  iHealth account association  
* 1.3: Model:  
* * Username: string, Password: string  
  
2.  Schedule automated tasks  
1.  Cron like service  
  
### Research:  
1.  Best ssh client options, tmsh options for scp  
2.  Best cron like application in node  
3.  Best email utility