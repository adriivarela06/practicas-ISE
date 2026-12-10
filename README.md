# Bitácora Prácticas ISE
**-Alumno:** Adrián Varela Jiménez

**-Grupo de prácticas:** C1

**-Usuario:** adriivarela06

**-Curso:** 2026/2027

---

# Práctica 1

  ## Lección 1:
  
  Hemos instalado el sistema operativo ***Debian*** en una máquina virtual, configurando así las particiones y creando una serie de **RAID1** de tal forma que, usando el comando `lsblk`, vemos que se nos queda el árbol de memoria que tenemos a continuación:
  
  <img width="2560" height="1329" alt="Captura desde 2026-09-24 21-42-29" src="https://github.com/user-attachments/assets/0cb120b5-c5b1-4555-a44c-e66168821c81" />
  
  ---
  
  ## Lección 2:
  
  En otra máquina virtual, hemos instalado esta vez el sistema operativo ***Alma*** por defecto.
  
  Una vez dentro de nuestra máquina, con la ayuda de comandos de la terminal y scripts de configuración como `fstab`, hemos conseguido agrandar el tamaño del directorio `/var`, y usando el comando `lsblk`, podemos observar que se nos ha quedado el siguiente árbol de memoria:
  
  <img width="2560" height="1329" alt="Captura desde 2026-09-24 21-13-53" src="https://github.com/user-attachments/assets/6fcc66d1-f8ce-4439-a957-77a12d3c167b" />
  
  Una vez establecida nuestra estructura en las memorias de ambas máquinas virtuales, con la ayuda de un un arhivo de configuración de las redes de ambas máquinas, las hemos configurado de tal forma en la que ***Debian*** y ***Alma*** puedan comunicarse entre sí.
  
  Para probarlo hemos hecho un test con el comando `ping`, probando así que se reciben señales de respuesta por parte de ambas máquinas:
  
  <img width="2557" height="1329" alt="Captura desde 2026-09-24 21-10-25" src="https://github.com/user-attachments/assets/40711117-6f47-4617-8d69-9173c65af537" />
  
  ---
  
  ## Lección 3:
  
  Al igual que en la sesión 3, hemos creado una nueva máquina virtual nueva con la instalación del sistema operativo ***Alma*** por defecto.
  
  Esta vez nuestro objetivo era hacer lo mismo que en la sesión anterior, es decir, agrandar el tamaño del directorio `/var` utilizando un **RAID1** y además cifrandolo.
  
  Para ello hemos ejecutado todos estos comandos en la terminal, los cuáles vemos utilizando el comando `history`:
  
  <img width="1920" height="969" alt="Captura desde 2026-10-01 17-15-56" src="https://github.com/user-attachments/assets/5ae2c524-70e3-4807-b382-4b65d5cfe4b4" />
  
  <img width="1920" height="969" alt="Captura desde 2026-10-01 17-16-10" src="https://github.com/user-attachments/assets/3763edee-9683-457b-b984-d7acae97a60f" />
  
  <img width="1920" height="969" alt="Captura desde 2026-10-01 17-16-24" src="https://github.com/user-attachments/assets/1a4bee10-9d81-443d-b27c-4e260655c24d" />
  
  <img width="1920" height="969" alt="Captura desde 2026-10-01 17-17-12" src="https://github.com/user-attachments/assets/26a6f029-fb17-4977-9030-ba35c626b4fa" />
  
  Además, también hemos modificado el archivo `fstab`, para que el punto de montaje de nuestro **RAID1** sea en `/var`, y también el archivo `crypttab` para que cuando iniciemos la máquina se nos pida la clave de desencriptado, teniendo así nuestra carpeta `/var` lista para su uso al encender la máquina. 
  
  Si no hiciéramos esto, cada vez que encendieramos la máquina tendriamos que hacer el comando `cryptsetup luksOpen /dev/mapper/vgraid-newvar vgraid-newvar_open`
  
  Una vez que tenemos todo hecho, comprobamos que el árbol de memoria se ha quedado como nosotros queríamos viéndolo con el comando `lsblk`:
  
  <img width="1920" height="969" alt="Captura desde 2026-10-01 17-17-46" src="https://github.com/user-attachments/assets/23945c4c-9413-4f56-b9dc-0a79504f66ff" />

---

