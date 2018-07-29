Useful commands:

```bash
# Start VM:
$ vagrant up
# Reload, no provision:
$ vagrant reload
# Reload and provision:
$ vagrant reload --provision
# List port info:
$ vagrant port
# SSH into VM:
$ vagrant ssh
# Suspend VM rather than fully shutting it down or destroying it:
$ vagrant suspend
# Resume previously suspended VM:
$ vagrant resume
# Shut down VM:
$ vagrant halt
# Terminate the use of any resources by the virtual machine:
$ vagrant destroy
# Completely remove the box file:
$ vagrant box remove
```

A full list of Vagrant’s CLI commands can be found here: [Command-Line Interface](https://www.vagrantup.com/docs/cli/).

When running `vagrant up`, Vagrant will install dependencies as defined by the provisioning script(s); this is called “[Automatic Provisioning](https://www.vagrantup.com/intro/getting-started/provisioning.html)”.

If you make any modifications to the [`Vagrantfile`](../Vagrantfile), `reload` should be called.

If you make changes to your `Vagrantfile`’s provisioner’s (i.e., any shell scripts in [`vagrant/bootstrap/`](../vagrant/bootstrap/)), you’ll want to call `reload --provision`.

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