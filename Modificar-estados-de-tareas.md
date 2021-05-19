### Modificar estados de tareas
##  Identificaciòn

|Campo|Informaciòn|
|--------------------|---------------------|
|Nombre|Modificar estados de tareas|
|Descripciòn|Por medio de la acción Drag & Drop el usuario tomará la tarea deseada y gráficamente la cambiará al estado que corresponda.|
|Datos entrada|Tarea a modificar|
|Datos salida|Según la tarea que se elija, el estado de la tarea a cambia (Posibles estados: Lista, por hacer, realizándose, interrumpida).|
|Mockup|Crear|
|Diagrama caso de uso modificar estados de tareas|![image](https://user-images.githubusercontent.com/69682620/118892241-365c8300-b8c6-11eb-8a4c-5b6048dc542c.png)|
|Actor|Usuario|
|Requerimiento bases||
|Precondiciones|El administrador debe crear y asignar una tarea a los usuarios de un grupo de trabajo.|
|Poscondiciones|El usuario recibe un mensaje de éxito y la información se actualiza en la base de datos.|
##  Flujo de eventos
|Paso|Autor|Acciòn|
|--------------------|---------------------|---------------------|
|1|Responsable|Toca la opción "ir a tablero de trabajo" en la pantalla principal.|
|2|Sistema|Muestra en pantalla un listado las tareas asignadas al usuario y a su grupo de usuarios según el estado en que se encuentran.|
|3|Responsable|Por medio de Drag & Drop, el usuario cambia de una manera visual el estado de la tarea.|
|4|Sistema|Muestra un mensaje de éxito.|
##  Excepciones
|Paso|Soluciòn|
|--------------------|---------------------|
|1|Si el usuario no tiene tareas asignadas la visualización de las tareas para cambio de estado no estará habilitada.|
|2|El sistema cambiará el atributo de la tarea en la base de datos cada vez que el usuario haga un cambio de estado (Drag & Drop).|
|3|El usuario no podrá cambiar de estado tareas que no estén asociadas directamente a el, es decir, así pueda visualizar las tareas del grupo de usuarios, este no podrá modificarlas.|