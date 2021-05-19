### Consultar tareas asignadas
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Consultar tareas asignadas|
|Descripciòn|El usuario selecciona una tarea de las que se muestren en pantalla para ver la información asociada.|
|Datos entrada|Tarea a consultar|
|Datos salida|Según la tarea que se seleccione, se observará el nombre de la tarea, la descripción, fecha de entrega, estado y prioridad.|
|Mockup|Crear|
|Diagrama de caso de uso consultar tareas asignadas|![image](https://user-images.githubusercontent.com/69682620/118892036-e41b6200-b8c5-11eb-803f-428bd08b16dc.png)|
|Requerimiento base|CU15|
|Precondiciones|El administrador debe crear y asignar una tarea a los usuarios de un grupo de trabajo.|
|Poscondiciones|El usuario observa en pantalla el nombre, la descripción, fecha de entrega, estado y prioridad de la tarea que se haya seleccionado.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Responsable|Toca la opción "ir a tablero de trabajo" en la pantalla principal|
|2|Sistema|Muestra en pantalla un listado las tareas asignadas al usuario y a su grupo de usuarios según el estado en que se encuentren.|
|3|Responsable|Elige y toca alguna de las tareas que se enlistan en pantalla |
|4|Sistema|Muestra en una ventana emergente la siguiente información de la tarea: Nombre de tarea, Descripción de la tarea, Fecha de entrega, Nivel de prioridad, Usuario asignado, Proyecto asociado.|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si el usuario no tiene tareas asignadas, podrá consultar única y exclusivamente las tareas de su grupo de usuarios.|
|2|Si ningún miembro del equipo de trabajo tiene tareas, el módulo de consultas no se habilitará para el usuario y se mostrará un mensaje que informe al respecto.|
|3|El sistema mostrará única y exclusivamente la información asociada correcta de la tarea seleccionada, según lo almacenado en la base de datos.|
|4|A la hora de consultar solo se muestran las tareas que estén asignadas al grupo de trabajo o al usuario.|