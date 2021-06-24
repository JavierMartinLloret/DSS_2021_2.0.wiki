## Contenido
Este es el último hito, dedicado especialmente a la unificación de las diferentes partes dando como resultado un proyecto final y funcional, como puntos fuertes del hito se ha añadido la opción de cancelación del pedido a la API que habíamos creado en el hito 3. Además se ha implementado la comunicación de los servicios ofrecidos por las APIs de los hitos 3 y 4.

## Añadidos en el Hito 5
## CancelOrder
Es una función que recibe la cafetería, el usuario y el pedido, si hay mas de media hora hasta que finalice el pedido el pedido se cancela llamando a RefundBalance.
## Refund
Ahora el Hito 5 permite devolver el dinero de un pedido, controlando la reposición del stock del producto devuelto y la devolución del saldo de la tarjeta.

*  RefundBalance: Es un endpoint que, al cancelar un pedido devuelve el coste a la tarjeta del usuario. 

## CloseOrder 
Función que finaliza el pedido, que permite cerrar el pedido e iniciar el proceso de pago. Esta función llama a GetCreditCardBalance para asegurar que el cliente tiene saldo suficiente para pagar el pedido, después llama a PagosConfirm, el pago se confirma y se finaliza el proceso.

## Diagrama de Secuencias. Realizar un Pedido.
![](https://github.com/JavierMartinLloret/DSS_2021_2.0/blob/main/data/Imagenes/Secuencia%20BQH.png)


