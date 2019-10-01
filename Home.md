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
Eclipse Photon
git version 2.22.0.windows.1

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
En este caso, en Sprint Boot, no es muy complicado configurarlo. Simplemente hay que traer como dependencia mybatis-spring-boot-starter a nuestro pom.xml de maven, que como habíamos seleccionado MyBatis en el estart de spring, ya tenemos.
Luego tendremos que mapear nuestras entidades con la BBDD. Y para ellos nos generamos unas interfaces anotadas como @Mapper con el siguiente aspecto : 

package com.yuscoru.cursos.model.mybatismappers;

import java.util.List;

import org.apache.ibatis.annotations.Insert;
import org.apache.ibatis.annotations.Mapper;
import org.apache.ibatis.annotations.Select;

import com.yuscoru.cursos.model.entities.CursoEntity;
import com.yuscoru.cursos.model.entities.ProfesorEntity;

import org.apache.ibatis.annotations.Result;
import org.apache.ibatis.annotations.Results;
import org.apache.ibatis.annotations.Param;
import org.apache.ibatis.annotations.One;
import org.apache.ibatis.annotations.Options;

@Mapper
public interface CursoMapper {
	
    @Select("SELECT ID_CURSO, NIVEL_CURSO, HORAS_CURSO, TITULO_CURSO, ACTIVO_CURSO, ID_PROFESOR FROM CURSOS WHERE ID_CURSO = #{id}")
    @Results(value = {
                @Result(property = "id", column = "ID_CURSO"),
                @Result(property = "nivel", column = "NIVEL_CURSO"),
                @Result(property = "horas", column = "HORAS_CURSO"),
                @Result(property = "titulo", column = "TITULO_CURSO"),
                @Result(property = "activo", column = "ACTIVO_CURSO"),
                @Result(property = "idProfesor", column = "ID_PROFESOR"),
                @Result(property = "profesor",  javaType = ProfesorEntity.class, 
                	    column = "ID_PROFESOR",
                	    one=@One(select = "com.yuscoru.cursos.model.mybatismappers.ProfesorMapper.getProfesor"))

            })
    public CursoEntity getCurso(@Param("id") int id);

    @Select("SELECT ID_CURSO, NIVEL_CURSO, HORAS_CURSO, TITULO_CURSO, ACTIVO_CURSO, ID_PROFESOR FROM CURSOS")
    @Results(value = {
                @Result(property = "id", column = "ID_CURSO"),
                @Result(property = "nivel", column = "NIVEL_CURSO"),
                @Result(property = "horas", column = "HORAS_CURSO"),
                @Result(property = "titulo", column = "TITULO_CURSO"),
                @Result(property = "activo", column = "ACTIVO_CURSO"),
                @Result(property = "idProfesor", column = "ID_PROFESOR"),
                @Result(property = "profesor",  javaType = ProfesorEntity.class, 
                	    column = "ID_PROFESOR",
                	    one=@One(select = "com.yuscoru.cursos.model.mybatismappers.ProfesorMapper.getProfesor"))
            })
    public List<CursoEntity> getCursos();
    
    @Insert("INSERT INTO CURSOS(NIVEL_CURSO, HORAS_CURSO, TITULO_CURSO, ACTIVO_CURSO, ID_PROFESOR) VALUES(#{nivel}, #{horas}, #{titulo}, #{activo}, #{idProfesor})")
    @Options(useGeneratedKeys=true, keyProperty="id", keyColumn="ID")
    public int save(CursoEntity nuevoCurso);
}


Este es el mapper para nuestro objeto entidad : 

package com.yuscoru.cursos.model.entities;

import java.io.Serializable;

public class CursoEntity implements Serializable{
	
	/**
	 * 
	 */
	private static final long serialVersionUID = 1L;
	private int id;
	private String nivel;
	private int horas;
	private String titulo;
	private boolean activo;
	private int idProfesor;
	private ProfesorEntity profesor;
	
	public int getId() {
		return id;
	}
	public void setId(int id) {
		this.id = id;
	}
	public String getNivel() {
		return nivel;
	}
	public void setNivel(String nivel) {
		this.nivel = nivel;
	}
	public int getHoras() {
		return horas;
	}
	public void setHoras(int horas) {
		this.horas = horas;
	}
	public String getTitulo() {
		return titulo;
	}
	public void setTitulo(String titulo) {
		this.titulo = titulo;
	}
	
	public boolean isActivo() {
		return activo;
	}
	public void setActivo(boolean activo) {
		this.activo = activo;
	}
	public int getIdProfesor() {
		return idProfesor;
	}
	public void setIdProfesor(int idProfesor) {
		this.idProfesor = idProfesor;
	}
	public ProfesorEntity getProfesor() {
		return profesor;
	}
	public void setProfesor(ProfesorEntity profesor) {
		this.profesor = profesor;
	}

}

