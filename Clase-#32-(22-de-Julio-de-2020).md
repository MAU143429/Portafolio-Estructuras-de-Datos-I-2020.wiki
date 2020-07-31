Se realizó el quiz #9

## Shortest-path : Floyd
## Algoritmo de Floyd

Si queremos obtener la ruta más corta de un nodo a otro con dijkstra no podríamos en una sola iteración , es decir si el grafo tiene 20 nodos hay que iterar 20 veces, para eso es que entre en juego el algoritmo Floyd, que sirve para encontrar la ruta mas rapida.

El algoritmo representa la matriz del grafo y sus pesos, la diagonal de la matriz va a ser 0. Floyd tiene una matriz de nxn en donde cada celda de esa matriz corresponde a la ruta más corta desde un vértice i hasta un vértice j .

Se genera una matriz de que se rellena de la siguiente manera

1. Cij con el peso de un nodo a otro, en caso de no existir relación se pone un infinito(∞)

Se van a ir generando matrices D1,D2,DN a la vez que se generarán las Q1,Q2,QN hacia hasta la N cantidad de iteraciones, esto para calcular los valores que corresponden a cada posición de la matriz.

## Matriz D
(Dk-1 , Dk-1 + Dk-1) de este par ordenado se debe escoger el menor.

## Matriz Q

0 si estamos en una diagonal o si en su posición de la matriz D hay un infinito
1 Valor que corresponda


![](https://i.ytimg.com/vi/RwNix28Sjw4/maxresdefault.jpg)


