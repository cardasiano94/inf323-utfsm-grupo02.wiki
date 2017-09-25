Welcome to the inf323-utfsm-grupo02 wiki!

# Laboratorio 1

## Issue 4:
Primero se agregaron las llaves ssh de ambos integrantes a la maquina.
Luego se activo el servidor OpenSSH con el comando **systemctl enable sshd.service**, luego configuramos **/etc/systemd/system/sshd.service.d/local.conf**. Por último se modificó el archivo **/etc/ssh/sshd_config**, para eliminar el acceso por password. 

## Issue 5:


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

## Issue 6:
Primero se creo el archivo */etc/yum.repos.d/nginx.repo* para poder agregar el repositorio de nginx y luego se instaló utilizando el comando **yum install nginx**
Luego utilizando *systemctl* se inicio y activo el servicio de nginx con los siguientes comandos:
* **systemctl start nginx**
* **systemctl enable nginx**

## Issue 8:
Comenzamos por crear un nuevo usuario al cual llamamos *administrador* y lo agregamos al grupo *wheel* para que pueda usar el comando **sudo**. Y nos logueamos al usuario usando **su - adminisitrador**.
Luego creamos el directorio con el comando **sudo mkdir -p /var/www/grupo02.mosorio.me/html** y le otorgamos permisos con el comando **sudo chown -R $USER:$USER /var/www/grupo02.mosorio.me/html**. Continuamos modificando los permisos con el comando **sudo chmod -R 755 /var/www**