## Contains
Esta operación me permite saber si un elemento esta en el arbol, para esto lo que realiza es un recorrido por el arbol y dependiendo de la existencia devuelve un booleano.

## Min-Max

Busca al menor o mayor elemento del arbol, para esto va o siempre hacia la derecha o siempre derecha dependiendo si es max o min

## Insert
Para agregar un elemento, primero se comienzan por comparaciones desde la raíz hasta encontrar un lugar en donde alojarlo, siempre sera un nodo que tenga el hijo en nulo es decir en la mayoría de ocasiones sera un nodo hoja aunque no siempre tiene que ser así.

## Delete 

Existen tres tipos de eliminación.

1. Eliminar nodo hoja
2. Eliminar un nodo que tiene un hijo
3. Eliminar un nodo que tiene dos hijos.

Caso 1.Para eliminar un nodo lo único que se hace es eliminar la referencia que va hacia ese nodo.

Caso 2.Para eliminar un nodo con un hijo lo que se hace es eliminar la referencia hacia el nodo que se desea eliminar y en este caso el nodo que lo referenciaba pasará ahora a referenciar al nodo hijo del nodo eliminado

Caso 3.Cuando hay dos hijos lo que se realiza es buscar al nodo de menor valor de los valores del lado derecho al nodo que voy a eliminar, simplemente se sustituye con el valor que se elimina y listo.


