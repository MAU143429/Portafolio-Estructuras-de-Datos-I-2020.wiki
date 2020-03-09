## Que es el modelo de estructura MVC??

El Modelo Vista Controlador(MVC) o Model View Controller es un estilo de arquitectura de software que separa los datos de una aplicación en la interfaz de usuario y la lógica del control en tres componentes diferentes.

El Modelo que contiene una representación de los datos que maneja el sistema, su lógica de negocio, y sus mecanismos de persistencia.
La Vista, o interfaz de usuario, que compone la información que se envía al cliente y los mecanismos interacción con éste.
El Controlador, que actúa como intermediario entre el Modelo y la Vista, gestionando el flujo de información entre ellos y las transformaciones para adaptar los datos a las necesidades de cada uno.

**Que hace el modelo??**
Accede a la capa de almacenamiento de datos. Lo ideal es que el modelo sea independiente del sistema de almacenamiento.
Define las reglas de  funcionalidad del sistema
Lleva un registro de las vistas y controladores del sistema.
Si estamos ante un modelo activo, notificará a las vistas los cambios que en los datos pueda producir un agente externo 
 
**Que hace el controlador?**
 Recibe los eventos de entrada.
Contiene reglas de gestión de eventos o acciones

**Que hace la vista??**

Recibir datos del modelo y los muestra al usuario.
Tienen un registro de su controlador asociado.
Puede dar servicios administrados por el controlador

![](https://si.ua.es/es/documentacion/asp-net-mvc-3/imagenes/introduccion/flujo-mvc.png)