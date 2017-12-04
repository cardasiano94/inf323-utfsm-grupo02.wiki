## Issue 21
Primero agregamos el repo para poder instalar docker con el comando: 
```
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```
y luego instalamos docker con el usando ``yum install docker-ce``, iniciamos el servicio ``systemctl start docker`` y probamos que todo funcione correctamente ``docker run hello-world``.