## Issue 28
Primero que nada se configura el archivo ``requirements.txt`` dejandolo con los valores:
```
Django==1.11.4
django-crispy-forms==1.6.1
gunicorn==19.7.1
olefile==0.44
Pillow==4.2.1
psycopg2==2.7.3
pytz==2017.2
uWSGI==2.0.15
django-storages==1.5.1
boto3==1.4.1
awscli
```

Luego al archivo ``production.py`` se le agrega ``storages`` en la parte de ``INSTALED APPS``obteniendo:
```
INSTALLED_APPS = [
    'django.contrib.admin',
    'django.contrib.auth',
    'django.contrib.contenttypes',
    'django.contrib.sessions',
    'django.contrib.messages',
    'django.contrib.staticfiles',
    'storages',
]
```

A continuación se agrega la configuración de Amazon S3 al mismo archivo:
```
S3_USE_SIGV4 = True
AWS_STORAGE_BUCKET_NAME = 'grupo02.mosorio.me'
AWS_ACCESS_KEY_ID = os.environ.get('AWS_ACCESS_KEY_ID', '') 
AWS_SECRET_ACCESS_KEY = os.environ.get('AWS_SECRET_ACCESS_KEY', '')
AWS_DEFAULT_REGION = 'us-east-1'
AWS_S3_SIGNATURE_VERSION = 's3v4'
AWS_S3_CUSTOM_DOMAIN = '%s.s3.amazonaws.com' % AWS_STORAGE_BUCKET_NAME
AWS_LOCATION = 'static'
AWS_S3_SECURE_URLS = False
STATIC_ROOT = os.path.join(BASE_DIR, 'static')
STATICFILES_DIRS = []
STATICFILES_STORAGE = 'storages.backends.s3boto3.S3Boto3Storage'
STATIC_URL = "https://%s/%s/" % (AWS_S3_CUSTOM_DOMAIN, AWS_LOCATION)
AWS_S3_OBJECT_PARAMETERS = {
    'CacheControl': 'max-age=86400',
}
```
Como se puede notar las variables ``AWS_ACCESS_KEY_ID `` y ``AWS_SECRET_ACCESS_KEY`` están almacenadas en variables de entorno. Estas variables se definen en el archivo ``.env_vars``, el uso de estas variables esta definido en el archivo ``docker-compose-master.yml`` de la siguiente manera:
```
    env_file:
      - .env_vars
```

Una vez configurados todos estos archivos, se procede a generar la imágen y contenedor Docker de Django con el siguiente comando:

```
docker-compose -f docker-compose-master.yml up --build -d
```

Luego para realizar el collect static se debe realizar la siguiente función en base al contenedor generado:

```
docker exec -ti inf323utfsmgrupo02_app_1 /venv/bin/python manage.py collectstatic
```

en donde inf323utfsmgrupo02_app_1 corresponde al nombre del contenedor generado por el comando anterior.

## Issue 29

1. Primeramente, para poder crear el contenedor de django dentro de la máquina secundaria, se debe instalar Docker en dicha máquina. Para eso, se instalará _yum-utils_ y _git_ con el comando `yum install yum-utils git` para poder agregar los repositorios de Docker, luego se agregan dichos repositorios y se instala docker con los siguientes comandos:

```
yum-config-manager --add-repo https://download.docker.com/linux/centos/docker-ce.repo
yum install docker-ce
```

2. Una vez instalado Docker, se debe configurar en esta máquina también el driver de almacenamiento, para eso se va a editar el archivo `/etc/docker/daemon.json` y se agrega el driver de almacenamiento _devicemapper_, puesto que el propósito por el que se usará docker en esta máquina será similar al de la otra.

```
{
  "storage-driver":"devicemapper"
}
```

3. Se inicia el servicio y se habilita para que inicie durante booteo:

```
systemctl start docker
systemctl enable docker
```

Para luego poder comprobar que docker funciona y tiene el driver asignado ejecutando: `docker info`

3. Una vez instalado Docker, se debe hacer lo mismo con _Docker-compose_. Para eso se ejecutan los siguientes comandos dados en la documentación oficial:

```
sudo curl -L https://github.com/docker/compose/releases/download/1.18.0/docker-compose-`uname -s`-`uname -m` -o /usr/local/bin/docker-compose
sudo chmod +x /usr/local/bin/docker-compose
```

para luego comprobar que se instaló correctamente con el comando `docker-compose --version`

4. El siguiente requerimiento para poder levantar el contenedor con django es obtener el repositorio con el Dockerfile, el proyecto de django y el resto de archivos necesarios. Para eso se utiliza `git clone https://github.com/cardasiano94/inf323-utfsm-grupo02.git`

