## Issue 17

Descargamos los archivos para *tls* que están en el moodle y copiamos los archivos a la maquina:
**scp fullchain.pem privkey.pem root@204.87.169.120:/etc/nginx**

Luego de eso movemos los archivos a las carpetas correspondientes:
* /etc/pki/tls/certs/fullchain.pem;
* /etc/pki/tls/private/private.key

Luego editamos el archivo de configuración **/etc/nginx/sites-enabled/grupo02.mosorio.me.conf** y agregamos la configuración Mozilla SSL Configuration Generator moderna y cambiamos las rutas del certificado y llave privada.
Para el ssl_trusted_certificate usamos también el certificado fullchain.pem

## Issue 10

### Instalación de PHP

* Para poder utilizar los repositorios ius, debemos instalarlos, para eso se debe ejecutar el comando _yum install https://centos7.iuscommunity.org/ius-release.rpm_, el cual corresponde al repositorio indicado para el SO del servidor.  De manera alternativa se pueden ejecutar los comandos _wget https://centos7.iuscommunity.org/ius-release.rpm_ seguiro de _sudo rpm ius-release*.rpm_.

* Una vez instalado este repositorio toca instalar PHP, para eso se utilizo el comando _yum search php_ para poder ver cuales son los paquetes adecuados para la instalación de PHP.

* Para instalar PHP en nginx se decidió instalar los paquetes *php70u*, *php70u-mysqlnd*, *php70u-fpm-nginx*, *php70u-json*. Para hacerlo basta con anteponer un _yum install_ antes de cada uno de estos paquetes.

### Explicación de términos:

* Un TCP socket es básicamente una dirección IP más un puerto, que representan un punto para recibir datos desde otro proceso, mientras que un Unix socket es un archivo de texto dentro del servidor que a través de permisos puede permitir la comunicación entre procesos. La gran diferencia entre estos 2 es que uno, al ser un archivo, sólo puede interactuar con otros procesos dentro del mismo servidor, lo cuál lo hace más seguro, además de ser más rápido.

* Un usuario es cualquier persona que interactue con el equipo (o SO), mientras que un grupo es un conjunto de usuarios. Ambos términos se usan al momento de manejar permisos de los archivos dentro de la máquina, pudiéndose cambiar los permisos de lectura, escritura y ejecución para el usuario dueño de cierto archivo y el grupo dueño.

* _pm.max_children_ es la cantidad de procesos que el proceso maestro de php puede crear para manejar las consultas a php-fpm. _pm.start_servers_ es la cantidad de procesos que creara php-fpm al iniciar el servicio. _pm.min_spare_servers_ permite determinar la cantidad mínima de procesos a crear al momento de manejar consultas para que se mantengan "en espera" (no usados). Por último, _pm.max_spare_servers_ define la cantidad deseable de procesos a crear al momento de tratar consultas para que se mantengan "en espera".
Para definir algunos valores, primeramente _pm.max_children_ se puede calcular estimando la cantidad de memoria disponible para php. En el caso de nuestra máquina se tiene un total de 650MB disponibles aproximadamente (sin el proceso para ver la memoria utilizada y con nginx corriendo), luego se estima la cantidad de memoria usada por cada proceso de php-fpm y se divide por la memoria disponible para obtener un "máximo" de procesos hijos que puede tener. Para _pm.start_servers_ se debe considerar cuantas consultas se harán una vez se inicie el proceso para tomar en cuenta cuantos se crearán, considerando que no debe superar la cantidad de procesos máximos que puede tener. Para los procesos spare se debe tener en cuenta el flujo de consultas que habrá.

* slowlog es una herramienta de mysql que permite debuggear o capturar queries lentas de esta manera podemos determinar que funciones se demoran más que el tiempo especificado. Los casos en los que lo ocuparía sería para queries que requieran obtener grandes cantidades de datos como, por ejemplo el obtener todos los productos tecnológicos.

## Issue 11

* Una vez instalado PHP, se deben configurar los server blocks de forma que estos puedan leer y manejar archivos php. Primeramente, para eso, las siguientes líneas de código fueron agregadas al serverblock que escucha en el puerto HTTPS, en el archivo */etc/nginx/sites-available/grupo02.mosorio.me.conf*:

