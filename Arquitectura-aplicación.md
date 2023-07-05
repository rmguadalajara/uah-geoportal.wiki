## Paradigma tecnológico de la aplicación: 
### 1. Tecnologías utilizadas:
Dado que se ha primado la mantenibilidad posterior al desarrollo inicial se ha optado por una combinación de tecnologías lo más simple posible. En este caso HTML5 y JavaScript.
De tal manera que no hay que tener en cuenta cualquier marco tecnológico externo, como podría ser NodeJS, Vue o React.
### 2. Librerías de desarrollo
La librería que se ha utilizado para implementar toda la funcionalidad en JavaScript ha sido [OpenLayers](https://openlayers.org/). Que es una librería de código abierto para el desarrollo GIS. Cuenta con una [documentación](https://openlayers.org/doc/) extensa y un conjunto de [ejemplos](https://openlayers.org/en/latest/examples/)

## Estructura de la aplicación: 
La raiz de la aplicación tiene este aspecto
![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/f2733e8b-f23c-419e-8083-7c2a731fe871)
En ella se puede ver:
### 1. Fichero index.html: 
Es la página de inicio de la aplicación. Aquí habrá que hacer las modificaciones que se quieran para la página de landing.
### 2. El fichero .gitignore: 
Es un fichero importante, aquí se manejan las exclusiones del repositorio git por tipo o nombre de archivo. Es importante mantenerlo actualizado para evitar subir ficheros innecesarios.
### 3. El fichero README.md: 
Es el que contiene la información que se muestra al abrir el repo en GitHub. Es la carta de presentación del proyecto y es importante tenerla bien alimentada para que la gente conozca lo que hay de un solo vistazo.
### 4. Carpeta pages: 
En esta carpeta estarán los ficheros .html donde estará el código que se muestre en la aplicación, dentro de esta carpeta existe el siguiente contenido:

![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/6d0cc44a-f057-482a-946d-2427522ca420)


*  4.1 Fichero maps.html : Es el fichero html más importante de la aplicación, tiene todo el código de la vista de los mapas. Tiene la declaración de los elementos visuales en lenguaje hmtl. 
*  4.2 Fichero contact.html : Actualmente desatendido. En el futuro debería contener la visualización de los datos de contacto y algún formulario de envío de cuestiones.
### 5. Carpeta static: 
En esta carpeta están todos los ficheros estáticos de la aplicación. Como CSS, javascript, imágenes o kml

![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/5bc2b7b5-34fe-466d-916f-4c0354b244cb)


* 5.1 Carpeta capas: Aquí estarán todos los ficheros con datos geográficos como pueden ser los kml's:
* 5.2 Carpeta css: Aquí estarán todos los ficheros css con las reglas de estilo a aplicar a las vistas
* 5.3 Carpeta js: Aquí estarán todos los ficheros javascript. Estos son los más importantes de la aplicación ya que es donde está todo el código de funcionalidad de la aplicación. A parte de los js referenciados por dependencia se han desarrollado 6 ficheros:

![image](https://github.com/rmguadalajara/uah-geoportal/assets/131444334/1948ee69-dbcd-4f4a-8fce-ff3d4ba16801)

  * 5.3.1 map-controls.js Fichero con funcionalidad de controles como posicionador del ratón, control de escala, barra lateral, zoom.
  * 5.3.2 map-drawing.js Fichero con funcionalidad de dibujo sobre los mapas.
  * 5.3.3 map-layers.js Fichero con funcionalidad de definición y representación de las distintas capas tanto kml como WMS referenciadas ad hoc y sus estilos asociados. También contiene la declaración del mapa.
  * 5.3.4 map-measures.js Fichero con funcionalidad de mediciones sobre el mapa.
  * 5.3.5 map-measures.js Fichero con funcionalidad de tooltips en el click sobre elementos.
  * 5.3.6 map-wms-control.js Fichero con funcionalidad de acceso a servicios WMS externos y añadirlos al mapa actual. También lo añade al layer switcher y da el control de opacidad sobre los mismos.