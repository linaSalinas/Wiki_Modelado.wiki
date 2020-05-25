_(Utilizando el ejemplo seleccionado se describirán los elementos sintácticos de la notación pata de gallina.)_

***


**Notación pata de gallina**, se caracteriza porque las entidades se representan como cuadros y las relaciones son líneas entre las entidades, la cardinalidad entre las entidades es lo que hace parecer las relaciones como una pata de una gallina, de ahí el nombre.

Para modelar en notación pata de gallina utilizamos la herramienta Datamodeler.

![Pata_de_Gallina_1-1](https://user-images.githubusercontent.com/47872256/82765152-d11ca180-9dd9-11ea-915b-b167487b3e56.png)

Aquí tenemos una `relación con cardinalidad 1:1` entonces decimos que por cada Pedido hay un Registro o en sentido contrario cada Registro tiene un Pedido.

![Pata_de_Gallina_1-N](https://user-images.githubusercontent.com/47872256/82765158-e1cd1780-9dd9-11ea-9172-67ea6ea6a0fc.png)

En una `relación con cardinalidad 1:N` decimos que la Tarjeta puede no tener un Sobrino asociado o tener muchos.
![Pata_de_Gallina_M-N](https://user-images.githubusercontent.com/47872256/82765176-fc06f580-9dd9-11ea-9cb9-c68883a9d6d1.png)

En una `relación con cardinalidad M:N` decimos que un Pedido puede tener muchas Pizzas y si lo vemos en sentido contrario hay muchas Pizzas en muchos pedidos.

![Pata_de_Gallina_Recursivo](https://user-images.githubusercontent.com/47872256/82765182-05905d80-9dda-11ea-8301-8fc883b6feab.png)

<<<<<<< HEAD
Puesto que la notación Pata de Gallina solo maneja relaciones binarias, las `relaciones n-arias` no existe, pero es posible modelarlas. Para esto se crea una nueva entidad que cumplira la función de relacionar las entidades usando unicamente relaciones binarias.

En nuestro ejemplo la entidad _"relación"_ llamda Registra, tiene 3 relaciones:

* _Empleado:: una relacion 1:N lo cual indica que un Empleado puede haber realizado muchos registros de un pedido, y un Registra solo puede tener una referencia con Empleado, quiere decir que un Registro solo es tomado por un Empleado. 

* _Cliente_: una relación 1:N, indicando que un Cliente puede realizar muchos pedidos, osea que puede tener muchos Registros con su referencia. Pero, un Registra solo puede referenciar a un Cliente.

* _Pedido_: una relación 1:1, esta relación indica que un Pedido solo puede tener una referencia de un Registra y un Registra solo una referencia de Pedido. Esta relación modifica a la Entidad Pedido y agrega la llave primaria de Registra como atributo.

En el siguiente apartado miraremos más a fondo la modificación de las Entidades cuando se hacen las relaciones y las tablas que estas relaciones generan. Recordemos que una entidad en una base de datos no es más que una tabla.
=======
Las `entidades recursivas en Pata de Gallina` funcionan de la misma forma, pero la relación se ve así, ya no se escriben en las relaciones los roles de los empleados, pero se infiere que un empleado tiene más empleados a su cargo.
>>>>>>> 9772571b36b1f1f37d2539da3e7df2540571aff2

![Pata_de_Gallina_Ternaria](https://user-images.githubusercontent.com/47872256/82765206-383a5600-9dda-11ea-9f3e-43f75fe4b949.png)

Las `relaciones n-arias`, en este caso ternaria para este ejemplo la hemos modelado de esta forma, un Empleado (que puede ser jefe o solo empleado) toma los Pedidos de uno o muchos Clientes y los registra, del mismo modo el Pedido tiene un registro del Empleado y el Cliente. Recordamos que esta es una de las muchas formas que se puede modelar este tipo de relaciones, pero hay otras que quedan a elección del lector implementar.

![Pata_de_Gallina_completo](https://user-images.githubusercontent.com/47872256/82765169-ef829d00-9dd9-11ea-8fd6-5edacc6ec19d.png)

Así es como se ve el diseño completo del ejemplo de Pizzeria en notación Pata de Gallina



