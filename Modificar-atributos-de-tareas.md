### Modificar atributos de tareas
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Modificar atributos de tareas|
|Descripciòn|El usuario ingresa los cambios deseados sobre la información actual de determinada tarea.|
|Datos entrada|Nuevos valores de los atributos a cambiar|
|Datos salida|Se actualiza la información en la base de datos y se visualiza en pantalla la información actualizada y un mensaje de éxito.|
|Mockup|![image](https://user-images.githubusercontent.com/69682620/116142876-098ac680-a6a0-11eb-92be-ec2fdd2cfdf5.png)|
|Diagrama caso de uso modificar atributos de tareas |![image](https://user-images.githubusercontent.com/69682620/118887363-dfec4600-b8bf-11eb-91c7-5f2d640caa62.png)|
|Actor|Usuario|
|Requerimiento bases|CU01,CU02|
|Precondiciones|El usuario debe realizar una consulta y seleccionar una tarea.|
|Poscondiciones|El sistema guarda los cambios en la base de datos y muestra un mensaje de éxito.|
##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Consulta un tarea de acuerdo al flujo de eventos del caso de uso CU02 (Consultar tarea)|
|2|Administrador|Edita el información de la tarea que el sistema muestra en los campos que se mencionan en el caso de uso CU01 (Crear tarea)|
|3|Administrador|Hace clic en el botón "Modificar"|
|4|Sistema|El sistema modifica la información en la base de datos y arroja un mensaje de éxito.|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si los cambios cumplen con las características de los atributos a cambiar, el sistema modifica exitosamente el registro en la base de datos y muestra un mensaje de éxito.|
|2|Si no se hace ningún cambio, la actualización se ejecuta normalmente y el registro permanece idéntico en la base de datos.|
|3|Si los cambios no cumplen con las características de los atributos a cambiar, el sistema no  realiza la actualización y muestra un mensaje de error.|

