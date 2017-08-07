## Links

- https://github.com/spiritix/vagrant-php7
- https://github.com/oscerd/vagrant-centos6.5-tomcat
- https://github.com/antonyh/vagrant-tomcat
- https://blog.hostonnet.com/install-php-5-6-on-centos-7-server
- https://gist.github.com/ayonliu/19a0bfe91f5d1fc7dec00eebc13b3314
- https://blog.tfm.ro/create-a-maintainable-centos-7-box-for-web-hosting/
- https://hub.docker.com/r/vaidasm/centos-lamp/builds/brcsn8qtwqljdlbgw8tz8e5/
- https://www.digitalocean.com/community/tutorials/how-to-install-mysql-on-centos-7
- https://github.com/BetterBrief/vagrant-skeleton
- https://gist.github.com/GaryRogers/5bada0244cf6d235f9f3
- https://github.com/mcloide/vagrant-packer
- https://stackoverflow.com/questions/38558730

## Tips

Use `sed` to find/replace line if file:

```bash
sed -i 's/EnableSendfile on/EnableSendfile off/i' /etc/httpd/conf/httpd.conf
```

If Apache fails, run:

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

Validate your `VagrantFile` using:

```bash
$ vagrant validate
```

… and use `puts ...` to print debug messages to the console.

If you need to clean up a box you no longer want and/or if you want to start fresh:

```bash
$ vagrant global-status
# Find id of box you want to completely remove, and:
$ vagrant destroy 06115b2
$ vagrant box remove 06115b2
```

If you need to be root, do this:

```bash
$ su -
# Password is `vagrant`.
```

### Ruby conventions:

- Use double quoted strings when you need to do: `"Hello #{var}"`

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

## Code Snippets

```bash
# Install remi repository:
sudo yum install -y epel-release
sudo wget https://rpms.remirepo.net/enterprise/remi-release-7.rpm
sudo rpm -ivh remi-release-7.rpm

# https://serverfault.com/a/732473/277089
sudo yum-config-manager --enable remi-php56
```

## Using host database

You can use an MySQL database (for example) on the host machine; get the 

```bash
$ vagrant ssh
$ netstat -rn | grep "^0.0.0.0 " | cut -d " " -f10
10.0.2.2
```

From there, just fire up MySQL and make sure your users/database exists.