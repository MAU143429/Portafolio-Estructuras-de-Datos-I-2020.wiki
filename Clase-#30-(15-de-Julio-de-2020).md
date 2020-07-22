# Grafos

Los grafos son estructuras de datos generales que tienen un rango grande de aplicaciones.

Condiciones para que haya un arbol:

Un nodo tiene solo un hijo a diferencia de un grafo que si puede tener varios padres.Un grafo agrupa cantidades físicas y conceptuales, un grafo está compuesto de:

1. Vértices-Nodos-Puntos
1. Aristas-Arcos-Líneas (representan relaciones)

Un grafo es denotado como G = {V,A}

Un grafo puede estar no dirigido o dirigido.(flechas para identificar)en el caso de los grafos no dirigidos la línea sin dirección viaja hacia ambos lados

![(https://www.researchgate.net/profile/Santiago_Bianco/publication/309278789/figure/fig7/AS:750920426078218@1556044789424/Ejemplos-de-un-grafo-dirigido-y-un-grafo-no-dirigido.ppm)

Una arista puede tener un peso asociado que se relaciona con el costo de trasladar datos, cuando se trabaja con un grafo en el cual las aristas tienen peso se le llama grafo pesado

En los grafos no dirigidos se habla del peso de un nodo a la cantidad de aristas que  posee ese nodo 

Cuando tenemos un grafo dirigido vamos a tener un grado de input y un grado de output es decir cuantos salen de ese nodo y cuantos entran en ese nodo

Una ruta P es un conjunto de nodos que forman la ruta para ir de un nodo a otro, el vertice V0 y Vn pueden ser iguales, ahora si los vértices que están entre V0 y Vn se dice que es un ruta simple


Un ciclo es una ruta simple que inicia y termina en el mismo lugar teniendo vértices diferentes en toda la ruta, no importa si v0 es igual a vn pero dentro de la ruta no se puede repetir, esto para considerarla simple.

Cuando tenemos un DAG se le llama un grafo acíclico debido a que no existen ciclos

Un grafo es conectado si existe una ruta hacia cualquier nodo, no tiene que ser directo, mientras se pueda llegar de uno a todo vale.

Si un grafo es conectado y dirigido tenemos un grafo fuertemente conectado

Existen dos formas de representar listas

1. Arreglo bidimensional(matriz de adyacencias)
2. Representaciones dinámicas(Listas de adyacencias)

Si el grafo es denso es mejor utilizar matriz pero si no lo es, es mejor utilizar la lista.

## MATRIZ DE ADYACENCIA

0 si no existe conexión
1 si existe conexión directa del ese nodo a otro

Si existe algun otro numero que no sea 0 y 1 indica el peso

## lista de adyacencia

Todos los nodos son un nodo de la lista y ese nodo tiene asociada otra lista con nodos con los cuales se puede comunicar

Recorrer un grafo es visitar el nodo 

Método para recorrer grafos

Breadth-Firts

Utiliza una cola yFIFO el primero que entró es el primero que visito.


Depth Firts

Lifo y trabaja con pila, ultimo que entro primero en salir 






