### Consultar usuarios
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Consultar usuarios|
|Descripciòn|El usuario selecciona una opción dentro de una lista que se genera a partir de la  búsqueda.|
|Datos entrada|Nivel de desagregación, Usuario a consultar|
|Datos salida|Se visualiza la información asociada al usuario que se haya seleccionado en la lista.|
|Mockup|crear|
|Diagrama caso de uso consultar usuarios|![image](https://user-images.githubusercontent.com/69682620/118888109-d44d4f00-b8c0-11eb-8071-811da2fc60c8.png)|
|Requerimiento base|CU06|
|Precondiciones|El usuario selecciona un nivel de desagregación: Por grupo de usuarios o por coincidencias de búsqueda.|
|Poscondiciones|El sistema muestra en pantalla el nombre, nickname, correo electrónico y dos campos para contraseña y confirmación de contraseña (Cambio).|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña "Usuarios"|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta sección (Observar Mockups)|
|3|Administrador|Hace clic en el botón "consultar usuarios"|
|4|Sistema|El sistema muestra en pantalla un campo para buscar usuarios por coincidencias de texto y los siguientes filtros de búsqueda: Por grupo de usuarios o por coincidencias de búsqueda.|
|5|Administrador|Digita información en el campo de texto y/o hace uso de los filtros de búsqueda |
|6|Administrador|Hace clic en el botón "Buscar"|
|7|Sistema|El sistema muestra en pantalla la información de la tarea que se ha seleccionado|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si no existen usuarios con las condiciones que solicita el usuario en la base de datos, al dar clic en el botón “Buscar” se mostrará una pantalla sin información y un mensaje que informe al respecto.|
|2|Si existen usuarios que cumplan con las condiciones que se indiquen, se deben listar única y exclusivamente los que cumplan con estas condiciones.|
|3|Si no se hace uso de ningún filtro o no se ingresa texto en el campo de búsqueda y se da clic en "Buscar" el sistema debe arrojar un mensaje de error|