`root /srv/www/opencart/`

```
location ~/.php$ {
   fastcgi_pass 127.0.0.1:9000;
   fastcgi_index index.php;
   fastcgi_param SCRIPT_FILENAME /srv/www/opencart$fastcgi_script_name;
   include fastcgi_params;
}
```

* Este último bloque de código permite a los serverblock reconocer a los archivos PHP y los puede manejar gracias a _FastCGI_, siendo la línea que define a _fastcgi_param_ la que asigna DocumentRoot de la página.

* Considerando que se escuchará al puerto TCP 127.0.0.1:9000 se debe entonces modificar el archivo que configura los pools de procesos de php-fpm, para eso, se debe primeramente editar dentro de nginx el archivo */etc/nginx/default.d/php-fpm.conf* para, editando que el puerto a escuchar sea 127.0.0.1:9000, comentando la línea con el socket unix.

* Ahora se debe modificar el archivo */etc/php-fpm.d/www.conf*, dentro de este se debe modificar la línea que contiene el socket TCP a escuchar para que coincida con el que se puso en el serverblock de Nginx, también se debe descomentar la línea que contiene al usuario y grupo que podrán realizar la interacción con php-fpm, en este caso es _nginx_, por lo que se descomenta la línea `listen.acl_users = nginx`.

* Una vez configurado el serverblock, se deben modificar los permisos de la carpeta que contiene el servidor de forma que nginx pueda leer y mostrar estas carpetas cuando algún usuario la pida. Para eso, seguimos lo dicho por http://nginxlibrary.com/403-forbidden-error/, en donde dice que debemos configurar los permisos de los directorios a 755 y los permisos del directorio que contiene directamente los php a 644, cambiando su dueño a nginx. Para todo esto basta con realizar los comandos en la carpeta raíz: `chmod -R 755 /srv/`, `chown -R nginx:nginx /srv/www/opencart`, `chmod -R 644 /srv/www/opencart/`.

* Por último, al ejecutar el comando `sealert -a /var/log/audit/audit.log`, se puede ver que selinux no permite que nginx pueda utilizar las carpetas php y recomienda diversas soluciones. Se escoge la opción con más confiabilidad, la cuál es: `/sbin/restorecon/ -v /srv/www/opencart/index.php`. Esta misma acción se repite para los otros php.

## Issue 12

### Instalación de Percona Server

* Siguiendo la documentación, para instalación de Percona se instalan primeramente los repositorios asociados a Percona, utilizando el comando: `yum install http://www.percona.com/downloads/percona-release/redhat/0.1-4/percona-release-0.1-4.noarch.rpm`

* Luego se realiza la instalación de la última versión de Percona: `yum install Percona-Server-server-57`

### Creación de base de datos y usuario para OpenCart

* Una vez instalado Percona server, se deben crear tanto la base de datos como el usuario asociado a OpenCar. Para esto, primeramente se inician los servicios de _MySQL_ con `systemctl start mysql.service`.

