# 1. Sistema de archivos linux
![](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel002.png)

**Meta:**
  * Entender los conceptos necesarios para la administración del sistema de archivos linux.

**Objetivos:** 
  * Describir como se organizan los archivos en Linux, y cual es el propósito de cada directorio en la jerarquía del sistema de archivos.

**Secciones:**
  * Describiendo el sistema de archivos linux conceptos. (Teoría - Quiz)

**Laboratorio:**
  * Explorando el sistema de archivos linux.

# Describiendo el sistema de archivos linux conceptos (Teoría)

**Objetivos**:
  Después de completar esta sección el estudiante estará preparado para:
* Describir la jerarquía de sistema de archivos linux.
* Desplazarse e interactuar sobre el sistema de archivos linux.

# Sistema de archivos linux conceptos (Teoría - Quiz)

![Linux FS](https://github.com/workshopopennova/tecnologiasredhat/blob/master/images/rhel001.png)

**El siguiente cuadro referencial indica en resumen la función de cada directorio del sistema de archivos linux**

| Directorio | Descripción |
| --- | --- |
| / | Jerarquía Principal, conocida como raíz |
| /bin | Binarios y/o programas y/o ejecutables de usuarios regulares |
| /boot | Ejecutables, drivers, archivos de configuración de arranque |
| /dev | Dispositivos físicos y lógicos |
| /etc | Archivos de configuración del sistema operativo |
| /home | Espacio de trabajo de usuarios regulares |
| /lib | Librerías 32 bits |
| /lib64 | Librerías 64 bits |
| /mnt | Directorio sugerido para montar recursos de tipo NAS como cliente |
| /opt | Directorio sugerido para instalación de software de terceros |
| /run | Directorio de datos relevantes de procesos en ejecución (se destruye y recrea al reinicio) |
| /usr | Jerarquía secundaria, destinada a usuarios |
| /root | Espacio de trabajo del usuario root |
| /sbin | Binarios y/o programas y/o ejecutables de super usuario |
| /srv | Data para servicios provistas por el sistema |
| /media | Montaje para dispositivos como usb, cdrom, dvd |
| /sys | Directorio de archivos virtual, exporta información sobre dispositivos y sus controladoras |
| /tmp | Archivos temporales |
| /proc | Directorio de archivos virtual, documenta el kernel y estado de procesos como archivos de texto |
| /var | Archivos Variables |

# Describiendo el sistema de archivos linux conceptos (Test)
1. ¿Que directorio contiene información sobre dispositivos lógicos?
<br> a) /tmp
<br> b) /boot
<br> c) /devs
<br> d) /dev

2. ¿Que directorio contiene archivos de configuración persistentes?
<br> a) /root
<br> b) /etc
<br> c) /mnt
<br> d) /sbin

3. ¿Que directorio contiene la información de logs del sistema?
<br> a) /tmp
<br> b) /srv
<br> c) /var/cache
<br> d) /var/log

4. ¿Que directorio contiene información de procesos en ejecución?
<br> a) /root
<br> b) /opt
<br> c) /ran
<br> d) /run

5. ¿Que directorio es utilizado para la instalación de software de terceros?
<br> a) /bin
<br> b) /opt
<br> c) /media
<br> d) /usr

6. ¿Cuales de los siguientes directorios son temporales?
<br> a) /tmp ; /var/tmp
<br> b) /var/cache ; /var
<br> c) /proc ; /sys
<br> d) /mnt ; /srv

7. ¿Que directorio contiene información de arranque del sistema?
<br> a) /proc
<br> b) /boot
<br> c) /etc
<br> d) /usr/local

8. ¿Que directorio contiene los binarios del super usuario?
<br> a) /var
<br> b) /bin
<br> c) /sbin
<br> d) /dev

9. ¿Que directorio es considerado la raíz del sistema?
<br> a) /
<br> b) /root
<br> c) /home
<br> d) /boot

10. ¿Que directorio es utilizado como sugerencia para publicar recursos de servicios?
<br> a) /srv
<br> b) /mnt
<br> c) /opt
<br> d) /media

Solucionario:
| Pregunta| Alternativa |
| --- | --- |
| 1 | d |
| 2 | b |
| 3 | d |
| 4 | d |
| 5 | b |
| 6 | a |
| 7 | b |
| 8 | c |
| 9 | a |
| 10 | a |

