### DISEÑO ARQUITECTÓNICO DEL SISTEMA Sprint 3

#### HISTORIAS DE USUARIO:

* [HU01](HU01) Consultar catálogo de álbumes
* [HU02](HU02) Consultar la información detallada de un álbum
* [HU03](HU03) Consultar listado de artistas
* [HU04](HU04) Consultar la información detallada de un artista
* [HU05](HU05) Consultar listado de coleccionistas
* [HU06](HU06) Consultar la información detallada de coleccionista
* [HU07](HU07) Crear un álbum
* [HU08](HU08) Menu de navegación
* [HU09](HU09) Asociar tracks con un álbum

------------

#### Diagrama de clases


![class-diagram](https://user-images.githubusercontent.com/98785911/204694743-7ff7dfbc-d394-4144-8d3d-750cc0c3c987.png)


Para este tercer Sprint y el desarrollo de las historias de usuario seleccionadas presentamos un diagrama de clases del sistema con 4 clases, álbum, musician, coleccionista y track, donde 1 coleccionista puede tener 1 o muchos álbumes, 1 álbum puede tener 1 o mucho artistas, un artista puede tener uno o mucho álbumes y un álbum puede tener 1 o más tracks.

Cada una de las clases tienen sus respectivos atributos, cada uno con su tipo de dato, en su mayoría son strings que se cargan del backend de la aplicación. 

La presente arquitectura parte de la evolución del desarrollo de la aplicación desde el sprint 1 y 2, así como del mejor entendimiento del funcionamiento y alcance que se espera de la aplicación.

Con esta información a nivel de diagrama de clases damos alcance a la arquitectura del sistema para el desarrollo de las nueve historias de usuario en mención.

------------------

### Diagrama de componentes

![componet-diagram](https://user-images.githubusercontent.com/98785911/204696248-99f683d3-3270-45d1-9f11-46f7bc1c5003.png)


En el diagrama de componentes ilustramos el diseño arquitectónico a nivel de las nueve historias de usuario en mención mediante el patrón MVVM, con 1 actividad y 9 fragmentos uno para cada funcionalidad. Esta actividad se comunican por medio de la VistaModelo con el Repository que a su vez se comunica con el servicio de datos remotos (backend) mediante llamados HTTP. A su vez la capa de modelo se comunica con Vista Modelo y con repository.

De esta manera abarcamos la totalidad de las 9 historias de usuario del Sprint 3 desarrolladas mediante el patrón idóneo para aplicaciones móviles android.

------------------

### Diagrama de despliegue

![pakage-diagram](https://user-images.githubusercontent.com/98785911/204696392-3bca3992-43af-45ca-b738-35d9bbf6adca.png)

El despliegue de la aplicación se lleva a cabo en 3 paquetes, el primero el compuesto por la arquitectura MVVM del sistema, un segundo paquete compuesto por el sistema operativo en el cual se despliega la aplicación (android) y un tercer paquete que es el dispositivo movil desde el cual se visualiza la aplicación.
