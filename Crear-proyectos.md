### Crear proyectos
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Crear proyectos|
|Descripciòn|El usuario ingresa la información de las entradas en los campos del formulario. Luego el usuario da clic en el botón “Crear”.|
|Datos entrada|Nombre del proyecto, Descripción, Fecha de inicio y Fecha de fin|
|Datos salida|Se visualiza un mensaje de éxito y la información que se almacena en la base de datos.|
|Mockup|crear|
|Diagrama caso de uso crear proyectos|![image](https://user-images.githubusercontent.com/69682620/118890259-fdbbaa00-b8c3-11eb-8f17-395bdef33050.png)|
|Requerimiento base||
|Precondiciones|No aplica|
|Poscondiciones|El sistema guarda en la base de datos la información que se ingresó en el formulario y muestra un mensaje de éxito. Luego se visualiza en la pantalla los datos que se ingresaron.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña "Proyectos"|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta sección (Observar Mockups)|
|3|Administrador|Hace clic en el botón "proyectos"|
|4|Sistema|El sistema muestra en pantalla los siguientes campos para ser diligenciados: Nombre del proyecto, Descripción, Fecha de inicio, Fecha de fin|


##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Sì un campo del formulario que es obligatorio y está sin diligenciar, al momento de intentar almacenar la información en la BD generà un mensaje de error.|
|2|Si un dato ingresado en el formulario tiene errores de formato, es incompatible con el tipo de dato o excede el tamaño establecido. Por tanto, se visualizará un mensaje de error en pantalla.|
