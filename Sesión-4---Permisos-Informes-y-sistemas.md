# Permisos

# Informes

# Sistemas

* Presentación: http://domatix.com/CursoOdooUpv2016v3.pdf


* Configurar conexión de red a las VMS:
 * Se para la VM
 * Se añade una interfaz de red en modo NAT
 * Se arranca la VM
 * En el fichero /etc/network/interfaces se añade al final:
 ```
 auto eth1
 iface eth1 inet dhcp
 ```
 * sudo ifup eth1
