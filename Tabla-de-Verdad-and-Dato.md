### `Class TablaVerdad:`
Es la clase encargada generar una tabla de verdad, la cual incluye los valores de entrada iniciales registrados por el usuario y la salida final obtenida. Al presionar el botón simulate se debe generar una nueva ventana que implemente el uso de `TableView`, donde se usan `ObservableList` para insertar filas de entradas y salida, cuyos dígitos también se encuentran en una lista enlazada.  

**Atributos:**
1. _TableView<Dato> TablaVerdad:_ es la variable que guarda la tabla que genera _JavaFx_
2. _Lista inList_: Esta es la lista donde se conservan las entradas del circuito
3. _Vbox BaseTabla:_ este objeto se encuentra en la nueva ventana, es donde se coloca _TablaVerdad_
4. _ObservableList<Dato> row:_ es la lista destinada a añadir valores que posteriormente constituirán las filas de la tabla.

**Métodos:**

_addIn():_ añade numeros a inList y crea un nuevo Dato en row cada vez que se llama

_CreateTable():_ Crea la ventana para la tabla de verdad y asigna las características a _TableView_, como las filas y columnas correspondientes.

### `Class Dato:`
Es una clase compuesta de _TablaVerdad_. Esta se encarga de instanciar cifras a determinadas variables las cuales están relacionadas con la inserción de filas en la tabla.

**Atributo:**

_SimpleIntegerProperty VALOR:_ guarda la cifra del nuevo Dato

**Constructor:** 

_Dato():_  instancia VALOR como un _SimpleIntegerProperty_ de una entrada






 
