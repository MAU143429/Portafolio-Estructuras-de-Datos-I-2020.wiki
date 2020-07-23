Se realizó el quiz #9

Shortest-path : Floyd
Algoritmo de Floyd

Si queremos obtener la ruta mas corta de un nodo a otro con djistra no podriamos en una sola iteración , es decir si el grafo tiene 20 nodos hay que iterar 20 veces, para eso es que entre en juego el algoritmo Floyd, que sirve para encontrar la ruta mas rapida

El algoritmo representa la matriz del grafo y sus pesos, la diagonal de la matriz va a ser 0. Floyd tiene una matriz de nxn en donde cada celda de esa matriz corresponde ha la ruta más corta desde un vértice i hasta un vértice j .

Se genera una matriz de que se rellena de la siguiente manera

1. Cij con el peso de un nodo a otro, en caso de no existir relación se pone un infinito(∞)

Vamos a tener una matriz Q que se genera desde Q0 y así sucesivamente

Matriz Q

0 si estamos en una diagonal o si en su posición de la matriz D hay un infinito
1 Valor que corresponda


