### DISEÑO ARQUITECTÓNICO DEL SISTEMA Sprint 1

#### HISTORIAS DE USUARIO:

* [HU01](HU01) Consultar catálogo de álbumes
* [HU02](HU02) Consultar la información detallada de un álbum
* [HU03](HU03) Consultar listado de artistas
* [HU04](HU04) Consultar la información detallada de un artista
* [HU05](HU05) Consultar listado de coleccionistas


------------

#### Diagrama de clases

![class-diagram](https://user-images.githubusercontent.com/98785911/202911543-34ddd54f-c899-4623-960b-f324b95e1c40.png)


Para este segundo Sprint y el desarrollo de las historias de usuario seleccionadas presentamos un diagrama de clases del sistema con 3 clases, álbum, musician y coleccionista, donde 1 coleccionista puede tener 1 o muchos álbumes, 1 álbum puede tener 1 o mucho artistas y un artista puede tener uno o mucho álbumes.

Cada una de las clases tienen sus respectivos atributos, cada uno con su tipo de dato, en su mayoría son strings que se cargan del backend de la aplicación. 

La presente arquitectura parte de la evolución del desarrollo de la aplicación desde el sprint 1 y un mejor entendimiento del funcionamiento y alcance que se espera de la aplicación.

Con esta información a nivel de diagrama de clases damos alcance a la arquitectura del sistema para el desarrollo de las cinco historias de usuario en mención.

------------------

### Diagrama de componentes

![componentDiagram](https://user-images.githubusercontent.com/98785911/202911552-65aab59e-9614-48c1-b4f4-00d789a659ab.png)

En el diagrama de componentes ilustramos el diseño arquitectónico a nivel de las cinco historias de usuario en mención mediante el patrón MVVM, con 1 actividad y 6 fragmentos uno para cada funcionalidad. Esta actividad se comunican por medio de la VistaModelo con el Repository que a su vez se comunica con el servicio de datos remotos (backend) mediante llamados HTTP. A su vez la capa de modelo se comunica con Vista Modelo y con repository.

De esta manera abarcamos la totalidad de las 5 historias de usuario del Sprint 2 desarrolladas mediante el patrón idóneo para aplicaciones móviles android.