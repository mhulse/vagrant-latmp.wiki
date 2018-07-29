Useful commands:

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
# Completely remove the box file:
$ vagrant box remove
# See state of all active Vagrant environments:
$ vagrant global-status
```

A full list of Vagrant’s CLI commands can be found here: [Command-Line Interface](https://www.vagrantup.com/docs/cli/).

When running `vagrant up`, Vagrant will install dependencies as defined by the provisioning script(s); this is called “[Automatic Provisioning](https://www.vagrantup.com/intro/getting-started/provisioning.html)”.

If you make any modifications to the [`Vagrantfile`](../blob/master/Vagrantfile), `reload` should be called.

If you make changes to your `Vagrantfile`’s provisioner’s (i.e., any shell scripts in [`vagrant/bootstrap/`](../blob/master/vagrant/bootstrap/)), you’ll want to call `reload --provision`.

## Multiple VMs in one

Example `Vagrantfile`:

```ruby
Vagrant.configure("2") do |config|

    config.vm.define "debbie" do |debbie|
        debbie.vm.box = "debian/jessie64"
        debbie.vm.network :forwarded_port, host: 80, guest: 80
        debbie.vm.network :forwarded_port, host: 81, guest: 8080
        debbie.vm.network :forwarded_port, host: 3306, guest: 3306
        debbie.vm.network :forwarded_port, host: 2299, guest: 22
        debbie.vm.provision "shell", inline: "echo Hello"
    end
    
    config.vm.define "cindy" do |cindy|
        cindy.vm.box = "bento/centos-7.2"
        cindy.vm.network :forwarded_port, host: 8888, guest: 88
        cindy.vm.network :forwarded_port, host: 8080, guest: 80
        cindy.vm.network :forwarded_port, host: 3333, guest: 3306
        cindy.vm.network :forwarded_port, host: 2298, guest: 22
        cindy.vm.provision "shell", inline: "echo Hello"
    end
    
    config.vm.define "chelsea" do |chelsea|
        # ...
    end
    
    config.vm.define "cathy" do |cathy|
        # ...
    end
    
end
```

Next, via command line:

```bash
$ vagrant up # both machines boot up. Then ...
$ vagrant ssh cindy
# … or:
$ vagrant ssh debbie
# … etc.
```