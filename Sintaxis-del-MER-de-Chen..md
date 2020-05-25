**_Utilizando el ejemplo seleccionado se describirán los elementos sintácticos de la notación MER de Chen. Elementos tales como, la representación de una entidad con sus atributos y relaciones, para realizar el respectivo diagrama_**

[Anterior](https://github.com/linaSalinas/Wiki_Modelado/wiki/C%C3%B3mo-hacer-un-modelo-conceptual)
***
Chen era un científico informático y profesor de ciencias de la computación en la universidad Estatal de Louisiana, desarrollo el modelo de relaciones entre entidades en 1976, esto es lo que hoy conocemos como modelo entidad-relación (MER).
El MER es como un idioma en el que se modelan las bases de datos, y como todo idioma tiene su sintaxis.

En un diagrama de MER podemos encontrar lo siguiente

![Untitled Diagram (3)](https://user-images.githubusercontent.com/47872256/82722021-63ad2b80-9c88-11ea-9bf9-4521ba8085b5.png)

Estas son las representaciones los elementos principales del MER en la sintaxis de Chen, las cuales ya hemos estudiado anteriormente.

![ed](https://user-images.githubusercontent.com/47872256/82722270-b4be1f00-9c8a-11ea-8a23-51f54038b254.png)

Los atributos que son claves principales se representan subrayando su nombre, las relaciones también pueden tener atributos como se puede observar. 
La relación de la imagese conoce como relación recursiva, este concepto lo desarrollaremos más a fondo en el transcurso de la solución del ejemplo anterior.

Diagrama en la notación MER de Chen del ejemplo Pizzería

![MER - Chen (2)](https://user-images.githubusercontent.com/47872256/82760655-a2430300-9dba-11ea-872e-02489a5dfe86.png)

Como podemos observar en el diagrama de notación de Chen, ya tenemos las entidades, relaciones y atributos de nuestra solución obtenida a partir del modelo conceptual.

La relación Encargado es una relación recursiva, nos damos cuenta de ello ya que en el enunciado dice lo siguiente _el dueño ha establecido diferentes roles dentro de sus trabajadores, donde hay un trabajador jefe encargado de un grupo de a los sumo 8 trabajadores_ esto nos da a entender que el empleado puede ser jefe y el jefe a la vez es un empleado de la pizzería; quien tiene a su cargo un grupo de empleados, así que es una relación de uno-muchos de empleado con empleado, lo cual es una relación recursiva.

También podemos observar una _entidad débil_, como lo habíamos visto en la definición estas entidades son dependientes; en este caso la entidad es Sobrino. En la notación de Chen las entidades débiles se representan con un rectángulo dentro de otro, por otro lado, podemos observar que esta entidad no tiene una llave principal y depende de la entidad Tarjeta; esto quiere decir que la unica forma de acceder a Sobrino es por medio de Tarjeta.

En nuestro diseño mayoría de las relaciones son _binarias_, estas relaciones son las que se dan entre dos entidades o en las entidades recursivas. En el diagrama anterior se puede observar una _relación n-aria_; estas relaciones se dan cuando hay más de dos entidades relacionadas, la tenemos entre Cliente-Empleado-Pedido, puesto que, el empleado toma el pedido del cliente. Cabe aclarar que este es solo una propuesta de diseño, no hay un diseño unico para una base de datos, por ejemplo, en la siguiente imagen se puede observar un diseño en el cual la relación n-aria es modelada con dos relaciones bianrias.

![Modificación MER - Chen](https://user-images.githubusercontent.com/47872256/82760662-aff88880-9dba-11ea-9508-d83e44c59731.png)

Para efectos de una explicación más amplia seguiremos usando el primer diseño en el resto de la wiki.
***
[Siguiente](https://github.com/linaSalinas/Wiki_Modelado/wiki/Sintaxis-del-MER-en-la-notaci%C3%B3n-pata-de-gallina)