# Laboratorio: Explorando el sistema de archivos linux
En el siguiente laboratorio tendrá que realizar las siguientes operaciones:
1. Identificar la ruta donde se encuentran los dispositivos asociados a los discos duros de la maquina virtual.
2. Identificar la ruta donde se encuentra el archivo de configuración del servicio SSH.
3. Identificar la ruta donde se encuentran los archivos de log: messages y secure.
4. Identificar la ruta donde se encuentran los archivos de booteo: vmlinuz y initramfs.
5. Identificar la ruta donde se encuentran los archivos de configuraciones por defecto.
6. Listar la información correspondiente a la memoria ram instalada.
7. Listar la información correspondiente al procesador instalado.
8. Indicar a que velocidad esta negociando la interfaz de red ens192 o equivalente.
9. Indicar en que modo de transmisión se encuentra la interfaz de red ens192 o equivalente.
10. Identificar la ruta donde se encuentran la documentación del servicio ssh.

Solución:

1. Identificar la ruta donde se encuentran los dispositivos asociados a los discos duros de la maquina virtual.
```
[root@server ~]# ls -l /dev/sd*
brw-rw----. 1 root disk 8,  0 Oct 13 22:26 /dev/sda
brw-rw----. 1 root disk 8,  1 Oct 13 22:26 /dev/sda1
brw-rw----. 1 root disk 8,  2 Oct 13 22:26 /dev/sda2
brw-rw----. 1 root disk 8,  3 Oct 13 22:26 /dev/sda3
brw-rw----. 1 root disk 8, 16 Oct 13 22:26 /dev/sdb
brw-rw----. 1 root disk 8, 32 Oct 13 22:26 /dev/sdc
brw-rw----. 1 root disk 8, 48 Oct 13 22:26 /dev/sdd
brw-rw----. 1 root disk 8, 64 Oct 13 22:26 /dev/sde
brw-rw----. 1 root disk 8, 80 Oct 13 22:26 /dev/sdf
```

2. Identificar la ruta donde se encuentra el archivo de configuración del servicio SSH y examinarlo.
```
[root@server ~]# ls -l  /etc/ssh/sshd_config
-rw-------. 1 root root 3674 Apr 13  2026 /etc/ssh/sshd_config
```
```
[root@server ~]# cat /etc/ssh/sshd_config
```

3. Identificar la ruta donde se encuentran los archivos de log: messages y secure. Luego examinarlos.
```
[root@server ~]# ls -l /var/log/messages
-rw-------. 1 root root 2841897 Oct 13 22:29 /var/log/messages
```
```
[root@server ~]# cat /var/log/messages
```

```
[root@server ~]# ls -l /var/log/secure
-rw-------. 1 root root 18093 Oct 13 22:27 /var/log/secure
```
```
[root@server ~]# cat /var/log/secure
```

4. Identificar la ruta donde se encuentran los archivos de booteo: vmlinuz y initramfs.
```
[root@server ~]# ls -l /boot/vmlinuz-*
-rwxr-xr-x. 1 root root 15178544 Oct  7 18:53 /boot/vmlinuz-0-rescue-abc0c9a2dc254bb3b491ea2f8294792e
-rwxr-xr-x. 1 root root 15178544 May  8 21:01 /boot/vmlinuz-5.14.0-687.5.3.el9_8.x86_64
```

