
## Instalar requerimientos

```
sudo apt-get install python-cups python-dateutil python-decorator python-docutils python-feedparser python-gdata python-geoip python-gevent python-imaging python-jinja2 python-ldap python-libxslt1 python-lxml python-mako python-mock python-openid python-passlib python-psutil python-psycopg2 python-pybabel python-pychart python-pydot python-pyparsing python-pypdf python-reportlab python-requests python-simplejson python-tz python-unicodecsv python-unittest2 python-vatnumber python-vobject python-werkzeug python-xlwt python-yaml git postgresql python-pip
```

El módulo de python werkzeug se instala con pip para tener la última versión
```
sudo pip install werkzeug
```

Instalamos la versión 0.12.1 de wkhtml2pdf de forma manual porque otras versiones pueden dar problemas.
```
wget http://download.gna.org/wkhtmltopdf/0.12/0.12.1/wkhtmltox-0.12.1_linux-wheezy-amd64.deb
sudo dpkg -i wkhtmltox-0.12.1_linux-wheezy-amd64.deb
```

## Descargar código

```
git clone https://www.github.com/odoo/odoo --depth 1 --branch 8.0 --single-branch .
```

## Crear usuario bbdd

```
sudo su - postgres

createuser --createdb --username postgres --no-createrole --no-superuser --pwprompt odoo
```

## Fichero de configuración

```
mkdir conf
cp odoo/debian/openerp-server.conf conf/
```

## Crear fichero start_odoo.sh

```
#!/bin/bash

/home/ubuntu/workspace/odoo/odoo.py -c /home/ubuntu/workspace/conf/openerp-server.conf
```

## Instalación al arranque

* Usar como base odoo/debian/init
* Modificar:
 * DAEMON
 * CONFIG
 * LOGFILE
 * USER
* Crear directorio para el log
* Copiar a /etc/init.d y hacer update-rc.d

