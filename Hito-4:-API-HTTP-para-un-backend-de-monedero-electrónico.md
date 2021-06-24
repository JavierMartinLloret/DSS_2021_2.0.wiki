## Contenido:

Este hito esta destinado a configurar todo el sistema de pagos del sistema mediante una nueva API de pagos.

## Modificaciones:

* Hemos realizado modificaciones en la estructura del sistema para optimizar la persistencia mediante el Spring Data.

* Aplicamos el patrón DAO para modificar el modelo de persistencia separando el acceso de datos al resto de la aplicación. 

* La persistencia se encuentra dentro de una estructura definida mediante el patrón Abstarct Factory.

* Se han creado los controladores, servicios y endpoints que gestionan la API de pagos

# Nuevas Clases:

## Payment
Es la clase que se encarga de tratar los pagos, para ello se utilizan las siguientes funciones:

* PostPagos: Genera un pago con los datos del pedido.

* PagosConfirm: Nos permite autorizar el pago de cada pedido.

## CreditCard
Es la clase que se utiliza para gestionar todo lo relacionado con tarjetas de crédito.

* GetCreditCards: Muestra una lista de todas las tarjetas registradas.

* PostCreditCard: Permite crear una nueva tarjeta a un usuario.

* PutCreditCard:  Simula la pasarela de pago.

* GetCreditCardBalance: Partiendo del email del usuario, devuelve el dinero que tiene disponible.




