# RESUMEN DEL HITO

Llegados a este punto del trabajo llegamos a la conclusión de que además de tener las clases que se referían al menú, los productos y el pedido necesitábamos una clase cafetería, para ello creamos la clase cafetería que incluiría "BQH" como atributo con el fin de utilizarlo como conexión entre el usuario y los pedidos, también necesitamos (obviamente) una clase cliente que nos permitiese almacenar los clientes dando lugar a una actualización en nuestro diagrama de clases que veremos a continuación.

Con estas novedades lo que conseguimos es permitir a un usuario poder utilizar diferentes cafeterías de la forma mas eficiente posible. En el diagrama de clases anterior esa eficiencia no existía ya que se generaba una relación entre tres clases, usuario, cafetería y pedido cuando realmente solo es necesario relacionar usuario con pedido y que pedido se relacione con cafetería, así mediante el pedido tenemos en que cafetería se realiza.

Por otro lado otra ineficiencia que se detectó fue en la composición de los elementos que conformaban un pedido, para ello introdujimos el patrón composite en el diagrama para ganar en claridad y en eficiencia.

# CLASES
## CLASE CAFETERÍA
Como mencionamos anteriormente, en cada cafetería se implementa la clase BQH. Además, la clase Cafetería posee dos maps, uno para cada pedido (order) que se está procesando y otro para un histórico de todos los pedidos de un usuario. Ambos maps tienen como clave un string que es el correo electrónico de cada usuario y una lista de pedidos con su usuario y su fecha.

Cada cafetería tiene también un correo electrónico único mediante el cual la cafetería recibe sus notificaciones de cada pedido. Además tenemos todos los métodos que ya tenía la clase BQH pero esta vez adaptados a la propia cafetería, añadiendo los parámetros que sean necesarios y las funcionalidades que añada la propia cafetería. Con esto entendemos la clase BQH como el "_core_" de la propia cafetería que juntos a las nuevas funciones forman una composición.

Cada cafetería tiene su propio fichero de datos, es decir, hemos creado un sistema descentralizado maximizando la escalabilidad de nuestro sistema desacoplando los elementos con el fin de que puedan añadirse nuevas cafeterías al sistema de tal forma que se generen su propio contenido y persistencias automáticamente.

## CLASE USER
La clase User almacena la información referente a los clientes que van a interactuar con el sistema, almacenaremos:
* userID
* nickname
* isAdult, que es un booleano que determina si el usuario es mayor de edad.
* email del usuario.
* password
* secManager, que es un objeto de tipo UserSecurityManager del que se hablará posteriormente.

Cada usuario pasa por el proceso de registrarse y sus datos se almacenan en el sistema para poder después utilizarlo en validaciones o asignación de pedidos.

## CLASE USERSECURITYMANAGET
Esta clase es la base de la seguridad del sistema, funciona gracias a un map en el que se relaciona cada correo electrónico con una clave secreta, luego mediante un método publico toma la contraseña del usuario y la encripta usando el método _AES_, crea una security key y la añade al map donde habiamos generado la key secreta del usuario. Esta clave secreta va a permitir que el sistema relacione el usuario con su contraseña y facilite el método de acceso y recuperación de la contraseña.

## CLASE EMAIL VALIDATOR
Esta clase está generada como una clase auxiliar con el fin de comprobar si el correo electrónico tiene un formato válido, es decir, que el correo tiene la estructura *@*.com

## CLASE ORDERWITHUSERANDDATE
Esta clase nos sirve para relacionar el cliente con un pedido para una determinada fecha, posee una función publica que nos devuelve el email del cliente, la caferteria en la que se realiza, la fecha y el id del pedido. Esto nos permite que, en la clase cafetería, podamos generar los pedidos para cada usuario cuando sean necesarios y asi ahorrarnos tener que acceder a usuarios o pedidos por separado.


También se incluye un diagrama de secuencias a modo de pequeña demostración del funcionamiento del sistema.
# DIAGRAMA DE CLASES
En primer lugar se planteó este diagrama de clases cuando no teníamos diseñado ni la clase usuario ni la clase cafetería.
![](https://github.com/JavierMartinLloret/DSS_2021_2.0/blob/main/data/Imagenes/Diagrama%20de%20Clases%20_Primera%20Actualizacion.png)

Posteriormente definimos las dos clases y cambiamos la representación, ahora el user se relaciona con la cafetería y esta esta clase la que gestiona todo el pedido. Como cada pedido puede componerse de menús y productos sueltos, por tanto utilizamos el patrón composite.
![](https://github.com/JavierMartinLloret/DSS_2021_2.0/blob/main/data/Imagenes/Diagrama%20UML_Segunda%20Actualizacion.png)

Finalmente se añaden las clases EmailVerificator y UserSecurityManager para completar la clase User, además se añade OrderWithUserAndDate para poder unificar las clases User Cafetería y Pedido.
![](https://github.com/JavierMartinLloret/DSS_2021_2.0/blob/main/data/Imagenes/Diagrama_UML_Clases_Tercera%20Actualizacion.png)

