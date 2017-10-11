### Issue 17

Descargamos los archivos para *tls* que están en el moodle y copiamos los archivos a la maquina:
**scp fullchain.pem privkey.pem root@204.87.169.120:/etc/nginx**

Luego de eso movemos los archivos a las carpetas correspondientes:
* /etc/pki/tls/certs/server.crt
* /etc/pki/tls/private/private.key