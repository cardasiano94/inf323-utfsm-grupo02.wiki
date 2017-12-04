## Issue 20
Primero instalamos percona xtrabackup con el comando `yum install percona-xtrabackup-24`.
Luego hacemos un backup de nuestra base de datos con el comando `innobackupex --user=root --password=Bol@1234 /etc/backup/`.

Con el comando `innobackupex --user=root --password=Bol@1234 \--apply-log /etc/backup/` le decimos a Percona XtraBackup que se conecte al servidor de la base de datos utilizando el usuario y contraseña y que haga el backup de todos los datos en el.

Copiamos el backup de Master a Slave utilizando el comando `rsync -avpP -e ssh /etc/backup/2017-11-15_16-05-35/ 10.10.15.195:/var/lib/mysql/backup/`, y se le dan permisos en slave a mysql para la carpeta backup `chown -R mysql:mysql /var/lib/mysql/backup/`


Copiamos el archivo my.cnf localizado en /etc/my.cnf.d/ desde master a slave con el comando rsync -avpP -e ssh /etc/my.cnf.d/my.cnf 10.10.15.195:/etc/my.cnf.d/my.cnf y editamos el server_id desde 1 a 2.
```
Utilizando el siguiente comando asignamos el master
CHANGE MASTER TO MASTER_HOST='10.10.15.202',
    -> MASTER_USER='rep',
    -> MASTER_PASSWORD='Uh6hVtya7ytpvCHeWZ2X!', 
    -> MASTER_LOG_FILE='mysql-bin.000018',
    -> MASTER_LOG_POS=154;
```

Para obtener los valores MASTER_LOG_FILE y MASTER_LOG_POS, en master se agrego al archivo my.cnf la linea log-bin=/var/lib/mysql/log-bin.log y luego el mysql se ejecuto el comando SHOW MASTER STATUS \G.

Luego iniciamos el slave con START SLAVE en la consola mysql de slave. Por último para verificar que todo este en orden utilizamos el comando SHOW SLAVE STATUS \G lo que nos entrega:
```
Slave_IO_State: Waiting for master to send event
                  Master_Host: 10.10.15.202
                  Master_User: rep
                  Master_Port: 3306
                  Connect_Retry: 60
                  Master_Log_File: mysql-bin.000018
                  Read_Master_Log_Pos: 154
                  Relay_Log_File: ip195-relay-bin.000002
                  Relay_Log_Pos: 320
                  Relay_Master_Log_File: mysql-bin.000018
                  Slave_IO_Running: Yes
                  Slave_SQL_Running: Yes
                  ...
                  Seconds_Behind_Master: 0
```

## Issue 18

* Durante la ejecución del wizard, se encuentran una serie de preguntas a responder, algunas de estas incluyen la cantidad de cores dentro del procesador, la cantidad de memoria RAM, si el servidor se ejecuta en un entorno virtual y la versión de MySQL. Para ver estos casos se realizan los siguientes comandos: `cat /proc/cpuinfo` para ver la información del procesador, `cat /proc/meminfo` para ver la información de la memoria RAM,  `virt-what` para ver el entorno virtual en que se monto el sistema operativo del servidor y `mysqld -V` para ver la versión de MySQL.

* Otra pregunta que hace el Wizard es cuantas tablas se tendran en el servidor, para saber la cantidad, se puede ejecutar el siguiente comando dentro de la consola de MySQL:

        ```
        mysql> SELECT IFNULL(table_schema,'Total') "Database",TableCount
            -> FROM (SELECT COUNT(1) TableCount,table_schema
            -> FROM information_schema.tables
            -> WHERE table_schema NOT IN ('information_schema','mysql')
            -> GROUP BY table_schema WITH ROLLUP) A;
        ```

    Este comando nos muestra que tenemos un total de 135 tablas para opencart, por lo que escoger la opción _menor que 1000_ es la más válida.

