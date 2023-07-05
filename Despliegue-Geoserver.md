Se van a detallar los pasos necesarios para poder desplegar una instancia de Geoserver. [Aquí](https://geoserver.org/) está toda la documentación del proyecto, así como todas las descargas necesarias y documentación.

### 1.	Desplegar geoserver: 
Copiar la carpeta /usr/local/geoserver de nuestro server a una ruta conocida en el server de destino (está totalmente autocontenido y agnóstico al entorno)

### 2.	Comprobar version de java: 
en el servidor de destino ejecutar: ``java -version``, ver el resultado. Geoserver necesita java 11 o 18, yo he trabajado con la 11.

### 3.	Instalar java 11 (en caso de ser necesario): 
Ejecutar: ``sudo yum install java-11-openjdk-devel``

### 4.	Configurar la version de java por defecto para ejecución: 
En el caso de nuestro server, he puesto que la versión de java por defecto que se ejecute sea la instalada anteriormente de la siguiente manera: ``sudo alternatives –config java``. Mostrará un listado con todas las versiones disponibles de java y habrá que introducir el número correspondiente a la versión 11 y pulsar intro. 

Hay que tener en cuenta una cosa, en caso de que en esa máquina se ejecuten otros servicios que tiran de la jdk este paso puede ser conflictivo. Ya que otras aplicaciones podrían empezar a ejecutarse bajo otra versión y eso puede dar problemas, se puede comprobar con el comando: ``ps ax |grep java``, si ese comando no da ninguna salida es que no hay ningún otro proceso en ejecución que ejecute la máquina virtual de java. 

Si el comando da alguna salida, en ese caso habría que ver varias posibilidades, desde modificar el script de startup de geoserver hasta hacer un fichero de arranque de servicio modificando la variable JAVA_HOME al vuelo. Lo ideal sería evitar este último caso, pero en caso contrario habría que valorar las distintas opciones. 

### 5.	Crear usuario de ejecución: 
Este paso opcional, yo lo he puesto a correr en nuestro server como root, pero es buena práctica tener usuarios dedicados para los servicios. Así que se puede crear un usuario llamado geoserver y un grupo llamado geoserver: ``sudo adduser -g geoserver  geoserver. ``

### 6.	Darle la propiedad al nuevo user de toda la carpeta de geoserver: 
Con el siguiente comando ``sudo chown -R geoserver [path a la carpeta de geoserver]``

### 7.	Configurar permisos de ejecución sobre scripts de arranque: 
Hay que darle permisos de ejecución a los scripts de arranque al propietario de los ficheros: ``chmod -R 741 [path a la carpeta de geoserver]/bin ``(valorar por los sysadmins si debe ser 741, 700, 770 o 740 mi sugerencia es 741)

### 8.	Crear un servicio:
Para que arranque de forma autónoma y desasistida se crea un servicio de ejecución, para hacerlo hay que crear un fichero de arranque, con el comando: ``nano /etc/init.d/geoserver.service`` Con el siguiente contenido:

````Description=GeoServer Service
After=network.target

[Service]
Type=simple

User=geoserver
Group=geoserver

Environment="GEOSERVER_HOME=[ruta a la carpeta geoserver]"

ExecStart=[ruta a la carpeta geoserver]/bin/startup.sh
ExecStop=[ruta a la carpeta geoserver]/bin/shutdown.sh

[Install]
WantedBy=multi-user.target
````

### 9.	Recarga de servicios:
Para recargar los servicios disponibles con el comando: ``systemctl daemon-reload``

### 10.	Habilitar servicio
Para configurar que se arranque automáticamente el servicio geoserver se hace con el comando: ``systemctl enable –now geoserver.service``

### 11.	Comprobación de estado: 
Se puede comprobar el estado de arranque del servicio con los comandos: 
*     systemctl status geoserver.service (comprobar estado)
*     systemctl start  geoserver.service (arrancar servicio)
*     systemctl stop geoserver.service (parar servicio)
*     systemctl restart geoserver.service (reiniciar servicio)

Si todo ha ido bien el comando de status debe devolver algo parecido a esto:
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/3f63214c-6c0f-4988-8bc4-28ec4cc7a717)

### 12. Casos a tener en cuenta
En este punto, si todo ha ido bien debería haberse levantado el proceso y estaría disponible en el puerto 8080 de esa máquina el geoserver con user/pass (admin/geoserver)
Ahora habría que valorar distintas opciones en función del entorno técnico y las restricciones de seguridad. 

En caso de no tener problema en publicar servicios en el puerto 8080 y haber instalado el geoserver en una máquina distinta al geoportal. Solo habría que cambiar en el geoportal en dos ficheros el valor localhost:8080 por [ip_servidos:8080].

En caso de no querer publicar el puerto 8080 y haberlo desplegado en una máquina distinta al geoportal. Habría que instalar un apache y hacer los virtual host en el fichero httpd.conf de apache necesarios para redirigir todo el tráfico del puerto 80 (http estándar) con una uri determinada al 8080/geoserver.

Sería algo parecido a esto: 

````
<VirtualHost *:80>

    ProxyPreserveHost On

    ProxyPass        "/geoserver" "http://localhost:8080/geoserver"

    ProxyPassReverse "/geoserver" "http://localhost:8080/geoserver"

    ServerName hostname.example.com

</VirtualHost>
````

En caso de no querer publicar el puerto 8080 y haber desplegado en la misma máquina que el geoportal. Es el mejor de los casos, en teoría no habría que hacer nada, ya que el geoportal referencia con localhost, y lo encuentra en la misma máquina. 

En el caso de querer funcionar con https, quedaría en manos de los sysadmins, ya que hay que hacer el virtual host en el 443 pero hay que empezar a referenciar a los certificados emitidos por la CA GEANT (por lo que he visto analizando el certificado ofrecido en la página del grupo) y su clave privada, información sólo en conocimiento de los sysadmins y que debería ser altamente restringida. En este caso puedo ayudar, pero estaría siempre en manos de otras personas. 
