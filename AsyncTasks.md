A continuación se listan los puntos donde se ha visto necesario utilizar tareas asíncronas en nuestra app:

* En la Home o pantalla principal de nuestra aplicación donde se visualiza el estado actual del ejercicio, cuando este se finaliza, su registro se realizará con una tarea asíncrona. (HomeFragment.java -> AsyncSaveExercise).
Ejemplo (si el usuario hace click en "Accept"):
![](https://github.com/otero9/tracksports/blob/master/images/home/exercise_home.png)

* Si el usuario se quiere sincronizar con el servicio web, la autenticación del mismo se realizará asíncronamente. (AutenticationWSAsync.java)

* En el registro de un nuevo perfil para poder estar sincronizado. (RegisterProfileWSAsync.java)

* En el caso de que el usuario esté sincronizado contra el servicio web, la operación de modificar los datos del perfil también se hace de manera asíncrona. (EditProfileWSAsync.java)

* La sincronización de los ejercicios contra el servicio web. (SaveExerciseWSAsync.java)

* La sincronización con GoogleFit de un nuevo ejercicio. (AsyncGoogleFitExercise.java)

* La sincronización con GoogleFit de los cambios de un ejercicio. (AsyncGoogleFitExercise.java)




