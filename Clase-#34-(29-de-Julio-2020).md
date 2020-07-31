## Arbol de Expansion Minima

Es un subconjunto del grafo que al tomar sus aristas y se suman nos de el peso mínimo.

Debe de ser conectados y no debe de haber ciclos 

* Si el arbol tiene n vértices tendremos n-1 aristas

* Única ruta entre cada vértice del arbol

* Si añadimos un vértice se puedo formar un ciclo, cosa que no queremos que ocurra

![](https://sites.google.com/site/optimizaciontarea2/_/rsrc/1444521573349/arbol-de-peso-minimo/grafo%202.png)

Cómo obtenerlo 

## Algoritmo de Prim

Ese arbol se va formando conforme avanzamos en las etapas. El algoritmo va encontrando cada vez un vértice para agregar siempre escogiendo primero al mínimo.

![](https://cmop17.wordpress.com/files/2009/08/prim.png?w=300)



## Algoritmo  Kruskal

Escoge siempre los menores y los ordena de los menores a mayores y escoge aristas que no formen ciclos.

![](https://jariasf.files.wordpress.com/2012/04/kruskals-algorithm.gif)

