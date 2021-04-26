### Crear tareas
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Crear tareas|
|Datos entrada|Nombre de tarea, Descripción de la tarea, Fecha de entrega, Nivel de prioridad, Usuario asignado, Proyecto asociado|
|Datos salida|Se visualiza un mensaje de éxito y la información que se almacena en la base de datos.|
|Descripciòn|El usuario ingresa la información de las entradas en los campos del formulario. Luego el usuario da clic en el botón “Crear”.|
|Mockup|![image](https://user-images.githubusercontent.com/69682620/116143230-7e5e0080-a6a0-11eb-8e7a-1f66b839ba01.png)|
|Actor|Usuario|
|Requerimiento base|RQ02, RQ03|
|Precondiciones|El usuario debe autenticarse con nombre de usuario y contraseña.|
|Poscondiciones|El sistema guarda en la base de datos la información que se ingresó en el formulario y muestra un mensaje de éxito. Luego se visualiza en la pantalla los datos que se ingresaron.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña tareas|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir|
|3|Administrador|Hace clic en el botòn crear tareas|
|4|Sistema|El sistema muestra en pantalla los siguientes campos para ser diligenciados: 
1. Nombre de tarea 
2. Descripción de la tarea 
3. Fecha de entrega 
4. Nivel de prioridad. 
5. Usuario asignado. 
6. Proyecto asociado|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si hay algún campo del formulario que es obligatorio y está sin diligenciar, al momento de intentar almacenar la información en la base de datos, se visualizará en pantalla un mensaje de error.|
|2|Si se ingresa un dato en el formulario que es incompatible con el tipo de dato asignado al campo, se visualizará en pantalla un mensaje de error.|
|3|Si se ingresa un dato en el formulario que excede la longitud establecida para el campo, se visualizará en pantalla un mensaje de error.|
|4|Si todos los campos del formulario están debidamente diligenciados, al momento de guardar la información en la base de datos, se visualizará en pantalla un mensaje de éxito.|
