### DISEÑO ARQUITECTÓNICO DEL SISTEMA Sprint 1

#### HISTORIAS DE USUARIO:

* [HU01](HU01) Consultar catálogo de álbumes
* [HU02](HU02) Consultar la información detallada de un álbum 

------------

#### Diagrama de clases

<img width="446" alt="Diagrama_de_clases" src="https://user-images.githubusercontent.com/98785911/199844552-fe58fcb1-bf56-4336-a45e-6e060e71da2c.png">

Para este primer Sprint y el desarrollo de las historias de usuario seleccionadas presentamos un diagrama de clases del sistema con 2 clases, canción y albúm, donde 1 albúm puede tener 1 o muchas canciones y muchas canciones pueden pertenecer a un álbum. 

La clase canciones se compone de nombre y duración, mientras que la clase álbum tiene nombre, cover (caratula del álbum), fecha de lanzamiento, breve descripción del álbum, genero al que prertenece y el sello discográfico que lo produjo. Dentro del atributo genero existe una enumeración con rock, pop y salsa por el momento, mientras que el sello incluye sony, universal y warner.

Con esta información a nivel de diagrama de clases damos alcance a la arquitectura del sistema para el desarrollo de las dos historias de usuario en mención.

------------------

### Diagrama de componentes

<img width="459" alt="Diagrama_de_componentes" src="https://user-images.githubusercontent.com/98785911/199844591-5b7f19aa-3fdf-489d-a206-537158da724b.png">

En el diagrama de componentes ilustramos el diseño arquitectónico a nivel de las dos historias de usuario en mención mediante el patrón MVVM, con 2 actividades, cada una con un fragmento, la primera para Album y la segunda para Detalle Álbum. Estas dos actividades se comunican por medio de la VistaModelo con el Modelo Album que es un repository, a su vez este repository se comunica con el servicio de datos remotos (backend) mediante llamados HTTP.

De esta manera abarcamos la totalidad de las 2 historias de usuario del Sprint 1 desarrolladas mediante el patrón idóneo para aplicaciones móviles android.
