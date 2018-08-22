Manually [Install Vagrant](https://www.vagrantup.com) and [VirtualBox](https://www.virtualbox.org/wiki/Downloads).

… **OR**, macOS users, install using [Homebrew](https://brew.sh/):

```bash
$ brew cask install virtualbox vagrant vagrant-manager
# Bonus! Use this to update previously installed casks:
$ brew cask outdated | xargs brew cask reinstall
```

Install [`vagrant-vbguest`](https://github.com/dotless-de/vagrant-vbguest) plugin:

```bash
$ vagrant plugin install vagrant-vbguest
```

Create a directory for your Vagrant projects; for example:

```text
~/dev/vagrant/<name of project>
```

Navigate to `vagrant/<name of project>` and install this code using one of these options:

1. From the command line: `$ bash <(curl -sL https://git.io/vQbL5)`
1. Download as a [`zip`](../../archive/master.zip)
1. Clone it: `$ git clone https://github.com/mhulse/vagrant-latmp.git .`
1. Fork it and clone: `$ git clone git@github.com:<username>/vagrant-latmp.git .`

Once installed and [configured](Pre-installation-configuration-options), run:

```bash
$ vagrant up
```

This command will download (first time installs), configure (using [`vagrant/bootstrap/init.sh`](../../blob/master/vagrant/bootstrap/init.sh)) and start the virtual machine.

Connect to the virtual machine using:

```bash
$ vagrant ssh
```