Las dependencias entre los diferentes componentes de la aplicación se gestionan mediante inyección de dependencias, utilizando el contenedor de Spring para administrar las instancias de los objetos y resolver las dependencias automáticamente. En el archivo pom se pueden encontrar dependencia utlizadas en este proyecto como:

* **spring-boot-starter-data-jpa**: Esta dependencia proporciona soporte para el acceso a datos utilizando JPA (Java Persistence API) en aplicaciones Spring Boot. Incluye Hibernate como implementación de JPA y las bibliotecas necesarias para interactuar con la base de datos.

* **mysql-connector-java:** Esta dependencia proporciona el controlador JDBC para conectarse a una base de datos MySQL. Permite que la aplicación se comunique con la base de datos MySQL utilizando JDBC (Java Database Connectivity).

* **hibernate-validator:** Esta dependencia proporciona las bibliotecas necesarias para la validación de datos en la capa de persistencia utilizando Hibernate Validator. Permite definir restricciones de validación en las clases de modelo y validar automáticamente los datos entrantes.

* **junit:** Esta dependencia proporciona la biblioteca JUnit para escribir y ejecutar pruebas unitarias en Java. Es una herramienta fundamental para la práctica de pruebas unitarias en el desarrollo de software.

* **mockito-core:** Esta dependencia proporciona la biblioteca Mockito para crear y configurar objetos simulados (mocks) en pruebas unitarias. Mockito es comúnmente utilizado para simular el comportamiento de las dependencias en las pruebas unitarias.

* **springdoc-openapi-starter-webmvc-ui**: Esta dependencia proporciona la integración de Springdoc OpenAPI con Spring MVC para generar y exponer automáticamente la documentación de la API en formato OpenAPI (anteriormente conocido como Swagger). Permite visualizar y probar la API directamente desde el navegador.
