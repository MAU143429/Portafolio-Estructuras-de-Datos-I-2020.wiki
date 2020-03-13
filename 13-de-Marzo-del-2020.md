El profe hablo de la situación del TEC con respecto a la virtualizacion del clases debido al coronavirus.
Se firmo una carta en caso de que sea necesario hacer reuniones virtuales si el profe lo ve necesario lo SI EL LO VE VIABLE Y NECESARIO NO ES OBLIGATORIO.

==================================================================

Como acceder a un elemento de un arreglo, si quiero acceder a un elemento del debo comenzar en cero y el ultimo en el (largo - 1) 
Es muy dificil alargar un array debido a que se tienen que crear un nuevo array y copiar todos los datos del arrglo con el tamaño pequeño al nuevo arreglo con el tamaño nuevo.

Otra limitacion es que en los arrays los datos se encuentran de una manera secuencial y las inserciones no son tan sencillas.


## Matrices

Tengo filas y columnas NXM
Una matriz puede ser visto como un arreglo bidimensional o como un arreglo de arreglos

Se declara de la siguiente manera:

int[] [] nums = new int[5][4]

En el primer espacio declaro las filas y en el segundo declaro las columnas

si deseo acceder a una posición dentro de la matriz debo colocar la numeración de la fila y la columna 

## Listas Enlazadas
Es una estructura de datos lineal donde cada elemento llamado nodo son objetos por separados y no necesariamente están secuencial en memoria 

es una estructura de datos dinámica debido a que su tamaño no es fijo

* El numero de nodos no es fijo
* El numero de objetos en la lista puede variar


Un nodo contiene un campo de dato que es una referencia a otro nodo de esa manera es como no es secuencial

![](data:image/png;base64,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)
 
 


