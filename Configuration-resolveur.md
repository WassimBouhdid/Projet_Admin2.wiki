pour lancer le resolveur il faut executer la commande suivante dans le terminal du container.

`named -c /etc/bind/named.conf -g`

* `-c` config-file
Use config-file as the configuration file instead of the default, /etc/named.conf. To ensure that reloading the configuration file continues to work after the server has changed its working directory due to to a possible directory option in the configuration file, config-file should be an absolute pathname.

* `-g` Run the server in the foreground and force all logging to stderr.


### Sources
* Manual for `named` command : https://linux.die.net/man/8/named