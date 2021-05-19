### Modificar atributos de usuarios
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Modificar atributos de usuarios|
|Descripciòn|El usuario ingresa los cambios deseados sobre la información actual de determinado usuario.|
|Datos entrada|Información de campos a modificar|
|Datos salida|Se actualiza la información en la base de datos y se visualiza en pantalla la información actualizada y un mensaje de éxito.|
|Mockup|crear|
|Diagrama caso de uso modificar atributos de usuarios|![image](https://user-images.githubusercontent.com/69682620/118888437-43c33e80-b8c1-11eb-8036-cd18124d04ba.png)|
|Requerimiento base|CU06|
|Precondiciones|El usuario debe realizar una consulta y seleccionar un usuario.|
|Poscondiciones|El sistema guarda los cambios en la base de datos y muestra un mensaje de éxito.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Consulta un tarea de acuerdo al flujo de eventos del caso de uso CU05 (Consultar usuario)|
|2|Administrador|Edita la información del usuario que el sistema muestra en los campos que se mencionan en el caso de uso CU03 (Crear usuario)|
|3|Administrador|Hace clic en el botón "Modificar"|
|4|Sistema|El sistema modifica la información en la base de datos y arroja un mensaje de éxito.|

##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si existe cambio de contraseña, el sistema solo actualizará la contraseña si y solo si lo digitado  en el campo de contraseña y cambio de contraseña es totalmente idéntico.|
|2|Si los cambios ingresados no cumplen con los requisitos del campo (longitud, tipo, sin caracteres especiales) se debe informar al usuario sobre el posible error cometido.|
|3|Si los cambios cumplen con las características de los atributos a cambiar, el sistema modifica    exitosamente el registro en la base de datos y muestra un mensaje de éxito.|
|4|Si no se hace ningún cambio, la actualización se ejecuta normalmente y el registro permanece idéntico en la base de datos.|
|5|Si los cambios cumplen con las características de los atributos a cambiar, el sistema modifica    exitosamente el registro en la base de datos y muestra un mensaje de éxito.|
