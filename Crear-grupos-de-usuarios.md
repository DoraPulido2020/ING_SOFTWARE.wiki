### Crear grupos de usuarios
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Crear grupos de usuarios|
|Descripciòn|El usuario ingresa la información de las entradas en los campos del formulario. Luego el usuario da clic en el botón “Crear”.|
|Datos entrada|Nombre del grupo, Descripción, Usuarios asociados (Opcional)|
|Datos salida|Se visualiza un mensaje de éxito y la información que se almacena en la base de datos.|
|Mockup|crear|
|Requerimiento base||
|Precondiciones|No aplica|
|Poscondiciones|El sistema guarda en la base de datos la información que se ingresó en el formulario y muestra un mensaje de éxito. Luego se visualiza en la pantalla los datos que se ingresaron.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña "Grupos de usuarios"|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta sección (Observar Mockups)|
|3|Administrador|Hace clic en el botón "consultar grupos de usuarios"|
|4|Sistema|El sistema muestra en pantalla un campo para buscar grupos de usuarios por coincidencias de texto|
|5|Administrador|Digita información en el campo de texto|
|6|Administrador|Hace clic en el botón "Buscar"|
|7|Sistema|Muestra en pantalla un listado con los grupos de usuarios que coinciden con la búsqueda.|
|8|Administrador|Da clic en un grupo de usuarios que desee consultar y que esté dentro del listado |
|9|Sistema|Muestra en pantalla la información del grupo de usuarios|

##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si hay algún campo del formulario que es obligatorio y está sin diligenciar, al momento de intentar almacenar la información en la base de datos, se visualizará en pantalla un mensaje de error.|
|2|Si se ingresa un dato en el formulario que es incompatible con el tipo de dato asignado al campo, se visualizará en pantalla un mensaje de error.|
|3|Si se ingresa un dato en el formulario que excede la longitud establecida para el campo, se visualizará en pantalla un mensaje de error.|
|4|Si todos los campos del formulario están debidamente diligenciados, al momento de guardar la información en la base de datos, se visualizará en pantalla un mensaje de éxito.|
|