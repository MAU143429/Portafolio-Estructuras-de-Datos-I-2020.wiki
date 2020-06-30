Cuando hacemos una operación de inserción hay 4 casos que violentan el balance
## Árboles Splay
Los árboles Splay son árboles binarios que se enfocan en reducir los tiempos de acceso a los datos.
No se hacen operaciones de balanceo debido a que el arbol no debe cumplir esa condición  
Una característica importante es que estos arboles a la hora de acceder a un elemento este se debe encontrar en la raiz del arbol
3 tipos de operaciones o rotaciones
Zig(Rotación simple) o Zag
Son las rotaciones simple del AVL
Zig Zag
Zig Zig

Algunas operación que se pueden aplicar en este arbol son:
1. Find / min-max
2. Delete / min-max
3. Remove

## Árbol Heap
Un arbol heap es un arbol binario que se pueden implementar con arrays y listas enlazadas esto permite que la inserción sea muy rápida.

Los nodos son acomodados en un orden de izquierda a derecha y se les asigna su valor en este mismo orden, de no estar asi el arbol no es considerado un arbol heap, podríamos decir que cada llave del nodo debe ser mayor a la de sus hijo esto para poder aplicar la prioridad.

Siendo k la posición del nodo se pueden aplicar las siguientes operaciones 

1. Obtener padre de cierto nodo se aplica (k-1)/2
2. Obtener hijo izquierdo de cierto nodo se aplica (k-1)+1
3. Obtener hijo derecho de cierto nodo se aplica (k2)+2

![](http://www.jgarces.info/wp-content/uploads/2013/09/091113_0241_MtodosdeOrd28.gif)

Luego de la clase el profe se reunió con cada grupo para preguntar como iba el avance respecto al proyecto 2.