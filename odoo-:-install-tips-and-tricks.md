### Install Odoo11 From the Debian Nightly Repository
for other version find in [Odoo Nightly builds](https://nightly.odoo.com/)

```
wget -O - https://nightly.odoo.com/odoo.key | apt-key add -
echo "deb http://nightly.odoo.com/11.0/nightly/deb/ ./" >> /etc/apt/sources.list
apt-get update && apt-get install odoo -y
```
### Install Less CSS via nodejs and npm

```	
sudo curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
```
install only setup_4.x if install setup_6.x css isn't display properly

### [How to set up and use a virtual python environment in Ubuntu](https://askubuntu.com/questions/244641/how-to-set-up-and-use-a-virtual-python-environment-in-ubuntu)

another [link](https://gist.github.com/FarhadurFahim/73c0fad6350332cef7a653bcd762f08d)

### Deploying Odoo With Virtualenv
Using virtualenv for you Odoo deployments and have startup-script running
```
PATH=/bin:/sbin:/usr/bin
VIRTENV=/opt/odoo/venv/bin/python
DAEMON=/opt/odoo/odoo/openerp-server
NAME=odoo-server
DESC=oodo-server
```
### Graph View
In the Odoo the graph view rendering by `D3.js`. You could see in `graph_view.js` and `graph_widget.js` in the `web` module

### Rendering  for Thai characters
* Install the  Thai Fonts
use `apt-get install libthai0 xfonts-thai` [link](https://github.com/wkhtmltopdf/wkhtmltopdf/issues/2087)

* Install the Microsoft Thai Fonts
```
apt-get install msttcorefonts
fc-cache -f -v
```