# Práctica 2

  ## Lección 1:

  En esta sesión lo que hemos hecho ha sido configurar el servicio `ssh` en las máquinas ***AlmaRaid*** y ***Debian***, así como algunas medidas de seguridad que voy a describir a continuación.

  Al instalar `ssh` en ambas máquinas, hemos editado el archivo de configuración `/etc/ssh/sshd_config` cambiando así el puerto por defecto al **22022** y prohibiendo el acceso al usuario **root** mediante `ssh`, aunque en ***Alma*** hemos tenido utilizar un comando que se nos indicaba en este archivo para hacer funcionar el nuevo puerto, además de abrir este puerto en el **firewall** con el comando `semanage`.

  A continuación hemos ejecutado ell comando `ssh-keygen` para crear claves de acceso, y las hemos compartido entre ambas máquinas con el comando `ssh-copy-id USUARIO@IP -p 22022`, siendo `USUARIO` a quien le quieres compartir clave del PC con dirección `IP`. Esto lo hemos hecho para poder conectar las máquinas sin falta de que estemos poniendo la contraseña cada vez que accedamos.

  <img width="1142" height="772" alt="Captura desde 2026-10-08 17-07-57" src="https://github.com/user-attachments/assets/3226f53e-388e-464e-8898-301b18442cc8" />

  Por último nos hemos descargado `fail2ban` para establecer los mecanismos extra de seguridad que he comentado antes. Para aplicar nuesta configuración de seguridad hemos copiado el contenido de  `/etc/fail2ban/jail.conf` en `/etc/fail2ban/jail.local`, y una vez dentro, hemos activado las restricciones de `ssh` logrando así que después de un número de intentos de inicio de sesión, se bloquee la IP durante un cierto periodo de tiempo.

  <img width="1920" height="969" alt="Captura desde 2026-10-08 17-15-44" src="https://github.com/user-attachments/assets/4ba4e115-96df-4479-8c20-1518b7867151" />

  ---

  ## Lección 2

  En esta sesión hemos creado una `lamp` tanto en ***Alma*** como en ***Debian***.

  En ***Debian*** nos hemos instalado `tasksel`, a través del cual nos hemos podido instalar `apache2`, y una vez tenemos esto hecho lo único que hay que hacer es arrancar el proceso con `systemctl start apache2` y, poniendo nuestra **IP** en nuestro navegador, comprobamos que efectivamente nuestro servidor web está funcionando.

  En ***Alma*** hemos instalado los servicios `httpd`, `php`, `mariadb` (mysql), y `mariadb-server` para poder alojar nuestro servidor en la máquina. Una vez tenemos todo instalado arrancamos los procesos con `systemctl start nombre_proceso` y si es necesario los activamos con `systemctl enable nombre_proceso`.

  Una vez tenemos todos los procesos funcionando, al igual que con ***Debian*** comprobamos en nuestro navegador si tenemos funcionando nuestro servidor web poniendo la **IP** de la máquina.

  A continuación hemos creado el fichero `/var/www/html/index.php` para hacer una serie de pruebas en nuestro servidor, y para que se vean los cambios desde el navegador, reiniciamos el servicio `httpd`.

  <img width="1920" height="969" alt="Captura desde 2026-10-15 16-27-57" src="https://github.com/user-attachments/assets/def1b2d3-262f-44e3-982b-336865ee9669" />

  <img width="1920" height="969" alt="Captura desde 2026-10-15 16-28-05" src="https://github.com/user-attachments/assets/3773e98b-051b-4cf9-9a36-f2de9ddbc064" />

  ---

  ## Lección 3
  
  En esta práctica hemos aprendido principalmente a utilizar `git`, además de `dd`, `cp`, `tar` y `rsync` entre otras utilidades más.
  
  Dentro de la máquina ***Debian*** hemos ido aprendiendo poco a poco las operaciones más importantes de `git`, como lo son `git init`, `git add`, `git commit` y `git status` entre algunas otras, y a su vez hemos creado,  modificado, y subido a la nube de `github` el repositorio `gta6`.

  Hemos aprendido también a crear nuevas ramas dentro del repositorio con el comando `git branch <nombre>`, a cambiar de rama con `git checkout <nombre>`, y a fusionarlas con `git merge<nombre>`.

  Por último, dejo aquí abajo una imagen con los `commit` que he ido haciendo en la clase, véase que he hecho pocos `commit` debido a que ya había utilizado `git` con anterioridad y me sabía la mayoría de los comandos vistos en la práctica.

  <img width="1920" height="969" alt="Git" src="https://github.com/user-attachments/assets/19edf2a0-efb2-4259-9a36-b7748ca8d64d" />

---

