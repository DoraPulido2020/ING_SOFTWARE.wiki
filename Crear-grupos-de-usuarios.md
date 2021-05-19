### Crear grupos de usuarios
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Crear grupos de usuarios|
|Descripciòn|El usuario ingresa la información de las entradas en los campos del formulario. Luego el usuario da clic en el botón “Crear”.|
|Datos entrada|Nombre del grupo, Descripción, Usuarios asociados (Opcional)|
|Datos salida|Se visualiza un mensaje de éxito y la información que se almacena en la base de datos.|
|Mockup|crear|
|Diagrama caso de uso crear grupos de usuarios|![image](https://user-images.githubusercontent.com/69682620/118888701-9b61aa00-b8c1-11eb-8741-a68930168fac.png)|
|Requerimiento base||
|Precondiciones|No aplica|
|Poscondiciones|El sistema guarda en la base de datos la información que se ingresó en el formulario y muestra un mensaje de éxito. Luego se visualiza en la pantalla los datos que se ingresaron.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña "Grupos de usuarios"|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta sección (Observar Mockups)|
|3|Administrador|Hace clic en el botón "crear grupos de usuarios"|
|4|Sistema|El sistema muestra en pantalla los siguientes campos para ser diligenciados: Nombre del grupo, Descripción y la opción de seleccionar los usuarios asociados.|
|5|Administrador|Ingresa información en los campos solicitados|
|6|Administrador|Hace clic en el botón "Aceptar"|
|7|Sistema|Guarda la información en la base de datos.|


##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si hay algún campo del formulario que es obligatorio y está sin diligenciar, al momento de intentar almacenar la información en la base de datos, se visualizará en pantalla un mensaje de error.|
|2|Si se ingresa un dato en el formulario que es incompatible con el tipo de dato asignado al campo, se visualizará en pantalla un mensaje de error.|
|3|Si se ingresa un dato en el formulario que excede la longitud establecida para el campo, se visualizará en pantalla un mensaje de error.|
|4|Si todos los campos del formulario están debidamente diligenciados, al momento de guardar la información en la base de datos, se visualizará en pantalla un mensaje de éxito.|
|