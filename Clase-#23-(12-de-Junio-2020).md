## Estructuras de Datos Jerárquicas.

# Árboles
Son una estructura de almacenamiento de datos fundamental, combina ciertas ventajas tanto de los arrays como de las litas enlazadas.
Su funcionamiento permite realizar busquedas de datos de manera mas rápida y sencilla, aparte de que se pueden agregar y eliminar elementos.

Los arboles están compuestos por círculos (nodos) y sus conexiones lineales (aristas) como se muestra en la foto

![](https://upload.wikimedia.org/wikipedia/commons/thumb/f/f7/Binary_tree.svg/192px-Binary_tree.svg.png)

### Tipos de árboles

1. Árboles binarios
2. Árboles AVL
3. Árboles Splay
4. Árboles Heap
5. Árboles de expresión
6. Árboles B,B+,B*
7. Árboles n-arios

Conceptos dentro de un árbol:

Raíz: Es el nodo en la parte mas alta del árbol, solo puede existir un nodo raíz por árbol.

Existen niveles y los elementos de un mismo nivel no tienen porque tener una relación

Un nodo que no cuenta con hijos se le llama nodo hoja y se encuentran al final del arbol, si dos nodos comparten padre, se considera que esos nodos son hermanos.

Largo de la ruta: Indica la cantidad de aristas de un nodo a otra, si la ruta de un nodo es el mismo, se dice que el largo de la ruta es 0 

La profundidad de un nodo es el largo de la ruta de la raíz ese el nodo, en este caso si se pide la profundidad de la raiz se determina que es 0 

La altura de un nodo es la ruta mas larga hacia el nodo hoja mas bajo del arbol.

Un nodo es visitado si y solo si se realiza una operación en el, puede ser incluso solo consultar información, de lo contrario no seria una visita, acá podemos añadir el concepto de atravesar un arbol que consiste en recorrer el arbol en un orden especifico


## Arboles Binarios

**Características**
1. Solo tiene dos hijos
2. Si el arbol se encuentra  ordenado es decir los elementos menores están ubicados a la izquierda y los mayores en la derecha se le considera un arbol binario de búsqueda 

