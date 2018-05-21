The following options can be set in the [`Vagrantfile`](../../Vagrantfile):

- `NETWORK_IP`: Leave blank for DHCP (default), or `192.168.x.x` for a static IP
- `NETWORK_TYPE`: Valid values: `public` (default) or `private`
- `VM_MEMORY`: VM RAM usage.
- `VM_CPUS`: VM CPU count.
- `VM_CPU_CAP`: CPU execution cap percentage.

The following options can be adjusted in the [`bootstrap/init.sh`](bootstrap/init.sh):

- `PHP_VERSION`: Valid values: `5.6`, `7.0`, `7.1`, `7.2`
- `PHP_MEMORY_LIMIT`
- `PHP_TIMEZONE`
- `PHP_MAX_EXECUTION_TIME`
- `NODE_VERSION`
- `GIT_CONFIG_NAME`
- `GIT_CONFIG_EMAIL`
- `RUBY_VERSION`