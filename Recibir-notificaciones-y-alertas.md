### Recibir notificaciones y alertas
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Recibir notificaciones y alertas|
|Descripciòn|El usuario visualiza en pantalla alertas y novedades que se presentan en el desarrollo de determinado proyecto.|
|Datos entrada|No aplica|
|Datos salida|En la pantalla principal de la aplicación, se informará al usuario sobre: Cambios de estado realizados por todo aquel que pertenezca al usuario y a su grupo de usuarios. Tareas nuevas asignadas o reasignadas al usuario o a grupos de usuarios por el administrador.Tareas que tengan fecha de entrega próxima y no se hayan realizado aún.|
|Mockup|Crear|
|Actor|Usuario|
|Requerimiento bases||
|Precondiciones|El usuario o el administrador deber hacer modificaciones sobre las tareas que pertenezcan al grupo de trabajo o el administrador debe crear o modificar usuarios o grupos de usuarios.|
|Poscondiciones|No aplica.|
##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Responsable|Ejecuta la aplicación y se dirige a la pantalla principal.|
|2|Sistema|Muestra en la pantalla principal las alertas y novedades que se presentan en la descripción. |

##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si no existen novedades o alertas, no se visualizará nada en pantalla y se informará al usuario al respecto.|
|2|El sistema mostrará única y exclusivamente las novedades y alertas que existan en la base de datos y que estén entre un rango de fechas del día actual y dos días atrás.|
