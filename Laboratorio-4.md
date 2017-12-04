## Issue 21
Primero agregamos el repo para poder instalar docker con el comando: 
```
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```
* luego instalamos docker: 
```yum install docker-ce```

* iniciamos el servicio 
```systemctl start docker``` 

* probamos que todo funcione correctamente 
```docker run hello-world```