# Práctica 3

  ## Lección 1

  ### Simulación de desconexión y reconexión de una parte del **RAID0** en ***Debian***

  Esta prueba la hemos hecho para simular un accidente hardware que nos podría ocurrir en la vida real, el cual es que nos deje de funcionar uno de los discos de un **RAID0**. 
  
  Provocamos un fallo software en el disco `/dev/sdb2`, el cual pertenece a nuestro raid `md1`, con el comando `sudo mdadm --manage --set-faulty /dev/md1 /dev/sdb2`, y al revisar el archivo `/proc/mdstat` podemos comprobar que se nos ha desconectado del raid, por lo que nuestro disco ha quedado expuesto a que si hay otro fallo perdamos todos los datos permanentemente.
  
  Para arreglarlo lo que vamos a hacer es primero eliminar y luego volver a conectar nuestro disco al raid con los comandos `sudo mdadm -r /dev/md1 /dev/sdb2` y `sudo mdadm -a /dev/md1 /dev/sdb2`.

  Por último, para comprobar que ha funcionado el montaje del raid, ejecutamos el comando `watch -n 1 cat /proc/mdstat` para ir viendo en tiempo real el porcentaje de los datos que se han copiado de una unidad a otra.

  <img width="2560" height="1329" alt="Captura desde 2026-10-31 18-56-05" src="https://github.com/user-attachments/assets/17c1b991-cfef-4281-bf2c-70ae252e2664" />

  ### Instalación **Zabbix** ***Debian***

  Para realizar la instalación del servidor **Zabbix** y su agente en la máquina ***Debian***, lo que vamos a hacer es seguir todos los pasos que se nos indica en su web, teniendo en cuenta que utilizamos la base de datos mysql(mariadb) y servidor apache:
  
    wget https://repo.Zabbix.com/Zabbix/7.4/release/debian/pool/main/z/Zabbix-release/Zabbix-release_latest_7.4+debian13_all.deb
    dpkg -i Zabbix-release_latest_7.4+debian13_all.deb
    apt update
    
    apt install Zabbix-server-mysql Zabbix-frontend-php Zabbix-apache-conf Zabbix-sql-scripts Zabbix-agent

    mysql -uroot -p
    password
    mysql> create database Zabbix character set utf8mb4 collate utf8mb4_bin;
    mysql> create user Zabbix@localhost identified by 'password';
    mysql> grant all privileges on Zabbix.* to Zabbix@localhost;
    mysql> set global log_bin_trust_function_creators = 1;
    mysql> quit;
    
    zcat /usr/share/Zabbix/sql-scripts/mysql/server.sql.gz | mysql --default-character-set=utf8mb4 -uZabbix -p Zabbix

    mysql -uroot -p
    password
    mysql> set global log_bin_trust_function_creators = 0;
    mysql> quit;

    Editar archivo /etc/Zabbix/Zabbix_server.conf:
    DBPassword=practicas,ise
    
    Por último ejecutamos los siguientes comandos:
    systemctl restart Zabbix-server Zabbix-agent apache2
    systemctl enable Zabbix-server Zabbix-agent apache2

  <img width="1722" height="1203" alt="Captura desde 2026-11-01 13-28-15" src="https://github.com/user-attachments/assets/f568bf20-f722-4a81-a1ff-aaa198f36f08" />
  <img width="1722" height="1203" alt="Captura desde 2026-11-01 13-28-29" src="https://github.com/user-attachments/assets/3ce37f90-57c1-486c-a814-36c47cc0faca" />

  Una vez tenemos instalado todo, nos metemos desde nuestro navegador y buscamos `http://192.168.56.105/Zabbix`, la cual es la URL de nuestro servidor **Zabbix**.

  <img width="2560" height="1329" alt="Captura desde 2026-11-01 13-28-58" src="https://github.com/user-attachments/assets/54888cb0-8a9f-4a2b-be88-bc0e52dc3a02" />
  
  Cuando tengamos ya nuestra web iniciada, iniciamos sesion con las credenciales `Usuario = Admin` y `Constraseña = Zabbix`, e inmediatamente cambiamos la contraseña para asegurarnos que nadie entre de una forma maliciosa.

  ### Instalación **Zabbix** ***Alma***

  Ahora, en nuestra máquina ***Alma***, únicamente vamos a instalar el agente de **Zabbix** de nuevo siguiedo los pasos que se nos indican en la web: 

    Comprobamos la versión de Alma que tenemos con:
    cat /etc/redhat-release
    
    Editamos el archivo /etc/yum.repos.d/epel.repo y añadimos lo siguiente:
    [epel]
    ...
    excludepkgs=Zabbix*

    Después ejecutamos los siguientes comandos:    
    rpm -Uvh https://repo.Zabbix.com/Zabbix/7.4/release/alma/10/noarch/Zabbix-release-latest-7.4.el10.noarch.rpm
    dnf clean all

    dnf install Zabbix-agent

    systemctl restart Zabbix-agent
    systemctl enable Zabbix-agent
    
    Una vez que tenemos Zabbix vamos a configurar en Alma el agente cambiando las siguentes lineas en el archivo /etc/Zabbix/Zabbix_agentd.conf:
    Server=192.168.56.105
    ServerActive=192.168.56.105
    Hostname=AlmaRaid

    Ahora, como Zabbix tiene como puerto predeterminado el 10050, ejecutamos el siguiente comando en ALMA para poder utilizarlo:
    sudo firewall-cmd --add-port=10050/tcp --permanent
    sudo firewall-cmd --reload

  <img width="1320" height="1369" alt="Captura desde 2026-11-01 13-38-47" src="https://github.com/user-attachments/assets/1f840cba-bee9-4a45-a2fe-e1d4aff435b3" />
  
  ### Configuración de la web **Zabbix**

  Ahora para configurar nuestra web **Zabbix** y poder monitorear nuestra máquina ***Debian*** y ***Alma***, mientras que para nuestra máquina ***Debian*** no hemos tenido que hacer nada porque ya viene por defecto, para nuestra máquina ***Alma*** la hemos tenido que dar de alta como host poniendo su respectiva IP y el *Puerto 10050*, ya que es el predeterminado que se utiliza para **Zabbix**, como grupo le ponemos *Linux servers*, y como plantilla *Linux by Zabbix agent*.

  <img width="1920" height="969" alt="Captura desde 2026-11-01 20-25-59" src="https://github.com/user-attachments/assets/12d538b9-1a83-4d2e-902b-41cce687a264" />

  A continuación, para controlar los puertos **SSH** y **HTTP** hemos añadido dos métricas:
  
  Estado del servicio **SSH**: es del tipo comprobación sencilla con clave `net.wqztcp.service[ssh,,22022]`, dejando ese hueco libre para que se utilice la IP que tenemos por defecto en el host, y ponemos 22022 porque es el puerto que habíamos establecido como predeterminado para este servicio.
  
  Estado del servicio **HTTP**: es del tipo comprobación sencilla y su clave es `net.tcp.service[http]`, y en este no cambiamos el puerto porque no lo habíamos tocado anteriormente.

  <img width="1210" height="130" alt="Captura desde 2026-11-01 20-27-32" src="https://github.com/user-attachments/assets/549a0c26-be25-4903-b42b-2315a7240aa9" />

  Además también vamos a añadir dos iniciadores para que de un aviso de cuando un servicio se caiga:
  
  Servicio **SSH** caído en AlmaRaid: Expresión `last(/AlmaRaid/net.tcp.service[ssh,,22022])=0` y *Severidad Alta*.
  
  Servicio **HTTP** caído en AlmaRaid: Expresión `last(/AlmaRaid/net.tcp.service[http])=0` y *Severidad Alta*.

  <img width="1308" height="80" alt="Captura desde 2026-11-01 20-29-25" src="https://github.com/user-attachments/assets/ecd4cb5b-54b0-4fda-91cf-5fd4213b9e17" />
  <img width="1308" height="77" alt="Captura desde 2026-11-01 20-30-29" src="https://github.com/user-attachments/assets/bcc4a2be-cf64-4dbc-b122-92b66d6732d0" />

  ### Simulación de caída del servicio **HTTP**

  Primero comprobamos los últimos valores que tenemos registrados de las conexiones a los servicios **SSH** y **HTTP** para ver que estén ambos funcionando.

  <img width="1920" height="969" alt="Captura desde 2026-11-01 20-33-09" src="https://github.com/user-attachments/assets/4c407d95-3680-4a45-9fa0-12d78895ec09" />

  <img width="1920" height="969" alt="Captura desde 2026-11-01 20-33-17" src="https://github.com/user-attachments/assets/4714dca3-e715-4247-8c77-dd4aae73df54" />

  A continuación apagamos el servicio **HTTP** con el comando `sudo systemctl stop httpd` para simular la caída, y comprobamos en nuestro panel principal de la web **Zabbix** que nos ha saltado el error.

  <img width="1920" height="969" alt="Captura desde 2026-11-01 20-36-07" src="https://github.com/user-attachments/assets/ec256693-4f0b-4bd3-bac3-cb6b8728ab68" />

  Por último encendemos de nuevo el servicio con el comando `sudo systemctl start httpd` y comprobamos que en nuestro panel se ha quitado la alerta del fallo y nos sale como resuelto.

  <img width="1920" height="969" alt="Captura desde 2026-11-01 20-38-13" src="https://github.com/user-attachments/assets/ed03d57e-f5f6-4af6-a818-c1f844bc1c64" />

  ### Problemas que me han surgido por el camino

  Al instalar el agente en ***Alma***, hemos tenido que modificar el archivo `/etc/Zabbix/Zabbix_agentd.conf` para establecer como servidor de **Zabbix** predeterminado el de nuestra máquina ***Debian***.

  En la métrica **SSH**, al poner `net.tcp.service[ssh]` y probarla nos daba error, por lo que tuvimos que modificarla añadiendo el puerto que habíamos cambiado por defecto quedándose así: `net.tcp.service[ssh,,22022]`.

  Al configurar el agente **Zabbix**, nos hemos topado con que el puerto 10050 no funcionaba (puerto por defecto de **Zabbix**), por lo que hemos tenido que abrir en el firewall para que pueda comunicarse con el agente y viceversa.

  ---

  ## Lección 2

  En esta lección, hemos aprendido como levantar un servicio de monitorización de discos RAID automatizado localmente en ***Debian***, y la configuración de `ansible` para ejecutar tareas remotas en ***AlmaRaid***.

  Para automatizar la revisión del estado de nuestros RAIDs sin depender de `cron`, se nos han dado tres ficheros llamados `mon_raid`, uno con extensión *.py*, otro con *.service*, y otro con *.timer*, los cuales he enviado a la máquina ***Debian*** haciendo uso del servicio `scp /ruta/local/archivo usuario@ip_remota:/ruta/destino/`.
  
