## Acerca de:
- Esta RestApi desarollada en Java nos sirve para el manejo de archivos. Entre las funciones que tiene, nos permite descargar archivos, verlos y eliminarlos. Ademas de poder avisarnos con notificaciones. Igualmente para lo que son los usuarios, a excepcion de editar, solamente se pueden editar usuarios mas no archivos. 

## Proyecto: 
Esta evidencia es una RestApi para manejar archivos , usuarios, notificaciones y directotorios. Fue desarrollado en Java 8 con la ayuda de Eclipse como IDE.

Propiedades: **org.springframework-version 4.2.5.RELEASE** | **org.aspectj-version 1.6.10** | **jackson.version 2.4.2** | **log4j.version 2.0.2**

Dependencias: **apache.commons** | **log4j** | **spring framework** | **jackson** | **glassfish server** | **javax.servlet.jsp**

## Clases
- **File**
**showOptions()** Nos despliega todas las opciones disponibles
**downloadFile()** Descargar archivos 
**deleteFile()** Eliminar archivos 
**uploadFile()** Permite subir un archivo

- **Directory**
**showOptions()**  Nos despliega todas las opciones disponibles 
**getFilesJSON()** Nos trae los archivos del directorio en formato JSON
**getFilesXML()** Permite obtener los archivos del directorio en XML

-- **Notify** 
**showOptions()** Nos despliega todas las opciones disponibles 
**getNotificationsJSON()** Obtiene las notificaciones en formato json 
**getNotificationsXML()** Obtiene las notificaciones en formato XML 
**Notify()** Responderá a la solicitud http con 4 parámetros de solicitud: subject, message, to y cc

## Configurar: 
1.- Clonar repositorio 
2.- Verificar dependencias. 
3.- Ejecutar la aplicacion
5.- Listo. Ya puedes navegar por la RestApi desde la URL y ver su informacion.