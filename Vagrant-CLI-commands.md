```bash
# Validate your `VagrantFile` using:
$ vagrant validate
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
# List boxes:
$ vagrant box list
# Completely remove the box file:
$ vagrant box remove <name>
# See state of all active Vagrant environments:
$ vagrant global-status

# Install a plugin (in this case, `vagrant-vbguest`):
$ vagrant plugin install vagrant-vbguest
# Update a plugin:
$ vagrant plugin update vagrant-vbguest
# Repairing a broken plugin install:
$ vagrant plugin repair vagrant-vbguest
```

A full list of Vagrant’s CLI commands can be found here: [Command-Line Interface](https://www.vagrantup.com/docs/cli/).

When running `vagrant up`, Vagrant will install dependencies as defined by the provisioning script(s); this is called “[Automatic Provisioning](https://www.vagrantup.com/intro/getting-started/provisioning.html)”.

If you make any modifications to the [`Vagrantfile`](../blob/master/Vagrantfile), `reload` should be called.

If you make changes to your `Vagrantfile`’s provisioner’s (i.e., any shell scripts in [`vagrant/bootstrap/`](../blob/master/vagrant/bootstrap/)), you’ll want to call `reload --provision`.

- **See also:** [Vagrant tips and tricks](../../mhulse.github.io/wiki/Vagrant-tips-and-tricks)