_(Usando el modelo resultante del ejemplo se explicará cómo pasar de MER a modelo relacional.)_

***

_Palabras clave: Llave Foránea, Llave Principal, Tupla, Relación, Dominio, Cardinalidad_

MR significa modelo relacional, en este es donde se representan todas las relaciones que hemos encontrado hasta el momento, está regido por las reglas de identidad (concepto que desarrollaremos más adelante), en el MR percibimos las bases de datos como un conjunto de tablas, en este modelo cada relación y entidad está representada por una tabla, que contiene los atributos de las entidades y las relaciones y las tuplas, que son los valores correspondientes a cada atributo.

Para identificar la cardinalidad debemos tener en cuenta lo siguiente 

![Untitled Diagram (4)](https://user-images.githubusercontent.com/47872256/82771025-4f8c3a00-9e00-11ea-94fd-3203f4886a78.png)


Para identificar obligatoriedad debemos tener en cuenta

![Untitled Diagram (5)](https://user-images.githubusercontent.com/47872256/82771140-9d08a700-9e00-11ea-9ccb-e71ce17971a0.png)






![Modelo_Relacional_Registra](https://user-images.githubusercontent.com/47872256/82767134-b3a40380-9dea-11ea-9845-6af01c91eb75.png)

En este caso tenemos la relación _Registra_ que representa la relación ternaria entre las entidades Empleado-Cliente-Pedido, esta relación tiene como atributo a Hora y también las  _llaves foráneas_ que son las _llaves primarias_ de las entidades que están relacionadas, esta propiedad siempre se debe cumplir en el MR. En este caso las llaves foráneas están acompañadas por una  pequeña F al lado izquierdo de su nombre.

![Modelo_Relacional_Empleado](https://user-images.githubusercontent.com/47872256/82767270-0af6a380-9dec-11ea-90f9-8a5fa50d878b.png)

En el caso de las relaciones recursivas, en este ejemplo es Empleado, se puede observar que el ID del empleado es la llave principal pero al mismo tiempo es una llave foránea, esto se da porque las llaves principales se convierten en foranes mediante la relación.


![Modelo_Relacional_Completo](https://user-images.githubusercontent.com/47872256/82767526-ea2f4d80-9ded-11ea-9a26-0d84768b22e2.png)

MR de todas las entidades y relaciones.
