Other about LXD please read  [The LXD 2.0: Blog post series](https://blog.ubuntu.com/2016/03/14/the-lxd-2-0-story-prologue?_ga=2.125470346.1863509385.1526544521-1781512536.1524629669?_ga=2.125470346.1863509385.1526544521-1781512536.1524629669)

### Enable Programmable Completion Features
Check your `/root/.bashrc` file for these lines
```
# enable programmable completion features (you don't need to enable
# this, if it's already enabled in /etc/bash.bashrc and /etc/profile
# sources /etc/bash.bashrc).
if [ -f /etc/bash_completion ] && ! shopt -oq posix; then
    . /etc/bash_completion
fi
```
### Creating a New Ubuntu 16.04 Container
For the further read [LXD 2.0: Your first LXD container](https://blog.ubuntu.com/2016/03/22/lxd-2-0-your-first-lxd-container)
```
lxc launch ubuntu:16.04 odoo11
```
### Enable Normal password SSH access into Container
The default config for sshd is to allow only Public Key Authentication access. Normal password access (PasswordAuthentication) is not configured. To enable normal password access:

```
$ sudo lxc exec container_name bash
root@ct01:~$ vim /etc/ssh/sshd_config

#Uncomment:
PasswordAuthentication yes
```

### Setting Up Public Key Authentication for SSH
The following simple steps come from [Public Key Authentication for SSH](https://www.ssh.com/ssh/public-key-authentication)
> 1. Key pair is created (typically by the user). This is typically done with `ssh-keygen`.
```
$ ssh-keygen -t rsa -b 4096
Generating public/private rsa key pair.
Enter file in which to save the key (/home/ubuntu/.ssh/id_rsa): 
Enter passphrase (empty for no passphrase): 
Enter same passphrase again: 
Your identification has been saved in /home/ubuntu/.ssh/id_rsa.
Your public key has been saved in /home/ubuntu/.ssh/id_rsa.pub.
The key fingerprint is:
SHA256:9T21orMa9KaBmvyAvfRqXvKyblTyVD0pfLkl26Ik4Mw ubuntu@odoo11
The key's randomart image is:
+---[RSA 4096]----+
|        . . o    |
|     .   + B .   |
|    + . . + B   .|
|     E + o = o ..|
|      = S.. o.o. |
|    o. .o.. . .. |
|   ..= o o =     |
|    o+X   = o    |
|    =X=+ o..     |
+----[SHA256]-----+
```

> 2. Private key stays with the user (and only there), while the public key is sent to the server. Typically with the `ssh-copy-id` utility.

```
$ ssh-copy-id -i ~/.ssh/id_rsa.pub ubuntu@10.254.162.133
/usr/bin/ssh-copy-id: INFO: Source of key(s) to be installed: "/home/kitcharoenp/.ssh/id_rsa.pub"
/usr/bin/ssh-copy-id: INFO: attempting to log in with the new key(s), to filter out any that are already installed
/usr/bin/ssh-copy-id: INFO: 1 key(s) remain to be installed -- if you are prompted now it is to install the new keys
ubuntu@10.254.162.133's password: 

Number of key(s) added: 1

Now try logging into the machine, with:   "ssh 'ubuntu@10.254.162.133'"
and check to make sure that only the key(s) you wanted were added.
```

### Failed to set LXC config: lxc.pts=1024
The error you’re getting is because LXD 2.0.11 doesn’t know how to interact with the liblxc 3.0.0 you installed from the PPA. [Further read](https://discuss.linuxcontainers.org/t/lxc-list-showing-containers-in-error-state/1685/3) 
```
$ sudo apt policy liblxc1
liblxc1:
  Installed: 3.0.0-0ubuntu2~ubuntu16.04.1~ppa1
  Candidate: 3.0.0-0ubuntu2~ubuntu16.04.1~ppa1
  Version table:
 *** 3.0.0-0ubuntu2~ubuntu16.04.1~ppa1 500
        500 http://ppa.launchpad.net/ubuntu-lxc/lxc-stable/ubuntu xenial/main amd64 Packages
        100 /var/lib/dpkg/status
     2.0.8-0ubuntu1~16.04.2 500
        500 http://th.archive.ubuntu.com/ubuntu xenial-updates/main amd64 Packages
     2.0.7-0ubuntu1~16.04.2 500
        500 http://security.ubuntu.com/ubuntu xenial-security/main amd64 Packages
     2.0.0-0ubuntu2 500
        500 http://th.archive.ubuntu.com/ubuntu xenial/main amd64 Packages

```
* Remove the PPA from /etc/apt/sources.list.d
* Run apt update
* Run apt install liblxc1=2.0.8-0ubuntu1~16.04.2

### Copying containers
Copying containers between hosts
```
lxc copy foo:c1 c2
```
For more about this please read [LXD 2.0: Remote hosts and container migration](https://stgraber.org/2016/04/12/lxd-2-0-remote-hosts-and-container-migration-612/)

## NAT the container to outside by iptable
```
sudo iptables -t nat -v -L -n --line-number 
sudo iptables -t nat -A PREROUTING -d {host_ip} -p tcp --dport {host_port} -j DNAT --to-destination {container_ip}:{container_port}
sudo iptables -t nat -v -L -n --line-number 
...
sudo dpkg-reconfigure iptables-persistent
```

### Clear Linux Memory Buffer Cache
[Further read](https://www.tecmint.com/clear-ram-memory-cache-buffer-and-swap-space-on-linux/)
```
sync; echo 1 > /proc/sys/vm/drop_caches
```
### Linux: add a existing user to existing group
Add a **ubuntu** user to the **odoo** group
```usermod -a -G odoo ubuntu```

