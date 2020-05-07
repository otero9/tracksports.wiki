Las funcionalidades que requieren almacenamiento son:
* El perfil del usuario.
* Los ejercicios del usuario. Tanto los ya realizados como los pendientes o planificados.
* Las posiciones en el mapa del usuario en cada ejercicio.

En este proyecto se ha utilizado el gestor de BBDD SQLite junto al patrón DAO para llevar a cabo la definición de la persistencia de datos. Se ha decidido utilizar esta tecnología porque Android proporciona una API muy completa y sencilla para su tratamiento. Esto junto al uso del patrón DAO, dan la posibilidad de independizar el acceso a los datos del resto de la aplicación permitiendo cambiar la implementación, o el propio gestor de BBDD, sólo modificando la capa Modelo quedando oculto el cambio al resto de capas.

En el siguiente diagrama se muestran las clases persistentes que componen el modelo de la aplicación:
![](https://github.com/otero9/tracksports/blob/master/images/Almacenamiento/clasesPersistentes.png)

El uso del patrón DAO se hace en conjunción con el patrón DTO, para definir los objetos de la persistencia de datos.

En el desarrollo de la aplicación, se ha decidido crear una clase DAO junto a su implementación por cada objeto del domino para mantener de manera independiente los métodos de acceso a cada tabla. Por tanto podemos diferenciar los siguientes DAO:

* ExerciseDAO y ExerciseDAOImpl: Proporciona el API necesaria para dar de alta, baja y listar las actividades que realiza un usuario.
* ProfileDAO y ProfileDAOImpl: Proporciona el API para el alta, baja, modificación y listado de perfiles.
* PendingExerciseDAO y PendingExerciseDAOImpl: Ofrece el API para insertar, borrar y listar ejercicios programados por el usuario para su ejecución a posteriori.
* MapPositionDAO y MapPositionDAOImpl: Interfaz de acceso a la tabla donde se almacenan las coordenadas.
* ExerciseMapPositionDAO y ExerciseMapPositionDAOImpl: Interfaz de acceso a la tabla donde se almacenan las relaciones entre ejercicios y coordenadas.

A continuación se muestra el detalle del DAO de acceso a las actividades:
![](https://github.com/otero9/tracksports/blob/master/images/Almacenamiento/exerciseDAO.png)

A la hora de representar los objetos del domino de persistencia y de transferencia de datos a otras aplicaciones, se ha decidido utilizar al patrón DTO para encapsular sus atributos y facilitar el manejo de dicha información.

Por un lado se ha definido un DTO por cada tabla de BBDD y por otro lado un DTO por cada objeto de comunicación a través del servicio Web. Podemos diferenciar entonces los siguientes DTO:
* Exercise: Encapsula los atributos de una actividad realizada por un usuario.
MapPosition: Encapsula la información de las coordenadas obtenidas en la aplicación.
* PendingExercise: Información de los ejercicios pendientes de ejecutar por el usuario.
* Profile: Lista de atributos que identifica a un usuario dentro de la aplicación.
* ProfileExerciseWS: Información de la lista de ejercicios que realiza un usuario en la comunicación a través del WebService.
* ExerciseWS: Información de un ejercicio en la comunicación a través del WebService.
* RoutePointWS: Coordenada de un ejercicio en la comunicación a través del WebService.
* ExerciseResponseWS: Respuesta que devuelve el WebService en la comunicación para la alta de ejercicios.
* RegistrationRequestWS: Petición para el registro de un perfil en la comunicación WebService.
* RegistrationResponseWS: Respuesta al registro de un perfil a través del WebService.
* EditRequestWS: Petición para la edición de un perfil en la comunicación WebService.
* EditResponseWS: Respuesta a la edición de un perfil a través del WebService.
* AuthenticationResponseWS: Respuesta de la autenticación de un perfil a través del WebService.

A continuación se muestra el detalle del DTO del perfil:
![](https://github.com/otero9/tracksports/blob/master/images/Almacenamiento/perfilDTO.png)


