_(Utilizando el ejemplo seleccionado se describirán los elementos sintácticos de la notación pata de gallina.)_

------------------------------------------------------------------------------------------------------------
**Notación pata de gallina**, se caracteriza porque las entidades se representan como cuadros y las relaciones son líneas entre las entidades, la cardinalidad entre las entidades es lo que hace parecer las relaciones como una pata de una gallina, de ahí el nombre.

Para modelar en notación pata de gallina utilizamos la herramienta Datamodeler.

https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Pata_de_Gallina_1-1.png

Aquí tenemos una `relación con cardinalidad 1:1` entonces decimos que por cada Pedido hay un Registro o en sentido contrario cada Registro tiene un Pedido.

https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Pata_de_Gallina_1-N.png

En una `relación con cardinalidad 1:N` decimos que la Tarjeta puede no tener un Sobrino asociado o tener muchos.

https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Pata_de_Gallina_M-N.png

En una `relación con cardinalidad M:N` decimos que un Pedido puede tener muchas Pizzas y si lo vemos en sentido contrario hay muchas Pizzas en muchos pedidos.

https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Pata_de_Gallina_Recursivo.png

Las `entidades recursivas en Pata de Gallina` funcionan de la misma forma, pero la relación se ve así, ya no se escriben en las relaciones los roles de los empleados, pero se infiere que un empleado tiene más empleados a su cargo.

https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Pata_de_Gallina_Ternaria.png

Las `relaciones n-arias`, en este caso ternaria para este ejemplo la hemos modelado de esta forma, un Empleado (que puede ser jefe o solo empleado) toma los Pedidos de uno o muchos Clientes y los registra, del mismo modo el Pedido tiene un registro del Empleado y el Cliente. Recordamos que esta es una de las muchas formas que se puede modelar este tipo de relaciones, pero hay otras que quedan a elección del lector implementar.

https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Pata_de_Gallina_completo.PNG

Así es como se ve el diseño completo del ejemplo de Pizzeria en notación Pata de Gallina
