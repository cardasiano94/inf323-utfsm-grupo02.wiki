Welcome to the inf323-utfsm-grupo02 wiki!

# Laboratorio 1

## Issue 4:
Primero se agregaron las llaves ssh de ambos integrantes a la maquina.
Luego se activo el servidor OpenSSH con el comando **systemctl enable sshd.service**, luego configuramos **/etc/systemd/system/sshd.service.d/local.conf**. Por último se modificó el archivo **/etc/ssh/sshd_config**, para eliminar el acceso por password. 

## Issue 5:

Los pasos que se siguieron son los siguientes:

### Formateo:

* Primeramente se ingresa con parted a la segunda partición en la que se trabajará, la cual según el comando _lsblk_ muestra que es el disco **/dev/sdb**, el cual posee un tamaño de 5 GB.

* Al ingresar con parted y usar el comando print, se muesta que el disco no tiene _label_, se le agrega esta con el comando mklabel y usamos el label _msdos_, el cual es el más común de los _label_ usados para computadores.

* Para crear una partición dentro de **/dev/sdb**, se usa el comando dado en la documentación _mkpart_, en donde se asigna el tipo de partición como primaria, y se le asigna el inicio y final en la memoria como 512B (tamaño de la partición lógica) y el final como el tamaño de la partición (5 GB)

* Ahora para asignarle el tipo de sistema de archivos, fuera de parted, se utiliza el comando _mkfs.ext4 /dev/sdb_. Se utilizó ext4 producto que es el sistema de archivos más estable en comparación a los otros a través de la calidad de las máquinas a utilizar.

* Ahora, para finalizar con el formateo, se le agrega un nombre a la partición con _e2label_, se decidió ponerle de nombre **/servidor** para distinguir con facilidad la partición.

### Automontado con FSTAB:

* Para asegurar que la partición sea montada automáticamente al iniciar la máquina, se debe editar el archivo **/etc/fstab** agregando la UUID de la partición creada.

* Para ver la UUID de esta partición, se utiliza el comando _blkid -o list_, y se identifica el UUID del disco del servidor.

* Luego, se agrega una nueva línea dentro del archivo **fstab** con la UUID y el punto de montado (la etiqueta).

* Para poder automatizar el montado para que se realice en el booteo de la máquina, se debe agregar una tercera opción dentro del archivo **fstab**, el cual viene después del tipo de sistema de archivos (en la cuarta columna) que debe decir _default_.

* Una vez finalizada la edición de **fstab**, para poder montar la partición sin necesidad de reiniciar la máquina, se usa el comando _mount /disk_, siendo disk igual a servidor en nuestro caso.
## Issue 3:
Se ingreso al archivo **epel.repo** y se cambio el **baseurl** por **http://ftp.inf.utfsm.cl/epel/7Server/x86_64/**
Luego se corrio el comando **yum update** para actualizar.

## Issue 1:
Primero accedemos a las configuraciones de ntp con el comando **nano /etc/ntp.conf** y reemplazamos los servidores actuales por los siguientes:
server 3.cl.pool.ntp.org
server 0.south-america.pool.ntp.org
server 2.south-america.pool.ntp.org

Luego limitamos las queries en el mismo archivo modificando la linea:
restrict default nomodify notrap nopeer noquery **kod limited**

Por último reinciamos ntp con el comando **systemctl restart ntpd**

## Issue 6
Primero se creo el archivo */etc/yum.repos.d/nginx.repo* para poder agregar el repositorio de nginx y luego se instaló utilizando el comando **yum install nginx**
Luego utilizando *systemctl* se inicio y activo el servicio de nginx con los siguientes comandos:
* **systemctl start nginx**
* **systemctl enable nginx**

Luego corregimos el bug donde dice q falló en leer el PID con los siguientes comandos:
* **mkdir /etc/systemd/system/nginx.service.d**
* **printf "[Service]\nExecStartPost=/bin/sleep 0.1\n" > /etc/systemd/system/nginx.service.d/override.conf**
* **systemctl daemon-reload**
* **systemctl restart nginx**

