Al ser una aplicación para el control y registro de la actividad física se debe calcular la distancia y el recorrido realizado por el usuario, y para ello es necesario que el dispositivo tenga activo el GPS/localización.

En caso de que no esté activa la localización en el dispositivo, la aplicación funcionará correctamente, excluyendo las funcionalidades dependientes de los datos de altitud y latitud (localización).

La implementación del rastreo de la localización se realiza en las siguientes clases:

* FallbackLocationTracker: Clase encargada de obtener la posición del dispositivo a partir de los servicios de red y del GPS.
* ProviderLocationTracker: Clase que se encarga de capturar los eventos de localización del dispositivo.

Por otro lado también se hace uso de la localización en las siguientes clases:

* GoogleMapPositionFragment: Clase encargada de calcular y representar la posición actual del dispositivo.
* GoogleMapRouteFragment: Clase encargada de calcular y representar la ruta finalizada.
* GoogleMapTrackerFragment: Clase encargada de calcular y representar la ruta actual.
