## Issue 20
Primero instalamos percona xtrabackup con el comando `yum install percona-xtrabackup-24`.
Luego hacemos un backup de nuestra base de datos con el comando `innobackupex --user=root --password=Bol@1234 /etc/backup/`.

Con el comando `innobackupex --user=root --password=Bol@1234 \--apply-log /etc/backup/` le decimos a Percona XtraBackup que se conecte al servidor de la base de datos utilizando el usuario y contraseña y que haga el backup de todos los datos en el.

Copiamos el backup de Master a Slave utilizando el comando `rsync -avpP -e ssh /etc/backup/2017-11-15_16-05-35/ 10.10.15.195:/var/lib/mysql/backup/`, y se le dan permisos en slave a mysql para la carpeta backup `chown mysql:mysql /var/lib/mysql/backup/`
