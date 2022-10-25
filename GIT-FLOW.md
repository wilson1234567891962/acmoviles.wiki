## GitFlow base


A continuación se propone un flujo de trabajo base para el desarrollo del proyecto del curso.

### Repositorios
---

|Nombre   |Ubicación (url/directorio)   |Propósito   |
|---|---|---|
|MISW4201-202214-Backend-Grupo38   |[https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo38](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo38)  | Repositorio Backend de la aplicación E-porra   |
|MISW4201-202214-FrontEnd-Grupo38   |[https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo38](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-FrontEnd-Grupo38)  | Repositorio FrontEnd de la aplicación E-porra   |
  
### Ramas
---
  
|Nombre rama   |Propósito   |
|---|---|
|Master / Main   | Esta rama contiene el paquete de funcionalidades entregadas al cliente.   |
|Release   | Esta rama contiene el paquete de funcionalidades listas para ser entregadas al cliente, aquí se pueden realizar ajustes menores a la funcionalidad, pruebas o documentación de código.   |
|Desarrollo   | En esta rama se integran los cambios desarrollados en cada feature. |
|Features   | Cada rama feature contiene la implementación de una funcionalidad o historia de usuario. |

### Flujo
---

![](https://github.com/MISW-4201-ProcesosDesarrolloAgil/MISW4201-202214-Backend-Grupo38/wiki/Image/gitflow.jpeg)
  
### Acuerdos
---
  
Indicar los acuerdos del equipo para uso de los repositorios y ramas. Incluir acciones como creación y clonación de repositorios, actualizaciones e integraciones (mezclas).

|Acción   |Quién   |Cuándo   |Dónde   |
|---|---|---|---|
|Crear una nueva rama “feature”, basada en la rama “develop”.   |Desarollador  |Inicia el desarrollo de una historia de usuario   |Repositorio local   |
| Realiza el desarrollo y pruebas requeridas en la rama feature| Desarrollador           |Termina una funcionalidad| Repositorio local|
| Obtener cambios de la rama develop del origin| Desarrollador           | Antes de realizar un merge con la rama develop local| Repositorio local|
| Realizar merge de la rama develop a la rama feature de la nueva funcionalidad| Desarrollador           | Antes de subir cambios al repositorio remoto| Repositorio local|
| Solucionar Conflictos de las ramas| Desarrollador           | Existen conflictos en el merge de develop a feature| Repositorio local|
| Subir cambios de la rama feature con el respectivo merge realizado previamente| Desarrollador           | Termina una tarea especifica de la historia| Repositorio remoto|
| Realizar solicitud de pull request desde la rama feature creada a la rama develop para incluir los cambios.| Desarrollador           | Termina el desarrollo de la historia de usuario| Repositorio remoto|
| Aprobar Pull request de desarrolladores| Revisor           | Solicitud de pull requests| Repositorio remoto|
| Crear una nueva rama “release”, basada en la rama “develop”.| Desarrolladores           | Termina todas las funcionalidades de un sprint| Repositorio remoto|
| Realizar merge de la rama release a la rama main | Desarrollador         | Es publicado la nueva versión| Repositorio remoto|