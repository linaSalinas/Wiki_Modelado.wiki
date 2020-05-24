

_(Utilizando el ejemplo seleccionado se describirán los elementos sintácticos de la notación MER de Chen. Elementos tales como, la representación de una entidad con sus atributos y relaciones, para realizar el respectivo diagrama)_


***
Chen era un científico informático y profesor de ciencias de la computación en la universidad Estatal de Louisiana, desarrollo el modelo de relaciones entre entidades en 1976, esto es lo que hoy conocemos como modelo entidad-relación (MER).
El MER es como un idioma en el que se modelan las bases de datos, y como todo idioma tiene su sintaxis.

En un diagrama de MER podemos encontrar lo siguiente

![Untitled Diagram (3)](https://user-images.githubusercontent.com/47872256/82722021-63ad2b80-9c88-11ea-9bf9-4521ba8085b5.png)

Estos son los elementos principales del MER las cuales ya hemos estudiado anteriormente.

![ed](https://user-images.githubusercontent.com/47872256/82722270-b4be1f00-9c8a-11ea-8a23-51f54038b254.png)

Los atributos que son claves principales se representan subrayando su nombre, las relaciones también pueden tener atributos como se puede observar. Esta relación se conoce como relación recursiva, este concepto lo desarrollaremos más a fondo en el transcurso de la solución del ejemplo anterior.

Diagrama en la notación MER de Chen del ejemplo Pizzería

![MER - Chen (1)](https://user-images.githubusercontent.com/47872256/82758497-88022880-9dac-11ea-8215-1c4a7cffc315.png)

Como podemos observar en el diagrama de notación de Chen, ya tenemos las entidades, relaciones y atributos de nuestra solución, observemos la relación Encargado esta relación es recursiva, nos damos cuenta de ello ya que en el enunciado dice lo siguiente _el dueño ha establecido diferentes roles dentro de sus trabajadores, donde hay un trabajador jefe encargado de un grupo de a los sumo 8 trabajadores_ esto nos da a entender que el empleado puede ser jefe y el jefe a la vez es un empleado de la pizzería, en estos casos se hace una relación recursiva en la entidad.

La mayoría de las relaciones son _binarias_, estas relaciones son las que se dan entre dos entidades o en las entidades recursivas; en este ejemplo se puede observar una _relación n-aria_, estas relaciones se dan cuando más de dos entidades están relacionadas, la tenemos entre Cliente-Empleado-Pedido ya que el empleado toma el pedido del cliente.
También podemos observar una _entidad débil_ como lo habíamos visto en la definición estas entidades son dependientes, en este caso la entidad es Sobrino, en la notación de Chen las entidades débiles se representan con un rectángulo dentro de otro, también podemos observar que esta entidad no tiene una llave principal y depende de la entidad Tarjeta.




