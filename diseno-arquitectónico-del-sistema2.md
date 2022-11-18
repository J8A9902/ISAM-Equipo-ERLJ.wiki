### DISEÑO ARQUITECTÓNICO DEL SISTEMA Sprint 1

#### HISTORIAS DE USUARIO:

* [HU01](HU01) Consultar catálogo de álbumes
* [HU02](HU02) Consultar la información detallada de un álbum
* [HU03](HU03) Consultar listado de artistas
* [HU04](HU04) Consultar la información detallada de un artista
* [HU05](HU05) Consultar listado de coleccionistas


------------

#### Diagrama de clases

![class-diagram](https://user-images.githubusercontent.com/98785911/202614139-44eab5bf-b886-4597-a078-13d335a213b6.jpeg)


Para este segundo Sprint y el desarrollo de las historias de usuario seleccionadas presentamos un diagrama de clases del sistema con 3 clases, álbum, artista y coleccionista, donde 1 coleccionista puede tener 1 o muchos álbumes, 1 álbum puede tener 1 o mucho artistas y un artista puede tener uno o mucho álbumes.

Cada una de las clases tienen sus respectivos atributos, cada uno con su tipo de dato, en su mayoría son strings que se cargan del backend de la aplicación. 

La presente arquitectura parte de la evolución del desarrollo de la aplicación desde el sprint 1 y un mejor entendimiento del funcionamiento y alcance que se espera de la aplicación.

Con esta información a nivel de diagrama de clases damos alcance a la arquitectura del sistema para el desarrollo de las cinco historias de usuario en mención.

------------------

### Diagrama de componentes

<img width="459" alt="Diagrama_de_componentes" src="https://user-images.githubusercontent.com/98785911/199844591-5b7f19aa-3fdf-489d-a206-537158da724b.png">

En el diagrama de componentes ilustramos el diseño arquitectónico a nivel de las dos historias de usuario en mención mediante el patrón MVVM, con 2 actividades, cada una con un fragmento, la primera para Album y la segunda para Detalle Álbum. Estas dos actividades se comunican por medio de la VistaModelo con el Modelo Album que es un repository, a su vez este repository se comunica con el servicio de datos remotos (backend) mediante llamados HTTP.

De esta manera abarcamos la totalidad de las 2 historias de usuario del Sprint 1 desarrolladas mediante el patrón idóneo para aplicaciones móviles android.