## Connect to MySQL on host machine

You can use a MySQL database (for example) on the host machine; get the IP using:

```bash
$ vagrant ssh
$ netstat -rn | grep "^0.0.0.0 " | cut -d " " -f10
10.0.2.2
```

From there, just fire up MySQL and make sure your users/database exists.

## phpMyAdmin

phpMyAdmin can be accessed at `<ip>/phpmyadmin` or `http.local/phpmyadmin`; login using `root` with no password.

## MailCatcher

MailCatcher can be accessed at `<ip>:1080`; if not accessible, you may need to run this command as root: `mailcatcher --ip=0.0.0.0`.