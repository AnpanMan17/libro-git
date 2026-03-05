# SdC - Practico #0

## Objetivo 1- contar con una instalación individual de Linux disponible
![image](https://hackmd.io/_uploads/HkZEdxUtbl.png)


## Objetivo 2- conocer herramientas de consola básicas
### Laboratorio - Revisión de Linux.
```powershell
anpanman17@Sony-Vaio:~$ ls
Descargas   Escritorio  libmicrohttpd-0.9.76  Plantillas  sonarqube       Vídeos
Documentos  Imágenes    Música                Público     sonarqube-data
anpanman17@Sony-Vaio:~$ ls Escritorio
 ED3-2025   GCS-2025   mi_proyecto  'Old Firefox Data'   PC-2025   SdC-2026   SOI-2025   Varios
anpanman17@Sony-Vaio:~$ ls -l
total 44
drwxr-xr-x  4 anpanman17 anpanman17 4096 mar  4 15:28 Descargas
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Documentos
drwxr-xr-x 10 anpanman17 anpanman17 4096 mar  4 14:47 Escritorio
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Imágenes
drwxr-xr-x  9 anpanman17 anpanman17 4096 sep 24 11:53 libmicrohttpd-0.9.76
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Música
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Plantillas
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Público
drwxrwxr-x  5 anpanman17 anpanman17 4096 oct 19 21:19 sonarqube
drwxrwxr-x  6 anpanman17 anpanman17 4096 oct 19 20:49 sonarqube-data
drwxr-xr-x  2 anpanman17 anpanman17 4096 sep  1  2025 Vídeos
anpanman17@Sony-Vaio:~$ ls -r
Vídeos          sonarqube  Plantillas  libmicrohttpd-0.9.76  Escritorio  Descargas
sonarqube-data  Público    Música      Imágenes              Documentos
anpanman17@Sony-Vaio:~$ ls -lr
total 44
drwxr-xr-x  2 anpanman17 anpanman17 4096 sep  1  2025 Vídeos
drwxrwxr-x  6 anpanman17 anpanman17 4096 oct 19 20:49 sonarqube-data
drwxrwxr-x  5 anpanman17 anpanman17 4096 oct 19 21:19 sonarqube
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Público
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Plantillas
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Música
drwxr-xr-x  9 anpanman17 anpanman17 4096 sep 24 11:53 libmicrohttpd-0.9.76
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Imágenes
drwxr-xr-x 10 anpanman17 anpanman17 4096 mar  4 14:47 Escritorio
drwxr-xr-x  2 anpanman17 anpanman17 4096 ago 10  2025 Documentos
drwxr-xr-x  4 anpanman17 anpanman17 4096 mar  4 15:28 
anpanman17@Sony-Vaio:~$ man ls
anpanman17@Sony-Vaio:~$ ls --help
anpanman17@Sony-Vaio:~$ pwd
/home/anpanman17
anpanman17@Sony-Vaio:~$ cd Documentos/
anpanman17@Sony-Vaio:~/Documentos$ cd /
anpanman17@Sony-Vaio:/$ pwd
/
anpanman17@Sony-Vaio:/$ cd /home/anpanman17/Documentos/
anpanman17@Sony-Vaio:~/Documentos$ cd ..
anpanman17@Sony-Vaio:~$ pwd
/home/anpanman17
anpanman17@Sony-Vaio:~$ cd Documentos/
anpanman17@Sony-Vaio:~/Documentos$ echo "ls .. /Escritorio" > myfile.sh
anpanman17@Sony-Vaio:~/Documentos$ cat myfile.sh
ls .. /Escritorio
anpanman17@Sony-Vaio:~/Documentos$ ./myfile.sh
bash: ./myfile.sh: Permiso denegado
anpanman17@Sony-Vaio:~/Documentos$ ls -l myfile.sh
-rw-rw-r-- 1 anpanman17 anpanman17 18 mar  4 20:38 myfile.sh
anpanman17@Sony-Vaio:~/Documentos$ chmod +x myfile.sh
anpanman17@Sony-Vaio:~/Documentos$ ./myfile.sh
ls: no se puede acceder a '/Escritorio': No existe el archivo o el directorio
..:
Descargas   Escritorio	libmicrohttpd-0.9.76  Plantillas  sonarqube	  Vídeos
Documentos  Imágenes	Música		      Público	  sonarqube-data
anpanman17@Sony-Vaio:~/Documentos$ sudo chown root myfile.sh
[sudo] contraseña para anpanman17:         
anpanman17@Sony-Vaio:~/Documentos$ ls -l
total 4
-rwxrwxr-x 1 root anpanman17 18 mar  4 20:38 myfile.sh
anpanman17@Sony-Vaio:~/Documentos$ mv myfile.sh /home/anpanman17/Escritorio/
anpanman17@Sony-Vaio:~/Documentos$ ls ../Escritorio
 ED3-2025   GCS-2025   mi_proyecto   myfile.sh  'Old Firefox Data'   PC-2025   SdC-2026   SOI-2025   Varios
anpanman17@Sony-Vaio:~/Documentos$ mv ../Escritorio/myfile.sh myfile.sh
anpanman17@Sony-Vaio:~/Documentos$ mv myfile.sh myfile_renamed.sh
anpanman17@Sony-Vaio:~/Documentos$ ls
myfile_renamed.sh
anpanman17@Sony-Vaio:~/Documentos$ cp myfile_renamed.sh myfile_renamed_and_copied.sh
anpanman17@Sony-Vaio:~/Documentos$ ls
myfile_renamed_and_copied.sh  myfile_renamed.sh
anpanman17@Sony-Vaio:~/Documentos$ rm myfile_renamed_and_copied.sh
anpanman17@Sony-Vaio:~/Documentos$ ls
myfile_renamed.sh
anpanman17@Sony-Vaio:~$ echo "¡Linux es impresionante!" > linux.txt
anpanman17@Sony-Vaio:~$ cat linux.txt > linux2.txt
anpanman17@Sony-Vaio:~$ cat linux2.txt
¡Linux es impresionante!
anpanman17@Sony-Vaio:~$ echo "¡AMO Linux!" >> linux2.txt
anpanman17@Sony-Vaio:~$ cat linux2.txt
¡Linux es impresionante!
¡AMO Linux!
anpanman17@Sony-Vaio:~$ echo "¡Linux es PODEROSO!" > linux.txt
anpanman17@Sony-Vaio:~$ cat linux.txt
¡Linux es PODEROSO!
anpanman17@Sony-Vaio:~$ grep anpanman17 /etc/passwd
anpanman17:x:1000:1000:AnpanMan17,,,:/home/anpanman17:/bin/bash
anpanman17@Sony-Vaio:~$ grep root /etc/passwd
root:x:0:0:root:/root:/bin/bash
nm-openvpn:x:112:116:NetworkManager OpenVPN,,,:/var/lib/openvpn/chroot:/usr/sbin/nologin
anpanman17@Sony-Vaio:~$ grep '^root' /etc/passwd
root:x:0:0:root:/root:/bin/bash
anpanman17@Sony-Vaio:~$ grep 'false$' /etc/passwd
dhcpcd:x:100:65534:DHCP Client Daemon,,,:/usr/lib/dhcpcd:/bin/false
tss:x:104:103:TPM software stack,,,:/var/lib/tpm:/bin/false
lightdm:x:113:117:Light Display Manager:/var/lib/lightdm:/bin/false
speech-dispatcher:x:115:29:Speech Dispatcher,,,:/run/speech-dispatcher:/bin/false
hplip:x:118:7:HPLIP system user,,,:/run/hplip:/bin/false
grafana:x:121:126::/usr/share/grafana:/bin/false
anpanman17@Sony-Vaio:~$ grep 'd..m' /etc/passwd
daemon:x:1:1:daemon:/usr/sbin:/usr/sbin/nologin
usbmux:x:103:46:usbmux daemon,,,:/var/lib/usbmux:/usr/sbin/nologin
avahi-autoipd:x:108:111:Avahi autoip daemon,,,:/var/lib/avahi-autoipd:/usr/sbin/nologin
avahi:x:110:112:Avahi mDNS daemon,,,:/run/avahi-daemon:/usr/sbin/nologin
dnsmasq:x:999:65534:dnsmasq:/var/lib/misc:/usr/sbin/nologin
fwupd-refresh:x:988:988:Firmware update daemon:/var/lib/fwupd:/usr/sbin/nologin
colord:x:119:123:colord colour management daemon,,,:/var/lib/colord:/usr/sbin/nologin
prometheus:x:122:127:Prometheus daemon,,,:/var/lib/prometheus:/usr/sbin/nologin
anpanman17@Sony-Vaio:~$ grep '[8-9]' /etc/passwd
mail:x:8:8:mail:/var/mail:/usr/sbin/nologin
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
list:x:38:38:Mailing List Manager:/var/list:/usr/sbin/nologin
irc:x:39:39:ircd:/run/ircd:/usr/sbin/nologin
systemd-network:x:998:998:systemd Network Management:/:/usr/sbin/nologin
systemd-timesync:x:996:996:systemd Time Synchronization:/:/usr/sbin/nologin
systemd-resolve:x:991:991:systemd Resolver:/:/usr/sbin/nologin
polkitd:x:990:990:User for polkitd:/:/usr/sbin/nologin
systemd-coredump:x:989:989:systemd Core Dumper:/:/usr/sbin/nologin
avahi-autoipd:x:108:111:Avahi autoip daemon,,,:/var/lib/avahi-autoipd:/usr/sbin/nologin
kernoops:x:109:65534:Kernel Oops Tracking Daemon,,,:/:/usr/sbin/nologin
dnsmasq:x:999:65534:dnsmasq:/var/lib/misc:/usr/sbin/nologin
tcpdump:x:114:119::/nonexistent:/usr/sbin/nologin
speech-dispatcher:x:115:29:Speech Dispatcher,,,:/run/speech-dispatcher:/bin/false
fwupd-refresh:x:988:988:Firmware update daemon:/var/lib/fwupd:/usr/sbin/nologin
hplip:x:118:7:HPLIP system user,,,:/run/hplip:/bin/false
colord:x:119:123:colord colour management daemon,,,:/var/lib/colord:/usr/sbin/nologin
anpanman17@Sony-Vaio:~$ grep '[,]' /etc/passwd
dhcpcd:x:100:65534:DHCP Client Daemon,,,:/usr/lib/dhcpcd:/bin/false
usbmux:x:103:46:usbmux daemon,,,:/var/lib/usbmux:/usr/sbin/nologin
tss:x:104:103:TPM software stack,,,:/var/lib/tpm:/bin/false
rtkit:x:105:104:RealtimeKit,,,:/proc:/usr/sbin/nologin
cups-pk-helper:x:107:105:user for cups-pk-helper service,,,:/nonexistent:/usr/sbin/nologin
avahi-autoipd:x:108:111:Avahi autoip daemon,,,:/var/lib/avahi-autoipd:/usr/sbin/nologin
kernoops:x:109:65534:Kernel Oops Tracking Daemon,,,:/:/usr/sbin/nologin
avahi:x:110:112:Avahi mDNS daemon,,,:/run/avahi-daemon:/usr/sbin/nologin
_flatpak:x:111:115:Flatpak system-wide installation helper,,,:/nonexistent:/usr/sbin/nologin
nm-openvpn:x:112:116:NetworkManager OpenVPN,,,:/var/lib/openvpn/chroot:/usr/sbin/nologin
speech-dispatcher:x:115:29:Speech Dispatcher,,,:/run/speech-dispatcher:/bin/false
hplip:x:118:7:HPLIP system user,,,:/run/hplip:/bin/false
colord:x:119:123:colord colour management daemon,,,:/var/lib/colord:/usr/sbin/nologin
anpanman17:x:1000:1000:AnpanMan17,,,:/home/anpanman17:/bin/bash
sssd:x:120:125:SSSD system user,,,:/var/lib/sss:/usr/sbin/nologin
prometheus:x:122:127:Prometheus daemon,,,:/var/lib/prometheus:/usr/sbin/nologin
anpanman17@Sony-Vaio:~$ grep 'new*' /etc/passwd
news:x:9:9:news:/var/spool/news:/usr/sbin/nologin
_apt:x:42:65534::/nonexistent:/usr/sbin/nologin
nobody:x:65534:65534:nobody:/nonexistent:/usr/sbin/nologin
systemd-network:x:998:998:systemd Network Management:/:/usr/sbin/nologin
messagebus:x:101:101::/nonexistent:/usr/sbin/nologin
syslog:x:102:102::/nonexistent:/usr/sbin/nologin
cups-pk-helper:x:107:105:user for cups-pk-helper service,,,:/nonexistent:/usr/sbin/nologin
kernoops:x:109:65534:Kernel Oops Tracking Daemon,,,:/:/usr/sbin/nologin
_flatpak:x:111:115:Flatpak system-wide installation helper,,,:/nonexistent:/usr/sbin/nologin
tcpdump:x:114:119::/nonexistent:/usr/sbin/nologin
cups-browsed:x:116:105::/nonexistent:/usr/sbin/nologin
saned:x:117:122::/var/lib/saned:/usr/sbin/nologin
anpanman17@Sony-Vaio:~$ date
jue 05 mar 2026 04:19:05 -03
anpanman17@Sony-Vaio:~$ shutdown +1 "Vuelva pronto!"
Shutdown scheduled for Thu 2026-03-05 04:20:37 -03, use 'shutdown -c' to cancel.
anpanman17@Sony-Vaio:~$ shutdown -c
anpanman17@Sony-Vaio:~$ ip address
1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 qdisc noqueue state UNKNOWN group default qlen 1000
    link/loopback 00:00:00:00:00:00 brd 00:00:00:00:00:00
    inet 127.0.0.1/8 scope host lo
       valid_lft forever preferred_lft forever
    inet6 ::1/128 scope host noprefixroute 
       valid_lft forever preferred_lft forever
2: enp2s0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc fq_codel state DOWN group default qlen 1000
    link/ether 54:42:49:2a:49:d8 brd ff:ff:ff:ff:ff:ff
3: wlp9s0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 qdisc noqueue state UP group default qlen 1000
    link/ether 78:dd:08:df:93:27 brd ff:ff:ff:ff:ff:ff
    inet 192.168.100.18/24 brd 192.168.100.255 scope global dynamic noprefixroute wlp9s0
       valid_lft 81925sec preferred_lft 81925sec
    inet6 2803:9800:988b:813c:9cfa:f0d3:c946:7319/64 scope global temporary dynamic 
       valid_lft 85644sec preferred_lft 81406sec
    inet6 2803:9800:988b:813c:8091:8f82:3505:dcb6/64 scope global dynamic mngtmpaddr noprefixroute 
       valid_lft 85644sec preferred_lft 85644sec
    inet6 fe80::ef26:dfdf:f394:1f00/64 scope link noprefixroute 
       valid_lft forever preferred_lft forever
4: docker0: <NO-CARRIER,BROADCAST,MULTICAST,UP> mtu 1500 qdisc noqueue state DOWN group default 
    link/ether 5e:28:8c:55:18:ed brd ff:ff:ff:ff:ff:ff
    inet 172.17.0.1/16 brd 172.17.255.255 scope global docker0
       valid_lft forever preferred_lft forever
anpanman17@Sony-Vaio:~$ ping -c 4 192.168.100.18
PING 192.168.100.18 (192.168.100.18) 56(84) bytes of data.
64 bytes from 192.168.100.18: icmp_seq=1 ttl=64 time=0.070 ms
64 bytes from 192.168.100.18: icmp_seq=2 ttl=64 time=0.053 ms
64 bytes from 192.168.100.18: icmp_seq=3 ttl=64 time=0.050 ms
64 bytes from 192.168.100.18: icmp_seq=4 ttl=64 time=0.053 ms

--- 192.168.100.18 ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3091ms
rtt min/avg/max/mdev = 0.050/0.056/0.070/0.007 ms
anpanman17@Sony-Vaio:~$ ping -c 4 www.cisco.com
PING www.cisco.com (2600:1419:a400:199::b33) 56 data bytes
64 bytes from g2600-1419-a400-0199-0000-0000-0000-0b33.deploy.static.akamaitechnologies.com (2600:1419:a400:199::b33): icmp_seq=1 ttl=59 time=14.0 ms
64 bytes from g2600-1419-a400-0199-0000-0000-0000-0b33.deploy.static.akamaitechnologies.com (2600:1419:a400:199::b33): icmp_seq=2 ttl=59 time=14.3 ms
64 bytes from g2600-1419-a400-0199-0000-0000-0000-0b33.deploy.static.akamaitechnologies.com (2600:1419:a400:199::b33): icmp_seq=3 ttl=59 time=14.4 ms
64 bytes from g2600-1419-a400-0199-0000-0000-0000-0b33.deploy.static.akamaitechnologies.com (2600:1419:a400:199::b33): icmp_seq=4 ttl=59 time=14.7 ms

--- www.cisco.com ping statistics ---
4 packets transmitted, 4 received, 0% packet loss, time 3003ms
rtt min/avg/max/mdev = 14.024/14.353/14.716/0.247 ms
anpanman17@Sony-Vaio:~$ sudo apt-get update
[sudo] contraseña para anpanman17:         
Obj:1 https://download.docker.com/linux/ubuntu noble InRelease
Des:2 https://packages.microsoft.com/repos/code stable InRelease [3.590 B]                                           
Ign:3 http://packages.linuxmint.com xia InRelease                                                                    
Obj:4 http://packages.linuxmint.com xia Release                                                                      
Obj:5 http://security.ubuntu.com/ubuntu noble-security InRelease                                                     
Err:2 https://packages.microsoft.com/repos/code stable InRelease                                                  
  Las firmas siguientes no se pudieron verificar porque su clave pública no está disponible: NO_PUBKEY EB3E94ADBE1229CF
Obj:6 http://archive.ubuntu.com/ubuntu noble InRelease                                  
Obj:7 http://archive.ubuntu.com/ubuntu noble-updates InRelease                          
Obj:8 https://ppa.launchpadcontent.net/obsproject/obs-studio/ubuntu noble InRelease
Obj:9 http://archive.ubuntu.com/ubuntu noble-backports InRelease
Leyendo lista de paquetes... Hecho
W: Error de GPG: https://packages.microsoft.com/repos/code stable InRelease: Las firmas siguientes no se pudieron verificar porque su clave pública no está disponible: NO_PUBKEY EB3E94ADBE1229CF
E: El repositorio «https://packages.microsoft.com/repos/code stable InRelease» no está firmado.
N: No se puede actualizar de un repositorio como este de forma segura y por tanto está deshabilitado por omisión.
N: Vea la página de manual apt-secure(8) para los detalles sobre la creación de repositorios y la configuración de usuarios.
anpanman17@Sony-Vaio:~$ sudo apt-get install
Leyendo lista de paquetes... Hecho
Creando árbol de dependencias... Hecho
Leyendo la información de estado... Hecho
Los paquetes indicados a continuación se instalaron de forma automática y ya no son necesarios.
  libgmp-dev libgmpxx4ldbl libgnutls-dane0t64 libgnutls-openssl27t64 libgnutls28-dev libidn2-dev libllvm19
  libmicrohttpd12t64 libp11-kit-dev libtasn1-6-dev libtasn1-doc libunbound8 linux-headers-6.8.0-71
  linux-headers-6.8.0-71-generic linux-headers-6.8.0-78 linux-headers-6.8.0-78-generic linux-headers-6.8.0-79
  linux-headers-6.8.0-79-generic linux-headers-6.8.0-85 linux-headers-6.8.0-85-generic linux-image-6.8.0-71-generic
  linux-image-6.8.0-78-generic linux-image-6.8.0-79-generic linux-image-6.8.0-85-generic
  linux-modules-6.8.0-71-generic linux-modules-6.8.0-78-generic linux-modules-6.8.0-79-generic
  linux-modules-6.8.0-85-generic linux-modules-extra-6.8.0-71-generic linux-modules-extra-6.8.0-78-generic
  linux-modules-extra-6.8.0-79-generic linux-modules-extra-6.8.0-85-generic linux-tools-6.8.0-71
  linux-tools-6.8.0-71-generic linux-tools-6.8.0-78 linux-tools-6.8.0-78-generic linux-tools-6.8.0-79
  linux-tools-6.8.0-79-generic linux-tools-6.8.0-85 linux-tools-6.8.0-85-generic nettle-dev python3-compose
  python3-docker python3-dockerpty python3-docopt python3-dotenv python3-json-pointer python3-jsonschema
  python3-pyrsistent python3-texttable python3-websocket
Utilice «sudo apt autoremove» para eliminarlos.
0 actualizados, 0 nuevos se instalarán, 0 para eliminar y 3 no actualizados.
anpanman17@Sony-Vaio:~$ sudo apt-get upgrade
Leyendo lista de paquetes... Hecho
Creando árbol de dependencias... Hecho
Leyendo la información de estado... Hecho
Calculando la actualización... Hecho
Los paquetes indicados a continuación se instalaron de forma automática y ya no son necesarios.
  libgmp-dev libgmpxx4ldbl libgnutls-dane0t64 libgnutls-openssl27t64 libgnutls28-dev libidn2-dev libllvm19
  libmicrohttpd12t64 libp11-kit-dev libtasn1-6-dev libtasn1-doc libunbound8 linux-headers-6.8.0-71
  linux-headers-6.8.0-71-generic linux-headers-6.8.0-78 linux-headers-6.8.0-78-generic linux-headers-6.8.0-79
  linux-headers-6.8.0-79-generic linux-headers-6.8.0-85 linux-headers-6.8.0-85-generic linux-image-6.8.0-71-generic
  linux-image-6.8.0-78-generic linux-image-6.8.0-79-generic linux-image-6.8.0-85-generic
  linux-modules-6.8.0-71-generic linux-modules-6.8.0-78-generic linux-modules-6.8.0-79-generic
  linux-modules-6.8.0-85-generic linux-modules-extra-6.8.0-71-generic linux-modules-extra-6.8.0-78-generic
  linux-modules-extra-6.8.0-79-generic linux-modules-extra-6.8.0-85-generic linux-tools-6.8.0-71
  linux-tools-6.8.0-71-generic linux-tools-6.8.0-78 linux-tools-6.8.0-78-generic linux-tools-6.8.0-79
  linux-tools-6.8.0-79-generic linux-tools-6.8.0-85 linux-tools-6.8.0-85-generic nettle-dev python3-compose
  python3-docker python3-dockerpty python3-docopt python3-dotenv python3-json-pointer python3-jsonschema
  python3-pyrsistent python3-texttable python3-websocket
Utilice «sudo apt autoremove» para eliminarlos.
Los siguientes paquetes se han retenido:
  linux-generic linux-headers-generic linux-image-generic
0 actualizados, 0 nuevos se instalarán, 0 para eliminar y 3 no actualizados.
anpanman17@Sony-Vaio:~$ sudo apt autoremove
Leyendo lista de paquetes... Hecho
Creando árbol de dependencias... Hecho
Leyendo la información de estado... Hecho
Los siguientes paquetes se ELIMINARÁN:
  libgmp-dev libgmpxx4ldbl libgnutls-dane0t64 libgnutls-openssl27t64 libgnutls28-dev libidn2-dev libllvm19
  libmicrohttpd12t64 libp11-kit-dev libtasn1-6-dev libtasn1-doc libunbound8 linux-headers-6.8.0-71
  linux-headers-6.8.0-71-generic linux-headers-6.8.0-78 linux-headers-6.8.0-78-generic linux-headers-6.8.0-79
  linux-headers-6.8.0-79-generic linux-headers-6.8.0-85 linux-headers-6.8.0-85-generic linux-image-6.8.0-71-generic
  linux-image-6.8.0-78-generic linux-image-6.8.0-79-generic linux-image-6.8.0-85-generic
  linux-modules-6.8.0-71-generic linux-modules-6.8.0-78-generic linux-modules-6.8.0-79-generic
  linux-modules-6.8.0-85-generic linux-modules-extra-6.8.0-71-generic linux-modules-extra-6.8.0-78-generic
  linux-modules-extra-6.8.0-79-generic linux-modules-extra-6.8.0-85-generic linux-tools-6.8.0-71
  linux-tools-6.8.0-71-generic linux-tools-6.8.0-78 linux-tools-6.8.0-78-generic linux-tools-6.8.0-79
  linux-tools-6.8.0-79-generic linux-tools-6.8.0-85 linux-tools-6.8.0-85-generic nettle-dev python3-compose
  python3-docker python3-dockerpty python3-docopt python3-dotenv python3-json-pointer python3-jsonschema
  python3-pyrsistent python3-texttable python3-websocket
0 actualizados, 0 nuevos se instalarán, 51 para eliminar y 3 no actualizados.
Se liberarán 1.350 MB después de esta operación.
¿Desea continuar? [S/n] s
(Leyendo la base de datos ... 739043 ficheros o directorios instalados actualmente.)
Desinstalando libgnutls28-dev:amd64 (3.8.3-1.1ubuntu3.5) ...
Desinstalando nettle-dev:amd64 (3.9.1-2.2build1.1) ...
Desinstalando libgmp-dev:amd64 (2:6.3.0+dfsg-2ubuntu6.1) ...
Desinstalando libgmpxx4ldbl:amd64 (2:6.3.0+dfsg-2ubuntu6.1) ...
Desinstalando libgnutls-dane0t64:amd64 (3.8.3-1.1ubuntu3.5) ...
Desinstalando libgnutls-openssl27t64:amd64 (3.8.3-1.1ubuntu3.5) ...
Desinstalando libidn2-dev:amd64 (2.3.7-2build1.1) ...
Desinstalando libllvm19:amd64 (1:19.1.1-1ubuntu1~24.04.2) ...
Desinstalando libmicrohttpd12t64:amd64 (1.0.0-2.1ubuntu2) ...
Desinstalando libp11-kit-dev:amd64 (0.25.3-4ubuntu2.1) ...
Desinstalando libtasn1-6-dev:amd64 (4.19.0-3ubuntu0.24.04.2) ...
Desinstalando libtasn1-doc (4.19.0-3ubuntu0.24.04.2) ...
Desinstalando libunbound8:amd64 (1.19.2-1ubuntu3.7) ...
Desinstalando linux-headers-6.8.0-71-generic (6.8.0-71.71) ...
Desinstalando linux-headers-6.8.0-71 (6.8.0-71.71) ...
Desinstalando linux-headers-6.8.0-78-generic (6.8.0-78.78) ...
Desinstalando linux-headers-6.8.0-78 (6.8.0-78.78) ...
Desinstalando linux-headers-6.8.0-79-generic (6.8.0-79.79) ...
Desinstalando linux-headers-6.8.0-79 (6.8.0-79.79) ...
Desinstalando linux-headers-6.8.0-85-generic (6.8.0-85.85) ...
Desinstalando linux-headers-6.8.0-85 (6.8.0-85.85) ...
Desinstalando linux-image-6.8.0-71-generic (6.8.0-71.71) ...
/etc/kernel/postrm.d/initramfs-tools:
update-initramfs: Deleting /boot/initrd.img-6.8.0-71-generic
/etc/kernel/postrm.d/zz-update-grub:
Sourcing file `/etc/default/grub'
Sourcing file `/etc/default/grub.d/50_linuxmint.cfg'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.8.0-88-generic
Found initrd image: /boot/initrd.img-6.8.0-88-generic
Found linux image: /boot/vmlinuz-6.8.0-87-generic
Found initrd image: /boot/initrd.img-6.8.0-87-generic
Found linux image: /boot/vmlinuz-6.8.0-85-generic
Found initrd image: /boot/initrd.img-6.8.0-85-generic
Found linux image: /boot/vmlinuz-6.8.0-79-generic
Found initrd image: /boot/initrd.img-6.8.0-79-generic
Found linux image: /boot/vmlinuz-6.8.0-78-generic
Found initrd image: /boot/initrd.img-6.8.0-78-generic
Found linux image: /boot/vmlinuz-6.8.0-51-generic
Found initrd image: /boot/initrd.img-6.8.0-51-generic
Warning: os-prober will be executed to detect other bootable partitions.
Its output will be used to detect bootable binaries on them and create new boot entries.
Adding boot menu entry for UEFI Firmware Settings ...
done
Desinstalando linux-image-6.8.0-78-generic (6.8.0-78.78) ...
/etc/kernel/postrm.d/initramfs-tools:
update-initramfs: Deleting /boot/initrd.img-6.8.0-78-generic
/etc/kernel/postrm.d/zz-update-grub:
Sourcing file `/etc/default/grub'
Sourcing file `/etc/default/grub.d/50_linuxmint.cfg'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.8.0-88-generic
Found initrd image: /boot/initrd.img-6.8.0-88-generic
Found linux image: /boot/vmlinuz-6.8.0-87-generic
Found initrd image: /boot/initrd.img-6.8.0-87-generic
Found linux image: /boot/vmlinuz-6.8.0-85-generic
Found initrd image: /boot/initrd.img-6.8.0-85-generic
Found linux image: /boot/vmlinuz-6.8.0-79-generic
Found initrd image: /boot/initrd.img-6.8.0-79-generic
Found linux image: /boot/vmlinuz-6.8.0-51-generic
Found initrd image: /boot/initrd.img-6.8.0-51-generic
Warning: os-prober will be executed to detect other bootable partitions.
Its output will be used to detect bootable binaries on them and create new boot entries.
Adding boot menu entry for UEFI Firmware Settings ...
done
Desinstalando linux-image-6.8.0-79-generic (6.8.0-79.79) ...
/etc/kernel/postrm.d/initramfs-tools:
update-initramfs: Deleting /boot/initrd.img-6.8.0-79-generic
/etc/kernel/postrm.d/zz-update-grub:
Sourcing file `/etc/default/grub'
Sourcing file `/etc/default/grub.d/50_linuxmint.cfg'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.8.0-88-generic
Found initrd image: /boot/initrd.img-6.8.0-88-generic
Found linux image: /boot/vmlinuz-6.8.0-87-generic
Found initrd image: /boot/initrd.img-6.8.0-87-generic
Found linux image: /boot/vmlinuz-6.8.0-85-generic
Found initrd image: /boot/initrd.img-6.8.0-85-generic
Found linux image: /boot/vmlinuz-6.8.0-51-generic
Found initrd image: /boot/initrd.img-6.8.0-51-generic
Warning: os-prober will be executed to detect other bootable partitions.
Its output will be used to detect bootable binaries on them and create new boot entries.
Adding boot menu entry for UEFI Firmware Settings ...
done
Desinstalando linux-image-6.8.0-85-generic (6.8.0-85.85) ...
/etc/kernel/postrm.d/initramfs-tools:
update-initramfs: Deleting /boot/initrd.img-6.8.0-85-generic
/etc/kernel/postrm.d/zz-update-grub:
Sourcing file `/etc/default/grub'
Sourcing file `/etc/default/grub.d/50_linuxmint.cfg'
Generating grub configuration file ...
Found linux image: /boot/vmlinuz-6.8.0-88-generic
Found initrd image: /boot/initrd.img-6.8.0-88-generic
Found linux image: /boot/vmlinuz-6.8.0-87-generic
Found initrd image: /boot/initrd.img-6.8.0-87-generic
Found linux image: /boot/vmlinuz-6.8.0-51-generic
Found initrd image: /boot/initrd.img-6.8.0-51-generic
Warning: os-prober will be executed to detect other bootable partitions.
Its output will be used to detect bootable binaries on them and create new boot entries.
Adding boot menu entry for UEFI Firmware Settings ...
done
Desinstalando linux-modules-extra-6.8.0-71-generic (6.8.0-71.71) ...
Desinstalando linux-modules-6.8.0-71-generic (6.8.0-71.71) ...
Desinstalando linux-modules-extra-6.8.0-78-generic (6.8.0-78.78) ...
Desinstalando linux-modules-6.8.0-78-generic (6.8.0-78.78) ...
Desinstalando linux-modules-extra-6.8.0-79-generic (6.8.0-79.79) ...
Desinstalando linux-modules-6.8.0-79-generic (6.8.0-79.79) ...
Desinstalando linux-modules-extra-6.8.0-85-generic (6.8.0-85.85) ...
Desinstalando linux-modules-6.8.0-85-generic (6.8.0-85.85) ...
Desinstalando linux-tools-6.8.0-71-generic (6.8.0-71.71) ...
Desinstalando linux-tools-6.8.0-71 (6.8.0-71.71) ...
Desinstalando linux-tools-6.8.0-78-generic (6.8.0-78.78) ...
Desinstalando linux-tools-6.8.0-78 (6.8.0-78.78) ...
Desinstalando linux-tools-6.8.0-79-generic (6.8.0-79.79) ...
Desinstalando linux-tools-6.8.0-79 (6.8.0-79.79) ...
Desinstalando linux-tools-6.8.0-85-generic (6.8.0-85.85) ...
Desinstalando linux-tools-6.8.0-85 (6.8.0-85.85) ...
Desinstalando python3-compose (1.29.2-6ubuntu1) ...
Desinstalando python3-docker (5.0.3-1ubuntu1.1) ...
Desinstalando python3-dockerpty (0.4.1-5) ...
Desinstalando python3-docopt (0.6.2-6) ...
Desinstalando python3-dotenv (1.0.1-1) ...
Desinstalando python3-json-pointer (2.0-0ubuntu1) ...
Desinstalando python3-jsonschema (4.10.3-2ubuntu1) ...
Desinstalando python3-pyrsistent:amd64 (0.20.0-1build2) ...
Desinstalando python3-texttable (1.6.7-1) ...
Desinstalando python3-websocket (1.7.0-1) ...
Procesando disparadores para man-db (2.12.0-4build2) ...
Procesando disparadores para install-info (7.1-3build2) ...
Procesando disparadores para libc-bin (2.39-0ubuntu8.7) ...
anpanman17@Sony-Vaio:~$ passwd -S
anpanman17 P 2025-08-10 0 99999 7 -1
```

## Objetivo 3- saber usar git

### Ejercicio 1
#### Configurar Git definiendo el nombre del usuario, el correo electrónico y activar el coloreado de la salida. Mostrar la configuración final.
```zsh
anpanman17@Sony-Vaio:~$ git config --global color.ui auto
anpanman17@Sony-Vaio:~$ git config --list
user.name=AnpanMan17
user.email=laurasurcoenzo@gmail.com 
gpg.format=ssh
commit.gpgsign=true
color.ui=auto
```
### Ejercicio 2
#### Crear un repositorio nuevo con el nombre libro y mostrar su contenido. 
```zsh
anpanman17@Sony-Vaio:~/Escritorio/SdC-2026$ mkdir libro
anpanman17@Sony-Vaio:~/Escritorio/SdC-2026$ cd libro/
anpanman17@Sony-Vaio:~/Escritorio/SdC-2026/libro$ git init
ayuda: Usando 'master' como el nombre de la rama inicial. Este nombre de rama predeterminado
ayuda: está sujeto a cambios. Para configurar el nombre de la rama inicial para usar en todos
ayuda: de sus nuevos repositorios, reprimiendo esta advertencia, llama a:
ayuda: 
ayuda: 	git config --global init.defaultBranch <nombre>
ayuda: 
ayuda: Los nombres comúnmente elegidos en lugar de 'master' son 'main', 'trunk' y
ayuda: 'development'. Se puede cambiar el nombre de la rama recién creada mediante este comando:
ayuda: 
ayuda: 	git branch -m <nombre>
Inicializado repositorio Git vacío en /home/anpanman17/Escritorio/SdC-2026/libro/.git/
anpanman17@Sony-Vaio:~/Escritorio/SdC-2026/libro$ ls -la
total 12
drwxrwxr-x 3 anpanman17 anpanman17 4096 mar  5 09:37 .
drwxrwxr-x 3 anpanman17 anpanman17 4096 mar  5 09:36 ..
drwxrwxr-x 7 anpanman17 anpanman17 4096 mar  5 09:37 .git
```
### Ejercicio 3
![image](https://hackmd.io/_uploads/S1UIngPtZl.png)

### Ejercicio 4
![image](https://hackmd.io/_uploads/S1c-bbvFWg.png)

### Ejercicio 5
![image](https://hackmd.io/_uploads/B1wnX-DFZg.png)

### Ejercicio 6
![image](https://hackmd.io/_uploads/S1AmdbDYWg.png)

**Se continuo trabajando este objetivo en el siguiente repositorio:**
https://github.com/AnpanMan17/libro-git
