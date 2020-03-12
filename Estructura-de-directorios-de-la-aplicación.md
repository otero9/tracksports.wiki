* **app**
  * **app\libs**: Librerías adicionales utilizadas en la aplicación.
  * **app\src**: 
    * **app\src\main\AndroidManifest.xml**: Es un fichero de configuración fundamental en cualquier aplicación Android. En este se definen entre otras cosas:
      * La versión de Android utilizada en la aplicación
      * Los permisos que requiere la aplicación.
      * Las diferentes Actividades y Servicios que componen la aplicación.
    * **app\src\main\res**: Conjunto de ficheros que definen el estilo y Vista de la aplicación.
      * **drawable**: Se definen los ficheros de configuración que representan los componentes de la vista que se definen de forma propia para cambiar el estilo por defecto que proporciona Android, tales como botones, interruptores, barras de progreso, etc.
      * **drawable-***: Se definen los diferentes elementos gráficos utilizados en la aplicación, tales como iconos o logos, en sus diferentes tamaños para adaptarse a la resolución de cada dispositivo móvil.
      * **layout**: Componen los ficheros XML que definen la vista estática que se le muestra al usuario y con la que se comunica a partir de los eventos que gestiona el Presentador.
      * **values***: Se definen las configuraciones de la aplicación relacionadas con estilos, colores y textos utilizados. Según el lenguaje del dispositivo o su versión se pueden definir diferentes configuraciones.
    * **app\src\androidTest**: Contiene tests simples de android.
    * **app\src\test**: Contiene tests de la aplicación.
    * **app\src\main\java**: Contiene el código de la aplicación dividido en subpaquetes para diferenciar el Modelo del Presentador.
      * **app\src\main\java\com\udc\master\tfm\tracksports**: En el directorio raíz se encuentra la actividad principal de la aplicación MainActivity junto con un Adaptador SectionPageAdapter y una factoría TabFactory que permiten construir la vista que se muestra al usuario.
        * **app\src\main\java\com\udc\master\tfm\tracksports\alarm**: En este paquete se encuentran los servicios y receptores definidos en la aplicación. Los servicios son componentes que permiten ejecutar determinadas tareas de larga duración en la aplicación. Los receptores permite a la aplicación recibir “intents” que son lanzados por el sistema o por otra aplicación aunque no existan componentes que estén en ejecución.
          * **AlarmReceiver**: Receptor encargado de ejecutar el servicio AlarmService.
          * **AlarmService**: Servicio encargado de comprobar si existen ejercicios dados de alta en la aplicación para su ejecución. En caso de existir notificará al usuario con una notificación.
          * **DiscardExerciseReceiver**: Receptor encargado de descartar un ejercicio pendiente cuando el usuario selecciona dicha opción en la notificación que ha recibido.
          * **StartExerciseReceiver**: Receptor encargado de ejecutar la aplicación iniciando un ejercicio pendiente cuando el usuario selecciona dicha opción en la notificación que ha recibido.
        * **app\src\main\java\com\udc\master\tfm\tracksports\bbdd**: En este conjunto de paquetes se define el código que representa el Modelo de la aplicación. En cada uno de los paquetes se define los DO y DAO para el acceso a cada tabla del modelo de datos de la aplicación. Además en el paquete Factory se define una factoría para obtener las implementaciones concretas de los métodos de acceso a la base de datos.
        * **app\src\main\java\com\udc\master\tfm\tracksports\common**: En este paquete se definen elementos propios de la aplicación que sobrescriben los que proporcionan las librerías de Android para proveer de una mayor funcionalidad adaptada a las necesidades requeridas.
          * **chrono**: Componente que representa un cronómetro como un TextView para poder medir el tiempo de ejecución de los ejercicios.
          * **dialog**: Componente propio que representa una ventana (con imagen y texto) que se le muestra al usuario para seleccionar una opción entre todas las disponibles.
          * **speak**: Componente para poder reproducir sonidos en la aplicación.
          * **spinner**: Componente propio que representa una lista de elementos (con título, imagen y texto) para que el usuario seleccione uno de ellos.
          * **textView**: Componente que representa un TextView propio para poder definir un valor por defecto y una medida. Se utiliza para mostrar en los elementos del spinner.
          * **touch**: Componente encargado de gestionar los eventos de pulsación del usuario sobre un elemento. Se utiliza para saber cuándo el usuario interactúa con los mapas de la aplicación.
        * **app\src\main\java\com\udc\master\tfm\tracksports\directcom**: En este paquete se almacenan las clases que permiten sincronizar los datos recogidos y almacenados en la aplicación con los servicios externos.
          * **fitness**: Se define el servicio para la sincronización de los ejercicios realizados con la plataforma de Google Fit.
          * **rest**: Se define el servicio Rest que permite sincronizar los perfiles y los ejercicios realizados a una plataforma Web definida por el usuario. Este paquete a su vez se divide en:
            * Los servicios encargados de comunicarse con la plataforma.
            * Los objetos de comunicación con esos servicios.
            * La factoría para instanciar dichos servicios.
            * Las tareas asíncronas que se invocan desde la aplicación para llevar a cabo la sincronización.
        * **app\src\main\java\com\udc\master\tfm\tracksports\fragments**: En este paquete se definen la gran mayoría de lógica que compone el Presentador de la aplicación. Se definen los diferentes fragmentos y actividades en que se divide la aplicación y que se encargan de gestionar toda su lógica.
          * **diary**: Paquete donde se encuentran las clases que gestionan el tratamiento de los ejercicios realizados y la propia creación de los mismos para su posterior ejecución. Esta paquete abarca las funcionalidades de:
            * Listar los ejercicios realizados
            * Eliminar ejercicios
            * Sincronizar ejercicios
            * Mostrar la gráfica resumen por día de los ejercicios
            * Mostrar el detalle de ejercicio
            * Mostrar el detalle gráfico del ejercicio
            * Mostrar la ruta del ejercicio
            * Listar los ejercicios pendientes
            * Añadir un ejercicio para su ejecución
            * Eliminar ejercicio pendiente
          * **home**: Paquete donde se encuentra la clase que representa la pantalla inicial que se muestra al usuario. Se define la lógica de la ejecución de ejercicios mostrando su avance al usuario.
          * **map**: Paquete donde se encuentra la clase que representa el mapa donde se muestra la ruta que realiza un usuario durante la ejecución de un ejercicio.
          * **profile**: Paquete donde se encuentran las clases para la gestión y tratamiento de perfiles. Este paquete abarca las funcionalidades de:
            * Alta y baja de perfiles
            * Listar los perfiles dados de alta
            * Seleccionar el perfil por defecto
            * Sincronizar los perfiles
          * **settings**: Paquete donde se encuentra la clase que representa los ajustes del sistema. Da la posibilidad al usuario de modificar los ajustes y guardarlos.
        * **app\src\main\java\com\udc\master\tfm\tracksports\graph**: En este paquete se declaran las clases encargadas de gestionar la visualización de las gráficas de los ejercicios realizados.
        * **app\src\main\java\com\udc\master\tfm\tracksports\locationtracker**: En este paquete se encuentran las clases que se encargan de monitorizar la posición actual del usuario. Para ello se comunican con los servicios de red y el GPS para obtener la posición e ir actualización a medida que el usuario se desplaza.
        * **app\src\main\java\com\udc\master\tfm\tracksports\map**: En este paquete se encuentra la lógica de pintar la posición del usuario en los mapas que provee Google Maps. Existen tres fragmentos diferentes, uno por cada tipo de mapa utilizado en la aplicación.
        * **app\src\main\java\com\udc\master\tfm\tracksports\stepdetector**: Conjunto de clases que engloban la lógica de obtener los datos del acelerómetro para llevar a cabo las mediciones durante un ejercicio. Se incluye también un paquete listener donde se definen los “Listeners” que se encargan de calcular toda esa lógica.
        * **app\src\main\java\com\udc\master\tfm\tracksports\time**: ”Listeners” utilizados para conocer cuando un cronómetro finaliza su ejecución.
        * **app\src\main\java\com\udc\master\tfm\tracksports\utils**: Clases de utilidad para la aplicación, se incluyen:
          * Gestión de alarmas
          * Utilidades de encriptado
          * Manejo de fechas
          * Utilidades de formateo
          * Gestión de notificaciones
          * Manejo de cadenas de caracteres
          * Manejo de las preferencias de la aplicación

