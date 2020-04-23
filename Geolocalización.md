Al ser una aplicación para el control y registro de la actividad física, para que se pueda cuantificar la distancia y el recorrido realizado será necesario que el usuario tenga activo el GPS/localización.
En cada de que no esté activa la localización la aplicación funcionará correctamente, excluyendo las funcionalidades dependientes de los datos de altitud y latitud.
La implementación del rastreo de la localización se realiza en las siguientes clase:
* FallbackLocationTracker: Clase encargada de obtener la posición del dispositivo a partir de los servicios de red y del GPS.
* ProviderLocationTracker: Clase que se encarga de capturar los eventos de localización del dispositivo.

Por otro lado también se hace uso de la localización en:
* GoogleMapPositionFragment: Clase encargada de calcular y representar la posición actual del usuario.
* GoogleMapRouteFragment: Clase encargada de calcular y representar la ruta finalizada.
* GoogleMapTrackerFragment: Clase encargada de calcular y representar la ruta actual.
