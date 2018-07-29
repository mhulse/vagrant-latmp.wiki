## Connect from VM to to MySQL on host machine

You can use a MySQL database (for example) on the host machine; get the IP using:

```bash
$ vagrant ssh
$ netstat -rn | grep "^0.0.0.0 " | cut -d " " -f10
10.0.2.2
```

From there, just fire up MySQL and make sure your users/database exists.

## Connect to VM MySQL from host

```bash
$ mysql -u vagrant -h <vm-ip>
```



