### Modificar grupos de usuarios
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Modificar grupos de usuarios|
|Descripciòn|El usuario ingresa los cambios deseados sobre la información actual de determinado grupo de usuarios.|
|Datos entrada|Información de campos a modificar|
|Datos salida|Se actualiza la información en la base de datos y se visualiza en pantalla la información actualizada y un mensaje de éxito.|
|Mockup|crear|
|Diagrama de caso de uso modificar grupos de usuarios|![image](https://user-images.githubusercontent.com/69682620/118889118-45413680-b8c2-11eb-8d41-577ca007eb21.png)|
|Requerimiento base||
|Precondiciones|El usuario debe realizar una consulta y seleccionar un grupo de usuarios.|
|Poscondiciones|El sistema guarda los cambios en la base de datos y muestra un mensaje de éxito.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Consulta una tarea de acuerdo al flujo de eventos del caso de uso CU07 (Consultar grupos de usuarios)|
|2|Administrador|Edita la información del usuario que el sistema muestra en los campos que se mencionan en el caso de uso CU07 (Consultar  grupos de usuarios)|
|3|Administrador|Hace clic en el botón "Modificar|
|4|Sistema|El sistema modifica la información en la base de datos y arroja un mensaje de éxito.|


##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si los cambios cumplen con las características de los atributos a cambiar, el sistema modifica exitosamente el registro en la base de datos y muestra un mensaje de éxito.|
|2|Si no se hace ningún cambio, la actualización se ejecuta normalmente y el registro permanece idéntico en la base de datos.|
|3|Si los cambios no cumplen con las características de los atributos a cambiar, el sistema no realiza la actualización y muestra un mensaje de error.|