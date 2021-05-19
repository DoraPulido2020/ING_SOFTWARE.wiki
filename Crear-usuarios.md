### Crear usuarios
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Crear usuarios|
|Descripciòn|El usuario ingresa la información de las entradas en los campos del formulario. Luego el usuario da clic en el botón “Crear”.|
|Datos entrada|Nombre, Nickname, Grupo de usuarios asociado, Correo electrónico, Contraseña, Confirmación de contraseña|
|Datos salida|Se visualiza un mensaje de éxito y la información que se almacena en la base de datos.|
|Mockup|![image](https://user-images.githubusercontent.com/69682620/116145886-7a7fad80-a6a3-11eb-99bc-586d7c88a5cf.png)|
|Diagrama caso de uso crear usuarios|![image](https://user-images.githubusercontent.com/69682620/118887753-66a12300-b8c0-11eb-97be-925a2567d315.png)|
|Actor|Usuario|
|Requerimiento base|CU05, CU06|
|Precondiciones|No aplica.|
|Poscondiciones|El sistema guarda en la base de datos la información que se ingresó en el   formulario y muestra un mensaje de éxito. Luego se visualiza en la pantalla los datos que se  ingresaron.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña "usuarios"|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta sección (Observar Mockups)|
|3|Administrador|Hace clic en el botón "crear usuario"|
|4|Sistema|El sistema muestra en pantalla los siguientes campos para ser diligenciados: Nombre, Nickname, Grupo de usuarios asociado, Correo electrónico, Contraseña, Confirmación de contraseña.|
|5|Administrador|Digita información en los campos solicitados|
|6|Administrador|Hace clic en el botón "Aceptar"|
|7|Sistema|Guarda la información en la base de datos|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si hay algún campo del formulario que es obligatorio y está sin diligenciar, al momento de intentar almacenar la información en la base de datos, se visualizará en pantalla un mensaje de error.|
|2|Si se ingresa un dato en el formulario que es incompatible con el tipo de dato asignado al campo, se visualizará en pantalla un mensaje de error.|
|3|Si todos los campos del formulario están debidamente diligenciados, al momento de guardar la información en la base de datos, se visualizará en pantalla un mensaje de éxito.|
