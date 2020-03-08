La clase comenzó con el quiz #2 que era de UML
Luego se hablo sobre la tarea extra-clase 2

## Patrones Creacionales: 
 
Simplificamos el proceso de instanciación, es decir tratamos de lograr que el sistema se independiente de como son creados y compuestos los objetos.

Se enfoca en dos principales cosas:

**1.** Encapsula el conocimiento que el sistema usa en ciertas clases en concreto.

**2.** Oculta el proceso mientras las instancias son creadas


## Singleton
Objetivo:Define una clase que le permite al cliente acceder a una sola instancia, es la única manera de crear instancias aplica cuando sólo queramos definir un único punto de acceso.

![](https://www.researchgate.net/profile/Armando_Rene_Narvaez_Contreras/publication/314175216/figure/fig8/AS:467513608806409@1488475338499/Singleton-pattern-class-diagram.png)


## **Abstract Factory:** 
**Objetivo:** Proveer una interfaz para crear familias de objetos relacionados o independientes sin especificar una clase concreta. Un cliente se encarga de crear familias de productos y solo se tiene una instancia creada en el tiempo de ejecución.
Ejm: Interfaz gráfica en la que puedo crear botones y demás. Se puede visualizar con esa misma librería tanto en Windows como en Linux pero puede tener un diferente botón para windows y otro par linux

Permite crear objetos diferentes
Separa los procesos

**Cuando debería aplicar el abstract Factory?**

Cuando un sistema debe ser independiente de cuando sus objetos son creados
El sistema necesita ser configurado con una o más familias de productos
Cuando queremos dar una librería de productos pero solo queremos revelar su apariencia pero no su implementación

![](https://miro.medium.com/max/710/1*qWRYA76F_iuxL_BOsYdVtA.png)


# Patrones Estructurales:

Describir las formas en cómo la composición de objetos me permite agregar más funcionalidades y crear estructuras mas grandes.


## Facade
Proveer una interfaz unificada para un conjunto de sistemas, el va busca lo que necesito y me lo da, aunque existan comunicaciones entre subsistemas

Los clientes se comunican con los subsistemas a través del facade
Permite que los subsistemas sean más fáciles de utilizar al crear una interfaz de alto nivel
Se aplica cuando hay muchos subsistemas y busca simplificar un proceso
Cuando existe mucha dependencia entre el cliente y las clases que están dentro de los subsistemas, básicamente desacopla o disminuye la dependencia

![](https://danielggarcia.files.wordpress.com/2014/02/022014_2335_patronesest1.png?w=620&zoom=2)

## Adapter
Convertir una interfaz de una clase en otra que si necesita otra clase, permite que dos clases trabajen juntas aunque normalmente no podrían

Aplica cuando queremos usar una clase que ya existe pero la interfaz no es compatible con la clase que ya existe.

![](https://media.geeksforgeeks.org/wp-content/uploads/classDiagram.jpg)


## Patrones de Comportamiento:
Asigna responsabilidades a ambos objetos, describe los patrones de comunicación entre clases

## Observer:
 Es una dependencia uno a muchos, que si ese uno cambia algo se notifica a todos que cambio es decir los listeners están en un objeto de interés.

Función el uno informa del cambio de manera masiva o bien los muchos observers preguntan por un cambio

Concrete subject notifica a los observadores

**Cuando la debemos aplicar?**

La aplicamos cuando el cambio de un objeto cambio el estado de muchos otros
El objeto puede ser notificado por otros objetos haciendo interrupciones.
Es difícil hacer que el observer se de cuenta que es lo que cambio

Consecuencias:
Actualizaciones inesperadas
Comunicación masiva
Desacople sujeto observador
Es un observador no sabe siempre que cambio 

![](https://media.geeksforgeeks.org/wp-content/uploads/ObserverPatternSet-2.png)


**Tarea**

Que es un patrón de arquitectura específicamente mvc