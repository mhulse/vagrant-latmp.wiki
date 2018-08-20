On the “host” computer (i.e. **NOT** the VM), add these lines to your hosts file:

```text
<ip> http.local
<ip> php.local
<ip> tomcat.local
<ip> node.local
<ip> ruby.local
```

On macOS, the hosts file is located at `/private/etc/hosts`; after editing this file, run `dscacheutil -flushcache` from the command line.

- **Tip:** Use [`Hosts.prefpane`](https://github.com/specialunderwear/Hosts.prefpane/downloads) and use a GUI to manage your hosts file.

In your browser, you should be able to visit demo sites/pages for:

- <http://http.local> Apache HTTP
- <http://php.local> PHP
- <http://tomcat.local> Apache Tomcat
- <http://node.local> Node.js
- <http://ruby.local> Ruby

## phpMyAdmin

phpMyAdmin can be accessed at `<ip>/phpmyadmin` or `http.local/phpmyadmin`; login using `root` with no password.

## MailCatcher

MailCatcher can be accessed at `<ip>:1080`; if not accessible, you may need to run this command as root: `mailcatcher --ip=0.0.0.0`.