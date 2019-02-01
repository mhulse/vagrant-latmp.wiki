## VirtualBox Guest Additions error

Guest Additions is VM system dependency that makes shared directories functional.

If you get this error during a `vagrant up`:

```bash
Vagrant was unable to mount VirtualBox shared folders. This is usually
because the filesystem "vboxsf" is not available. This filesystem is
made available via the VirtualBox Guest Additions and kernel module.
Please verify that these guest additions are properly installed in the
guest. This is not a bug in Vagrant and is usually caused by a faulty
Vagrant box. For context, the command attempted was:

mount -t vboxsf -o dmode=775,fmode=664,uid=1000,gid=1000 vagrant /vagrant

The error output from the command was:

/sbin/mount.vboxsf: mounting failed with the error: No such device
```

… You can try to bump your VM’s version:

```ruby
# https://app.vagrantup.com/boxes/search
config.vm.box = 'centos/7'
config.vm.box_version = '1812.01'
```

**Latest versions of `centos/7` found here:** <https://app.vagrantup.com/centos/boxes/7>

Note that the `box_version` is optional, yet I like to lock things down in case the latest version of the box has a regression.

Next, assuming you’re in the project’s root, run `vagrant halt` and `vagrant destroy`; now try `vagrant up` again.

If that still doesn’t work, you may need to remove the box completely via `vagrant box remove centos/7` and then `vagrant up`.

Hopefully by the end of this madness, you should get Guest Additions to install and the box up and running.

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