* Otro valor que se debe definir en el Wizard es el del cache de las tablas, el cual depende de _max_connections_, teniendo que ser un múltiplo de este(Fuente: https://dev.mysql.com/doc/refman/5.7/en/table-cache.html) y de la cantidad de tablas que se han abierto en el servidor, lo cual se puede ver desde la consola de mysql con el comando `SHOW GLOBAL STATUS LIKE 'Opened_tables';`. Ejecutando este comando se puede ver que hay un total de 233 tablas que han sido abiertas, por lo que tener un cache de tablas con un valor igual al de conexiones máximas basta.

Una vez finalizado el Wizard, nos entrega un archivo de texto que representa al archivo de configuración de mysql: `/etc/my.cnf`, eso sí, el lugar apropiado para colocar toda esta configuración corresponde al archivo /etc/percona-server.conf.d/mysqld.cnf`.
El archivo de configuración generado agregó una serie de configuraciones para distintos ámbitos:

* MyISAM: Como se usa InnoDB, la configuración de 

* SAFETY: Define cosas como el tamaño máximo que se puede recibir en un paquete, máxima cantidad de errores de conexión y otras definiciones que se dieron en el wizard en la sección de seguridad, como usar SQL estricto, ignorar el host al que se conecta el usuario y la transformación de SYSDATE() a NOW(). En el archivo generado se puede ver que  un paquete a lo más tendrá 16MB de tamaño, habrá un máximo de 1000000 de errores para el servidor, hay más restricciones a nivel de SQL y se modifico SYSDATE para que sea igual a NOW.

* DATA STORAGE: Donde se almacenaran los datos dentro de MySQL. Por defecto esto viene ya asignado al directorio `/etc/lib/mysql`.

* BINARY LOGGING: Define la configuración necesaria para documentar las consultas que modificaron o pudieron modificar la base de datos del servidor con el propósito principal de replicar dichos cambios a bases de datos esclavas o recuperación de datos. Algunas de las configuraciones incluyen: directorio donde se guardan las consultas, días en que expira dicho log y la cantidad de sincronizaciones que se deben hacer al disco al momento de realizar las consultas del log (Fuente: https://dev.mysql.com/doc/refman/5.7/en/replication-options-binary-log.html). En la configuración generada se da a entender que el log binario esta habilitado, se almacena en `/var/lib/mysql/opencart/mysql-bin` y sólo habrá una sincronización al momento de transferir los datos desde el búffer al disco.

* CACHES AND LIMITS: Todas las configuraciones necesarias respecto a que se debe guardar en caché y define los límites del acceso a los recursos o la cantidad de estos que se usan. 
Algunas características importantes que define esta sección es la cantidad de conexiones que pueden haber al servidor: _max_connections_, lo cual implica que el tener una conexión más que esta conlleve a un error de MySQL (https://dev.mysql.com/doc/refman/5.5/en/too-many-connections.html).
Otro punto importante es el de query_cache: Este define si se guarda alguna consulta del tipo lectura (SELECT) dentro del caché, para luego entregar una respuesta inmediatamente en caso de que se vuelva a repetir la consulta. Como dicha configuración no se mencionó en el Wizard, por defecto viene desactivado dentro de la configuración, tal como se demuestra con los 2 valores: `query_cache_size = 0`y `query_cache_type = 0` (Fuente: https://dev.mysql.com/doc/refman/5.7/en/query-cache.html).
El resto de configuraciones incluyen el tamaño máximo de las tablas temporales y de heap, tamaño del caché de threads (procesos que manejan las conexiones al servidor), límite de archivos abiertos a la vez, entre otros.

* INNODB: Toda la configuración asociada al motor de base de datos utilizado en el caso de nosotros es InnoDB. El Wizard entregó una serie de configuraciones, las cuales incluyen: 

    - innodb_flush_method: Determina el método de pasar los datos desde algún buffer como la memoria RAM o física a la base de datos. El método que salió del Wizard es O_DIRECT, el cual es el método nativo de los sistemas Linux (realmente siendo un flag de la función open() de Linux) para abrir archivos y usa fsync() (nativo de linux) para traspasar los archivos desde el búffer a la base de datos.
    - innodb_log_file_size: Determina el tamaño máximo de un bloque dentro del grupo de logs que se usan para la recuperación de transacciones en caso de alguna falla, usualmente traspasados desde el búffer. En la configuración se dió un valor total de 64MB.
    - innodb_file_per_table: Habilita la opción de almacenar las tablas en su propio archivo .idb, lo cuál permite mayor rendimiento al momento de hacer operaciones como `DROP TABLE` o `TRUNCATE TABLE`, esta opción en la configuración esta habilitada.
    - innodb_flush_log_at_trx_commit: Indicador que controla el equilibrio entre fortalecer las característica de una buena base de datos (ACID) y mejor rendimiento. Un indicador de 1 implica una transferencia del búffer al disco por cada transacción, un indicador de 0 implica una transferecia del búffer al disco por segundo y un indicador de 2 implica escritura del búffer al log file por transacción y transferencia del log file al disco duro por segundo, esta opción esta activada para que las transferencias se hagan por cada transacción
    - innodb_buffer_pool_size: es un valor que indica la cantidad de memoria que será destinada al cache e índices de la base de datos. Este valor es usualmente calculado en base a la cantidad de memoria que no será utilizado dentro del servidor. Este valor da un total de 592MB, el cuál más arriba es mencionado.
    - innodb_log_buffer_size: Determina el tamaño del búffer que escribe en el log file que a su vez escribe en el disco los cambios a la base de datos, este valor no fue especificado en el archivo generado, por lo que tendrá su valor por defecto de 16MB.

(Fuente: https://dev.mysql.com/doc/refman/5.7/en/innodb-parameters.html, https://dev.mysql.com/doc/refman/5.7/en/innodb-parameters.html#sysvar_innodb_flush_log_at_trx_commit).

* LOGGING: Definición del lugar donde se encontrarán los archivos de log para errores de la base de datos. Se puede definir la dirección donde se encontrarán los errores documentados, si se separarán los errores debido a consultas lentas y donde se encontrarán estas.

## Issue 19

* La realización del wizard es bastante similar a la del issue anterior, sólo que hay que marcar la casilla que indica que el servidor será una réplica del servidor maestro, esto conlleva a la inclusión de más opciones de configuración para la replicación de datos.

* Una vez finalizado el wizard, se genera un archivo. De la misma forma que el issue anterior, este debe ir dentro del directorio `/etc/percona-server.conf.d/mysqld.cnf`.

* Las diferencias más notorias que se encuentran dentro del archivo de configuración es la aparición de un nuevo segmento que agrupa las configuraciones de replicación. Dentro de dicho segmento se encuentran los siguientes valores:
 
    - skip-slave-start: Define si los threads se inicializan una vez inicia el servidor, la configuración que se generó indica que estos no se iniciarán hasta que haya una replicación.
    - relay-log: Indica el nombre de donde se pondrá el log que indica los cambios hechos a la base de datos. Por defecto se tendrá en el archivo `/var/lib/mysql/backup/relay-bin`
    - slave-net-timeout: Segundos totales que hay para manetener la conexión entre el servidor maestro y esclavo, una vez pasado este tiempo se considera que la conexión esta rota y se intentará reconectar. En la configuración se dió un límite de 1 minuto.
    - sync-relay-log: Indica la cantidad de eventos que toma para que se sincronice el relay log con el disco.

    (Fuente: https://dev.mysql.com/doc/refman/5.7/en/replication-options-slave.html#option_mysqld_relay-log)

* Además de estos valores dentro del segmento de replicación, no hay otros que sean distintos respecto a la configuración del servidor maestro. En base a esto se puede decir que la definición de las variables que se piden serán las mismas que para la configuración maestro.