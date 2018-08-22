## `Vagrantfile`

The following options can be set in the `Vagrantfile`:

- `NETWORK_IP`: Leave blank for DHCP (default), or `192.168.x.x` for a static IP
- `NETWORK_TYPE`: Valid values: `public` (default) or `private`
- `VM_MEMORY`: VM RAM usage.
- `VM_CPUS`: VM CPU count.
- `VM_CPU_CAP`: CPU execution cap percentage.

## `init.sh`

The following options can be adjusted in the `vagrant/bootstrap/init.sh`:

- `PHP_VERSION`: Valid values: `5.6`, `7.0`, `7.1`, `7.2`
- `PHP_MEMORY_LIMIT`
- `PHP_TIMEZONE`
- `PHP_MAX_EXECUTION_TIME`
- `PYTHON_VERSION`
- `NODE_VERSION`
- `GIT_CONFIG_NAME`
- `GIT_CONFIG_EMAIL`
- `RUBY_VERSION`

Optionally, you can disable packages/tools by commenting out `source` lines in `vagrant/bootstrap/init.sh` for example:

```bash
# source /vagrant/bootstrap/ruby.sh
```

Disable what you don’t need to speed up the provisioning process.