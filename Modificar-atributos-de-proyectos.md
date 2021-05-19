### Modificar atributos de proyectos
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Modificar atributos de proyectos|
|Descripciòn|El usuario ingresa los cambios deseados sobre la información actual de determinado proyecto.|
|Datos entrada|Información de campos a modificar|
|Datos salida|Se actualiza la información en la base de datos y se visualiza en pantalla la información actualizada y un mensaje de éxito.|
|Mockup|crear|
|Diagrama caso de uso modificar atributos de proyectos |![image](https://user-images.githubusercontent.com/69682620/118890856-082a7380-b8c5-11eb-84fb-7a845aeeb59f.png)|
|Requerimiento base||
|Precondiciones|El usuario debe realizar una consulta y seleccionar un grupo de usuarios.|
|Poscondiciones|El sistema guarda los cambios en la base de datos y muestra un mensaje de éxito.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Consulta un tarea de acuerdo al flujo de eventos del caso de uso CU11 (Consultar proyectos)|
|2|Administrador|Edita la información del usuario que el sistema muestra en los campos que se mencionan en el caso de uso CU10 (Crear proyectos)|
|3|Administrador|Hace clic en el botón "Modificar|
|4|Sistema|El sistema modifica la información en la base de datos y arroja un mensaje de éxito.|


##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si no existen proyectos con las condiciones que solicita el usuario en la base de datos, al dar clic en el botón “Buscar” se mostrará una pantalla sin información y un mensaje que informe al respecto.|
|2|Si los cambios cumplen con las características de los atributos a cambiar, el sistema modifica exitosamente el registro en la base de datos y muestra un mensaje de éxito.|
|3|Si no se hace ningún cambio, la actualización se ejecuta normalmente y el registro permanece idéntico en la base de datos.|
|4|Si los cambios no cumplen con las características de los atributos a cambiar, el sistema no realiza la actualización y muestra un mensaje de error.|