# Creación de módulos

## Código utilizado

* descargar

```
git clone git@github.com:Domatix/curso_upv.git
```

* actualizar, desde dentro de la carpera curso_upv

```
git pull origin master
```

## Estructura de módulos

Se puede crear el esqueleto con odoo.py scaffold nombre_nuevo_modulo, esto crea los directorios y ficheros de ejemplo para crear un módulo

### __openerp__.py

Manifiesto del módulo

### __init__.py

Definición del paquete python

### Modelos
* _name
* Campos: [https://www.odoo.com/documentation/8.0/reference/orm.html#fields](https://www.odoo.com/documentation/8.0/reference/orm.html#fields)

### Vistas

[https://www.odoo.com/documentation/8.0/reference/views.html](https://www.odoo.com/documentation/8.0/reference/views.html)

Many2many widgets [http://ludwiktrammer.github.io/odoo/form-widgets-many2many-fields-options-odoo.html](http://ludwiktrammer.github.io/odoo/form-widgets-many2many-fields-options-odoo.html)