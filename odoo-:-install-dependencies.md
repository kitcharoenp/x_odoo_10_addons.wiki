### Install Dependencies
```
$ apt-get install libjpeg-dev curl wget git python-pip gdebi-core python-dev libxml2-dev libxslt1-dev zlib1g-dev libldap2-dev libsasl2-dev
```
### Installing Python 3 + pip3
```
$ sudo apt-get install python3 python3-pip -y 
```
### Install tool packages
```
$ sudo apt-get install wget git bzr python-pip gdebi-core -y
```
### Install python packages
```
sudo apt-get install python-pypdf2 python-dateutil python-feedparser \ 
python-ldap python-libxslt1 python-lxml python-mako python-openid \ 
python-psycopg2 python-pybabel python-pychart python-pydot python-pyparsing \ 
python-reportlab python-simplejson python-tz python-vatnumber python-vobject \ 
python-webdav python-werkzeug python-xlwt python-yaml python-zsi \ 
python-docutils python-psutil python-mock python-unittest2 python-jinja2 \ 
python-pypdf python-decorator python-requests python-passlib python-pil -y

sudo pip3 install pypdf2 Babel passlib Werkzeug decorator \ 
python-dateutil pyyaml psycopg2 psutil html2text docutils lxml \ 
pillow reportlab ninja2 requests gdata XlsxWriter vobject \
python-openid pyparsing pydot mock mako Jinja2 ebaysdk feedparser \ 
xlwt psycogreen suds-jurko pytz pyusb greenlet xlrd 
```
### Install python libraries
```
sudo apt-get install python3-suds
```
### Installing Less CSS via nodejs
Install nodejs v4.x if system had a newer remove its with
`sudo apt-get purge --auto-remove nodejs` . The new version cause web display not proper.
```
$ sudo curl -sL https://deb.nodesource.com/setup_4.x | sudo -E bash -
$ sudo apt-get install nodejs  -y
$ sudo apt-get install npm -y
$ sudo npm install -g less
$ sudo npm install -g less-plugin-clean-css
```


### Install other required packages
```
sudo apt-get install node-clean-css -y
sudo apt-get install node-less -y
sudo apt-get install python-gevent -y
```

### The Odoo cmis addon and the Python cmislib library
```
sudo pip install 'cmislib>=0.6'
```

```
sudo apt remove odoo
sudo adduser --system --home=/opt/odoo --group odoo
```