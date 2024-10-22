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
## Actualizar la version de LXD
```shell
sudo snap refresh lxd --channel=latest/stable
```
## Correr LXD
```shell
lxd init
```
## Asignar Memoria RAM, numero de procesadores y disco duro para evitar problemas de compilacion
```shell
lxc profile set default limits.cpu=6 limits.memory=8GB
lxc config device override ubuntu-vm root size=200GiB
```
## Instalar el sistema operativo Ubuntu 22.04
```shell
lxc launch ubuntu:22.04 ubuntu-vm --vm
```
## Ejecutar el sistema operativo ubuntu
```shell
lxc exec ubuntu-vm -- bash
```
## Configurar el bridge en el host
```shell
nano /etc/netplan/99_config.yaml
```

```shell                                                                                   
network:
  version: 2
  renderer: networkd
  ethernets:
    eno2:
      dhcp4: no
      addresses:
        - 192.168.23.219/24
      gateway4: 192.168.23.1
  bridges:
    lxdbr0:
      dhcp4: yes
      interfaces:
        - eno2
```
```shell
sudo netplan apply
```
```shell
lfarizav@aio1:~$ ifconfig
wlo1: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.23.54  netmask 255.255.255.0  broadcast 192.168.23.255
        inet6 fe80::7aec:a387:84fb:113d  prefixlen 64  scopeid 0x20<link>
        ether b4:6b:fc:da:bb:4b  txqueuelen 1000  (Ethernet)
        RX packets 10993  bytes 6856633 (6.8 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 7974  bytes 2499476 (2.4 MB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
eno2: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.23.219  netmask 255.255.255.0  broadcast 192.168.23.255
        ether d8:9e:f3:8f:78:31  txqueuelen 1000  (Ethernet)
        RX packets 3719  bytes 1215101 (1.2 MB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 2516  bytes 260903 (260.9 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
        device interrupt 20  memory 0xd1300000-d1320000  
lxdbr0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.23.165  netmask 255.255.255.0  broadcast 192.168.23.255
        inet6 fd42:a130:e548:e45:216:3eff:fe4b:540a  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::216:3eff:fe4b:540a  prefixlen 64  scopeid 0x20<link>
        ether 00:16:3e:4b:54:0a  txqueuelen 1000  (Ethernet)
        RX packets 2251  bytes 768388 (768.3 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 1011  bytes 92360 (92.3 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```

## Configurar red en la maquina virtual
```shell
lxc exec ubuntu-vm -- bash
nano /etc/netplan/99_config.yaml
```
```shell
network:
  version: 2
  renderer: networkd
  ethernets:
    enp5s0:
      addresses:
        - 192.168.23.20/24
      routes:
        - to: default
          via: 192.168.23.1
      nameservers:
          addresses: [8.8.8.8, 8.8.4.4]
```
```shell
sudo netplan apply
```
En este punto nuestra maquina virtual asigno la IP 192.168.23.20 y puede comunicarse con la red del host y tiene acceso a internet
## Validar que la maquina virtual tiene ip y accede a internet
```shell
root@ubuntu-vm:~# ifconfig
docker0: flags=4099<UP,BROADCAST,MULTICAST>  mtu 1500
        inet 172.17.0.1  netmask 255.255.0.0  broadcast 172.17.255.255
        ether 02:42:ac:53:8e:00  txqueuelen 0  (Ethernet)
        RX packets 0  bytes 0 (0.0 B)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 0  bytes 0 (0.0 B)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

enp5s0: flags=4163<UP,BROADCAST,RUNNING,MULTICAST>  mtu 1500
        inet 192.168.23.20  netmask 255.255.255.0  broadcast 192.168.23.255
        inet6 fd42:a130:e548:e45:216:3eff:feb3:37de  prefixlen 64  scopeid 0x0<global>
        inet6 fe80::216:3eff:feb3:37de  prefixlen 64  scopeid 0x20<link>
        ether 00:16:3e:b3:37:de  txqueuelen 1000  (Ethernet)
        RX packets 951  bytes 91673 (91.6 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 253  bytes 17840 (17.8 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0

lo: flags=73<UP,LOOPBACK,RUNNING>  mtu 65536
        inet 127.0.0.1  netmask 255.0.0.0
        inet6 ::1  prefixlen 128  scopeid 0x10<host>
        loop  txqueuelen 1000  (Local Loopback)
        RX packets 133  bytes 10674 (10.6 KB)
        RX errors 0  dropped 0  overruns 0  frame 0
        TX packets 133  bytes 10674 (10.6 KB)
        TX errors 0  dropped 0 overruns 0  carrier 0  collisions 0
```
```shell
root@ubuntu-vm:~# ping google.com
PING google.com (172.217.172.14) 56(84) bytes of data.
64 bytes from bog02s09-in-f14.1e100.net (172.217.172.14): icmp_seq=1 ttl=118 time=4.01 ms
64 bytes from bog02s09-in-f14.1e100.net (172.217.172.14): icmp_seq=2 ttl=118 time=4.52 ms
64 bytes from bog02s09-in-f14.1e100.net (172.217.172.14): icmp_seq=3 ttl=118 time=4.00 ms
root@ubuntu-vm:~# route -n
Kernel IP routing table
Destination     Gateway         Genmask         Flags Metric Ref    Use Iface
0.0.0.0         192.168.23.1    0.0.0.0         UG    0      0        0 enp5s0
0.0.0.0         192.168.23.1    0.0.0.0         UG    100    0        0 enp5s0
172.17.0.0      0.0.0.0         255.255.0.0     U     0      0        0 docker0
192.168.23.0    0.0.0.0         255.255.255.0   U     0      0        0 enp5s0
192.168.23.1    0.0.0.0         255.255.255.255 UH    100    0        0 enp5s0

```
## Revisar las redes que utiliza LXD

