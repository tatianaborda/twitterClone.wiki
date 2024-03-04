
# Descripción del Proyecto
Twitter Clone es una aplicación web diseñada para permitir a los usuarios compartir mensajes cortos, conocidos como "tweets", con otros usuarios. La aplicación está desarrollada utilizando Java con Spring Boot y utiliza tecnologías como Hibernate, JPA y MySQL para el almacenamiento de datos.

Arquitectura General
Twitter Clone sigue una arquitectura de tres capas, con una capa de presentación, una capa de negocio y una capa de acceso a datos. La comunicación entre estas capas se realiza mediante inyección de dependencias y siguiendo el patrón de diseño Modelo-Vista-Controlador (MVC).
¿Por qué utilizar MVC? Porque es un patrón de diseño de software probado y se sabe que funciona. Con MVC la aplicación se puede desarrollar rápidamente, de forma modular y mantenible. Separar las funciones de la aplicación en modelos, vistas y controladores hace que la aplicación sea muy ligera, además permite la reutilización del código y la facilidad de testing, lo que lo convierte en una elección popular para el desarrollo de servicios REST.

Componentes Principales
Capa de Presentación: Controladores RESTful que manejan las solicitudes HTTP y generan respuestas JSON para la interfaz de usuario.
Capa de Negocio: Servicios que contienen la lógica de negocio de la aplicación, como la creación de usuarios, la publicación de tweets y la gestión de seguidores.
Capa de Acceso a Datos: Repositorios que interactúan con la base de datos MySQL para realizar operaciones de lectura y escritura.
Tecnologías Utilizadas
Java 17
Spring Boot
Hibernate
MySQL
Patrones de Diseño
La aplicación utiliza los siguientes patrones de diseño:

MVC (Modelo-Vista-Controlador): Para separar la lógica de negocio de la presentación y la manipulación de datos.
DTO (Objeto de Transferencia de Datos): Para transferir datos entre las diferentes capas de la aplicación de manera eficiente.
Repositorio: Para encapsular la lógica de acceso a datos y proporcionar una interfaz para interactuar con la base de datos.
Comunicación entre Componentes
Los controladores se comunican con los servicios para manejar las solicitudes HTTP, mientras que los servicios interactúan con los repositorios para acceder a los datos en la base de datos. La comunicación entre los diferentes componentes se realiza a través de inyección de dependencias.

Gestión de Dependencias
Las dependencias entre los diferentes componentes de la aplicación se gestionan mediante inyección de dependencias, utilizando el contenedor de Spring para administrar las instancias de los objetos y resolver las dependencias automáticamente.

Escalabilidad y Rendimiento
La arquitectura de la aplicación está diseñada para ser escalable y garantizar un rendimiento óptimo incluso con un gran volumen de usuarios y tweets. Se utilizan prácticas de desarrollo eficientes y se optimizan las consultas a la base de datos para mejorar el rendimiento.

Seguridad
La seguridad es una preocupación importante en Twitter Clone. Se implementan medidas de seguridad como autenticación de usuarios, autorización de acceso a recursos y protección contra vulnerabilidades de seguridad conocidas.