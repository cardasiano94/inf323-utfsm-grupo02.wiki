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

## Issue 23

### Creando el repositorio con el proyecto de Django y su Dockerfile

* Para tener un proyecto en django, se decidió realizar una búsqueda en google de uno para ahorrarse la instalación de django. La búsqueda llevó al repositorio: https://github.com/codingforentrepreneurs/CFE-Blank-Project, del cuál se extrajo el proyecto.

* Para poder crear un archivo de Docker para Django, se crea un archivo de texto llamado Dockerfile siguiendo la documentación, por lo que dentro del archivo queda el siguiente contenido:

'''
FROM python:3.5-alpine

# Copy in your requirements file
ADD requirements.txt /requirements.txt

# OR, if you’re using a directory for your requirements, copy everything (comment out the above and uncomment this if so):
# ADD requirements /requirements

# Install build deps, then run `pip install`, then remove unneeded build deps all in a single step. Correct the path to your production requirements file, if needed.
RUN set -ex \
    && apk add --no-cache --virtual .build-deps \
            gcc \
            make \
            libc-dev \
            musl-dev \
            linux-headers \
            pcre-dev \
            postgresql-dev \
            jpeg-dev \
    && pyvenv /venv \
    && /venv/bin/pip install -U pip \
    && LIBRARY_PATH=/lib:/usr/lib /bin/sh -c "/venv/bin/pip install --no-cache-dir -r /requirements.txt" \
    && runDeps="$( \
            scanelf --needed --nobanner --recursive /venv \
                    | awk '{ gsub(/,/, "\nso:", $2); print "so:" $2 }' \
                    | sort -u \
                    | xargs -r apk info --installed \
                    | sort -u \
    )" \
    && apk add --virtual .python-rundeps $runDeps \
    && apk del .build-deps

# Copy your application code to the container (make sure you create a .dockerignore file if any large files or directories should be excluded)
RUN mkdir /code/
WORKDIR /code/
ADD . /code/

# uWSGI will listen on this port
EXPOSE 8000

# Add any custom, static environment variables needed by Django or your settings file here:
ENV DJANGO_SETTINGS_MODULE=inf323-utfsm-grupo02.settings.deploy

# uWSGI configuration (customize as needed):
ENV UWSGI_VIRTUALENV=/venv UWSGI_WSGI_FILE=my_project/wsgi.py UWSGI_HTTP=:8000 UWSGI_MASTER=1 UWSGI_WORKERS=2 UWSGI_THREADS=8 UWSGI_UID=1000 UWSGI_GID=2000 UWSGI_LAZY_APPS=1 UWSGI_WSGI_ENV_BEHAVIOR=holy

# Call collectstatic (customize the following line with the minimal environment variables needed for manage.py to run):
RUN DATABASE_URL=none /venv/bin/python manage.py collectstatic --noinput

# Start uWSGI
CMD ["/venv/bin/uwsgi", "--http-auto-chunked", "--http-keepalive"]
'''

    Se guarda este archivo y se sube al repositorio.

### Configurando DockerHub

* El siguiente paso es crear el auto-build en DockerHub. Para eso se crea una cuenta en dicha página.

* Luego se asocia el repositorio donde se tienen el proyecto en django y el Dockerfile a la cuenta y se crea un nuevo auto-build.

* Este autobuild se llamará inf323-utfsm-grupo02 y se escoge visión pública siguiendo la documentación, luego, aquí se automatizará todo el proceso de ejecución del Dockerfile.

### Configurando Jenkins

* Se debe realizar una nueva tarea, la cual se decidió llamar django-jenkins.

* Siguiendo los pasos del tutorial de katacoda, se asigna como label a docker-agent.

* Se referencia al código fuente a través de Git, poniendo la URL: https://github.com/cardasiano94/inf323-utfsm-grupo02/ y las credenciales correspondientes para obtener permisos de pull y push.

* De la misma forma que dice el tutorial, se agregan los comandos de ejecución, los cuales son:

'''
docker build -t grupo02docker/inf323-utfsm-grupo02:${BUILD_NUMBER} .
docker tag grupo02docker/inf323-utfsm-grupo02:${BUILD_NUMBER} grupo02docker/inf323-utfsm-grupo02:latest
docker images
'''



## Issue 26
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