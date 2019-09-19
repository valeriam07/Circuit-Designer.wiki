## Operaciones

Todas estas clases son las encargadas de realizar las operaciones logicas correspondientes a la compuerta elegida por el usuario.

**Atributos generales:**
Todas las clases tienen el mismo atributo llamado res, este únicamente guarda el resultado de operar los dos valores ingresados.

**Métodos generales:**
Todas las clases tiene un método principal llamado operar(); sin embargo, son propios de cada clase ya que la estructura es diferente.

### `Clase OpAND:`
Realiza la operación "^" o "and" de la leyes lógicas:

[0 ^ 0 = 0]

[0 ^ 1 = 0]

[1 ^ 0 = 0]

[1 ^ 1 = 1]

### `Clase OpOR:`
Realiza la operación "v" o "or" de las leyes lógicas:

[0 v 0 = 0]

[0 v 1 = 1]

[1 v 0 = 1]

[1 v 1 = 1]

### `Clase OpNOT:`
Este algoritmo únicamente invierte el valor ingresado, también interpretado por **¬A**:

[¬0 = 1]

[¬1 = 0]

### `Clase OpNOR:`
Realiza la operación lógica de OR negada o la suma negada de dos valores:

[¬(0 v 0) = 1]

[¬(0 v 1) = 0]

[¬(1 v 0) = 0]

[¬(1 v 1) = 0]

### `Clase OpNAND:`
Realiza la operación AND negada o la multiplicación negada de dos valores:

[¬(0 ^ 0) = 1]

[¬(0 ^ 1) = 1]

[¬(1 ^ 0) = 1]

[¬(1 ^ 1) = 0]

### `Clase OpXOR:`
Realiza la operación lógica OR-exclusiva, la cual también se interpreta como **(¬A ^ B) v (A ^ ¬B)**. Su símbolo es un + encerrado por un circulo, en este caso sera representado por una x:

[0 x 0 = 0]

[0 x 1 = 1]

[1 x 0 = 1]

[1 x 1 = 0]

### `Clase OpXNOR:`
Realiza la operacion NOR-exclusiva, tambien se representa como **¬(A x B)** o **(A ^ B) v ¬(A ^ B)**:

[¬(0 x 0) = 1]

[¬(0 x 1) = 0]

[¬(1 x 0) = 0]

[¬(1 x 1) = 1]











