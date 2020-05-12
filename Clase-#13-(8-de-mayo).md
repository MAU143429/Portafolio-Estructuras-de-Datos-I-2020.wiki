La clase comenzó con un Kahoot

## Patrones de diseño

Es una regularidad discernible en el mundo realizado por una persona
.
Los diseñadores expertos usan soluciones realizadas en el pasado, solo modifican cosas para que se adapte mejor al problema que se desea resolver, es por eso que un patrón de diseño es considerado como una solución general utilizable.
Contiene una descripción de como los objetos se comunican con las classes para resolver un problema en un concepto en particular.

El primer catalogo de patrones de diseño se hizo en 1994 por
**Erick Gamma**
**Richard Helm**
**Ralph Jhonson**
**John Vlissides**

Ellos lograron reunir las mejores practicas que habian en el mercado e incluso propusieron nuevos patrones

Los patrones tiene 2 categorías. Se pueden clasificar por **propósito**(lo que hace el patrón) o **alcance**(si aplica para clases u objetos)


## Patrones Creacionales: 

Dirigidos a abstraer las instanciaciones de los objetos por lo que nos permite que el sistema sea independiente de la forma en que se crean ose representaciones y por otro lado tengo la representación de sistemas y otro la creación de objetos
Porque un Patrón Creacional tiene relación con clases concretas:

La clase abstracta no está completa al 100%, faltan detalles de implementación, por lo que necesita que otra clase extienda de ella para que defina lo que hace falta.

Ejemplo la clase padre en una herencia es abstracta, por lo que la hija toma un papel de clase concreta, debido a que son de las que puedo sacar objetos.

## Patrones Estructurales: 
Están relacionados en la forma en como los objetos y las clases hacen composición para generar estructuras más grandes o agregar mas funcionalidades.

## Patrones de Comportamiento: 

Relacionado en la forma en que se asignan responsabilidades entre objetos es decir esta relaciona con la comunicación entre los objetos y las clases para aplicar funcionalidades 


En síntesis el patrón creacional esta relacionado con la instanciación , el estructural en la composición de estructuras mas grandes y mas funcionalidades y el de comportamiento comunicación entre objetos y clases para realizar funciones.

Ejemplos

### Creacional: 
**Singleton**
**Abstract Factory**

### Estructural:
**Facade**
**Adapter**

### Comportamiento:
**Observer**


### Singleton: 

**Propósito**: Asegurarse que para una clase solo exista una instancia 
**Aplica cuando**: Queremos que esa instancia provea un punto de acceso de un sistema hacia los objetos .

### Abstract Factory: 
**Propósito**: Provee una interfaz para crear familia de productos sin especificar una clase en concreto. 
**Aplica cuando**: Cuando un sistema debe ser independiente de cómo se elaboran los productos 

### Facade: 
**Propósito**: Proveer una interfaz unificada a un conjunto de interfaces en  múltiples subsistemas. Definir una interfaz en alto nivel que simplifica la forma de actuar a los subsistemas

**Aplica cuando**: Cuando queremos establecer una interfaz sencilla a un sistema complejo es decir aplica cuando hay muchas dependencias entre los clientes y las clases de implementación del sistema, con el fin de generar una única dependencia de todos las clases hacia un único elemento

**Consecuencias de aplicarlo** Me permite ocultar muchos componentes del subsistemas por lo que se vuelve mas fácil utilizarlo, promueve un bajo acoplamiento y los subsistemas.
Como ya los clientes tienen acceso a los subsistemas y las clases es complicado saber si un cliente tiene acceso a la información


### Adapter:
**Propósito**: Convertir la interfaz de una clase en otra interfaz, ya que permite que clases que son incompatible entre ellas, agregando un intermediario que permite que ambas puedan interactuar juntas

**Aplica cuando**: Tenemos un clase pero la interfaz de la clase no hace match con otra, entonces se crea el intermediario o cuando se desea crear una clase reutilizable que colabore con otras pero tal vez esa clase no es compatible.

**Consecuencias de aplicarlo**: Aplica tanto para clases como para objetos:

Clases Adapter: No funciona bien cuando necesitamos adaptar una clase que muchas subclases dependen de él
Objetos Adapter: Puede agregar funcionalidad a todos los adaptados en incluso a las sub clases que depende los adaptados


### Observer: 
**Propósito**: Cuando tenemos una dependencia de uno a muchos objetos y en el momento que eso uno realice un cambio se notifique a los demás.

**Aplica cuando**: Cuando tenemos un objeto y muchos dependiendo de el y necesitamos que cuando el realice un cambio se notifique a todos.

**Consecuencias de aplicarlo**: 
Desacopla el mensaje de los observados.
Soporta comunicación masiva.
El observador no sabe cuántos otros observadores hay aparte de él.
El observado no sabe a cuantos envía el cambio

## Patrones de Arquitectura: Los patrones de diseño aplican cuando uno desea diseñar un sistema, ahora de forma análoga a los patrones de diseño también existen los patrones de arquitectura. Antes de que inicie el proceso de diseño los arquitectos de software diseña los patrones es decir uno no comienza a implementar un sistema hasta no tener la estructura del mismo.
El arquitecto define todos los componentes que va a incluir el sistema.

Dentro de los patrones de arquitectura uno delos mas conocidos es el MVC o Model View Controller:

Divide el sistema en tres partes por separado, ya que tenemos un model un view y un controller, entonces el usuario ve el view e interactúa con el, luego el controller detecta esa interacción y lo pasa al modelo que es donde se encuentran los datos.

Controller: Envía datos y actualiza datos maneja la lógica
Modelo: Se almacena la información, los datos
View: Nos permite mostrar información o nos permite que el usuario realice la información que quiera realizar.

Luego de esto se hizo una Actividad que consiste en realizar un UML que representara un sistema para un Super
