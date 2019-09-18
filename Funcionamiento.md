A continuación de procede a explicar el funcionamiento del programa y código desarrollados: 

Class Controller:
Esta clase se es la encaragada de ejecutar las funciones relacionadas con la pagina principal, el archivo de la misma, de nombre App.fxml, esta desarrollada en JavaFx. En esta se encuentran los elementos principales del Circuit Designer como la paleta de compuertas, en la cual se encuentran las diferentes operaciones que pueden ser utilizadas para un circuito; el pane constructor, sobre el cual se dibuja el circuito; boton para simular o resolver el circuito; entre otros.

Atributos:
1. Elementos de la pagina principal: Vbox palette, StackPane Stack, AnchorPane Constructor y Vbox BasePane (para la tabla de verdad)
2. Listas para cada guardar las entradas a operar en cada compuerta
3. Labels para colocar las compuertas logicas
4. Imagenes para colocar sobre los labels de las compuertas, estos se ubican en la paleta para seleccionar una operacion

Metodos:

Boton: Esta contiene las acciones ocurridas al presionar el boton simulate, principalmente la de generar la tabla de verdad con las respectivas entradas y salida del circuito

AddImage: Se encarga de posicionar las imagenes sobre los labels de la compuerta respectiva


SelectComp: Indica la compuerta a la que se le va a realizar el drag and drop mediante la funcion OnClickDetected()





