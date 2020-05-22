_(Para explicar como hacer un modelo conceptual haremos uso de un ejemplo, aquí lo describiremos, y explicáremos como identificar los elementos principales, mostrando como sacar las entidades candidatas y hacer el respectivo descarte, además de identificar los atributos y relaciones)_
***

Cuando estamos desarrollando una base de datos el modelo conceptual es muy importante, es el momento en el que identificamos los elementos importantes que contendrá nuestra base de datos. Para mostrar detalladamente como funciona hemos elegido un ejemplo para ilustrar el paso a paso que se debe seguir al momento de diseñar el modelo conceptual.

**Ejemplo pizzería**  [enlace](https://docs.google.com/document/d/1j1XiH9B7OEQubiIvMbxTxXbfoO9_VCynRVr0-Btk6PQ/edit?usp=sharing)


_`La pizzería` Tío Sam  es un negocio familiar que requiere de una aplicación y una base de datos para soportar los procesos de compra/venta y despacho de `pizzas`. A la fecha, toda la información se guarda manualmente en una `libreta de pedidos` y luego se contabiliza usando Excel. 
`El menú` del `restaurante` es sencillo. `Los clientes` pueden comprar uno de los 10 `sabores` de `pizza` (e.g. pepperoni, hawaiana, vegetariana, etc.) en uno de los tres posibles `tamaños` (personal, mediana y grande). `El dueño` de la pizzería es ecologista por tanto sólo incluye en `el menú`  `jugos naturales` (de frutas, en agua o leche, por vaso o jarra y endulzados con panela o stevia).  También se sirve agua (sin costo alguno) para `los clientes` que no quieren tomar jugo.
En la pizzería Tío Sam,  las pizzas pueden servirse para (1) ser consumidas en el restaurante, (2) para llevar,  o (3) para ser despachadas a domicilio. Cuando se realiza una venta, se debe registrar el tipo de servicio.   Las pizzas tienen un `precio` base, pero su precio de venta varía dependiendo del tipo de servicio así:  (1) se suman $5.000  si se sirve en el restaurante; (2) se suman $2.000 por el empaque si es para llevar;  y (3) se suman $7.000 por los empaques más el servicio de domicilio._ 

_Ahora bien, el dueño de la pizzería quiere registrar los clientes que hacen pedidos a domicilio.  La idea es registrar los datos de un cliente cuando hace un pedido a domicilio por primera vez. De esta forma, cuando el cliente vuelve a llamar solo hay que preguntarle su número telefónico.  A partir del número telefónico se recuperan los datos necesarios para hacer el domicilio y se continúa registrando el pedido._

_También se quiere crear un programa de fidelización de los clientes, se llama la tarjeta sobrinos del Tío Sam.  Los clientes que tienen esta tarjeta la presentan cada que hacen una compra para ganar puntos y reclamar premios. La idea del dueño de Tío Sam es que la tarjeta quede asociada un número telefónico.  De esta forma, todos los miembros de una familia pueden acumular los puntos cuando el pedido se hace por domicilio._ 

_Cada tarjeta tiene asociados un grupo de sobrinos que pueden ganar puntos con sus compras y a quienes ``El Tío Sam'' recompensa en el día de su cumpleaños con una pizza personal y una tarjeta de felicitación personalizada (con nombre propio y personaje favorito)._

**Utilizaremos los siguientes pasos para diseñar el modelo conceptual:**

1. Leer detalladamente el enunciado del problema.

2. Especificar el objetivo de la aplicación (esto con el fin de contextualizarnos sobre el qué, para qué, por qué, entre otros de lo que desarrollaremos)

3. Identificar todos los sustantivos que contenga el enunciado y listarlos (esto se puede realizar en una tabla)
 Esto nos servirá para identificar entidades, atributos y relaciones.
 Aquí tenemos algunos de los sustantivos identificados:
  * Pizzeria
  * Pizza
  * Libreta de pedidos
  * Menú
  * Restaurante
  * Cliente
  * Sabor
  * Tamaño
  * Dueño
  * Jugo Natural
  * Precio

Cuando listamos los sustantivos debemos plantearnos una serie de preguntas que nos ayudarán a descubrir cuáles de ellos son entidades, atributos y relaciones.

Si recordamos la definición, entidad es una representación de un objeto que guarda información, por ello nos planteamos las siguientes preguntas.

¿Este sustantivo guarda información?
¿Este sustantivo pertenece a otro?

Para observarlo mejor tomemos el primer sustantivo y respondamos las preguntas.

Pizzería. Si observamos detalladamente en el enunciado la pizzería no es un elemento que guarde información y tampoco hay otro elemento que guarde información de la pizzería, entonces esta no es una entidad.

Pizza. En este caso según el enunciado la pizza tiene características como sabor y tamaño (en este caso serían atributos) por ello podemos decir que Pizza es una entidad.

Tamaño. Como se ha mencionado anteriormente este sustantivo en un atributo, pero si revisamos en el enunciado nos encontramos que se pueden elegir diferentes tipos de tamaño (personal, mediana y grande) cuando esto sucede se dice que el atributo es un dominio, ya que de él se pueden escoger varias opciones.


4. Cuando ya tenemos todos identificados, listamos y miramos según la definición que tenemos de los conceptos, si los sustantivos que tenemos son entidades, atributos o elementos que pertenecen al dominio de una entidad.
   
    ![Captura1](https://user-images.githubusercontent.com/47872256/82698065-bc9ca580-9c2f-11ea-9664-37787250987a.JPG)
   
5. Lo siguiente es plasmar en una tabla las entidades que hemos encontrado, ponemos en las columnas y las filas los nombres de las entidades, esto para saber cuáles entidades están relacionadas y cuáles podrían ser los nombres de estas relaciones (cada nombre se representa como un verbo)

    ![Captura2](https://user-images.githubusercontent.com/47872256/82698116-d50cc000-9c2f-11ea-859e-29eb8c8070d8.JPG)