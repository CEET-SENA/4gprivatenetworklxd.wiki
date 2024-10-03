<table style="border-collapse: collapse; border: none;">
  <tr style="border-collapse: collapse; border: none;">
    <td style="border-collapse: collapse; border: none;">
      <a href="http://www.openairinterface.org/">
         <img src="https://github.com/CEET-SENA/spectrumanalyzer/assets/172843591/c4225b60-514d-483d-aec1-66559bcf4329" alt="" border=3 height=50 width=120>
         </img>
      </a>
    </td>
    <td style="border-collapse: collapse; border: none; vertical-align: center;">
      <b><font size = "5">Instalacion red 4G 5G privada en LXD</font></b>
    </td>
  </tr>
</table>

# Author
**Luis Felipe Ariza Vesga** (larizav@sena.edu.co)
# Descripción
Esa espacio esta dedicado a explicar la instalacion del software necesario para la implementacion de la red celular 4g privada utilizando LXD. Esta herramienta soporta ambas cosas, conectividad a traves de red local mediante la creacion de un bridge y la conectividad por USB.
El usuario por defecto es root, por tal motivo no es necesario utilizar sudo en la ejecucion de comandos porque ya el usuario tiene los permisos para realizar todas las acciones de un administrador de Ubuntu.

## Instalacion de LXD
Para la instlacion de LXD debemos ejecutar los siguiente comandos:

```shell
snap install lxd
```
## Correr LXD
```shell
lxd init
```
## Instalar el sistema operativo
```shell
lxc launch ubuntu:22.04 ubuntu-container --vm
```
## Ejecutar el sistema operativo ubuntu
```shell
lxc exec ubuntu-vm -- bash

```
## Revisar las redes que utiliza LXD

## Revisar los volumenes 

## Revisar las imagenes
```shell
lxc image list
```