_**Usando el modelo resultante del ejemplo se explicará cómo pasar de MER a modelo relacional.**_
_Palabras clave: Llave Foránea, Llave Principal, Tupla, Relación, Dominio, Cardinalidad_

***

MR significa Modelo Relacional, en este es donde se representan todas las relaciones que hemos encontrado hasta el momento, está regido por las [Reglas de Identidad](https://github.com/linaSalinas/Wiki_Modelado/wiki/Restricciones-de-integridad). En el MR percibimos las bases de datos como un conjunto de tablas, en este modelo cada relación y entidad está representada por una tabla, que contiene los atributos de las entidades, las relaciones y las tuplas, que son los valores correspondientes a cada atributo.

Una `Entidad en MR` se ve como lo muestra la imagen. P indica cual es la llave primaria, lo que esta en verde especifica el tipo de dato del atributo. Adicionalmente en el apartado inferior indica cual es el atributo que se utiliza como llave primaria de la entidad `PIZZA_PK(ID_PIZZA)`

![Modelo_Relacional_Pizza](https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Modelo_Relacional_Pizza.PNG)

Una `Relacion 1:N en MR` se representa como una tabla extra cuyos atributos son las llaves primarias de las entidades relacionadas, PF indica que el atributo es una llave foranea. Como podemos observar la llave primaria `PEDIDO_TARJETA_PK(PEDIDO_ID_PEDIDO, TARJETA_TELEFONO)` es una llave compuesta por las llaves foranes y en el ultimo apartado inferior presenta que atributos son llaves foraneas.

![Modelo_Relacional_Pedido_Tarjeta](https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Modelo_Relacional_Pedido_Tarjeta.PNG)

En el caso de las `relaciones recursivas`, en este ejemplo es Empleado, se puede observar que el ID del empleado es la llave principal y que hay un nuevo atributo EMPLEADO_ID_EMPLEADO que es una llave foránea la cual se agrega debido a la relación recursiva.

<<<<<<< HEAD
![Modelo_Relacional_Empleado](https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Modelo_Relacional_Empleado.PNG)
=======
Para identificar la cardinalidad debemos tener en cuenta lo siguiente 

![Untitled Diagram (4)](https://user-images.githubusercontent.com/47872256/82771025-4f8c3a00-9e00-11ea-94fd-3203f4886a78.png)


Para identificar obligatoriedad debemos tener en cuenta

![Untitled Diagram (5)](https://user-images.githubusercontent.com/47872256/82771140-9d08a700-9e00-11ea-9ccb-e71ce17971a0.png)






![Modelo_Relacional_Registra](https://user-images.githubusercontent.com/47872256/82767134-b3a40380-9dea-11ea-9845-6af01c91eb75.png)
>>>>>>> 9772571b36b1f1f37d2539da3e7df2540571aff2

Para las `relaciones N:M` se crea una tabla como la de la siguiente imagen. Es igual a la Relacion 1:N, la diferencia real esta en el código de SQL; pues una relación N:M podra tener repeticion de cualquiera de las llaves fonareas en las tuplas, mientras que la relación 1:N solo podra estar repetida la llave de la Entidad hacia la cual tiene 1. Pero, en ninguno de los dos casos puede existir una tupla exactamente igual; esto por las [reglas de integridad](https://github.com/linaSalinas/Wiki_Modelado/wiki/Restricciones-de-integridad).

![Modelo_Relacional_Pedido_Pizza](https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Modelo_Relacional_Pedido_Pizza.PNG)

En la _"Entidad/Relacion"_ `Registra` se observa que tiene dos llaves foráneas que hacen referencia a Empleado y a Cliente, pero, no hay una con Pedido, esto es porque, Pedido es quien tiene la llave de Registra. Se debe modelar así, puesto que, si dejamos a Registra con las tres llaves foraneas, no será posible acceder a la información del Empleado y Cliente que corresponden a dicho Pedido desde la tabla Pedido. Notece además, que la llave de Registra es compuesta.

![Modelo_Relacional_Registra](https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Modelo_Relacional_Registra.PNG)

Ahora en la tabla `Pedido`, puede notarse que tiene una llave foránea compuesta por las llaves de Empleado y Cliente que vienen desde la tabla Registra `PEDIDO_REGISTRA_FK(REGISTRA_EMPLEADO_ID_EMPLEADO, REGISTRA_CLIENTE_TELEFONO)`.

![Modelo_Relacional_Pedido](https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Modelo_Relacional_Pedido.PNG)

MR de todas las entidades y relaciones.

![Modelo_Relacional_Completo](https://github.com/linaSalinas/Wiki_Modelado/blob/master/Images/Modelo_Relacional_Completo.PNG)

[Anterior](https://github.com/linaSalinas/Wiki_Modelado/wiki/Notaci%C3%B3n-de-Chen-vs.-Notaci%C3%B3n-pata-de-gallina) <div style="text-align: right"> [Siguiente](https://github.com/linaSalinas/Wiki_Modelado/wiki/Restricciones-de-integridad) </div>


