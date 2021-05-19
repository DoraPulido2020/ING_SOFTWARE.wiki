### Consultar proyectos
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Consultar proyectos|
|Descripciòn|El usuario selecciona una opción dentro de una lista que se genera a partir de la búsqueda.|
|Datos entrada|Texto para coincidencias de búsqueda|
|Datos salida|El sistema muestra en pantalla la información del proyecto seleccionado.|
|Mockup|crear|
|Diagrama caso de uso consultar proyectos|![image](https://user-images.githubusercontent.com/69682620/118890441-46736300-b8c4-11eb-9f55-8230bfff21a5.png)|
|Requerimiento base|CU12|
|Precondiciones|El usuario digita en un campo de texto para encontrar coincidencias en la base de datos según lo ingresado.|
|Poscondiciones|El sistema muestra en pantalla la información del proyecto seleccionado.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña "Proyectos"|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta sección (Observar Mockups)|
|3|Administrador|Hace clic en el botón "consultar proyectos"|
|4|Sistema|El sistema muestra en pantalla un campo para buscar proyectos por coincidencias de texto|
|5|Administrador|Digita información en el campo de texto|
|6|Administrador|Hace clic en el botón "Buscar"|
|7|Sistema|Muestra en pantalla un listado de proyectos que coincidieron con la búsqueda.|
|8|Administrador|Selecciona un proyecto del listado generado|
|9|Sistema|Muestra en pantalla la información del proyecto seleccionado por el administrador|


##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si existen proyectos que cumplan con las condiciones que se indiquen, se deben listar única y exclusivamente los que cumplan con estas condiciones.|
|2|Si no se ingresa texto en el campo de búsqueda y se da clic en "Buscar" el sistema debe arrojar un mensaje de error.|
