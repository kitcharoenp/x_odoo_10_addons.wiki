[Further Read](https://discuss.linuxcontainers.org/t/rsync-files-into-container-from-host/822) from Linux Containers
### Make a `fake-ssh` script file 
```
kitcharoenp:~$ cat fake-ssh 
#!/bin/sh
ctn="${1}"
shift
exec lxc exec "${ctn}" -- "$@"
```
### Run Rsync
```
kitcharoenp:~$ rsync -avPz /opt/odoo10_backup/odoo -e ~/fake-ssh odoo10:/opt/
...
odoo/setup/win32/static/pixmaps/openerp-slogan.bmp
        106,554 100%  132.56kB/s    0:00:00 (xfr#62456, to-chk=0/67391)

sent 13,616,982,122 bytes  received 1,216,714 bytes  15,955,710.41 bytes/sec
total size is 15,267,437,581  speedup is 1.12
kitcharoenp:~$ 

```