5. Como se debe utilizar una única base de datos (La base de datos de postgres en master), se debe tener un host distinto en la máquina esclavo, de forma que se tendrá que tener una variable de entorno distinta y por ende se tendrán archivos _.yml_ distintos para cada máquina. Para la máquina maestra se tendrá un archivo llamado `docker-compose-master.yml`, el cual tendrá el siguiente contenido:

```
version: '2'

services:
  db:
    environment:
      POSTGRES_DB: postgres_db
      POSTGRES_USER: postgres_admin
      POSTGRES_PASSWORD: Bola1
    restart: always
    image: postgres:9.6
    expose:
      - "5432"
  app:
    build:
      context: .
    env_file:
      - .env_vars
    environment:
      DJANGO_MANAGEPY_MIGRATE: "on"
    links:
      - db:db
    ports:
      - "8000:8000"
```

y un YML para la máquina esclava:

```
version: '2'

services:
  app:
    build:
      context: .
    env_file:
      - ./.env_vars
    environment:
      DJANGO_MANAGEPY_MIGRATE: "on"
    ports:
      - "8000:8000"
```

La diferencia es debido a que dentro de la máquina esclava no se necesita el contenedor de la base de datos y una diferencia en `.env_vars`, donde `.env_vars` cambia la variable de entorno a la IP de la máquina maestra que posee la base de datos.

6. Una vez listos los _.yml_, el Dockerfile y el repositorio clonado dentro de la máquina esclava, se procede a realizar la imágen y contenedor utilizando un comando similar al caso anterior:

```
docker-compose -f docker-compose-slave.yml up --build -d
```

7. Una vez creada la imágen y contenedor, se procede a realizar el collectstatic de la misma forma que se hice en la otra máquina:

```
docker exec -ti inf323utfsmgrupo02_app_1 /venv/bin/python manage.py collectstatic
```

8. Luego para crear el superusuario se debe realizar una migración, para eso se debe realizar el siguiente commando:

```
docker exec -ti inf323utfsmgrupo02_app_1 /venv/bin/python manage.py migrate
```

Después se debe ejecutar el comando normal para crear el superusuario:

```
docker exec -ti inf323utfsmgrupo02_app_1 /venv/bin/python manage.py createsuperuser
```


## Issue 30
### Métodos de balanceo
#### Round‑Robin
El método round-robin es uno de los métodos más simples de balanceo de carga, éste lleva las request de los clientes a cada servidor en turno en la lista de servidores en el grupo (una vez llegue al último vuelve a partir por el primero).

#### Least Connections
El método de balanceo de carga Least Connections es el método por defecto, ya que, en el mayor de los casos entrega el mejor rendimiento. Este método se encarga de seleccionar el servicio con la menor cantidad de conexiones activas. Considera las conexiones en espera como pertenecientes al servicio, de esta manera, no se abren nuevas conexiones para esos servicios.

#### Hash
Este método de balanceo se basa en hashear cierta información provista por el cliente y el servicio como la URL, el dominio, la IP de destino, la IP fuente, etc. El servidor que atiende es el que logre el mayor valor hash.

#### IP Hash 
Este método de balanceo de carga usa un algoritmo que toma la dirección IP de inicio y destino del cliente y servidor, y las combina para generar una llave hash. Esta llave se utiliza para asignar al cliente a un servidor en particular. Como la llave se puede regenerar en caso de que la sesión termine el método puede asegurar que la request del cliente sea dirigida al mismo servidor que estaba utilizando previamente. Ésto es particularmente útil cuando se desea que el cliente se pueda conectar a una sesión que siga activa después de una desconexión.

*El método elegido fue IP Hash según las distintas fuentes investigadas, para esto nos vamos al archivo /etc/nginx/sites-available/django_uwsgi.conf donde se modifica la parte que dice upstream django quedando:

```
upstream django{
    ip_hash;
    server 127.0.0.1:8000;
    server 10.10.15.195:8000;
}
```

Luego hacemos systemctl restart nginx, para que los cambios surtan efecto.

* Para comprobar que el balanceo de cargas funciona, ejecutamos `docker-compose -f docker-compose-master.yml/docker-compose-slave.yml up` en cada máquina con su respectivo _.yml_ dentro de los directorios `/home/administrador/inf323-utfsm-grupo02/` y `/home/inf323-utfsm-grupo02` en la máquina pública y privada respectivamente.

* Se escogió Round Robin para poder comprobar que el balanceo de cargas funciona, puesto que de esta forma es más fácil de ver en los logs que las consultas se redirijan adecuadamente, para escoger Round-Robin, bastaba con no especificar el algoritmo de balanceo.