En este reto se intenta desarrollar una pequeña aplicacion que gestione un catalogo de cursos.
Se mostrará un catálogo de cursos y se dará la posibilidad al usuario de dar de alta cursos.


Para ello se quiere hacer uso de:
Sprint Boot, Mybatis y Jersey para la parte back.
Angular con TypeScript para la parte front.
Como IDE de desarrollo opto por Eclipse y Visual Studio.

En este repositorio está alojado el código del backend.

Entorno de trabajo
Sistema Operativo : Windows 10 PRO
Java:1.8.0.201
Apache Maven 3.6.0
Sprint Boot 2.1.8.RELEASE
MyBatis 2.1.0
Jersey 2.1.8.RELEASE

Empezamos conociendo Spring Boot. Es una solución para el FrameWork de Spring cuyo objetivo es reducir la complijedad del desarrollo. No tanto del desarrollo en si, como de la gestión de la infraestructura(servidor de aplicaciones TOMCAT embebido) y las dependencias de nuestros proyectos. Para ello, desde la página [Start Spring](https://start.spring.io/) podemos arrancar un proyecto sobre Spring Boot facilmente. Elegimos version de Spring Boot, versión de Java, gestión con maven, y dependencias por aplicaciones. En nuestro caso Jersey y Mybatis. Nos genera un zip con la base de nuestro proyecto y el pom con todas las dependecias para los proyectos elegidos.

En nuestro caso montamos el proyecto desempaquetando el zip y llevádolo a Photon.
Desde ahí ya podemos gestionar nuestro proyecto con maven y construirlo o empaquetarlo en un jar : 

mvn clean install

En la carpeta target se creara el jar que luego podremos ejecutar desde la línea de comandos : 

java -jar nombreproyecto-0.0.1-SNAPSHOT.jar

El servidor web quedará, en nuestro caso un Tomcat, visible en localhost:8080.

Tenemos el entorno de trabajo. Empezamos a pensar en el modelo de datos. En nuestro caso, el modelo de datos, constará de dos tablas, una de cursos y una de profesores, en una relación many to one, donde la clave de profesor, será clave foráne en la tabla curos. Estos son los esquemas de las tablas pensadas para el modelo : 

CREATE TABLE PROFESORES (
  ID_PROFESOR INT(11) NOT NULL AUTO_INCREMENT,
  NOMBRE_PROFESOR VARCHAR(150) NOT NULL,
  PRIMARY KEY (ID_PROFESOR)
);

DROP TABLE IF EXISTS CURSOS;
CREATE TABLE CURSOS (
  ID_CURSO int(11) NOT NULL AUTO_INCREMENT,
  NIVEL_CURSO varchar(20) NOT NULL,
  HORAS_CURSO int(3) NOT NULL,
  TITULO_CURSO varchar(200)  NOT NULL,
  ACTIVO_CURSO int(1) NOT NULL,
  ID_PROFESOR int(11) NOT NULL,
  PRIMARY KEY (ID_CURSO),
  CONSTRAINT ID_PROFESOR FOREIGN KEY (ID_PROFESOR) REFERENCES profesores (ID_PROFESOR) ON DELETE CASCADE ON UPDATE CASCADE
);

En nuestra aplicación, vamos a gestionar la persistencia con Mybatis. Su misión será mapear nuestras entidades con las tablas de la BBDD, así como realizar las operaciones SQL necesarias en el mantenimiento de esas tablas.
Expliquemos un poco como se configura y utiliza Mybatis.



CORS
https://chariotsolutions.com/blog/post/angular-2-spring-boot-jwt-cors_part1/

