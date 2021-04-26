### Modificar atributos de tareas
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Modificar atributos de tareas|
|Descripciòn|El usuario ingresa los cambios deseados sobre la información actual de determinada tarea.|
|Datos entrada|Nuevos valores de los atributos a cambiar|
|Datos salida|Se actualiza la información en la base de datos y se visualiza en pantalla la información actualizada y un mensaje de éxito.|
|Mockup|![image](https://user-images.githubusercontent.com/69682620/116142876-098ac680-a6a0-11eb-92be-ec2fdd2cfdf5.png)|
|Actor|Usuario|
|Requerimiento bases|RQ01,RQ02|
|Precondiciones|El usuario debe realizar una consulta y seleccionar una tarea.|
|Poscondiciones|El sistema guarda los cambios en la base de datos y muestra un mensaje de éxito.|
##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hacer clic en la pestaña tareas|
|2|Sistema|Consulta un tarea de acuerdo al flujo de eventos del caso de uso CU 03 (Consultar tarea)|
|3|Administrador|Edita el información de la tarea que el sistema muestra en los campos que se mencionan en el caso de uso UC-01 (Crear tarea)|
|4|Sistema|El sistema muestra en pantalla un campo para buscar tareas por coincidencias de texto y los siguientes filtros de búsqueda: Por usuario, por grupo de usuarios, por proyecto, por rango de fechas de entrega o por prioridad|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si no existen tareas con las condiciones que solicita el usuario en la base de datos, al dar clic en el botón “Buscar” se mostrará una pantalla sin información y un mensaje que informe al respecto.|
|2|Si existen tareas que cumplan con los filtros que el usuario indique, se deben listar única y exclusivamente las tareas que cumplan con estas condiciones.|
|3|Si no se hace uso de ningún filtro y se da clic en el botón buscar, el sistema debe arrojar un mensaje de error.|

