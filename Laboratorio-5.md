## Issue 28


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

4. El siguiente requerimiento para poder levantar el contenedor con django es obtener el repositorio con el Dockerfile, el proyecto de django y el resto de archivos necesarios. Para eso se utiliza `git clone https://github.com/cardasiano94/inf323-utfsm-grupo02.git`