Complejidad en la definición de los Mapper, pues será equivalente a la complejidad de nuestro modelo de datos. En este caso no es muy complicado, ya que la relación entre las tablas no es compleja.

Sprint Boot sigue facilitándonos el trabajo, y se encarga de la configuración de acceso a BBDD. Solo tenemos que indicarle en un fichero properties en la carpeta resources los datos de accesoa a BBDD. En nuestro caso y ya que estamos en un entorno de desarrollo, elegimos como BBDD h2Database. La añadimos como dependencia en el pom.xml.
<dependency>
 <groupId>com.h2database</groupId>
 <artifactId>h2</artifactId>
</dependency>

En el fichero propeties como dijimos la conexión a BBDD : 

### Enable H2 Console Access
spring.h2.console.enabled=true
spring.h2.console.path=/h2-console
 
### Define H2 Datasource configurations
spring.datasource.platform=h2
spring.datasource.url=jdbc:h2:mem:app_db;DB_CLOSE_ON_EXIT=FALSE
spring.datasource.username=sa
spring.datasource.password=
spring.datasource.driver-class-name=org.h2.Driver

Y también podemos dejar un fichero schema.sql para que Mybatis nos genere los creates de nuestras tablas en H2 y ya las tengamos cargadas en memoria en el arranque de Sprint Boot y listas para acceder.
Con esto tendríamos nuestra parte del modelo de datos.
Además para la parte de test nos ayudamos de mybatis-spring-boot-starter-test, y anotando nuestra clase de test con @MyBatisTest, obtendremos la configuración automáticamente de todos los componente Sprint y la h2Dabase para poder hacer los test. Haría la configuración de forma similar a como la hace Sprint Boot pero en este caso para los test.

Nos creamos dos interfaces y sus implementaciones en forma de servicios para acceder a los @Mapper. Así, si hay necesidad de cambiar de gestor de acceso a BBDD o incluso de BBDD, tendremos desacoplada la capa de servicios de la capa del modelo.

Esta sería una de las interfaces y su implementacion : 

package com.yuscoru.cursos.services;

import java.util.List;

import com.yuscoru.cursos.model.entities.CursoEntity;

public interface CursosService {
	
	public List<CursoEntity> consultaCatalogoCursos(boolean asc);
	public CursoEntity altaCurso(CursoEntity nuevoCurso);

}
package com.yuscoru.cursos.services.mybatisimpl;

import java.util.Collections;
import java.util.Comparator;
import java.util.List;
import java.util.Optional;
import java.util.stream.Collectors;

import org.springframework.stereotype.Service;

import com.yuscoru.cursos.model.entities.CursoEntity;
import com.yuscoru.cursos.model.mybatismappers.CursoMapper;
import com.yuscoru.cursos.services.CursosService;

@Service
public class CursosServiceMybatisImpl implements CursosService{

	private CursoMapper cursoMapper;
	
	
	public CursosServiceMybatisImpl(CursoMapper cursoMapper) {
		super();
		this.cursoMapper = cursoMapper;
	}

	@Override
	public List<CursoEntity> consultaCatalogoCursos(boolean asc) {
		return Optional.ofNullable(cursoMapper.getCursos())
                .orElseGet(Collections::emptyList)
				.stream()
				.filter(curso -> curso!= null && curso.isActivo())
				.sorted(elegirOrden(asc))
				.collect(Collectors.toList());
	}

	private Comparator<CursoEntity> elegirOrden(boolean asc) {
		return asc?Comparator.comparing(CursoEntity::getTitulo):Comparator.comparing(CursoEntity::getTitulo).reversed();
	}

	@Override
	public CursoEntity altaCurso(CursoEntity nuevoCurso) {
		cursoMapper.save(nuevoCurso);
		return nuevoCurso;
	}

}

Los test de los servicios los hacemos con Mockito. De esta forma moqueamos los mapper del modelo de datos. Aunque podríamos habernos planteado hacer directamente test de integración ayudándonos de SpringBootTest y aprovechando que tenemos el servidor embebido y la BBDD en memoria. Puede que hubiese sido la mejor opción.

Finalmente pasamos a la definición de nuestros EndPoints. En nuestro caso definiremos nuestra API REST(Representational State Transfer) sobre Jersey, que es una implementación de JAX RS y nos proporcionará el soporte Java para la creación de nuestros servicios web. Nuestros servicios por lo tanto estarán basados en el protocolo HTTP y concretamente en los métodos GET y POST. GET para los endpoints de acceso a Cursos y Profesores, y POST para el alta de los cursos.
Esta es la definición de uno de nuestros endpoints :

package com.yuscoru.cursos.endpoints;

