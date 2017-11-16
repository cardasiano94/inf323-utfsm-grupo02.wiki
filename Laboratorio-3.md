## Issue 20
Primero instalamos percona xtrabackup con el comando `yum install percona-xtrabackup-24`.
Luego hacemos un backup de nuestra base de datos con el comando `innobackupex --user=root --password=Bol@1234 /etc/backup/`.

Con el comando `innobackupex --user=root --password=Bol@1234 \--apply-log /etc/backup/` le decimos a Percona XtraBackup que se conecte al servidor de la base de datos utilizando el usuario y contraseña y que haga el backup de todos los datos en el.

Copiamos el backup de Master a Slave utilizando el comando `rsync -avpP -e ssh /etc/backup/2017-11-15_16-05-35/ 10.10.15.195:/var/lib/mysql/backup/`, y se le dan permisos en slave a mysql para la carpeta backup `chown mysql:mysql /var/lib/mysql/backup/`

## Issue 18

* Durante la ejecución del wizard, se encuentran una serie de preguntas a responder, algunas de estas incluyen la cantidad de cores dentro del procesador, la cantidad de memoria RAM, si el servidor se ejecuta en un entorno virtual y la versión de MySQL. Para ver estos casos se realizan los siguientes comandos: `cat /proc/cpuinfo` para ver la información del procesador, `cat /proc/meminfo` para ver la información de la memoria RAM,  `virt-what` para ver el entorno virtual en que se monto el sistema operativo del servidor y `mysqld -V` para ver la versión de MySQL.

* Otra pregunta que hace el Wizard es cuantas tablas se tendran en el servidor, para saber la cantidad, se puede ejecutar el siguiente comando dentro de la consola de MySQL:

```
mysql> SELECT IFNULL(table_schema,'Total') "Database",TableCount
    -> FROM (SELECT COUNT(1) TableCount,table_schema
    ->       FROM information_schema.tables
    ->       WHERE table_schema NOT IN ('information_schema','mysql')
    ->       GROUP BY table_schema WITH ROLLUP) A;
```

Este comando nos muestra que tenemos un total de 135 tablas para opencart, por lo que escoger la opción _menor que 1000_ es la más válida.

* `innodb_buffer_pool_size` es un valor que indica la cantidad de memoria que será destinada al cache e índices de la base de datos. Este valor es usualmente calculado en base a la cantidad de memoria que no será utilizado dentro del servidor (Fuente: https://dev.mysql.com/doc/refman/5.7/en/innodb-parameters.html#sysvar_innodb_buffer_pool_size).

* `` 