Una vez que ya tenemos los archivos en nuestra máquina ***Debian***, usando la herramienta `systemctl`, habilitamos primero nuestro `mon_raid.timer`, el cual es el trigger de `mon_raid.system`, con el comando `sudo systemctl enable mon_raid.timer`. Por último habilitamos y arrancamos nuestro sistema `mon_raid.system`, el cual nos ejecuta el fichero `mon_raid.py`, con los comandos `sudo systemctl enable mon_raid` y `sudo systemctl start mon_raid`.

Ahora, para ver que todo está funcionando correctamente ejecutamos `sudo systemctl status mon_raid.timer` y `sudo systemctl status mon_raid.timer`, y después, para ver si se ha ejecutado nuestro servicio y sus salidas, ejecutamos `sudo journaltrl -u mon_raid`.

<img width="1920" height="969" alt="Captura desde 2026-11-05 16-07-25" src="https://github.com/user-attachments/assets/a27461af-9188-4fe6-9197-94d5f22fbc19" />
<img width="1762" height="939" alt="Captura desde 2026-11-08 20-20-30" src="https://github.com/user-attachments/assets/acfac4b8-0a0e-4a04-a5b0-28dce0f5aacd" />

A continuación, hemos instalado el servicio `ansible`, el cual sirve para ejecutar comandos en varias máquinas al mismo tiempo desde solamente una. Inmediatamente ejecutamos el comando `sudo ansible-config init >> /etc/ansible/ansible.conf` para poder modificar los parámetros del servicio a nuestro gusto dentro de su archivo de configuración.

Después, hemos creado un fichero `hosts` con las IPs de las máquinas en las que queremos ejecutar los comandos, siendo estas IPs las de ***Debian*** y ***AlmaRaid***. Una vez que tenemos nuestro fichero, para que funcione el comando `ansible` hemos tenido que exportar desde la máquina ***Debian*** a si misma su clave pública de **SSH**, y la de ***AlmaRaid*** no ha hecho falta porque ya la habíamos exportado en una lección anterior.

Una vez tenemos todo configurado, hemos probado que funcionara con `ansible -i hosts all -m ping`, y hemos pasado con `scp` el archivo `mon_raid.py` a la máquina ***AlmaRaid*** para poder ejecutarlo de forma remota. Por último, hemos ejecutado `ansible -i hosts all -a "/home/adrian/mon_raid.py"` y comprobado que los resultados son los que esperamos.

<img width="1762" height="939" alt="Captura desde 2026-11-08 12-55-21" src="https://github.com/user-attachments/assets/e3385fa1-a0f8-4a94-8c02-e3d878896222" />

---

