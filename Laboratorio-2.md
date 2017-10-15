## Issue 17

Descargamos los archivos para *tls* que están en el moodle y copiamos los archivos a la maquina:
**scp fullchain.pem privkey.pem root@204.87.169.120:/etc/nginx**

Luego de eso movemos los archivos a las carpetas correspondientes:
* /etc/pki/tls/certs/fullchain.pem;
* /etc/pki/tls/private/private.key

Luego editamos el archivo de configuración **/etc/nginx/sites-enabled/grupo02.mosorio.me.conf** y agregamos la configuración Mozilla SSL Configuration Generator moderna y cambiamos las rutas del certificado y llave privada.
Para el ssl_trusted_certificate usamos también el certificado fullchain.pem

## Issue 17

### Instalación de PHP

* Para poder utilizar los repositorios ius, debemos instalarlos, para eso se debe ejecutar el comando _yum install https://centos7.iuscommunity.org/ius-release.rpm_, el cual corresponde al repositorio indicado para el SO del servidor.  De manera alternativa se pueden ejecutar los comandos _wget https://centos7.iuscommunity.org/ius-release.rpm_ seguiro de _sudo rpm ius-release*.rpm_.

* Una vez instalado este repositorio toca instalar PHP, para eso se utilizo el comando _yum search php_ para poder ver cuales son los paquetes adecuados para la instalación de PHP.

* Para instalar PHP en nginx se decidió instalar los paquetes *php70u*, *php70u-mysqlnd* y *php70u-fpm-nginx*. Para hacerlo basta con anteponer un _yum install_ antes de cada uno de estos paquetes.