## Issue 8
Comenzamos por crear un nuevo usuario al cual llamamos *administrador* y lo agregamos al grupo *wheel* para que pueda usar el comando **sudo**. Nos logueamos al usuario usando su - adminisitrador. Luego creamos el directorio con el comando **sudo mkdir -p /srv/www/test/grupo02.mosorio.me/html** y le otorgamos permisos con el comando **sudo chown -R $USER:$USER /srv/www/test/grupo02.mosorio.me/html**. Continuamos modificando los permisos con el comando **sudo chmod -R 755 /srv/www**.
Creamos la página *index.html*
Luego creamos los directorios para almacenar los server blocks con los comandos:
* **sudo mkdir /etc/nginx/sites-available**
* **sudo mkdir /etc/nginx/sites-enabled**

Luego le decimos a nginx que busque los server blocks en *sites-enabled* agregando al final del bloque *http{}* en el archivo */etc/nginx/nginx.conf* las siguientes lineas:
* include /etc/nginx/sites-enabled/*.conf;
* server_names_hash_bucket_size 64;

Ahora usamos como base para crear un server block el que viene por default en nginx:

**sudo cp /etc/nginx/conf.d/default.conf /etc/nginx/sites-available/grupo02.mosorio.me.conf**

Ahora editamos el archivo de configuración con el comando **sudo nano /etc/nginx/sites-available/grupo02.mosorio.me.conf** y modificamos las siguientes lineas:
* *server_name  grupo02.mosorio.me www.grupo02.mosorio.me;*
* *root   /srv/www/test/grupo02.mosorio.me/html;*
* y agregamos abajo de root la linea *try_files $uri $uri/ =404;*

Luego le hacemos saber a nginx que hemos creado el server block con el comando:
** sudo ln -s /etc/nginx/sites-available/grupo02.mosorio.me.conf /etc/nginx/sites-enabled/grupo02.mosorio.me.conf** y reiniciamos nginx con **sudo systemctl restart nginx**

## Issue 2

Para poder configurar las interfaces de IP pública y privada, se debe especificar la información de estos dentro de la carpeta **/etc/sysconfig/network-scripts/**.

* Para configurar ambas interfaces, se crean los archivos de texto para ambos, en nuestro caso existe el primero, para la IP privada, llamado _ifcfg-eth0_, por lo que se editará este y se creará el segundo, llamado _ifcfg-eth1_.

* Para la configuración de la interfaz de la IP privada _eth0_, la información que se debe agregar es la siguiente:

DEVICE="eth0"    

ONBOOT=yes    

BOOTPROTO=none    

IPADDR=10.10.15.202   

NETMASK =255.255.255.0    

ONBOOT=yes    

IPV6INIT=no

* Para la configuración de la interfaz con IP pública _eth1_, se hace de manera similar: 

DEVICE="eth1"    

ONBOOT=yes    

BOOTPROTO=none    

IPADDR=204.87.169.120 

NETMASK =255.255.255.248    

GATEWAY =204.87.169.65    

DNS1 =200.1.19.129    

DNS2 =204.87.169.22    

IPV6INIT=no    

* Se consideran los DNS puesto que se debe poder acceder desde cualquier lugar que tenga permisos adecuados a la máquina.

## Issue 9:

* El modo enforced de SELINUX viene puesto por defecto, para saber si esta de esta forma ase debe ejecutar el comando _sestatus_, el cual para el caso nuestro mostró que estaba en el modo necesario.

* Para poder ver de mejor forma los problemas que puede ocurrir con selinux es instalar el troubleshhooter de selinux. Para eso se instala con yum con el comando: _yum install setroubleshooter setools_.

## Issue 7:

Para la zona publica se dejo la zona *public* y para la zona privada se dejo la zona *work* modificando los archivos:
* **nano /etc/sysconfig/network-scripts/ifcfg-eth0** para la red privada
* **nano /etc/sysconfig/network-scripts/ifcfg-eth1** para la red pública

Por último agregamos los servicios http y https a la zona pública con los comandos:
* ** firewall-cmd --permanent --zone=public --add-service=https **
* ** firewall-cmd --permanent --zone=public --add-service=http **

Y reiniciamos la red y el firewall:
* **systemctl restart network**
* **systemctl restart firewalld**