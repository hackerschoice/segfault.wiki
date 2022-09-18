The following list of variables can be set before `docker-compose up` or added to the `.env` file.

# Variables for `docker-compose`

Any of these variables can be added to the `.env`:
```
SF_BASEDIR=          A location to store configuration data. [default=~ubuntu/segfault]
SF_SEED=             The master seed. [default=$(head -c 1024 /dev/urandom | tr -dc '[:alpha:]' | head -c 32)]
SF_HOST_USER=        The user name in root@segfault.net. [default=root]
SF_FQDN=             A unique domain name to reach the Server Centre [default=auto]
SF_HOST_PASSWORD=    The user password for root@segfault.net. [default=segfault]
SF_SHMDIR=           A volatile location. [default=/dev/shm/sf-*]
SF_SSH_PORT=         The TCP port on which the Server Centre should run on [default=22]
SF_DEBUG=1           Turn on debug output.
```

# Variables for `init-linux.sh`

Any of the above variables or any of the variables from `${SF_BASEDIR}/config/etc/sf/sf.conf` or from the list below can be used to overwrite the defaults for the `provision/init-linux.sh` script.

```
SF_SSH_PORT_MASTER=  Move the hosting server's SSH port to this port [default=64222]
```

Example:
```shell
SF_BASEDIR=/sf \
SF_SEED=foobar \
provision/init-linux.sh
```


