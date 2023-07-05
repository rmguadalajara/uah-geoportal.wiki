Para configurar un entorno de desarrollo funcional para modificar la aplicación habrá que dar los siguientes pasos
### 1. Clonar el repositorio:
Con el comando `git clone https://github.com/rmguadalajara/uah-geoportal.git` esto nos da un directorio de trabajo

### 2. Instalar el VSCode:
Es el editor de código más adecuado para el caso, ya que es ligero y flexible. [Aquí ](https://keepcoding.io/blog/que-es-y-como-instalar-visual-studio-code/) hay unas instrucciones básicas.

### 3. Importar el directorio de clonado al workspace de VSCode:
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/8180b174-8bca-4706-bdd5-559f5ebf6bda)
Seleccionar la carpeta de clonado del repo

### 4. Instalar el XAMPP (windows):
Para desarrollar en un caso lo más parecido a un entorno real y para evitar la protección CORS de los navegadores, hay que alojar la aplicación tras un apache. El Apache se puede instalar en windows con la aplicación XAMPP. [Aquí](https://www.ionos.es/digitalguide/servidores/herramientas/instala-tu-servidor-local-xampp-en-unos-pocos-pasos/) unas instrucciones básicas.

### 5. Configurar el apache:
En la ruta [path a xampp]/apache/conf en el fichero httpd.conf habrá que añadir las siguientes líneas:
```
Alias /geoportal/ [ruta local repo clonado]

<Directory "[ruta local repo clonado]">
      Options Indexes FollowSymLinks MultiViews
      AllowOverride All
      Require local
</Directory>
```
De tal manera al levantar el apache el geoportal estará disponible en la ruta del navegador: http://localhost/geoportal
