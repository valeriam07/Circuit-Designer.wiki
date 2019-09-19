### `Class DragDropButton`

Esta clase se encarga de las mismas funciones de la clase _Controller_, sin embargo su funcionamiento es a partir de botones. El propósito de esta clase es generar botones cuyo valor cambie entre 0 y 1 según el usuario lo desee, esto para las entradas de los valores iniciales del circuito. Debido a que las características del botón y algunas de las funciones que debe desempeñar son diferentes a las de las compuertas, las cuales era Labels, se opto por crear esta nueva clase; razón por la cual tampoco se encuentra en el diagrama de clases inicial. Cabe destacar que es subclase de _Controller_ pero con sus propios métodos.

**Atributos:** Hereda los atributos de su superclase.

**Métodos:**

_MoveButton():_ Esta clase toma como parámetro el botón creado en Controller el cual se posiciona originalmente en la paleta de compuertas y realiza la función Drag and Drop sobre el mismo. A diferencia del método `DragDrop()`, ubicado en su clase "padre", dentro de el _EventHandler_ `.setOnDragExited` se ubica un nuevo handler para controlar el click del botón. Al botón añadido se le hace `.setOnAction` y toma el texto ubicado sobre el mismo, asignando un nuevo valor, tanto gráfico como lógico, al elemento cada vez que se presiona. 

**Clases Compuestas:**

_Clase compuesta BoundLine:_ Es importante notar que dentro de _DragDropButton_ se encuentra una clase del mismo nombre que en la clase _Controller_, estas clases realizan las mismas funciones, sin embargo en esta ocasión toma como parámetro el botón que se agrega al _AnchorPane Constructor_.

_Clase compuesta Anchor:_ Cumple los mismos propósitos que _Controller.Anchor_ tomando como parámetro el botón en lugar de un Label.
* _Método SendOp():_ Este método utiliza una condicional para averiguar si la salida del botón interseca con una entrada de tipo _Controller.Anchor_, lo cual quiere decir que realiza las funciones únicamente en caso de que el valor inicial se conecte a una compuerta. Posteriormente envía a operar una vez el tamaño de la lista donde han sido guardados los valores sea igual a dos.
     



