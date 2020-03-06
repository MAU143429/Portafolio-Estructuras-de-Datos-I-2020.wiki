La clase comenzó con el quiz #2 que era de UML
Luego se hablo sobre la tarea extra-clase 2


Patrones Creacionales: Es un solo sistema queel sistema en general sea dependiente de como son creados los objetos
Se enfoca en dos principales cosas.

1. encapsula el conocimiento el de una clase en concreta
2.


**## Singleton**
Objetivo:Define una clase que le permite al cliente acceder a una sola instancia, es la unica manera de crear instancias aplica cuando solo queramos definir un unico punto de acceso.


## **Abstract Factory:** 
Objetivo: Proveer una interfaz para crear familias de objetos relacionados o independientes sin especificar una clase concreta.

Permite crear objetos diferentes
Separa los procesos

Cuando debería aplicar el abstract Factory
Cuando un sistema debe ser independiente de cuando sus objetos son creados
El sistema necesita ser configurado con una o mas familias de productos
Cuando queremos dar una librería de productos pero solo queremos revelar su apariencia pero no su implementación


**### Patrones Estructurales:**

Describir las formas en como la composición de objetos me permite agregar mas funcionalidades 


## **Facade**
Proveer una interfaz unificada para un conjunto de sistemas, el va busca lo que necesito y me lo da, aunque existan comunicaciones entre subsistemas

Permite que los subsistemas sean mas fáciles de utilizar
Se aplica cuando hay muchos subsistemas y busca simplificar un proceso
Cuando existe mucha dependencia entre el cliente y las clases que estan dentro de los subsitemas, basicamente desacopla o disminuye la dependencia

**## Adapter**
Convertir una interfaz de una clase en otra que si necesita otra clase, permite que dos clases trabajen juntas aunque normalmente no podrian

Aplica cuando queremos usar una clase que ya existe pero la interfaz no es compatible con la clase que ya existe.

**## Patrones de Comportamiento:**
Asigna responsabilidades a ambos objetos, describe los patrones de comunicacion entre clases

**Observer**: Es una dependencia 1 aa muchos, que si ese 1 cambia algo se notifica a todos que cambio.

Función el 1 informa cambio
o los muchos preguntan por un cambio

Concrete subject notifica a los observadores

La aplicamos cuando el cambio de un objeto cambio el estado de muchos otros
El objeto puede ser notificado por otros objetos haciendo interrupciones.

Consecuencias:
Actualizaciones inesperadas
Comunicación masiva
Desacople sujeto observador
Es un observador no sabe siempre que cambio 



Tarea

que es un patron de arquitectura!mvc