```
[root@server ~]# ls -l /boot/initramfs-*
-rw-------. 1 root root 269770591 Oct  7 18:54 /boot/initramfs-0-rescue-abc0c9a2dc254bb3b491ea2f8294792e.img
-rw-------. 1 root root  62840118 Oct  7 18:58 /boot/initramfs-5.14.0-687.5.3.el9_8.x86_64.img
-rw-------. 1 root root  39127040 Oct  7 19:10 /boot/initramfs-5.14.0-687.5.3.el9_8.x86_64kdump.img
```
5. Identificar la ruta donde se encuentran los archivos de configuraciones por defecto.
```
[root@server ~]# ls -l /usr/lib
total 76
drwxr-xr-x.   3 root root    18 Oct  7 18:51 alsa
drwxr-xr-x.   2 root root     6 Apr  2  2026 binfmt.d
lrwxrwxrwx.   1 root root    10 Oct 31  2025 cpp -> ../bin/cpp
drwxr-xr-x.   9 root root   109 Oct  7 18:50 cups
drwxr-xr-x.   4 root root    76 Oct  7 18:48 debug
drwxr-xr-x.   4 root root  4096 Oct  7 18:50 dracut
drwxr-xr-x.   2 root root    33 Oct  7 18:48 environment.d
drwxr-xr-x.   8 root root    97 Oct  7 18:48 firewalld
drwxr-xr-x. 106 root root 24576 Oct  7 18:51 firmware
drwxr-xr-x.   3 root root    19 Oct  7 18:48 fontconfig
dr-xr-xr-x.   2 root root     6 Jun 25  2024 games
drwxr-xr-x.   2 root root     6 Mar  9  2026 grub
drwxr-xr-x.   6 root root    76 Oct  7 18:48 kbd
drwxr-xr-x.   3 root root   100 Oct  7 18:50 kdump
drwxr-xr-x.   3 root root    43 Oct  7 18:48 kernel
drwxr-xr-x.  38 root root  4096 Oct  7 18:48 locale
drwxr-xr-x.   2 root root    89 Oct  7 18:48 modprobe.d
drwxr-xr-x.   4 root root    76 Oct  7 18:50 modules
drwxr-xr-x.   2 root root   103 Oct  7 18:51 modules-load.d
-rw-r--r--.   1 root root     0 Feb  7  2024 motd
drwxr-xr-x.   2 root root     6 Feb  7  2024 motd.d
drwxr-xr-x.   5 root root    69 Oct  7 18:48 mozilla
drwxr-xr-x.   6 root root    77 Oct 27  2025 NetworkManager
-rw-r--r--.   1 root root   617 Apr  7  2026 os-release
drwxr-xr-x.   2 root root    55 Oct  7 18:50 ostree
drwxr-xr-x.   2 root root    26 Oct  7 18:48 pam.d
drwxr-xr-x.   2 root root    50 Oct  7 18:48 polkit-1
drwxr-xr-x.   3 root root    27 Oct  7 18:50 python3.9
drwxr-xr-x.   2 root root    60 Oct  7 18:51 realmd
drwxr-xr-x.   6 root root  4096 Oct  7 18:50 rpm
drwxr-xr-x.   3 root root    24 Oct  7 18:48 swidtag
drwxr-xr-x.   2 root root   181 Oct  7 18:48 sysctl.d
drwxr-xr-x.   2 root root     6 Jun 25  2024 sysimage
drwxr-xr-x.  15 root root  4096 Oct  7 18:51 systemd
drwxr-xr-x.   2 root root  4096 Oct  7 18:51 sysusers.d
drwxr-xr-x.   2 root root  4096 Oct  7 18:51 tmpfiles.d
drwxr-xr-x.  18 root root  4096 Oct  7 18:51 tuned
drwxr-xr-x.   4 root root  4096 Oct  7 18:51 udev
```
6. Listar la información correspondiente a la memoria ram instalada.
```
[root@server ~]# cat /proc/meminfo
MemTotal:        3742936 kB
MemFree:         2126816 kB
MemAvailable:    2522988 kB
Buffers:            6408 kB
Cached:           592480 kB
SwapCached:            0 kB
Active:          1085552 kB
Inactive:         196604 kB
Active(anon):     705516 kB
Inactive(anon):        0 kB
Active(file):     380036 kB
Inactive(file):   196604 kB
Unevictable:           0 kB
Mlocked:               0 kB
SwapTotal:       2097148 kB
SwapFree:        2097148 kB
Zswap:                 0 kB
Zswapped:              0 kB
Dirty:                 0 kB
Writeback:             0 kB
AnonPages:        683320 kB
Mapped:           282412 kB
Shmem:             22248 kB
KReclaimable:      46716 kB
Slab:             124184 kB
SReclaimable:      46716 kB
SUnreclaim:        77468 kB
KernelStack:        8736 kB
PageTables:        16120 kB
SecPageTables:         0 kB
NFS_Unstable:          0 kB
Bounce:                0 kB
WritebackTmp:          0 kB
CommitLimit:     3968616 kB
Committed_AS:    3829748 kB
VmallocTotal:   34359738367 kB
VmallocUsed:       30648 kB
VmallocChunk:          0 kB
Percpu:              628 kB
HardwareCorrupted:     0 kB
AnonHugePages:    317440 kB
ShmemHugePages:        0 kB
ShmemPmdMapped:        0 kB
FileHugePages:         0 kB
FilePmdMapped:         0 kB
CmaTotal:              0 kB
CmaFree:               0 kB
Unaccepted:            0 kB
HugePages_Total:       0
HugePages_Free:        0
HugePages_Rsvd:        0
HugePages_Surp:        0
Hugepagesize:       2048 kB
Hugetlb:               0 kB
DirectMap4k:      112028 kB
DirectMap2M:     3033088 kB
DirectMap1G:     3145728 kB
```
7. Listar la información correspondiente al procesador instalado.
```
[root@server ~]# cat /proc/cpuinfo 
processor       : 0
vendor_id       : GenuineIntel
cpu family      : 6
model           : 85
model name      : Intel(R) Xeon(R) Silver 4214R CPU @ 2.40GHz
stepping        : 7
microcode       : 0x500320a
cpu MHz         : 2399.999
cache size      : 16896 KB
physical id     : 0
siblings        : 1
core id         : 0
cpu cores       : 1
apicid          : 0
initial apicid  : 0
fpu             : yes
fpu_exception   : yes
cpuid level     : 22
wp              : yes
flags           : fpu vme de pse tsc msr pae mce cx8 apic sep mtrr pge mca cmov pat pse36 clflush mmx fxsr sse sse2 ss syscall nx pdpe1gb rdtscp lm constant_tsc arch_perfmon nopl xtopology tsc_reliable nonstop_tsc cpuid tsc_known_freq pni pclmulqdq ssse3 fma cx16 pcid sse4_1 sse4_2 x2apic movbe popcnt tsc_deadline_timer aes xsave avx f16c rdrand hypervisor lahf_lm abm 3dnowprefetch cpuid_fault ssbd ibrs ibpb stibp ibrs_enhanced fsgsbase tsc_adjust bmi1 avx2 smep bmi2 invpcid avx512f avx512dq rdseed adx smap clflushopt clwb avx512cd avx512bw avx512vl xsaveopt xsavec xgetbv1 xsaves arat pku ospke avx512_vnni md_clear flush_l1d arch_capabilitiesbugs            : spectre_v1 spectre_v2 spec_store_bypass swapgs itlb_multihit mmio_stale_data retbleed eibrs_pbrsb gds bhi spectre_v2_user its
bogomips        : 4799.99
clflush size    : 64
cache_alignment : 64
address sizes   : 45 bits physical, 48 bits virtual
power management:
```
8. Indicar a que velocidad esta negociando la interfaz de red ens192 o equivalente.
```
[root@server ~]# cat /sys/class/net/ens192/speed
10000
```
9. Indicar en que modo de transmisión se encuentra la interfaz de red ens192 o equivalente.
```
[root@server ~]# cat /sys/class/net/ens192/duplex
full
```
10. Identificar la ruta donde se encuentran la documentación del servicio ssh.
```
[root@server ~]# ls -l /usr/share/doc/openssh/
total 428
-rw-r--r--. 1 root root 289319 Sep 19  2024 ChangeLog
-rw-r--r--. 1 root root   5494 Sep 19  2024 CREDITS
-rw-r--r--. 1 root root   6333 Sep 19  2024 OVERVIEW
-rw-r--r--. 1 root root  28502 Sep 19  2024 PROTOCOL
-rw-r--r--. 1 root root   4380 Sep 19  2024 PROTOCOL.agent
-rw-r--r--. 1 root root  13134 Sep 19  2024 PROTOCOL.certkeys
-rw-r--r--. 1 root root   4631 Sep 19  2024 PROTOCOL.chacha20poly1305
-rw-r--r--. 1 root root   1618 Sep 19  2024 PROTOCOL.key
-rw-r--r--. 1 root root   7037 Sep 19  2024 PROTOCOL.krl
-rw-r--r--. 1 root root   8997 Sep 19  2024 PROTOCOL.mux
-rw-r--r--. 1 root root   3425 Sep 19  2024 PROTOCOL.sshsig
-rw-r--r--. 1 root root  11080 Sep 19  2024 PROTOCOL.u2f
-rw-r--r--. 1 root root   2134 Sep 19  2024 README
-rw-r--r--. 1 root root   1615 Sep 19  2024 README.dns
-rw-r--r--. 1 root root   4081 Sep 19  2024 README.platform
-rw-r--r--. 1 root root   2216 Sep 19  2024 README.privsep
-rw-r--r--. 1 root root   4890 Sep 19  2024 README.tun
-rw-r--r--. 1 root root   2600 Sep 19  2024 TODO
```

<p><br><a href="rhel">Volver al Indice</a></p>