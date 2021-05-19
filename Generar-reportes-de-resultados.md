### Generar reportes de resultados
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Generar reportes de resultados|
|Descripciòn|El usuario da clic en el botón "Generar" y el reporte se visualiza en pantalla. |
|Datos entrada|Usuario, proyecto o por grupo de usuarios|
|Datos salida|Se visualiza una gráfica de líneas estadística en donde se compara las tareas realizadas Vrs Las tareas que se realizaron semanalmente, además de un cuadro de salida donde se muestra: Cantidad de tareas asignadas, Cantidad de tareas realizadas, Cantidad de tareas realizándose, Cantidad de tareas por realizar, Lista de tareas asignadas. Todo esto según el usuario, proyecto o grupo de usuarios seleccionado.|
|Mockup|crear|
|Diagrama caso de uso generar reportes de resultados|![image](https://user-images.githubusercontent.com/69682620/118891832-930b6e00-b8c5-11eb-9c94-e54a2779212f.png)|
|Requerimiento base|CU07|
|Precondiciones|El usuario debe seleccionar un usuario, proyecto o un grupo de usuarios.|
|Poscondiciones|Se visualiza gráfica de líneas estadísticas y el cuadro de salida.|

##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Administrador|Hace clic en la pestaña "Reportes".|
|2|Sistema|Muestra en pantalla las opciones que se pueden elegir en esta sección: Reporte por usuarios, por grupo de usuarios o por proyecto.|
|3|Administrador|Hace clic en alguna de las tres opciones.|
|4|Sistema|Muestra en pantalla una lista donde se permite escoger un usuario, o un grupo de usuario o un proyecto. Segun lo seleccionado.|
|5|Administrador|Selecciona una opción dentro de la lista y da clic en el botón "Generar reporte".|
|6|Administrador|Hace clic en el botón "Aceptar".|
|7|Sistema|Muestra en pantalla gráfica de lineas estadísticas y cuadros de salida.|


##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si no existen usuarios, proyectos o grupos de usuarios en la base de datos, el sistema no permitirá el ingreso al módulo de reportes.|
|2|Se selecciona un usuario, proyecto o grupos de usuarios y el sistema debe generar la gráfica estadística y el cuadro de salida exclusivamente con los datos que pertenezcan a la opción que el usuario elija.|
|3|Si el usuario, proyecto o grupos de usuarios no tienen tareas asignadas aún, a la hora de generar el reporte el sistema debe arrojar un mensaje de alerta.|