# Práctica 4

  ## Lección 1:

  ### Ejercicio Obligatorio 1: Benchmarking del sistema con **Phoronix Test Suite** en ***Debian*** y ***Alma***

  En esta primera parte de la práctica, nuestro objetivo ha sido evaluar y comparar el rendimiento de CPU de nuestras dos máquinas virtuales ***Debian*** y ***Alma*** ejecutando un mismo benchmark individual de **Phoronix Test Suite** y monitorizando simultáneamente el consumo de recursos desde **Zabbix**.

  Antes de lanzar las pruebas, comprobamos que ambas máquinas virtuales contaban exactamente con los mismos recursos hardware asignados (4 vCPUs y 4 GiB de RAM) ejecutando el comando `lscpu | grep -E "Model name|CPU\(s\):" && free -h` en ambas terminales para asegurarnos de que la comparativa fuera justa:

  <img width="2560" height="1329" alt="Captura desde 2026-12-03 10-47-30" src="https://github.com/user-attachments/assets/8aca4774-272a-4b94-8cb2-ccf117eec0ff" />

  Para no saturar el disco de las máquinas virtuales, hemos elegido el benchmark individual `pts/compress-7zip`, que mide la capacidad de compresión y descompresión en **MIPS**.

  En ***Debian***, tras instalar la herramienta, ejecutamos el benchmark con `phoronix-test-suite benchmark pts/compress-7zip`, guardando los resultados bajo el nombre `benchmark_debian`. Durante la ejecución, monitorizamos en tiempo real la gráfica de uso de CPU en **Zabbix**, observando un pico máximo del **80.62 %** y obteniendo una media de **28 433 MIPS** en compresión y **14 871 MIPS** en descompresión:

  <img width="1320" height="1369" alt="Captura desde 2026-12-03 11-02-07" src="https://github.com/user-attachments/assets/e0bcc11c-bfd0-4766-b993-2be55fd6e0dc" />
  <img width="1824" height="465" alt="Captura desde 2026-12-03 11-02-23" src="https://github.com/user-attachments/assets/e86096b0-dde9-4d00-b6c3-08dff387d8e1" />

  A continuación, repetimos exactamente el mismo proceso en ***Alma*** ejecutando `phoronix-test-suite benchmark pts/compress-7zip` y guardando los resultados como `benchmark_alma`. En este caso, el pico de CPU registrado en **Zabbix** alcanzó el **52.59 %**, logrando una media de **29 198 MIPS** en compresión y **15 580 MIPS** en descompresión:

  <img width="1320" height="1369" alt="Captura desde 2026-12-03 11-08-31" src="https://github.com/user-attachments/assets/3f847034-f7da-4cf1-8e9c-da3dd74250bb" />
  <img width="1824" height="465" alt="Captura desde 2026-12-03 11-09-20" src="https://github.com/user-attachments/assets/015a7e17-bd6d-42e9-85f4-c6975ec33579" />

  Comparando ambos resultados, observamos que ***Alma*** obtiene un rendimiento ligeramente superior a ***Debian***. Esto puede deberse a que ***Debian*** soporta en segundo plano la carga del servidor **Zabbix** y su base de datos, lo que también puede explicar que su pico de CPU sea más elevado.
  

  ### Ejercicio Opcional 1: Benchmark en contenedor **Docker**

  Como ampliación, hemos vuelto a ejecutar exactamente el mismo test `pts/compress-7zip` dentro de un contenedor **Docker** con imagen de ***Debian*** sobre nuestra propia máquina virtual ***Debian***, manteniendo así exactamente el mismo hardware con el que hemos ejecutado los benchmarks anteriormente.

  Al finalizar la prueba, obtuvimos **28 918 MIPS** en compresión y **14 788 MIPS** en descompresión:

  <img width="1320" height="1369" alt="Captura desde 2026-12-03 11-19-14" src="https://github.com/user-attachments/assets/487c444f-d62b-4454-a018-c14a62262f55" />

  Como podemos comprobar, los valores son prácticamente idénticos a los obtenidos ejecutando el test directamente sobre la máquina virtual sin contenedor. Esto demuestra que **Docker** apenas introduce penalización en tareas intensivas de CPU al compartir directamente el kernel del sistema anfitrión sin necesidad de virtualizar el hardware como hace un hipervisor.
  
  #### Aclaración sobre los resultados

  Al ejecutar los benchmarks, ver los resultados que nos da el PC, y mirar el porcentaje de uso de la CPU desde **Zabbix**, nos indica una hora distinta debido a que el benchmark utiliza el formato UTC.

  ---

  ## Lección 2:

  ### Ejercicio Obligatorio 2: Benchmarking de servidores web con **Apache Benchmark** en ***Debian*** y ***Alma***

  En esta segunda parte de la práctica, nuestro objetivo ha sido evaluar y comparar el rendimiento de los servidores web **Apache** en nuestras máquinas virtuales ***Debian*** (`192.168.56.105`) y ***Alma*** (`192.168.56.110`) mediante la herramienta `ab`, monitorizando simultáneamente el tráfico de red en tiempo real desde **Zabbix**.

  Para que la prueba fuera realista y el cliente no compitiera por recursos de CPU contra el propio servidor web, instalamos el paquete `apache2-utils` en nuestro equipo anfitrión y lanzamos desde él las peticiones HTTP a través de la red privada virtual, comprobando además en el cliente que `ab` no llegaba a saturar los núcleos de nuestro portátil ni a generar cuellos de botella durante el envío de peticiones.

  Para probar cada servidor con dos niveles de carga distintos y mantener el tráfico el tiempo suficiente para que **Zabbix** reflejara los picos en sus gráficas, ejecutamos estas dos pruebas:
  1. Una prueba ligera de baja concurrencia: `ab -n 1000 -c 10 http://<IP>/`
  2. Una prueba sostenida de alta concurrencia durante 65 segundos con 200 clientes simultáneos: `ab -t 65 -n 2000000 -c 200 http://<IP>/`

  En ***Debian***, con 10 usuarios concurrentes se alcanzaron **26 000.36 peticiones/segundo** y una latencia media de **0.385 ms**. Al aumentar la carga sostenida a 200 usuarios concurrentes durante 65 segundos, el servidor completó un total de **753 684 peticiones** sin ningún fallo, estabilizándose en **11 595.07 peticiones/segundo** con una latencia media de **17.249 ms**:

  <img width="1320" height="1369" alt="Captura desde 2026-12-03 12-44-09" src="https://github.com/user-attachments/assets/1818a2f8-9a4d-417f-979a-6bff3bbc0c19" />
  <img width="1320" height="1369" alt="Captura desde 2026-12-03 12-45-07" src="https://github.com/user-attachments/assets/a6844968-5ab2-4aed-aa34-8d8a33cec8ea" />

  Al revisar la gráfica `Interface enp0s8: Network traffic` de ***Debian*** en **Zabbix**, observamos cómo el tráfico saliente pasa de apenas **269 Kbps** en reposo a alcanzar un pico máximo de **394.51 Mbps** durante la ráfaga de 200 conexiones simultáneas:

  <img width="1824" height="535" alt="Captura desde 2026-12-03 12-48-17" src="https://github.com/user-attachments/assets/2f0d041c-b789-49e6-b5c1-79d44289b8cb" />

  A continuación, repetimos exactamente las mismas pruebas contra ***Alma***. Con 10 usuarios concurrentes obtuvimos **6 367.89 peticiones/segundo** y una latencia media de **1.570 ms**. Durante la prueba sostenida de 65 segundos a 200 usuarios concurrentes, ***Alma*** completó **428 321 peticiones** sin errores, manteniendo una tasa media de **6 589.55 peticiones/segundo** y una latencia media de **30.351 ms**:

  <img width="1320" height="1369" alt="Captura desde 2026-12-03 12-49-01" src="https://github.com/user-attachments/assets/968f180d-53d6-4284-8bc7-a9cc6b3b6edf" />
  <img width="1320" height="1369" alt="Captura desde 2026-12-03 12-50-26" src="https://github.com/user-attachments/assets/ccdb4d90-f115-4420-8a7e-073c3e0bff6e" />

  En la gráfica `Interface enp0s8: Network traffic` de ***Alma*** en **Zabbix**, el tráfico saliente sube desde los **4.3 Kbps** en reposo hasta un pico máximo de **6.58 Mbps** (un volumen menor en Mbps que en ***Debian***, lo que puede deberse a que nuestro fichero `index.html` de prueba en ***Alma*** ocupa 117 bytes frente a los 10 703 bytes de la página por defecto de ***Debian***):

  <img width="1824" height="535" alt="Captura desde 2026-12-03 12-56-27" src="https://github.com/user-attachments/assets/067c349b-83fd-436a-8f74-8eae3a42cb91" />

  Analizando los resultados en conjunto, comprobamos que ambos servidores aguantan sin perder una sola petición ráfagas prolongadas de 200 usuarios concurrentes. Aunque ***Alma*** sirve un fichero `index.html` mucho más ligero que el de ***Debian***, ***Debian*** ofrece un rendimiento bruto notablemente superior en peticiones por segundo (casi el doble bajo máxima concurrencia y cuatro veces más con baja concurrencia), lo cual se explica por diferencias en la configuración por defecto de Apache y el filtrado de red activo (`firewalld`) en ***Alma***. En ambos casos, aumentar de 10 a 200 usuarios simultáneos incrementa lógicamente el tiempo medio de respuesta al repartirse la CPU y los hilos de Apache entre más conexiones activas.

  #### Aclaración sobre la captura de picos en Zabbix

  Inicialmente ejecutamos pruebas cortas de 10 000 peticiones que finalizaban en apenas medio segundo. Al comprobar las gráficas de **Zabbix**, notamos que apenas se reflejaba el pico de red debido a que **Zabbix** actualiza los datos una vez por minuto. Por ello sustituimos esa carga puntual por una ejecución sostenida de 65 segundos mediante el parámetro `-t 65`, lo que nos permitió capturar el impacto real en las gráficas.

  ### Ejercicio Obligatorio 3: Pruebas de carga y rendimiento de una API REST con **JMeter** y **Docker**

  En este tercer ejercicio de la práctica, nuestro objetivo ha sido desplegar una aplicación basada en microservicios mediante contenedores **Docker** en nuestra máquina virtual ***Debian*** (`192.168.56.105`) y someter su API REST a un escenario de carga concurrente con **Apache JMeter**, simulando el comportamiento simultáneo de alumnos y administradores.

  Para comenzar, clonamos el repositorio `ISE-P4App` en ***Debian*** y revisamos su historial y contenido. Al inspeccionar el registro con `git log --stat`, identificamos varias malas prácticas en el uso de **Git**: un único *commit* masivo (`41 files changed, 35624 insertions(+)`) con un mensaje poco descriptivo (*"Refactorizado!"*) en el que además se incluyeron archivos de configuración local del entorno de desarrollo (`.idea/`) y bloqueos de dependencias (`package-lock.json`) que deberían estar excluidos en `.gitignore`:

  <img width="1320" height="1369" alt="Captura desde 2026-12-03 18-21-06" src="https://github.com/user-attachments/assets/4d7e5f66-e7c3-4c20-a12f-23ed2711bb73" />

  A continuación, levantamos la arquitectura de la aplicación compuesta por dos contenedores y verificamos mediante `sudo docker ps` que ambos servicios estuvieran activos y exponiendo correctamente sus puertos:

  <img width="1320" height="1369" alt="Captura desde 2026-12-03 18-29-47" src="https://github.com/user-attachments/assets/0f52ac3b-f154-4ac3-b3a1-14c0efcfe43e" />

  Para lanzar la carga desde nuestro equipo anfitrión sin competir por recursos de CPU con los contenedores, desplegamos **JMeter** y diseñamos el plan `plan_pruebas_ise.jmx`. En la raíz del **Plan de Pruebas** definimos un **Gestor de Cabecera HTTP** con `Content-Type: application/x-www-form-urlencoded` y centralizamos la IP (`192.168.56.105`) y el puerto (`3000`) en **Valores por Defecto para Petición HTTP**:

  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-41-40" src="https://github.com/user-attachments/assets/ad451df3-4c1d-4da7-8b1f-2ace3c41fab0" />

  El escenario de carga modela **25 usuarios virtuales concurrentes** repartidos en dos grupos de hilos independientes:

  1. **Grupo de Hilos `Alumnos`:** simula **20 usuarios** con un periodo de subida de **110 segundos** y **1 iteración**, tomando sus credenciales de `alumnos.csv` mediante un *CSV Data Set Config*. Cada alumno realiza `POST /api/v1/authentication/login` con autenticación básica HTTP (`etsiitApi`) en el **Gestor de Autorización HTTP**, captura el token JWT devuelto (`El token es:(.+)`) mediante un **Extractor de Expresiones Regulares** en la variable `${token}`, y consulta su ficha en `POST /api/v1/alumnos/alum/` enviando `email=${login}` junto con la cabecera `Authorization: Bearer ${token}`. Entre peticiones añadimos un **Temporizador Aleatorio Gaussiano** (**3000 ms** de retardo base y **1000 ms** de desviación) para reproducir pausas reales de navegación:

  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-41-45" src="https://github.com/user-attachments/assets/5366edea-ceb5-46e7-a754-e06c827cab64" />
  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-41-49" src="https://github.com/user-attachments/assets/fe2ccdcc-9008-4db4-b4cd-dbc9606880a4" />
  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-42-25" src="https://github.com/user-attachments/assets/06909482-fbb7-4cc3-aa3a-ef350fb1cf40" />

  2. **Grupo de Hilos `Administradores`:** simula **5 administradores** con un *Ramp-up* de **5 segundos** y **1 iteración**. Tras autenticarse leyendo `administradores.csv` contra `POST /api/v1/authentication/login` y extraer su JWT, cada administrador entra en un **Controlador de Bucle de 10 iteraciones** para lanzar consultas consecutivas a `POST /api/v1/alumnos/alum/` parametrizadas con los correos de `alumnos.csv`:

  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-42-34" src="https://github.com/user-attachments/assets/7948ad8e-90c6-4a55-964b-1f7d640c73ce" />

  #### Validación funcional y análisis de resultados

  Para comprobar el correcto funcionamiento del flujo de autenticación y consulta antes de analizar las métricas globales, revisamos las peticiones en **Ver Resultados en Árbol**, verificando que todas las llamadas finalizan con código `200 OK`: tanto la emisión del token JWT en el inicio de sesión (`El token es:eyJ...`) como la recuperación del documento JSON completo del alumno en las peticiones posteriores:

  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-44-46" src="https://github.com/user-attachments/assets/09a655cb-caea-43bd-9458-f26d9fe89f4f" />
  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-45-13" src="https://github.com/user-attachments/assets/76f1e0e9-b954-49ae-b3e2-d851d7afc24e" />

  Una vez completada la ejecución de los 25 hilos concurrentes, el **Informe Agregado** refleja una tasa de error del **0.00%** en las cuatro operaciones evaluadas (`Login Admin`, `Consultar Alumno (Admin)`, `Login Alumno` y `Recuperar datos alumno`). Al ejecutarse sobre la red privada virtual (`Host-Only`), los tiempos de respuesta son muy bajos: la media global se sitúa en **2 ms** y el 95 % de las consultas se resuelven en **5 ms o menos**, registrándose únicamente un pico puntual de **21 ms** en el primer inicio de sesión administrativo debido a la sobrecarga inicial de validación criptográfica y firma del token JWT. En conjunto, la API soporta sin saturarse la concurrencia planteada, alcanzando **12.6 peticiones/segundo** en las consultas en bucle de los administradores:

  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-45-42" src="https://github.com/user-attachments/assets/f02d2990-bb43-498d-944f-13337151a712" />
  <img width="2098" height="1202" alt="Captura desde 2026-12-03 20-45-47" src="https://github.com/user-attachments/assets/c4bdc6a8-012a-4326-ba85-d67107f74f45" />

  ---

  ## Lección 3:

  ### Ejercicio Opcional 2: Ajuste y optimización del servidor web **Apache** en ***Debian***

  En esta última parte de la práctica, nuestro objetivo ha sido analizar el impacto real que tiene el ajuste de parámetros internos del servidor web **Apache** en nuestra máquina virtual ***Debian*** (`192.168.56.105`) ante una carga sostenida de alta concurrencia, comparando su rendimiento antes y después de la optimización mediante **Apache Benchmark** (`ab`) y la monitorización de red en **Zabbix**.

  En primer lugar, inspeccionamos la configuración inicial del servicio en ***Debian*** para establecer una referencia. Comprobamos que **Apache** estaba operando con el módulo de multiprocesamiento `mpm_prefork` (que crea un proceso independiente del sistema operativo por cada conexión simultánea), con un límite máximo de **150 trabajadores** (`MaxRequestWorkers 150`) y un tiempo de retención de conexiones persistentes de **5 segundos** (`KeepAliveTimeout 5`):

  <img width="1000" height="1009" alt="Captura desde 2026-12-04 16-12-45" src="https://github.com/user-attachments/assets/68464d7f-2e40-474c-8064-64642bf42ad3" />

  Con esta configuración por defecto, lanzamos desde nuestro equipo anfitrión una ráfaga sostenida de **200 conexiones concurrentes durante 65 segundos** mediante `ab -t 65 -n 2000000 -c 200 http://192.168.56.105/`. El servidor completó **1 758 399 peticiones** sin ningún fallo, alcanzando una tasa media de **27 052.29 peticiones/segundo**, un tiempo medio de respuesta de **7.393 ms** y una mediana de **7 ms**:

  <img width="1000" height="1009" alt="Captura desde 2026-12-04 16-15-58" src="https://github.com/user-attachments/assets/1191e3c7-e252-4b20-b8fb-d0003adc22b4" />

  A continuación, aplicamos tres modificaciones orientadas a mejorar la gestión de la concurrencia y reducir la latencia de respuesta bajo múltiples clientes simultáneos:

  1. **Cambio de modelo de concurrencia (`mpm_prefork` → `mpm_event`):** sustituimos el MPM basado en procesos por el modelo híbrido orientado a eventos (`mpm_event`), que gestiona las conexiones mediante hilos ligeros asíncronos. Para mantener compatibilidad con la interfaz web de **Zabbix** bajo `mpm_event`, migramos la ejecución de PHP al gestor de procesos independiente **PHP-FPM** (`proxy_fcgi`).
  2. **Ampliación de trabajadores simultáneos (`MaxRequestWorkers`):** elevamos el límite de **150** a **250** hilos trabajadores (`StartServers 3`, `MinSpareThreads 75`, `MaxSpareThreads 250` y `ThreadsPerChild 25`) en `/etc/apache2/mods-available/mpm_event.conf`, evitando que los 200 clientes simultáneos tuvieran que esperar en cola.
  3. **Reducción del tiempo de espera en conexiones persistentes (`KeepAliveTimeout`):** rebajamos este parámetro de **5** a **2 segundos** en `/etc/apache2/apache2.conf` para liberar con mayor rapidez los hilos ocupados por conexiones inactivas.

  Tras validar la sintaxis y reiniciar el servicio, verificamos en la terminal de ***Debian*** que `Server MPM: event` y todos los nuevos valores estuvieran activos:

  <img width="1000" height="1009" alt="Captura desde 2026-12-04 16-36-27" src="https://github.com/user-attachments/assets/634174c9-71c7-49b0-b966-585c80f166e7" />

  Seguidamente, repetimos exactamente el mismo test de carga (`ab -t 65 -n 2000000 -c 200 http://192.168.56.105/`) desde nuestro anfitrión para evaluar el comportamiento tras los ajustes. En esta segunda ejecución, el servidor completó **1 390 011 peticiones** sin errores, logrando una tasa media de **21 384.78 peticiones/segundo** y una latencia media de **9.352 ms**:

  <img width="1000" height="1009" alt="Captura desde 2026-12-04 16-38-52" src="https://github.com/user-attachments/assets/fd4034d0-f3bd-43bf-9a4c-ff0c4ac3745f" />


  En la gráfica `Interface enp0s8: Network traffic` de **Zabbix**, observamos cómo el tráfico saliente de ***Debian*** durante la ráfaga optimizada alcanza un pico máximo de **727.54 Mbps** sin registrar ningún paquete descartado ni errores de transmisión:

  <img width="1811" height="529" alt="Captura desde 2026-12-04 16-42-30" src="https://github.com/user-attachments/assets/df341dec-a88c-4708-bfe5-0537b532de5a" />

  #### Conclusiones sobre el ajuste de rendimiento

  Al contrastar las métricas detalladas de ambos benchmarks, observamos un comportamiento característico del ajuste de sistemas en entornos virtualizados con recursos finitos:

  * **Reducción de la latencia típica (mediana):** la combinación de hilos asíncronos en `mpm_event` y la liberación rápida de conexiones (`KeepAliveTimeout 2`) reduce la mediana del tiempo de respuesta a menos de la mitad, pasando de **7 ms** a **3 ms** (con un mínimo de **0 ms** frente a los **2 ms** iniciales), lo que significa que más del 50 % de las peticiones se resuelven de forma prácticamente instantánea.
  * **Compromiso entre concurrencia y capacidad de CPU de la MV:** al elevar `MaxRequestWorkers` a **250** y mantener activo en segundo plano el demonio **PHP-FPM**, la máquina virtual acepta más hilos trabajando en paralelo bajo saturación extrema (`-c 200`), lo que introduce mayor contención de CPU en los picos (elevando el percentil 99 % de **22 ms** a **115 ms** y el tiempo máximo puntual de **131 ms** a **479 ms**) y sitúa el rendimiento medio sostenido en **21 384.78 req/s**. Esto demuestra que aumentar el número de hilos máximos mejora la respuesta mediana y evita rechazos de conexión, pero debe equilibrarse siempre con los núcleos virtuales asignados al servidor.