* Luego se debe ingresar a la consola de _MySQL_, para eso uno se debe logear con algún usuario y clave. Por la forma en que se instaló Percona, un usuario y clave ya se crearon de manera automática, para poder encontrar la clave que se autogeneró, se tiene que revisar el log de _MySQL_ en el directorio `sudo grep 'temporary password' /var/log/mysqld.log` (Fuente: https://dev.mysql.com/doc/refman/5.7/en/linux-installation-yum-repo.html), luego le cambiamos la contraseña utilizando el comando `ALTER USER 'root'@'localhost' IDENTIFIED BY 'Bol@1234';`.

* Una vez dentro de la consola de _MySQL_, se debe crear una nueva base de datos, para eso ejecutamos el comando `CREATE DATABASE opencart;`. (Fuente: https://dev.mysql.com/doc/refman/5.7/en/creating-database.html).

* Por último se debe crear un nuevo usuario que sea el dueño de esta base de datos (aparte de root), para eso, primeramente se crea el usuario con el comando `CREATE USER 'opencartadmin'@'localhost' IDENTIFIED BY 'Hol@1234';`. Luego se le dan todos los privilegios dentro de la base de datos de opencart con la línea: `GRANT ALL PRIVILEGES ON opencart.* TO 'opencartadmin'@'localhost';` (Fuente: https://www.digitalocean.com/community/tutorials/how-to-create-a-new-user-and-grant-permissions-in-mysql).

## Issue 13

* Siguiendo las instrucciones dadas en el repositorio de OpenCart, se utilizó wget para obtener el repositorio de GitHub, se movió el directorio *upload* a la dirección `/srv/www/` y se renombró los archivos mencionados en la guía de instalación.

* Respecto a los permisos, se reviso con el comando `ll -l` cada uno de los directorios mencionados y para asegurarse que tuvieran permisos de escritura las carpetas, bastaba con cambiar de dueño a estas carpetas, para eso, se utiliza el comando `chown nginx:nginx /directorio/` en todas las carpetas seleccionadas.

* Se realiza el comando `sealert -a /var/log/audit/audit.log` y se encuentran los mismos errores que ocurrieron hace 2 issues. Por lo que se realizan los comandos recomendados: `/sbin/restorecon -a /srv/www/opencart/...`. Para ahorrarse la enorme cantidad de archivos, se agrega -R al comando para hacerlo en todos los subdirectorios.

* Nuevamente se realiza el mismo comando y muestra errores similares para las carpetas *logs* y *session* dentro de `/srv/www/opencart/system/storage/`, por lo que se ejecutan los comandos recomendados:

``` 
semanage fcontext -a -t httpd_sys_rw_content_t 'session (o logs)'
restorecon -v 'session (o logs)' 
```

Sin embargo, al realizar los comandos, reiniciar los logs de selinux e intentar reproducir el caso de uso que arrojo el error, vuelve a aparecer el mismo error, por lo que se realiza el segundo comando recomendado por *sealert*, el cual es `setsebool -P http_unified 1`.

* Se reinicia el servicio de auditd, se vuelven a hacer los casos de uso para revisar si aún persiste el error y este ya no se encuentra.

* Una vez solucionados los problemas dados por sealert, se siguen los pasos de instalación, nos aseguramos de que todos los paquetes requeridos fueran instalados (en nuestro caso falto *php70u-gd*). Luego se procede a agregar los datos de la base de datos de MySQL que se creó: 'opencartadmin' con su clave asociada y la base de datos llamada opencart.

* Una vez finalizada la instalación basta con eliminar la carpeta *install* y Opencart será de manera correcta instalado.

## Issue 16
Dentro de el archivo de configuración de nginx localizado en */etc/nginx/nginx.conf*, editamos los parámetros de *worker_processes* como 1 debido a que es la cantidad de CPU cores disponibles (obtenidos con el comando **grep processor /proc/cpuinfo | wc -l**) y de *worker_connections* como 1024, ya que es el limite de nuestro core (obtenido con el comando **ulimit -n**).

Agregamos en la sección de http la linea *server_tokens off;* para indicar que queremos deshabilitar el mostrar la versión de nginx cuando ocurra un error.

Por último, dentro del archivo *nginx.conf* se encuentran las variables error_log a la cual le asignamos **/var/log/nginx/error.log warn;** y access_log con el valor **/var/log/nginx/access.log  main;** para indicar donde se guardaran los log.

## Issue 14

### Instalación de ansible

* Primero configuramos la nueva maquina para que acepte conexiones por ssh de la maquina pública, luego instalamos ansible con el comando **yum install ansible** y configuramos el archivo hosts con el comando  **nano /etc/ansible/hosts** y agregamos:

``` 
[maquina_privada]
privada ansible_ssh_host=10.10.15.195
``` 

### Creación de Ansible Playbooks

* Se decidió crear 3 archivos, llamados *nginx.yml*, *php-fpm.yml* y *serverblocks.yml*. Estos se encargarán de instalar nginx, php-fpm y crear los serverblocks junto a configurar nginx para que los incluya y agregar los certificados.

* El primer ansible: nginx.yml, se le agregó el siguiente contenido:

```
---
- hosts: all
  become: true
  vars:
    nginx_repo_path: /etc/yum.repos.d/nginx.repo
  tasks:
    - name: Creacion archivo de configuración de repositorios Nginx
      file: path={{ nginx_repo_path }} state=touch owner=root group=root

    - name: Crear archivo nginx.repo y agregarle la configuración de los repositorios
      template: src=repo_nginx.tpl dest={{ nginx_repo_path }}

    - name: Instalación de nginx
      yum: name=nginx state=latest

    - name: Iniciar y mantener iniciado nginx al rebootear
      command: "{{ item }}"
      with_items:
         - systemctl start nginx
         - systemctl enable nginx
```

* Al segundo ansible php-fpm.yml se le agregó el siguiente código:

```

---
- hosts: all
  become: true
  vars:
    ius_repo_url: https://centos7.iuscommunity.org/ius-release.rpm
  tasks:
    - name: Instalación del repositorio ius
      yum: name={{ ius_repo_url }}

    - name: Instalación de php
      yum: name={{ item }} state=latest
      with_items:
         - php70u
         - php70u-mysqlnd
         - php70u-fpm-nginx
         - php70u-json
      #notify: iniciar php-fpm

    - name: Inicio del servicio y autoinicio al booteo
      command: "{{ item }}"
      with_items:
         - systemctl start php-fpm
         - systemctl enable php-fpm

```

* En serverblocks.yml se agregaron las siguientes líneas:

```
---
- hosts: all
  become: true
  vars:
    html_root: /srv/www/test/grupo02.mosorio.me/html
    nginxowner_path: /srv/www/test
    nginx_root: /etc/nginx/
    cert_root: /etc/pki/tls/certs/
    key_root: /etc/pki/tls/private/
    conf_file: grupo02.mosorio.me.conf
  tasks:
    - name: Crear el archivo html
      file: path={{ html_root }} state=directory force=yes owner=root group=root

    - name: Cambiar el dueño desde test hacia abajo
      file: path={{ nginxowner_path }} owner=nginx group=nginx recurse=yes

    - name: Creacion de pagina test de html
      template: src=index.html dest={{ html_root }} force=no

    - debug: msg={{nginx_root}}sites-available

    - name: Crear las carpetas sites-available y enable
      file: path={{ nginx_root }}{{ item }} state=directory owner=root group=root
      with_items:
         - sites-available
         - sites-enabled

    - name: Modificar el archivo nginx.conf para agregar sites-enabled
      template: src=nginxconf.tpl dest={{nginx_root}}nginx.conf

    - name: Agregar los certificados a la máquina
      template: src={{ item.nombre }} dest={{ item.destino }} force=no
      with_items:
         - { nombre: 'fullchain.pem', destino: "{{cert_root}}" }
         - { nombre: 'private.key', destino: "{{key_root}}" }
         - { nombre: "{{conf_file}}", destino: "{{nginx_root}}sites-available" }

    - name: Copiar en sites-enabled la configuración
      command: ln -s "{{nginx_root}}sites-available/{{conf_file}}" "{{nginx_root}}sites-enabled/{{conf_file}}"
```

Para la mayoría de los tasks se utilizaron templates, estos mismos se encuentran dentro de la misma carpeta donde están los Playbooks, los cuales se encuentran en `/etc/ansible/ansible-playbooks/`


## Issue 15
Creamos el archivo **my.cnf** dentro del directorio */etc/my.cnf.d/* y agregamos la configuración:
```
[mysqld]
user            = mysql
pid-file        = /var/run/mysqld/mysqld.pid
socket          = /var/run/mysqld/mysqld.sock
port            = 3306
basedir         = /usr
datadir         = /var/lib/mysql
tmpdir          = /tmp
language        = /usr/share/mysql/English
bind-address    = 10.10.15.202
# skip-networking

``` 
Ejecutamos el siguiente comando para conectar master a slave:
```
GRANT REPLICATION SLAVE ON *.*  TO 'rep'@'10.10.15.195' IDENTIFIED BY 'Uh6hVtya7ytpvCHeWZ2X!';
```
Luego ejecutamos `/sbin/iptables -A INPUT -i eth0 -p tcp --destination-port 3306 -j ACCEPT` para aceptar las conexiones desde el slave y ejecutamos el comando `firewall-cmd --zone=work --add-service=mysql` para agregar al firewall la conexión por ip privada