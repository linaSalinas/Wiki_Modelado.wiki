_**Se explicará cada una de las diferencias entre la notación MER de chen y la notación pata de gallina.**_

[Anterior](https://github.com/linaSalinas/Wiki_Modelado/wiki/Sintaxis-del-MER-en-la-notaci%C3%B3n-pata-de-gallina)
***

Para mostrar la diferencia de notaciones tomaremos diferentes partes del ejemplo para ilustrarlo

En el caso de la relación _Targeta-Sobrino_ se puede observar lo siguiente

![sobrino_targeta](https://user-images.githubusercontent.com/47872256/82771835-ece86d80-9e02-11ea-879e-18f43c46add9.png)

![Pata_de_Gallina_1-N](https://user-images.githubusercontent.com/47872256/82771842-ef4ac780-9e02-11ea-9fe5-88f4db818aff.png) 

En la notación de Chen las entidades, atributos y relaciones son más visibles, pero en la notación pata de gallina no se infiere tan fácilmente la cardinalidad de la relación, y tanto atributos como llaves foráneas están dentro del cuadro que indica relación, también el nombre de la relación no se ve.

En el caso de la entidad recursiva Empleado

![Recursivo (1)](https://user-images.githubusercontent.com/47872256/82772814-f7583680-9e05-11ea-9a55-a6d54841b317.png) ![Pata_de_Gallina_Recursivo](https://user-images.githubusercontent.com/47872256/82772128-e0184980-9e03-11ea-9fac-edb17b16a729.png)

En la notación de Chen vemos más elementos que en la notación pata gallina, como se mencionó anteriormente puede leerse con más facilidad la cardinalidad entre las relaciones.

En el caso de la relación M:N entre Pizza y Pedido.

![pedido-pizza](https://user-images.githubusercontent.com/47872256/82772425-b01d7600-9e04-11ea-93c6-e7e4990cdaf8.png)

![Pata_de_Gallina_M-N](https://user-images.githubusercontent.com/47872256/82772419-ad228580-9e04-11ea-8aac-5601c4c58415.png)

También cabe mencionar que aunque la relación sea de M:N hay una entidad origen y otra entidad destino, en ese caso la entidad origen es Pedido y la de destino es Pizza.

***
[Siguiente](https://github.com/linaSalinas/Wiki_Modelado/wiki/Transformaci%C3%B3n-MER-a-MR)