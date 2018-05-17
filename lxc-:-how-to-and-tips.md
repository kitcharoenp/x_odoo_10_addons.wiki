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