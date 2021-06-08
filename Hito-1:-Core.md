## RESUMEN DEL HITO
Durante este hito se solicita el diseño de de una API Java para la recepción de los pedidos de los clientes, para ello se desarrollan las siguientes funciones:
* Crear nuevo pedido (createOrder())
* Ver productos disponibles (getProducts())
* Añadir producto al pedido (addToOrder(int id, IProduct item, int quantity))
* Eliminar producto del pedido (removeFromOrder(int id, IProduct item))
* Finalizar pedido (endOrder(int id))
* Consultar caja del día (getDayIncome())

Además se ha creado la interfaz del servicio, un desarrollo de los test en JUnit y se ha implementado el servicio y las entidades del dominio.

## CASOS DE USO

* [Crear Pedido]()
* [Ver Productos Disponibles]()
* [Añadir Producto al Pedido]()
* [Eliminar Producto del Pedido]()
* [Finalizar Pedido]()
* [Consultar Caja del Día]()

## FUNCIONAMIENTO

Una vez se crea un nuevo pedido se crea un identificador de ese pedido conocido como **id**, este id entrará como parámetro en las posteriores llamadas a funciones que modifiquen el objeto pedido de un usuario concreto. Las funciones modificadoras de este objeto son las que permiten modificarlo, ya sean añadiendo productos (addToOrder), eliminando productos (removeFromOrder) o cerrando el pedido (endOrder). 

Cuando hablamos de añadir o eliminar productos se utiliza el parámetro **item** para referenciarlos y en el caso de añadir un producto aparece también el dato de tipo entero **quantity** para expresar la cantidad del producto que queremos añadir. 

Toda la creación de finalización de pedidos va generando una caja diaria, la cual podemos consultar utilizando la función 'getDayIncome' formulada solo para un día para poder tener maniobrabilidad si se desease obtener la caja de varios días o de un periodo de tiempo concreto.