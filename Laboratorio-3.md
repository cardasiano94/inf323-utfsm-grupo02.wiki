## Issue 20
Primero instalamos percona xtrabackup con el comando `yum install percona-xtrabackup-24`.
Luego hacemos un backup de nuestra base de datos con el comando `innobackupex --user=root --password=Bol@1234 /etc/backup/`.

Con el comando `innobackupex --user=root --password=Bol@1234 \--apply-log /etc/backup/` le decimos a Percona XtraBackup que se conecte al servidor de la base de datos utilizando el usuario y contraseña y que haga el backup de todos los datos en el.

Copiamos el backup de Master a Slave utilizando el comando `rsync -avpP -e ssh /etc/backup/2017-11-15_16-05-35/ 10.10.15.195:/var/lib/mysql/backup/`, y se le dan permisos en slave a mysql para la carpeta backup `chown mysql:mysql /var/lib/mysql/backup/`

## Issue 18

* Durante la ejecución del wizard, se encuentran una serie de preguntas a responder, algunas de estas incluyen la cantidad de cores dentro del procesador, la cantidad de memoria RAM, si el servidor se ejecuta en un entorno virtual y la versión de MySQL. Para ver estos casos se realizan los siguientes comandos: `cat /proc/cpuinfo` para ver la información del procesador, `cat /proc/meminfo` para ver la información de la memoria RAM,  `virt-what` para ver el entorno virtual en que se monto el sistema operativo del servidor y `mysqld -V` para ver la versión de MySQL.

* 