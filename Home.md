Code snippets:

```bash
# Install remi repository:
sudo yum install -y epel-release
sudo wget https://rpms.remirepo.net/enterprise/remi-release-7.rpm
sudo rpm -ivh remi-release-7.rpm

# https://serverfault.com/a/732473/277089
sudo yum-config-manager --enable remi-php56
```