Welcome to the inf323-utfsm-grupo02 wiki!

# Laboratorio 1

## Issue 4:
Primero se agregaron las llaves ssh de ambos integrantes a la maquina.
Luego se activo el servidor OpenSSH con el comando **systemctl enable sshd.service**, luego configuramos **/etc/systemd/system/sshd.service.d/local.conf**. Por último se modificó el archivo **/etc/ssh/sshd_config**, para eliminar el acceso por password. 

## Issue 5:


## Issue 3:
Se ingreso al archivo **epel.repo** y se cambio el **baseurl** por **http://ftp.inf.utfsm.cl/epel/7Server/x86_64/**
Luego se corrio el comando **yum update** para actualizar.

## Issue 1:
