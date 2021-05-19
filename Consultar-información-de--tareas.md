### Consultar información de tareas
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Consultar información de tareas|
|Descripciòn|El usuario selecciona una tarea dentro de una lista generada.|
|Datos entrada|Nivel de desagregación, Tarea a consultar|
|Datos salida|Se visualiza nombre y descripción de la tarea, prioridad, fecha de entrega, estado, responsable y comentarios del responsable de una tarea|
|Mockup|![image](https://user-images.githubusercontent.com/69682620/116143674-0ba15500-a6a1-11eb-884a-96601efc9027.png)|
|Diagrama casos de uso consultar información de tareas|![image](https://user-images.githubusercontent.com/69682620/118887090-779d6480-b8bf-11eb-86b3-1d4c182814c5.png)|
|Actor|Usuario|
|Requerimiento base|CU03|
|Precondiciones|El usuario selecciona un nivel de desagregación: Por usuario, por grupo de usuarios, por proyecto, por rango de fechas de entrega o por prioridad.|
|Poscondiciones|El sistema muestra en pantalla nombre y descripción, prioridad, fecha de entrega, estado, responsable y comentarios del responsable de la tarea seleccionada.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hacer clic en la pestaña tareas|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta secciòn|
|3|Administrador|Hace clic en el botòn consultar tareas|
|4|Sistema|El sistema muestra en pantalla un campo para buscar tareas por coincidencias de texto y los siguientes filtros de búsqueda: Por usuario, por grupo de usuarios, por proyecto, por rango de fechas de entrega o por prioridad|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si no existen tareas con las condiciones que solicita el usuario en la base de datos, al dar clic en el botón “Buscar” se mostrará una pantalla sin información y un mensaje que informe al respecto.|
|2|Si existen tareas que cumplan con los filtros que el usuario indique, se deben listar única y exclusivamente las tareas que cumplan con estas condiciones.|
|3|Si no se hace uso de ningún filtro y se da clic en el botón buscar, el sistema debe arrojar un mensaje de error.|


