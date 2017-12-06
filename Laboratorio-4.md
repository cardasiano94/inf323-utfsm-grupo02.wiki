## Issue 21

Primero se agrega el repo para poder instalar docker con el comando: 
```
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
```
* luego se instala docker: 
```yum install docker-ce```

* se inicia el servicio 
```systemctl start docker``` 

* se prueba que todo funcione correctamente 
```docker run hello-world```

Para configurar el Storage Driver de Docker se buscan los recomendados para nuestra distribución y tipo de Docker (CentOS y Docker CE); se escogió la edición Docker CE principalmente debido a que se trata de un contexto experimental, por lo que la edición de comunidad calza mejor. Dentro del sistema operativo y la edición se tienen 2 opciones: **devicemapper** y **vfs**. Se eligió **devicemapper** debido a que **vfs** ofrece mejor manejo de espacio del disco a cambio de una baja en rendimiento, lo cual no resulta favorable en el contexto actual.
Para configurarlo se crea el archivo *daemon.json* en el directorio */etc/docker* y se agrega el campo:
```
{
  "storage-driver": "devicemapper"
}
```
Reiniciamos el servicio y ejecutamos el comando ``docker info`` para verificar que todo este en orden

## Issue 22
Para ejecutar el docker con jenkins utilizamos el comando:
```
docker run -d -u root --name jenkins \
    -p 8080:8080 -p 50000:50000 \
    -v /root/jenkins:/var/jenkins_home \
    jenkins:1.651.1-alpine
```
Luego cambiamos en la ruta `/usr/lib/systemd/system` el archivo `doker.service` el valor de `ExecStart` y lo dejamos:
```
ExecStart = /usr/bin/dockerd -H tcp://0.0.0.0:2376 -H unix:///var/run/docker.sock
```
Y ejecutamos los comandos `systemctl daemon-reload` y `systemctl restart docker.service` para que los cambios surtan efecto.

Luego editamos la configuración del firewall para permitir las conexiones desde afuera:
```
firewall-cmd --zone=public --add-port=2376/tcp --permanent
```

Ahora en el dashboard de Jenkins procedemos a instalar **Docker Plugin**:
* Ingresamos a la sección *Administrar Jenkins*
* Ingresamos a la sección *Administrar Plugins*
* Buscamos `Docker Plugin` e instalamos sin reiniciar.

Luego agregamos una nueva nube:
* Ingresamos a la sección *Administrar Jenkins*
* Ingresamos a la sección *Configurar Sistema*
* En el menu desplegable que dice *Agregar una nueva nube* seleccionamos *Docker*
* De nombre le asignamos **docker-agent** y colocamos como URL `tcp://204.87.169.120:2376`.
* Colocamos probar conexión y nos retorna la versión de docker.
* Aplicamos los cambios y guardamos.

Ahora configuraremos la imagen:
* Desde el menú de Images seleccionamos `Docker Template`.
* Elegimos la imagen como `benhall/dind-jenkins-agent`
* Agregamos como label `docker-agent`.
* Nos vamos a la sección de credenciales y agregamos credenciales. Seleccionamos `Username with password` y ocupamos **jenkins** como username y password.
* Por último nos vamos a *Container Settings* y colocamos en el campo de *Volumes* el valor `/var/run/docker.sock:/var/run/docker.sock`
* Guardar



## Issue 25
Debemos crear un serverblock para Jenkins. 
Creamos `jenkins.conf`en el directorio `/etc/nginx/sites-available/` con lo siguinte:
```
server {
    listen 80;
    listen [::]:80;

    server_name jenkins.grupo02.mosorio.me ;

    location / {
                proxy_set_header X-Real-IP $remote_addr;
                  proxy_set_header X-Forwarded-For $proxy_add_x_forwarded_for;
                  proxy_set_header Host $http_host;
                  proxy_set_header X-NginX-Proxy true;
                  proxy_set_header X-Ssl on;
                  proxy_pass http://127.0.0.1:8080;
                  proxy_redirect http://127.0.0.1:8080 http://jenkins.grupo02.mosorio.me;
        }
}
```

Agregamos el archivo a `sites-enabled`:
```
ln /etc/nginx/sites-available/jenkins.conf /etc/nginx/sites-enabled/jenkins.conf
```
Y por último reiniciamos nginx con `systemctl restart nginx`.

## Issue 24
Primero se confira el proxy para django con uwsgi:
* creamos el archivo `django_uwsgi.conf`en el directorio `/etc/nginx/sites-available` con lo siguiente:
```
upstream django{
    server 127.0.0.1:8000;
}

server{
    listen 80;
    listen [::]:80;
    server_name django.grupo02.mosorio.me;
    location / {
        proxy_pass http://django/;
        include /etc/nginx/uwsgi_params;
    }
}
```
* Luego hacemos `ln /etc/nginx/sites-available/django_uwsgi.conf /etc/nginx/sites-enabled/django_uwsgi.conf` y reiniciamos el servicio `systemctl restart nginx`.