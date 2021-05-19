### Consultar grupos de usuarios
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Consultar grupos de usuarios|
|Descripciòn|El usuario selecciona una opción dentro de una lista que se genera a partir de la búsqueda.|
|Datos entrada|Texto para coincidencias de búsqueda|
|Datos salida|El sistema muestra en pantalla la información del grupo seleccionado, así como un listado de todos los usuarios asociados a el.|
|Mockup|crear|
|Diagrama caso de uso consultar grupos de usuarios|![image](https://user-images.githubusercontent.com/69682620/118888903-ebd90780-b8c1-11eb-981b-b97852d20362.png)|
|Requerimiento base|CU07|
|Precondiciones|El usuario digita en un campo de texto para encontrar coincidencias en la base    de datos según lo ingresado.|
|Poscondiciones|El sistema muestra en pantalla la información del grupo seleccionado, así como un listado de todos los usuarios asociados a el.|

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
|1|Si no existen usuarios con las condiciones que solicita el usuario en la base de datos, al dar clic en el botón “Buscar” se mostrará una pantalla sin información y un mensaje que informe al respecto.|
|2|Si no se ingresa texto en el campo de búsqueda y se da clic en "Buscar" el sistema debe arrojar un mensaje de error.|
