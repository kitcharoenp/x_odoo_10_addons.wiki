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
The following simple steps from this [link](https://www.ssh.com/ssh/public-key-authentication)
> 1. Key pair is created (typically by the user). This is typically done with `ssh-keygen`.
> 2. Private key stays with the user (and only there), while the public key is sent to the server. Typically with the `ssh-copy-id` utility.