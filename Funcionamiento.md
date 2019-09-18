### `Class Controller:`

Esta clase se es la encaragada de ejecutar las funciones relacionadas con la pagina principal, el archivo de la misma, de nombre `App.fxml`, esta desarrollada en _JavaFx_. En esta se encuentran los elementos principales del _Circuit Designer_ como la paleta de compuertas, en la cual se encuentran las diferentes operaciones que pueden ser utilizadas para un circuito; el pane constructor, sobre el cual se dibuja el circuito; botón para simular o resolver el circuito; entre otros.

**Atributos:**
1. Elementos de la pagina principal: Vbox palette, StackPane Stack, AnchorPane Constructor y Vbox BasePane (para la tabla de verdad)
2. Listas para cada guardar las entradas a operar en cada compuerta
3. Labels para colocar las compuertas lógicas
4. Imágenes para colocar sobre los labels de las compuertas, estos se ubican en la paleta para seleccionar una operacion

**Métodos:**

_Boton():_ Esta contiene las acciones ocurridas al presionar el botón simulate, principalmente la de generar la tabla de verdad con las respectivas entradas y salida del circuito

_AddImage():_ Se encarga de posicionar las imágenes sobre los labels de la compuerta respectiva


_SelectComp():_ Indica la compuerta a la que se le va a realizar el drag and drop mediante la función `OnClickDetected()`, de esta manera no se generan problemas con la imagen que se inserta en el pane `Constructor` al hacer el drop

_DragDrop():_ Esta función tiene como propósito otorgar la posibilidad de moverse y reposicionarse a los labels de las compuertas, así como generar un nuevo label cada vez que se realiza el movimiento de una imagen. Para esto se utilizan todas las funciones de mouse event: `DragDetected`, `DragOver`, `DragEntered`, `DragExited` y `DragDone`. 











