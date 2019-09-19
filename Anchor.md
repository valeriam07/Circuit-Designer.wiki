### `Class Anchor:`

Esta clase crea la linea que conecta los circulos creados en la clase _BoundLine_, esto para conectar nodos y entradas.
Gráficamente enlaza una salida, identificada por un circulo rojo; con el final de la línea, el cual es un circulo verde; a la entrada de la nueva compuerta. Esto al otorgar la característica _draggable_ a los elementos mencionados. Así se logra obtener el nombre de la operación lógica para producir un resultado. Es una clase compuesta que se ubica dentro de _Contoller_ y extiende a _Circle_.

**Atributos:** 
1. Hereda los atributos de su superclase
2. Compuerta mi compuerta: asigna la operación de la compuerta creada, esta ligada a la clase _Compuerta_

**Constructor:**

_Anchor:_ Asigna las propiedades físicas de la línea 

**Métodos:**

_setMiCompuerta():_ Fija la operación elegida en una variable.

_enableDrag():_ Realiza las mismas funciones de Drag and Drop para extender las líneas de conexión desde las salidas a las nuevas entradas.

_sendOp():_ En caso de que el circulo final de una línea sea conectado a un circulo de entrada de una compuerta, obtiene el _ID_ de la función `getIntersectedNode()` para agregar el valor a una lista de la compuerta respectiva. Una vez la lista contiene dos elementos, envía a operar los valores de la lista, guarda el resultado en una variable y vacía la lista para las nuevas operaciones del mismo tipo.















