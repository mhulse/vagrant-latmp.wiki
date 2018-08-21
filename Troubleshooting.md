## Services not starting during provisioning

For general Apache info:

```bash
$ sudo systemctl status httpd.service
```

If Vagrant up succeeds, yet sites fail to load, then:

```bash
$ sudo systemctl is-active httpd
failed
$ sudo systemctl start httpd # Or restart, if "active".
$ sudo systemctl is-active httpd
active
$ sudo systemctl restart tomcat
```

If, for some reason, Apache fails to (re)start, then run:

```bash
$ sudo journalctl -xe
```