## Revisar los volumenes 

## Revisar las imagenes
```shell
lxc image list
```
## Ampliar la dimension del disco duro del LXD dentro del host

```shell
df -lh
root@ubuntu-vm:~# df -lh
Filesystem      Size  Used Avail Use% Mounted on
/dev/root       9.6G  9.2G  323M  97% /
tmpfs           488M     0  488M   0% /dev/shm
tmpfs           196M  620K  195M   1% /run
tmpfs           5.0M     0  5.0M   0% /run/lock
tmpfs            50M   12M   39M  24% /run/lxd_agent
/dev/sda15      105M  6.1M   99M   6% /boot/efi
```
```shell
lxc config device override ubuntu-vm root size=200GiB
```
## Habilitar ip estatica asignada desde el router al cual se conecta el host
Para habilitar una IP estatica en nuestra maquina virtual, debemos ingresar a ella utilizando el comando lxc exec ubuntu-vm -- bash. Una vez adentro de la maquina virtual, se procede a configurar la Ip a traves de netplan.
```shell
lxc exec ubuntu-vm -- bash
nano /etc/netplan/99_config.yaml
network:
  version: 2
  renderer: networkd
  ethernets:
    enp5s0:
      addresses:
        - 192.168.23.20/24
      routes:
        - to: default
          via: 192.168.23.1
      nameservers:
          addresses: [8.8.8.8, 8.8.4.4]
```
## Habilitar usb en LXD
En el host ejecutar el siguiente comando en el host
```shell
lsusb
Bus 002 Device 005: ID 2500:0020 Ettus Research LLC USRP B210
Bus 002 Device 001: ID 1d6b:0003 Linux Foundation 3.0 root hub
Bus 001 Device 005: ID 0bda:818b Realtek Semiconductor Corp. RTL8192EU 802.11b/g/n WLAN Adapter
Bus 001 Device 003: ID 0d3d:0040 Tangtop Technology Co., Ltd PS/2 Adapter
Bus 001 Device 004: ID 04b3:4010 IBM Corp. XClarity Controller
Bus 001 Device 002: ID 2a4b:0400 EMULEX Corporation Pilot4 Integrated Hub
Bus 001 Device 001: ID 1d6b:0002 Linux Foundation 2.0 root hub

```
Una vez determinamos nuestro usb objetivo, en este caso sera el puerto usb que controla la USRP de Ettus Research ejecutamos el siguiente comando en el host
```shell
lxc config device add ubuntu-vm flashdrive usb vendorid=2500 productid=0020
```
