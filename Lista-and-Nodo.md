### `Class Lista:`
Contiene el algoritmo para generar listas enlazadas y agregar nodos a este. Se utiliza en el proyecto para guardar valores temporales, como al realizar las operaciones; al igual que valores que se conservan como las entradas iniciales las cuales se necesitan para generar la tabla de verdad.

**Atributos:**
1. _Nodo first:_ este nodo es la cabeza o primer elemento de la lista
2. _int size:_ es la variable que guarda la cantidad de nodos que contiene la lista
3. _String Lista:_ Se usa para meter los nodos en un string para poder imprimirlos en la consola
4. _int In1:_ guarda el valor de la primera entrada o valor agregado a la lista
5. _int In2:_ guarda el valor de la segunda entrada de la lista

**Constructor:**

_Lista():_ instancia el valor de _first_ y el _String Lista_ en la memoria.

**Métodos:**

_addLast():_ añade nodos al final de la lista conforme se añadan nuevas entradas

_getSize():_ retorna el valor de _int size_ 

_getIn1():_ retorna el valor de _In1_

_getIn2():_ retorna el valor de _In2_

### `Class Nodo:`
Crea los nodos para las listas enlazadas generadas por la clase Lista.

**Atributos: **
1. _int dato:_ contiene el numero que ingresa como nuevo nodo
2. _Nodo next:_ este nodo es para leer una lista, inicia en null y representa el nodo siguiente a current; que seria la posición actual de la lista que se recorre.

**Constructor:**

_Nodo():_  Instancia el valor de _dato_ y _next_ en la memoria.



