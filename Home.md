### Initial goals:  
1.  Multiple user access.  
* Model:  User: email.  OAuth options; G, FB, Twitter.  TODO: AD option?  node-passport options?  

2. Private list of managed servers per user.  
* Model:  IP: string (v4, v6)  |  Admin Name(user that created it): string  |  Admin email: string  | Tag (to sort or categorize it)  
* Controllers:  
ssh to ip -> tmsh create sys ucs $HOSTNAME.$DATE -> scp file -> Update view  
ssh to ip -> qkview -> scp file -> upload to iHealth api -> pull findings into db and update view, if critical hit, email finding to Admin  

3.  iHealth account association  
* Model:  Username: string, Password: string  
  

1.  Schedule automated tasks  
2.  Cron like service  
  
### Research:  
1.  Best ssh client options, tmsh options for scp  - done  
2.  Best cron like application in node  - done  
3.  Best email utility - node mailer, need to test  