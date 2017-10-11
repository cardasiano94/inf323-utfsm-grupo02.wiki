### Issue 17

Descargamos los archivos para *tls* que están en el moodle y copiamos los archivos a la maquina:
**scp fullchain.pem privkey.pem root@204.87.169.120:/etc/nginx**

Luego de eso movemos los archivos a las carpetas correspondientes:
* /etc/pki/tls/certs/fullchain.pem;
* /etc/pki/tls/private/private.key

Luego editamos el archivo de configuración **/etc/nginx/sites-enabled/grupo02.mosorio.me.conf** y agregamos la configuración Mozilla SSL Configuration Generator moderna y cambiamos las rutas del certificado y llave privada.
Para el ssl_trusted_certificate usamos también el certificado fullchain.pem