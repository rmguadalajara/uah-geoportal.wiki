Para poder crear las capas a partir de ficheros GeoTIFF primero, habrá que guardar el fichero que se pretenda usar como capa en el directorio que aparece en la imagen. Habrá que tener en cuenta la ruta de despliegue del Geoserver para calcular la ruta exacta.
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/07db3e7b-0158-4efc-aac8-e86da634b44e)

Una vez tengamos el fichero disponible para GeoServer, accedemos a la consola web, nos logamos como administradores, con las credenciales admin/geoserver. Y pichamos en la opción: Espacios de trabajo.
En este punto nos tenemos que asegurar que hay un espacio de trabajo propio sobre el cual añadir nuestros orígenes de datos. Yo he dejado creado uno que se llama uah, pero esto es interesante que se discuta a nivel interno del grupo, ya que irá ligado a la dinámica de trabajo. Se puede plantear que cada persona tenga su espacio y publique su información o que todos contribuyan al mismo.  
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/3e52aac5-b696-465b-b89e-b1c34d09af2a)


![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/e83f1463-c9d6-44b9-b146-59b141f5c971)

Una vez comprobado que el espacio de trabajo está correctamente creado hay que pinchar en la pestaña: Almacenes de datos.
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/d87c1a4c-3bb2-43c5-b6f8-4a58555b6e39)

Una vez dentro se pincha en: Agregar nuevo almacén.
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/66229da4-3ba7-491e-ba53-e68d1fe83311)

Cuando nos pide el tipo de almacén, en este caso será GeoTIFF, pero existe la capacidad de trabajar con múltiples tipos de orígenes de datos. Es interesante para explorar distintas contribuciones a la publicación de capas o mapas. 
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/bd67fffa-49db-4ae1-8a7e-e66284ca1a77)

Una vez seleccionado el tipo, se configura el origen de datos concreto. En rojo se han marcado los campos importantes a tener en cuenta para rellenar. A tener en cuenta que donde pone: Parámetros de conexión, la url, coincide con la definición de la carpeta que hemos creado donde se alojan los ficheros GeoTIFF.
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/8167386e-7c8a-4b0a-a8af-d10be8d1c9ac)

Se pulsa el botón guardar y aparece la siguiente pantalla, que quiere decir que una vez configurado el origen se puede añadir la capa contenida, para ello se pincha en el texto marcado en rojo: publicación

 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/87d14782-4711-468f-9441-230e7a882bd5)

Esto te lleva al proceso de publicación de la capa, se puede rellenar una gran cantidad de información que os puede ser de gran relevancia, como puede ser la autoría, etc… Pero yo he marcado en este manual solamente los parámetros indispensables para que se visualice con el estilo requerido por el proyecto. Esto es, en la pestaña publicación:
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/562dfb90-5b42-40ff-b3dd-99515c0aae56)

En el apartado estilos, debe aparecer como estilo por defecto uah:estilo_uah_rsg (definido a partir de vuestro requisitos) y como estilos seleccionados el mismo estilo. 

![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/02a3a609-a5c9-43f7-862d-1f9b1c38a6ea)

 
Una vez añadida, se puede comprobar en el siguiente menú que la publicación ha sido correcta:
 
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/afbb7d89-71c3-4ba1-aab0-5298baccc979)

Pinchando en el texto OpenLayers se puede acceder a un visualizador basado en OpenLayers 
que muestra la capa y sus atributos, con un menú para jugar con sus parámetros:  

![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/e84df6d3-5dfd-47d0-aa8d-c43987756ab2)
