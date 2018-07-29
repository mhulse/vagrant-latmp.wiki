## General shell scripting tips

Use `sed` to find/replace line if file:

```bash
sed -i 's/EnableSendfile on/EnableSendfile off/i' /etc/httpd/conf/httpd.conf
```

If you need to be root, do this:

```bash
$ su -
# Password is `vagrant`.
```

## CentOS tips

If Apache fails to (re)start for some reason, run:

```bash
$ sudo journalctl -xe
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

This will show you what’s installed for a particular package:

```bash
$ yum list installed | grep "java"
java-1.8.0-openjdk.x86_64            1:1.8.0.131-3.b12.el7_3         @updates
java-1.8.0-openjdk-devel.x86_64      1:1.8.0.131-3.b12.el7_3         @updates
java-1.8.0-openjdk-headless.x86_64   1:1.8.0.131-3.b12.el7_3         @updates
javapackages-tools.noarch            3.4.1-11.el7                    @base
python-javapackages.noarch           3.4.1-11.el7                    @base
tzdata-java.noarch                   2017b-1.el7                     @updates
```

## Vagrant tips

Validate your `VagrantFile` using:

```bash
$ vagrant validate
```

If you need to clean up a box you no longer want and/or if you want to start fresh:

```bash
$ vagrant global-status
# Find id of box you want to completely remove, and:
$ vagrant destroy 06115b2
$ vagrant box remove 06115b2
```

## Ruby tips

- Use double quoted strings when you need to do: `"Hello #{var}"`
- Use `puts ...` to print debug messages to the console.