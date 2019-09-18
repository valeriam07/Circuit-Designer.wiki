# Planificación de Tareas

A la hora de comenzar a trabajar en el proyecto propuesto se realizo una organización de ideas y labores para tener un mayor orden. Comenzando por las tareas mas generalizadas hasta las mas especificas según se realizaban los avances respectivos. Durante los primeros días las tareas se basaban principalmente en investigar y aprendes funciones como: `Drag and Drop`, líneas Ortogonales, listas enlazadas, `mouse events`, `javafx`, interfaz grafica, entre otros. 

1. Lo primero que se desarrollo fue la **ventana principal**, desde el código se lograron agregar imágenes y _labels_, esto con el propósito de generar el movimiento y relocalización de las compuertas. 

2. Posteriormente se busco **conectar nodos** mediante líneas, estas debían tener relación con la compuerta de la que provenían y conocer la compuerta a la que se conectaban. Para esto se usaron funciones como `getIntersectedNode()` y se identificaron las figuras y _labels_ con _ID_ para conocer la operación a realizar mas fácilmente.

3. Una vez conseguido identificar las operaciones se ocupaba obtener las entradas para poder **producir un resultado**. Para las entradas iniciales se implemento el uso de botones, los cuales también poseen la función `Drag and Drop` y sus líneas de conexión. Al hacer _click_ a la nueva entrada botón se puede seleccionar el valor, ya sea 1 o 0.

4. Se conecto el valor del botón hacia las condicionales para operar mediante una variable, esto permite añadir cada entrada conectada a un nodo en un **lista enlazada** para operar, la cual se vacía una vez se haya obtenido un resultado. 

5. Para hacer mas eficiente la obtención de valores desde el botón de entrada se hizo un disable del mismo luego de que este fuera conectado a un **nodo**, esto para efectos de la **tabla de verdad** y del resultado del circuito.

6. A continuación se busco la manera de obtener una salida de un nodo y usarla como entrada de otro, así como combinar salidas para crear una nueva operación.

7. Para la **tabla de verdad** se utilizo el botón `Simulate`, el cual genera una nueva ventana con los datos booleanos de las entradas originales y la salida final. Para esto se llama una clase encargada de añadir las entradas guardadas en una lista a la tabla, así como la salida.

8. Guardado de circuitos.