import javax.ws.rs.Consumes;
import javax.ws.rs.DefaultValue;
import javax.ws.rs.GET;
import javax.ws.rs.POST;
import javax.ws.rs.Path;
import javax.ws.rs.Produces;
import javax.ws.rs.QueryParam;
import javax.ws.rs.core.MediaType;
import javax.ws.rs.core.Response;

import org.springframework.stereotype.Component;

import com.yuscoru.cursos.model.entities.CursoEntity;
import com.yuscoru.cursos.services.CursosService;

@Component
@Path("/rest/api/v1/cursos")
public class GestorCursosEndPoint {

	private CursosService cursosServicio;
	
    public GestorCursosEndPoint(CursosService cursosServicio) {
		super();
		this.cursosServicio = cursosServicio;
	}

	@POST
	@Path("/curso")
	@Produces(MediaType.APPLICATION_JSON)
	@Consumes(MediaType.APPLICATION_JSON)
	public Response altaCurso(CursoEntity curso) {
		if(requestValida(curso)) {
			return Response.ok().entity(cursosServicio.altaCurso(curso)).build();
		}else {
			return Response.status(400).build();
		}
    }

	private boolean requestValida(CursoEntity curso) {
		if(curso.getHoras()<=0
			|| curso.getIdProfesor()<=0
			|| "".equals(curso.getNivel())
			|| "".equals(curso.getTitulo())){
			
			return false;
		}
		return true;
	}

	@GET
	@Produces(MediaType.APPLICATION_JSON)
	public Response consultaCursos(
			@DefaultValue("true") @QueryParam("ascendente") boolean ascendente
			) {
		return Response.ok().entity(cursosServicio.consultaCatalogoCursos(ascendente)).build();
    }
}

Importante aquí, la configuración de nuestros servicios en el contenedor de Servlets. Lo haremos puramente con una clase de configuracion que extiende de ResourceConfig.

package com.yuscoru.cursos.configuration;

import org.glassfish.jersey.server.ResourceConfig;
import org.springframework.context.annotation.Configuration;

import com.yuscoru.cursos.endpoints.GestorCursosEndPoint;
import com.yuscoru.cursos.endpoints.GestorProfesoresEndPoint;

@Configuration
public class JerseyConfig  extends ResourceConfig{
	   public JerseyConfig() {
	        register(GestorCursosEndPoint.class);
	        register(GestorProfesoresEndPoint.class);
	    }

}

Hasta aquí la experiencia de la parte back del proyecto. Comentar que durante el proceso de desarrollo se ha utilizado el pluigin SonarLint para la resvisión de la calidad del código. 
El desarrollo se ha hecho basado en TDD. Se ha utilzado también coverage para ver la cobertura de los Test.

En esta parte del desarrollo, la mayor dificultad con la que me encontré, fue con el problema de visibilidad entre angular y la API REST. Aunque había hecho los test de integración sobre los rest y además había probado desde POSTMAN, cuando empecé a atacar desde el servidor de angular, a la API, no obtenía respuesta. Al final con la herramienta de desarroladores de Chrome, logré ver en la consola un error. No se si hacía directamente referencia a CORS.
Pues bien ese era el problema. Cross-origin resource sharing. Los navegadores impiden el salto entre dominios diferentes, a no ser que hay autorizacion, es este caso de nuestra API REST. Para ello, hay que hacer otra clase de configuracion para Sprint Boot. Con ella se filtran las peticiones, para dejar una cabecera HTTP que le diga al navegador que se acepta el CORS. Esta es la clase 

package com.yuscoru.cursos.configuration;
import org.springframework.context.annotation.Bean;
import org.springframework.context.annotation.Configuration;
import org.springframework.web.cors.CorsConfiguration;
import org.springframework.web.cors.UrlBasedCorsConfigurationSource;
import org.springframework.web.filter.CorsFilter;
@Configuration
public class RestCrossOriginResourceSharing {
	   @Bean
	    public CorsFilter corsFilter() {
	        UrlBasedCorsConfigurationSource source = new UrlBasedCorsConfigurationSource();
	        CorsConfiguration config = new CorsConfiguration();
	        config.setAllowCredentials(true);
	        config.addAllowedOrigin("*");
	        config.addAllowedHeader("*");
	        config.addAllowedMethod("OPTIONS");
	        config.addAllowedMethod("GET");
	        config.addAllowedMethod("POST");
	        config.addAllowedMethod("PUT");
	        config.addAllowedMethod("DELETE");
	        source.registerCorsConfiguration("/**", config);
	        return new CorsFilter(source);
	    }
}

[Y esta la publicación que me dio luz](https://chariotsolutions.com/blog/post/angular-2-spring-boot-jwt-cors_part1/)