Se realizo el quiz #5


### Quick Sort

Es uno de los algoritmos mas populares y rapidos.

Se trabaja partiendo el arreglo en dos y se llama en las dos partes aplicando el quick sort, para poder aplicarlo se calcula un pivot(pivote) luego de que se parte la lista se crean dos punteros en el indice mayor y otro en el menor. Se comienza a revisar si el elemento en el indice mayor es mayor que el pivot que se calculo y el mismo proceso con el indice menor. En caso que esta comparación sea errónea lo que es un swap entre los elementos. Este mismo proceso lo aplica con todos los elementos de la lista

Es muy parecido en rendimiento con el Merge.

### Radix Sort

Se comporta diferente a los demás algoritmos 
Funciona creando dos arreglos y se comienzan a analizar unidad por unidad, las cuales se van ordenando dependiendo de su valor del 0 al 9 y luego se analiza la siguiente unidad en caso de tener. Para cada análisis se deben de sumar los valores del array del 0 al 9 y conforme se acomodan se ira restando 1, esto se hace hasta que el nuevo array se encuentre lleno. Esto se realiza de esta manera sucesivamente hasta que ya se hayan alcanzado la mayor unidad de los elementos de los arrays.