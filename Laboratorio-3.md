## Issue 20
Primero instalamos percona xtrabackup con el comando `yum install percona-xtrabackup-24`.
Luego hacemos un backup de nuestra base de datos con el comando `innobackupex --user=root --password=Bol@1234 /etc/backup/`.

Con el comando `innobackupex --user=root --password=Bol@1234 \--apply-log /etc/backup/` le decimos a Percona XtraBackup que se conecte al servidor de la base de datos utilizando el usuario y contraseña y que haga el backup de todos los datos en el.