---

# Seminario: Introducción a la Administración de Servidores

  ## Actividad 1: Búsqueda, clasificación y análisis de ofertas de empleo
  
  Para realizar la comparativa se han seleccionado dos ofertas de nivel **Junior (sin experiencia previa exigida)** con perfiles técnicos equivalentes orientados a la administración de sistemas Linux, automatización e infraestructura como código (IaC).
  
  ### 1. Oferta Nacional: *Automation Engineer Junior* (Logicalis Spain)
  * **Ubicación y modalidad:** Madrid (100 % Teletrabajo).
  * **Contrato y salario:** Indefinido | 30.000 € – 35.000 € brutos/año.
  * **Tecnologías principales:** Linux, Ansible (AAP/AWX), Terraform, Python, Git, Rundeck/Jenkins, APIs REST; valorable Bash, Kubernetes/OpenShift y cloud (AWS, Azure, GCP).
  * **Capturas de la oferta:**
  
  <img width="889" height="830" alt="Captura desde 2026-12-10 18-48-00" src="https://github.com/user-attachments/assets/ef301603-e965-4b20-9c09-a9fbf5ebbde3" />
  <img width="889" height="830" alt="Captura desde 2026-12-10 18-48-26" src="https://github.com/user-attachments/assets/bd9233fc-40e0-4076-80c8-cc3b0568cc3f" />
  <img width="889" height="830" alt="Captura desde 2026-12-10 18-48-32" src="https://github.com/user-attachments/assets/4780eff3-283b-4c9d-ab07-c24888aec1cc" />
  
  ### 2. Oferta Internacional: *Junior DevOps Engineer* (Crowder Consulting)
  * **Ubicación y modalidad:** Birkenhead, Reino Unido (Trabajo híbrido).
  * **Contrato y salario:** Indefinido (*Permanent*, 37,5 h/semana) | Desde £30.000 brutos/año (~35.000 €).
  * **Tecnologías principales:** Infraestructura como Código (IaC), scripting (Python), control de versiones, CI/CD, monitorización de sistemas operativos y entornos cloud (AWS, Azure, GCP).
  * **Capturas de la oferta:**

  <img width="889" height="830" alt="Captura desde 2026-12-10 18-51-47" src="https://github.com/user-attachments/assets/fb9cdaf9-0b6d-4ea7-beb6-a84ee789670c" />
  <img width="889" height="830" alt="Captura desde 2026-12-10 18-52-09" src="https://github.com/user-attachments/assets/606bc402-c165-4f87-ab9e-08326857a210" />
  <img width="889" height="830" alt="Captura desde 2026-12-10 18-52-15" src="https://github.com/user-attachments/assets/7a1ef991-d30a-4f42-9a89-1a9492612549" />

  ---
  
  ### Clasificación según los grupos empresariales del seminario
  
  Atendiendo a la división funcional expuesta en el seminario para departamentos de administración de sistemas:
  
  1. **Grupo de Administración de Virtualización y Contenedores (Perfil principal):** Ambas ofertas giran en torno al aprovisionamiento automatizado de infraestructura (Terraform / IaC), despliegue en nube pública (AWS, Azure, GCP) y orquestación de contenedores (Kubernetes, OpenShift).
  2. **Grupo de Administración del Sistema Operativo (Perfil principal):** En los dos puestos se exige base en administración de sistemas Linux, automatización de tareas mediante *scripting* (Python, Bash) y monitorización de sistemas en producción.
  3. **Grupo de Administración de Servidor de Aplicaciones (Perfil secundario):** Aparece de forma transversal mediante la gestión de flujos CI/CD, integración con APIs REST y nociones de bases de datos.
  4. **Grupo de Administración de Almacenamiento (Storage):** No se requiere especialización dedicada a nivel de cabinas SAN/NAS en ninguno de los dos puestos, al delegarse el almacenamiento en proveedores cloud o equipos de infraestructura de nivel base.
  
  > **Nota estructural:** Se aprecia claramente la diferencia entre una gran consultora/integradora con áreas muy definidas (**Logicalis**, donde el puesto se integra en un equipo específico de Automatización que colabora con Arquitectura e Infraestructura) y una empresa de tamaño medio (**Crowder Consulting**), donde el rol adopta un enfoque más transversal ("navaja suiza") abarcando despliegue, monitorización y políticas de seguridad.
  
  ---
  
  ### Comparativa y reflexión
  
  | Criterio | Oferta Nacional (Logicalis Spain) | Oferta Internacional (Crowder Consulting - UK) |
  | :--- | :--- | :--- |
  | **Puesto** | Automation Engineer Junior | Junior DevOps Engineer |
  | **Salario bruto anual** | 30.000 € – 35.000 € | Desde £30.000 (~35.000 € – 36.000 €) |
  | **Modalidad** | 100 % Remoto | Híbrido (oficina + teletrabajo) |
  | **Stack exigido** | Más concreto en herramientas (Ansible, AWX, Terraform, Rundeck) | Más conceptual y generalista (IaC, CI/CD, scripting, Cloud) |
  | **Formación** | Plan de carrera y certificaciones adaptadas al puesto | Mentor asignado y formación interna para obtener certificaciones |
  
  **Reflexión:**
  * **Similitud técnica:** El mercado nacional y el internacional convergen en el mismo perfil moderno de administración de sistemas: ya no se busca únicamente operar servidores manualmente, sino automatizar su ciclo de vida mediante código (Ansible, Terraform, Python) y buenas prácticas de control de versiones (Git), aplicando directamente los principios de automatización y reproducibilidad vistos en el seminario.
  * **Acceso sin experiencia:** Ambas ofertas demuestran que la puerta de entrada para perfiles recién titulados pasa por demostrar una base sólida en Linux, *scripting* y fundamentos de redes/cloud, mientras que el dominio de plataformas corporativas específicas se adquiere dentro de la empresa.
  * **Apuesta por las certificaciones:** Un punto muy positivo en ambos casos es que las propias empresas incluyen la financiación y preparación de certificaciones oficiales como parte del plan de incorporación.
  
  ---
  
  ## Actividad 2: Selección de certificaciones de interés
  
  Tras analizar el temario del seminario y los requisitos reales de las ofertas anteriores, las certificaciones más interesantes para complementar mi perfil como ingeniero informático son:
  
  1. **RHCSA (*Red Hat Certified System Administrator*):**
     * **Por qué:** Es una de las certificaciones de administración Linux más demandadas y prácticas del mercado (examen 100 % basado en resolución de tareas reales en terminal). Además, conecta directamente con el ecosistema empresarial de Red Hat (Ansible Automation Platform y OpenShift) que aparece en ofertas como la de Logicalis.
  2. **LFCS (*Linux Foundation Certified System Administrator*) o LPIC-1:**
     * **Por qué:** Como alternativa independiente de la distribución, acredita conocimientos sólidos en administración de sistemas, redes, almacenamiento y seguridad en entornos Linux estándar.
  3. **Certificación Cloud de nivel Associate (AWS Certified SysOps Administrator / Solutions Architect o Microsoft Azure Administrator AZ-104):**
     * **Por qué:** Tanto en la oferta española como en la británica se menciona explícitamente el trabajo con **AWS, Azure y GCP**. Combinar una certificación de administración Linux (RHCSA/LFCS) con una de infraestructura en la nube cubre exactamente la intersección entre *Administración de SO* y *Virtualización/Cloud* que demanda el sector.
  4. **CKA (*Certified Kubernetes Administrator*):**
     * **Por qué:** A medio plazo, dado el peso creciente de los contenedores y plataformas como OpenShift frente a la virtualización tradicional, es la certificación de referencia para gestionar clústeres en producción.
