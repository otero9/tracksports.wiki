En la aplicación se utilizarán los siguientes tipos de sensores:
* Sensores de Movimiento: Miden la aceleración y rotación en los tres ejes. Permiten contar pasos y detectar la inclinación, rotaciones, golpes y balanceos.
* Sensores de Posición: Son capaces de obtener la posición física del dispositivo.


Sensor acelerómetro:

* UpdatableRunningFragment.java: Clase abstracta que engloba los fragmentos en los que se actualizara la información del recorrido.
  * method registerDetector(): Método que registra un listener para medir los pasos con el acelerómetro. Se instancia utilizando Sensor.TYPE_ACCELEROMETER
* StepDetector.java: Clase encargada de detectar los pasos realizados y notificar a todos sus listeners. Se utiliza Sensor.TYPE_ACCELEROMETER para detectar si el evento recibido proviene del sensor del acelerómetro.

Sensor posición:
* Para obtener la posición física del dispositivo se consulta su geolocalización a través de los APIs de GoogleMaps.

