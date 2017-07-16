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

## Code Snippets

```bash
# Install remi repository:
sudo yum install -y epel-release
sudo wget https://rpms.remirepo.net/enterprise/remi-release-7.rpm
sudo rpm -ivh remi-release-7.rpm

# https://serverfault.com/a/732473/277089
sudo yum-config-manager --enable remi-php56
```