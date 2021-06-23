## Contenido 

Este hito esta destinado a configurar todo el sistema de pagos del sistema mediante una nueva API de pagos.

## Modificaciones

* Hemos realizado modificaciones en la estructura del sistema para optimizar la persistencia mediante el Spring Data.

* Aplicamos el patrón DAO para modificar el modelo de persistencia separando el acceso de datos al resto de la aplicación. 

* La persistencia se encuentra dentro de una estructura definida mediante el patrón Abstarct Factory.

* Se han creado los controladores, servicios y endpoints que gestionan la API de pagos
