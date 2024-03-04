**Spring MVC** es un framework de desarrollo web bastante conocido, basado en el patrón de arquitectura Model-View-Controller, de ahí su abreviatura MVC.
1. Posee una capa **controller** el cual es responsable de manejar las solicitudes HTTP entrantes, procesar los datos recibidos y devolver la respuesta adecuada al cliente.
* Recibe solicitudes HTTP
* Procesa los datos de entrada
* Interactúa con los servicios
* Devuelve respuestas.

2. También utiliza un **model** que se refiere a la representación de los datos que se utilizan en la aplicación. El modelo representa la capa de datos de la arquitectura MVC, el mismo:
* Representa la lógica de negocio y los datos
* Interactúa con la capa de persistencia
* Encapsula la lógica de negocio
* Proporciona datos a la vista para que la vista pueda renderizar la interfaz de usuario.

3. Y se vale del **service** en una aplicación Spring MVC es responsable de contener la lógica de negocio de la aplicación y de coordinar las operaciones entre los controladores y los repositorios de datos. El servicio es el responsable de:
* Lógica de negocio
* Coordinación de operaciones
* Abstracción de la lógica de acceso a datos
* Reutilización y modularidad

4. Por último el **repository** es una interfaz que proporciona métodos para realizar operaciones de persistencia en una base de datos. Algunas funciones principales de un repositorio en Spring:
* Abstracción de acceso a datos: El repositorio actúa como una capa de abstracción entre el código de la aplicación y el sistema de almacenamiento de datos subyacente, como una base de datos relacional en este caso MySql.
* Operaciones CRUD (Crear, Leer, Actualizar, Eliminar)
* Consulta personalizada: Estas consultas pueden ser consultas simples basadas en criterios específicos o consultas más complejas que involucren múltiples entidades y criterios de filtrado.
* Abstracción de la tecnología de persistencia