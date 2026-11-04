# 4. Dos proyectos paso a paso

Dos APIs REST **completas**, desde cero hasta el `.jar`, con **CRUD entero, paginación, ordenación y criterios de búsqueda**.

| | Proyecto | Entidades | Relaciones | Lo que añade |
|:-:|---|:-:|---|---|
| **A** | [Funkos](#proyecto-a-funkos) | 2 | **Una 1:N**: categoría → funkos | Las capas con JPA, paginación, ordenación y tres filtros |
| **B** | [Discos](#proyecto-b-discos) | 3 | **Dos 1:N**: artista → discos, sello → discos | Dos relaciones a la vez, `@EntityGraph` doble y cuatro filtros |

**Los dos se arrancan con H2 en fichero y con PostgreSQL**, sin cambiar una línea de Java.

!!! info "Cómo se trabaja"
    No se lee: **se teclea**. Cada paso deja el proyecto arrancando, y acaba diciendo qué comprobar.

    `git commit` al final de cada paso, que es la única forma de volver atrás cuando el paso 9 rompe algo del paso 4.

---

# Proyecto A · Funkos

Una API de funkos agrupados por categoría.

```
GET    /api/v1/funkos?page=0&size=20&sort=precio,desc&categoria=anime&nombre=go&precioMax=25
GET    /api/v1/funkos/{id}
POST   /api/v1/funkos
PUT    /api/v1/funkos/{id}
PATCH  /api/v1/funkos/{id}
DELETE /api/v1/funkos/{id}     ← borrado lógico

GET    /api/v1/categorias?page=0&size=20&sort=nombre,asc
GET    /api/v1/categorias/{id}
POST   /api/v1/categorias
DELETE /api/v1/categorias/{id}
```

| Paso | Qué se hace |
|:-:|---|
| **1** | Crear el proyecto y los paquetes |
| **2** | La configuración: H2 y PostgreSQL |
| **3** | **Las entidades y la relación 1:N** |
| **4** | Los datos de prueba |
| **5** | **Los repositorios** |
| **6** | Los DTOs |
| **7** | Los mapeadores |
| **8** | Las excepciones y el manejador de errores |
| **9** | **El servicio: el CRUD completo** |
| **10** | El controlador |
| **11** | **Paginación, ordenación y criterios** |
| **12** | Probarlo todo |
| **13** | Con PostgreSQL, y el `.jar` |

---

## Paso 1 · Crear el proyecto y los paquetes

```bash
curl https://start.spring.io/starter.zip \
  -d dependencies=web,validation,data-jpa,h2,postgresql,devtools \
  -d type=maven-project \
  -d javaVersion=25 \
  -d bootVersion=3.5.6 \
  -d groupId=es.iesx \
  -d artifactId=funkos-api \
  -d packageName=es.iesx.funkos \
  -d name=funkos-api \
  -o funkos-api.zip

unzip funkos-api.zip -d funkos-api && cd funkos-api
./mvnw spring-boot:run
```

**Los paquetes, por capas y por recurso:**

```
src/main/java/es/iesx/funkos/
├── FunkosApiApplication.java
├── common/
│   └── GlobalExceptionHandler.java
├── categorias/
│   ├── controllers/   dto/   exceptions/
│   ├── mappers/       models/
│   ├── repositories/  services/
└── funkos/
    ├── controllers/   dto/   exceptions/
    ├── mappers/       models/
    ├── repositories/  services/
```

!!! success "Comprueba el paso 1"
    `./mvnw spring-boot:run` arranca y en el log aparece `Tomcat started on port 8080`.

---

## Paso 2 · La configuración

```properties title="src/main/resources/application.properties"
spring.application.name=funkos-api

server.port=${PORT:8080}
api.path=/api
api.version=v1

### El perfil por defecto
spring.profiles.active=${SPRING_PROFILES_ACTIVE:dev}

### Lo IMPORTANTE de este fichero
spring.jpa.open-in-view=false

### Errores legibles mientras desarrollamos
server.error.include-message=always
server.error.include-binding-errors=always
server.error.include-stacktrace=never

logging.level.es.iesx=DEBUG
```

=== "dev · H2 en fichero"

    ```properties title="application-dev.properties"
    spring.datasource.url=jdbc:h2:file:./datos/funkos;AUTO_SERVER=TRUE
    spring.datasource.username=sa
    spring.datasource.password=

    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql=true
    spring.jpa.properties.hibernate.format_sql=true

    spring.jpa.defer-datasource-initialization=true
    spring.sql.init.mode=always
    spring.sql.init.data-locations=classpath:data.sql

    spring.h2.console.enabled=true
    spring.h2.console.path=/h2-console
    ```

=== "postgres"

    ```properties title="application-postgres.properties"
    spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/funkos}
    spring.datasource.username=${DB_USER:dwes}
    spring.datasource.password=${DB_PASSWORD:dwes2026}

    spring.jpa.hibernate.ddl-auto=update
    spring.jpa.show-sql=true
    spring.jpa.properties.hibernate.format_sql=true

    spring.jpa.defer-datasource-initialization=true
    spring.sql.init.mode=always
    spring.sql.init.data-locations=classpath:data-postgres.sql

    spring.h2.console.enabled=false
    ```

=== "prod"

    ```properties title="application-prod.properties"
    spring.datasource.url=${DB_URL}
    spring.datasource.username=${DB_USER}
    spring.datasource.password=${DB_PASSWORD}

    spring.jpa.hibernate.ddl-auto=validate
    spring.jpa.show-sql=false
    spring.sql.init.mode=never
    spring.h2.console.enabled=false

    logging.level.root=WARN
    server.error.include-message=never
    ```

```yaml title="compose.yaml — para la parte de PostgreSQL"
services:
  postgres:
    image: postgres:17-alpine
    container_name: funkos-postgres
    environment:
      POSTGRES_DB: funkos
      POSTGRES_USER: dwes
      POSTGRES_PASSWORD: dwes2026
    ports:
      - "5432:5432"
    volumes:
      - postgres-datos:/var/lib/postgresql/data
    healthcheck:
      test: ["CMD-SHELL", "pg_isready -U dwes -d funkos"]
      interval: 5s
      retries: 5

volumes:
  postgres-datos:
```

!!! danger "Las cuatro líneas que más duelen si faltan"
    | Línea | Si no está |
    |---|---|
    | `spring.jpa.open-in-view=false` | Los errores de carga perezosa **se esconden** hasta producción |
    | `defer-datasource-initialization=true` | `data.sql` se ejecuta antes de crear las tablas: `Table "FUNKOS" not found` |
    | `ddl-auto=update` en `dev` | Con `create-drop`, los datos **se borran en cada reinicio** |
    | `ddl-auto=validate` en `prod` | Hibernate puede cambiar el esquema de producción sin avisar |

!!! success "Comprueba el paso 2"
    Arranca y abre `http://localhost:8080/h2-console` con la URL `jdbc:h2:file:./datos/funkos`. Todavía no hay tablas: eso es correcto.

---

## Paso 3 · Las entidades y la relación 1:N

**Una categoría tiene muchos funkos. La clave ajena vive en `funkos`.**

```mermaid
erDiagram
    CATEGORIAS ||--o{ FUNKOS : "agrupa"

    CATEGORIAS {
        bigint id PK
        varchar_50 nombre "UNIQUE"
    }

    FUNKOS {
        bigint id PK
        varchar_100 nombre "UNIQUE"
        decimal precio
        int cantidad
        bigint categoria_id FK
        boolean is_deleted
        timestamp created_at
        timestamp updated_at
    }
```

```java title="categorias/models/Categoria.java"
package es.iesx.funkos.categorias.models;

import jakarta.persistence.*;

@Entity
@Table(name = "categorias")
public class Categoria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 50)
    private String nombre;

    /** JPA lo necesita. protected para que no se use desde fuera. */
    protected Categoria() {}

    /** El que usa tu codigo. */
    public Categoria(String nombre) {
        this.nombre = nombre;
    }

    public Long getId()     { return id; }
    public String getNombre() { return nombre; }

    public void setNombre(String nombre) { this.nombre = nombre; }
}
```

```java title="funkos/models/Funko.java"
package es.iesx.funkos.funkos.models;

import es.iesx.funkos.categorias.models.Categoria;
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "funkos", indexes = {
        @Index(name = "idx_funko_nombre",  columnList = "nombre"),
        @Index(name = "idx_funko_deleted", columnList = "is_deleted")
})
public class Funko {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 100)
    private String nombre;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal precio;

    @Column(nullable = false)
    private Integer cantidad;

    /** LA RELACION. El lado dueño: aqui esta la clave ajena. */
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "categoria_id", nullable = false,
                foreignKey = @ForeignKey(name = "fk_funko_categoria"))
    private Categoria categoria;

    @Column(name = "is_deleted", nullable = false)
    private boolean deleted = false;

    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "updated_at")
    private LocalDateTime updatedAt = LocalDateTime.now();

    protected Funko() {}

    public Funko(String nombre, BigDecimal precio, Integer cantidad, Categoria categoria) {
        this.nombre = nombre;
        this.precio = precio;
        this.cantidad = cantidad;
        this.categoria = categoria;
    }

    /** Hibernate lo llama justo antes de cada UPDATE. */
    @PreUpdate
    void alActualizar() { this.updatedAt = LocalDateTime.now(); }

    public Long getId()                 { return id; }
    public String getNombre()           { return nombre; }
    public BigDecimal getPrecio()       { return precio; }
    public Integer getCantidad()        { return cantidad; }
    public Categoria getCategoria()     { return categoria; }
    public boolean isDeleted()          { return deleted; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }

    public void setNombre(String nombre)          { this.nombre = nombre; }
    public void setPrecio(BigDecimal precio)      { this.precio = precio; }
    public void setCantidad(Integer cantidad)     { this.cantidad = cantidad; }
    public void setCategoria(Categoria categoria) { this.categoria = categoria; }
    public void setDeleted(boolean borrado)       { this.deleted = borrado; }
}
```

!!! success "Las cuatro decisiones de la relación"
    **1 · `@ManyToOne` en `Funko`, no `@OneToMany` en `Categoria`.** La columna `categoria_id` está en la tabla de los muchos, y la entidad refleja la tabla.

    **2 · `fetch = LAZY`.** El valor por defecto de `@ManyToOne` es `EAGER`: listar 20 funkos traería 20 categorías aunque nadie las mire.

    **3 · `optional = false` y `nullable = false`.** Un funko siempre tiene categoría.

    **4 · Sin `@OneToMany` en `Categoria`.** No hace falta: para contar los funkos de una categoría se pregunta al repositorio de funkos. Menos código y ningún ciclo al serializar.

!!! danger "Dos constructores, y ningún builder"
    | | Para qué |
    |---|---|
    | `protected Funko() {}` | **Lo necesita Hibernate**, que construye por reflexión |
    | `Funko(nombre, precio, cantidad, categoria)` | **El que usa tu código**: solo los campos que decide el cliente |

    El `id` lo pone la base de datos, las fechas se inicializan en la declaración y `deleted` arranca en `false`. **Y por esto una entidad no puede ser un `record`**: un `record` es `final` y sus campos inmutables.

!!! warning "`equals` y `hashCode`: NO los generes con el IDE"
    El que genera IntelliJ compara todos los campos. Antes de guardar el `id` es `null`, después no, el `hashCode` cambia, y si la entidad está en un `HashSet` **se pierde dentro**.

!!! success "Comprueba el paso 3"
    ```bash
    ./mvnw spring-boot:run
    ```

    En el log tienen que salir los `create table`. Y en la consola de H2:

    ```sql
    SHOW TABLES;                 -- CATEGORIAS y FUNKOS
    ```

---

## Paso 4 · Los datos de prueba

```sql title="src/main/resources/data.sql — H2"
MERGE INTO categorias (id, nombre) KEY(id) VALUES
  (1, 'DISNEY'), (2, 'MARVEL'), (3, 'ANIME'), (4, 'OTROS');

MERGE INTO funkos (id, nombre, precio, cantidad, categoria_id,
                   is_deleted, created_at, updated_at) KEY(id) VALUES
  (1, 'Mickey Mouse', 15.99, 10, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (2, 'Stitch',       17.00,  8, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (3, 'Spider-Man',   19.99,  5, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (4, 'Iron Man',     21.50,  2, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (5, 'Goku',         22.50,  3, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (6, 'Naruto',       18.75,  0, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP);

ALTER TABLE categorias ALTER COLUMN id RESTART WITH 5;
ALTER TABLE funkos     ALTER COLUMN id RESTART WITH 7;
```

```sql title="src/main/resources/data-postgres.sql — PostgreSQL"
INSERT INTO categorias (id, nombre) VALUES
  (1, 'DISNEY'), (2, 'MARVEL'), (3, 'ANIME'), (4, 'OTROS')
ON CONFLICT (id) DO NOTHING;

INSERT INTO funkos (id, nombre, precio, cantidad, categoria_id,
                    is_deleted, created_at, updated_at) VALUES
  (1, 'Mickey Mouse', 15.99, 10, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (2, 'Stitch',       17.00,  8, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (3, 'Spider-Man',   19.99,  5, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (4, 'Iron Man',     21.50,  2, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (5, 'Goku',         22.50,  3, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (6, 'Naruto',       18.75,  0, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP)
ON CONFLICT (id) DO NOTHING;

-- Dejar la secuencia donde toca, o el primer POST choca
SELECT setval('categorias_id_seq', (SELECT COALESCE(MAX(id), 0) + 1 FROM categorias), false);
SELECT setval('funkos_id_seq',     (SELECT COALESCE(MAX(id), 0) + 1 FROM funkos),     false);
```

!!! danger "Por qué `MERGE` y `RESTART WITH`"
    Con H2 en fichero, `data.sql` se ejecuta **en cada arranque**. Con `INSERT` normal, el segundo arranque falla por clave duplicada; con `MERGE … KEY(id)`, actualiza en vez de insertar.

    Y los ids 1 a 6 están ocupados: sin el `RESTART WITH 7`, el primer `POST` intenta usar el id 1 y choca. En PostgreSQL ese papel lo hace `setval`.

!!! success "Comprueba el paso 4"
    Arranca **dos veces seguidas** sin error, y en la consola de H2:

    ```sql
    SELECT f.nombre, c.nombre AS categoria
      FROM funkos f JOIN categorias c ON c.id = f.categoria_id;
    ```

---

## Paso 5 · Los repositorios

**Aquí no se escribe ni una línea de SQL.**

```java title="categorias/repositories/CategoriasRepository.java"
package es.iesx.funkos.categorias.repositories;

import es.iesx.funkos.categorias.models.Categoria;
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Optional;

public interface CategoriasRepository extends JpaRepository<Categoria, Long> {

    Optional<Categoria> findByNombreIgnoreCase(String nombre);

    boolean existsByNombreIgnoreCase(String nombre);
}
```

```java title="funkos/repositories/FunkosRepository.java"
package es.iesx.funkos.funkos.repositories;

import es.iesx.funkos.funkos.models.Funko;
import org.springframework.data.domain.*;
import org.springframework.data.jpa.repository.*;
import org.springframework.data.repository.query.Param;

import java.util.Optional;

public interface FunkosRepository
        extends JpaRepository<Funko, Long>,
                JpaSpecificationExecutor<Funko> {          // ← para los filtros del paso 11

    // ── derivadas del nombre: sin cuerpo ──────────────────────────────
    Optional<Funko> findByIdAndDeletedFalse(Long id);

    boolean existsByNombreIgnoreCaseAndDeletedFalse(String nombre);

    long countByCategoriaIdAndDeletedFalse(Long categoriaId);

    /** Listado paginado, trayendo la categoria en la MISMA consulta. */
    @EntityGraph(attributePaths = {"categoria"})
    Page<Funko> findByDeletedFalse(Pageable pageable);

    // ── borrado logico ────────────────────────────────────────────────
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
           UPDATE Funko f
              SET f.deleted = true, f.updatedAt = CURRENT_TIMESTAMP
            WHERE f.id = :id AND f.deleted = false
           """)
    int borradoLogico(@Param("id") Long id);
}
```

!!! success "Qué hace cada cosa"
    | | |
    |---|---|
    | `extends JpaRepository<Funko, Long>` | Trae `findAll`, `findById`, `save`, `deleteById`, `count`… gratis |
    | `extends JpaSpecificationExecutor<Funko>` | Añade `findAll(spec, pageable)` para los filtros del paso 11 |
    | `findByIdAndDeletedFalse` | **Derivada del nombre**: Spring escribe el SQL leyendo el método |
    | `@EntityGraph(attributePaths = {"categoria"})` | Trae la categoría en la misma consulta: **sin esto hay N+1** |
    | `@Modifying` + `@Query` | Para un `UPDATE` masivo. Necesita `@Transactional` en quien lo llame |

!!! danger "Un nombre mal escrito impide ARRANCAR"
    ```
    PropertyReferenceException: No property 'categoría' found for type 'Funko'
    ```

    Es la mejor propiedad de Spring Data: el error sale **en tu pantalla**, no en producción.

!!! warning "El sufijo `AndDeletedFalse` está en TODOS los métodos, y es deliberado"
    Con borrado lógico, olvidarlo en una sola consulta hace que los borrados reaparezcan **sin ningún error**. Si el sufijo está siempre, un método que no lo lleve se ve a simple vista.

!!! success "Comprueba el paso 5"
    Arranca. Si la aplicación levanta, los nombres de los métodos son correctos: Spring los valida al construir los repositorios.

---

## Paso 6 · Los DTOs

```java title="funkos/dto/FunkoResponse.java"
package es.iesx.funkos.funkos.dto;

import java.math.BigDecimal;
import java.time.LocalDateTime;

/** Lo que SALE. Lleva el NOMBRE de la categoria, no su id. */
public record FunkoResponse(
        Long id,
        String nombre,
        BigDecimal precio,
        Integer cantidad,
        String categoria,
        LocalDateTime createdAt,
        LocalDateTime updatedAt
) {}
```

```java title="funkos/dto/FunkoCreateRequest.java"
package es.iesx.funkos.funkos.dto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

/** Entra en POST y PUT: todos los campos obligatorios. */
public record FunkoCreateRequest(

        @NotBlank(message = "El nombre es obligatorio")
        @Size(max = 100, message = "El nombre no puede pasar de 100 caracteres")
        String nombre,

        @NotNull(message = "El precio es obligatorio")
        @DecimalMin(value = "0.0", inclusive = false, message = "El precio tiene que ser mayor que 0")
        @Digits(integer = 8, fraction = 2)
        BigDecimal precio,

        @NotNull(message = "La cantidad es obligatoria")
        @PositiveOrZero(message = "La cantidad no puede ser negativa")
        Integer cantidad,

        @NotBlank(message = "La categoría es obligatoria")
        String categoria
) {}
```

```java title="funkos/dto/FunkoUpdateRequest.java"
package es.iesx.funkos.funkos.dto;

import jakarta.validation.constraints.*;
import java.math.BigDecimal;

/** Entra en PATCH: todo opcional, solo reglas de formato. */
public record FunkoUpdateRequest(
        @Size(max = 100) String nombre,
        @DecimalMin(value = "0.0", inclusive = false) BigDecimal precio,
        @PositiveOrZero Integer cantidad,
        String categoria
) {}
```

```java title="categorias/dto/"
public record CategoriaResponse(Long id, String nombre, long numeroDeFunkos) {}

public record CategoriaCreateRequest(
        @NotBlank @Size(max = 50) String nombre
) {}
```

!!! success "Por qué tres DTOs y no uno"
    | | Qué lleva | Por qué |
    |---|---|---|
    | `Response` | `id`, fechas y el **nombre** de la categoría | Es lo que el cliente necesita ver |
    | `CreateRequest` | **Sin `id` ni fechas**, todo obligatorio | Si llevara `id`, un cliente podría sobrescribir otro registro |
    | `UpdateRequest` | Todo opcional | En un PATCH, «no enviado» significa «no lo cambies» |

    **Y la categoría entra y sale por su nombre**, no por su id: el cliente manda `"ANIME"`, no un `3` que no significa nada.

---

## Paso 7 · Los mapeadores

```java title="funkos/mappers/FunkoMapper.java"
package es.iesx.funkos.funkos.mappers;

import es.iesx.funkos.categorias.models.Categoria;
import es.iesx.funkos.funkos.dto.*;
import es.iesx.funkos.funkos.models.Funko;
import org.springframework.stereotype.Component;

import java.util.List;

@Component
public class FunkoMapper {

    /** Entidad -> DTO. Toca getCategoria(): se llama DENTRO de la transaccion. */
    public FunkoResponse toResponse(Funko f) {
        return new FunkoResponse(
                f.getId(), f.getNombre(), f.getPrecio(), f.getCantidad(),
                f.getCategoria().getNombre(),
                f.getCreatedAt(), f.getUpdatedAt());
    }

    public List<FunkoResponse> toResponse(List<Funko> funkos) {
        return funkos.stream().map(this::toResponse).toList();
    }

    /** POST: entidad nueva. El servicio ya ha resuelto la categoria. */
    public Funko toModel(FunkoCreateRequest r, Categoria categoria) {
        return new Funko(r.nombre().trim(), r.precio(), r.cantidad(), categoria);
    }

    /** PUT: reemplaza TODOS los campos editables. */
    public void reemplazar(Funko funko, FunkoCreateRequest r, Categoria categoria) {
        funko.setNombre(r.nombre().trim());
        funko.setPrecio(r.precio());
        funko.setCantidad(r.cantidad());
        funko.setCategoria(categoria);
    }

    /** PATCH: solo lo que llega distinto de null. */
    public void parchear(Funko funko, FunkoUpdateRequest r, Categoria categoria) {
        if (r.nombre()   != null) funko.setNombre(r.nombre().trim());
        if (r.precio()   != null) funko.setPrecio(r.precio());
        if (r.cantidad() != null) funko.setCantidad(r.cantidad());
        if (categoria    != null) funko.setCategoria(categoria);
    }
}
```

```java title="categorias/mappers/CategoriaMapper.java"
@Component
public class CategoriaMapper {

    public CategoriaResponse toResponse(Categoria c, long numeroDeFunkos) {
        return new CategoriaResponse(c.getId(), c.getNombre(), numeroDeFunkos);
    }

    public Categoria toModel(CategoriaCreateRequest r) {
        return new Categoria(r.nombre().trim().toUpperCase());
    }
}
```

!!! danger "La diferencia grande con la UT4"
    | | UT4 (`record`) | UT5 (`@Entity`) |
    |---|---|---|
    | Modificar | **Crear otro objeto** y guardarlo | **`setters` sobre el que ya está** |
    | `reemplazar` / `parchear` | Devolvían un `Funko` nuevo | **No devuelven nada** (`void`) |
    | Guardar el cambio | `repositorio.update(nuevo)` | **Nada**: Hibernate lo detecta |

    Dentro de una transacción las entidades están **gestionadas**: Hibernate compara el estado al confirmar y lanza el `UPDATE` solo.

!!! warning "El `getCategoria().getNombre()` del `toResponse`"
    Esa línea **toca la relación perezosa**, así que el mapeador se llama **desde el servicio**, que está dentro de la transacción. Nunca desde el controlador: ahí la sesión ya está cerrada y salta `LazyInitializationException`.

---

## Paso 8 · Las excepciones y el manejador de errores

```java title="funkos/exceptions/"
@ResponseStatus(HttpStatus.NOT_FOUND)
public class FunkoNotFoundException extends RuntimeException {
    public FunkoNotFoundException(Long id) {
        super("No se ha encontrado el funko con id: " + id);
    }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class FunkoConflictException extends RuntimeException {
    public FunkoConflictException(String mensaje) { super(mensaje); }
}

@ResponseStatus(HttpStatus.BAD_REQUEST)
public class FunkoBadRequestException extends RuntimeException {
    public FunkoBadRequestException(String mensaje) { super(mensaje); }
}
```

```java title="categorias/exceptions/"
@ResponseStatus(HttpStatus.NOT_FOUND)
public class CategoriaNotFoundException extends RuntimeException {
    public CategoriaNotFoundException(Long id) {
        super("No se ha encontrado la categoría con id: " + id);
    }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class CategoriaConflictException extends RuntimeException {
    public CategoriaConflictException(String mensaje) { super(mensaje); }
}
```

```java title="common/GlobalExceptionHandler.java"
package es.iesx.funkos.common;

import org.springframework.dao.DataIntegrityViolationException;
import org.springframework.data.mapping.PropertyReferenceException;
import org.springframework.http.HttpStatus;
import org.springframework.http.converter.HttpMessageNotReadableException;
import org.springframework.web.bind.MethodArgumentNotValidException;
import org.springframework.web.bind.annotation.*;
import org.springframework.web.method.annotation.MethodArgumentTypeMismatchException;

import java.util.LinkedHashMap;
import java.util.Map;

@RestControllerAdvice
public class GlobalExceptionHandler {

    /** 400 con los errores campo a campo. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Map<String, Object> validacion(MethodArgumentNotValidException ex) {
        Map<String, String> campos = new LinkedHashMap<>();
        for (var error : ex.getBindingResult().getFieldErrors()) {
            campos.put(error.getField(), error.getDefaultMessage());
        }
        return Map.of("status", 400, "error", "Datos de entrada inválidos", "campos", campos);
    }

    /** 400 cuando el JSON no se puede ni leer. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public Map<String, Object> jsonIlegible() {
        return Map.of("status", 400, "error", "El cuerpo no es un JSON válido");
    }

    /** 400 cuando /funkos/abc intenta convertirse en Long. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public Map<String, Object> tipoMalo(MethodArgumentTypeMismatchException ex) {
        return Map.of("status", 400,
                "error", "El parámetro '%s' no tiene el tipo esperado".formatted(ex.getName()));
    }

    /** 400 cuando ?sort= pide un campo que no existe. SIN ESTO, es un 500. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(PropertyReferenceException.class)
    public Map<String, Object> ordenacionMala(PropertyReferenceException ex) {
        return Map.of("status", 400,
                "error", "No se puede ordenar por '%s': ese campo no existe"
                        .formatted(ex.getPropertyName()));
    }

    /** 409 cuando salta una restriccion de la tabla: UNIQUE, CHECK, FK. */
    @ResponseStatus(HttpStatus.CONFLICT)
    @ExceptionHandler(DataIntegrityViolationException.class)
    public Map<String, Object> integridad() {
        return Map.of("status", 409,
                "error", "La operación viola una restricción de la base de datos");
    }
}
```

!!! success "Tus excepciones NO van aquí"
    `FunkoNotFoundException` y las demás llevan su `@ResponseStatus` en la propia clase: **Spring las traduce solas**.

    En esta clase solo van los errores de **hablar HTTP**, que son los que no puedes anotar porque no son tus clases.

---

## Paso 9 · El servicio: el CRUD completo

```java title="funkos/services/FunkosService.java"
package es.iesx.funkos.funkos.services;

import es.iesx.funkos.funkos.dto.*;
import org.springframework.data.domain.*;

public interface FunkosService {
    Page<FunkoResponse> findAll(Pageable pageable);
    FunkoResponse findById(Long id);
    FunkoResponse save(FunkoCreateRequest request);
    FunkoResponse replace(Long id, FunkoCreateRequest request);
    FunkoResponse update(Long id, FunkoUpdateRequest request);
    void deleteById(Long id);
}
```

```java title="funkos/services/FunkosServiceImpl.java"
package es.iesx.funkos.funkos.services;

import es.iesx.funkos.categorias.models.Categoria;
import es.iesx.funkos.categorias.repositories.CategoriasRepository;
import es.iesx.funkos.funkos.dto.*;
import es.iesx.funkos.funkos.exceptions.*;
import es.iesx.funkos.funkos.mappers.FunkoMapper;
import es.iesx.funkos.funkos.repositories.FunkosRepository;
import org.slf4j.Logger;
import org.slf4j.LoggerFactory;
import org.springframework.data.domain.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

@Service
public class FunkosServiceImpl implements FunkosService {

    private static final Logger log = LoggerFactory.getLogger(FunkosServiceImpl.class);

    private final FunkosRepository repositorio;
    private final CategoriasRepository categoriasRepository;
    private final FunkoMapper mapper;

    public FunkosServiceImpl(FunkosRepository repositorio,
                             CategoriasRepository categoriasRepository,
                             FunkoMapper mapper) {
        this.repositorio = repositorio;
        this.categoriasRepository = categoriasRepository;
        this.mapper = mapper;
    }

    // ─────────────────────────── LECTURAS ───────────────────────────

    @Override
    @Transactional(readOnly = true)
    public Page<FunkoResponse> findAll(Pageable pageable) {
        return repositorio.findByDeletedFalse(pageable)
                .map(mapper::toResponse);          // Page.map: sigue siendo un Page
    }

    @Override
    @Transactional(readOnly = true)
    public FunkoResponse findById(Long id) {
        var funko = repositorio.findByIdAndDeletedFalse(id)
                .orElseThrow(() -> new FunkoNotFoundException(id));

        return mapper.toResponse(funko);
    }

    // ─────────────────────────── ESCRITURAS ─────────────────────────

    /** POST */
    @Override
    @Transactional
    public FunkoResponse save(FunkoCreateRequest request) {

        // R2 · el nombre no puede repetirse
        if (repositorio.existsByNombreIgnoreCaseAndDeletedFalse(request.nombre())) {
            throw new FunkoConflictException("Ya existe un funko llamado " + request.nombre());
        }

        // R3 · la categoria tiene que existir
        var categoria = buscarCategoria(request.categoria());

        var guardado = repositorio.save(mapper.toModel(request, categoria));

        log.info("Funko creado: {} ({})", guardado.getNombre(), guardado.getId());
        return mapper.toResponse(guardado);
    }

    /** PUT: reemplaza todos los campos */
    @Override
    @Transactional
    public FunkoResponse replace(Long id, FunkoCreateRequest request) {

        var funko = repositorio.findByIdAndDeletedFalse(id)
                .orElseThrow(() -> new FunkoNotFoundException(id));

        // el nombre solo choca si es el de OTRO funko
        if (!funko.getNombre().equalsIgnoreCase(request.nombre())
                && repositorio.existsByNombreIgnoreCaseAndDeletedFalse(request.nombre())) {
            throw new FunkoConflictException("Ya existe un funko llamado " + request.nombre());
        }

        mapper.reemplazar(funko, request, buscarCategoria(request.categoria()));

        return mapper.toResponse(funko);           // sin save(): dirty checking
    }

    /** PATCH: solo lo que llega */
    @Override
    @Transactional
    public FunkoResponse update(Long id, FunkoUpdateRequest request) {

        var funko = repositorio.findByIdAndDeletedFalse(id)
                .orElseThrow(() -> new FunkoNotFoundException(id));

        if (request.nombre() != null
                && !funko.getNombre().equalsIgnoreCase(request.nombre())
                && repositorio.existsByNombreIgnoreCaseAndDeletedFalse(request.nombre())) {
            throw new FunkoConflictException("Ya existe un funko llamado " + request.nombre());
        }

        var categoria = request.categoria() == null ? null : buscarCategoria(request.categoria());
        mapper.parchear(funko, request, categoria);

        return mapper.toResponse(funko);
    }

    /** DELETE: borrado LOGICO */
    @Override
    @Transactional
    public void deleteById(Long id) {

        var funko = repositorio.findByIdAndDeletedFalse(id)
                .orElseThrow(() -> new FunkoNotFoundException(id));

        repositorio.borradoLogico(funko.getId());
        log.info("Funko borrado (lógico): {}", id);
    }

    // ─────────────────────────── AUXILIAR ───────────────────────────

    /** Busca la categoria por NOMBRE, o lanza 400. */
    private Categoria buscarCategoria(String nombre) {
        return categoriasRepository.findByNombreIgnoreCase(nombre)
                .orElseThrow(() -> new FunkoBadRequestException(
                        "La categoría '" + nombre + "' no existe"));
    }
}
```

```java title="categorias/services/CategoriasServiceImpl.java"
@Service
public class CategoriasServiceImpl implements CategoriasService {

    private final CategoriasRepository repositorio;
    private final FunkosRepository funkosRepository;
    private final CategoriaMapper mapper;

    public CategoriasServiceImpl(CategoriasRepository repositorio,
                                 FunkosRepository funkosRepository,
                                 CategoriaMapper mapper) {
        this.repositorio = repositorio;
        this.funkosRepository = funkosRepository;
        this.mapper = mapper;
    }

    @Override
    @Transactional(readOnly = true)
    public Page<CategoriaResponse> findAll(Pageable pageable) {
        return repositorio.findAll(pageable)
                .map(c -> mapper.toResponse(
                        c, funkosRepository.countByCategoriaIdAndDeletedFalse(c.getId())));
    }

    @Override
    @Transactional(readOnly = true)
    public CategoriaResponse findById(Long id) {
        var categoria = repositorio.findById(id)
                .orElseThrow(() -> new CategoriaNotFoundException(id));

        return mapper.toResponse(
                categoria, funkosRepository.countByCategoriaIdAndDeletedFalse(id));
    }

    @Override
    @Transactional
    public CategoriaResponse save(CategoriaCreateRequest request) {
        if (repositorio.existsByNombreIgnoreCase(request.nombre())) {
            throw new CategoriaConflictException(
                    "Ya existe la categoría " + request.nombre());
        }
        return mapper.toResponse(repositorio.save(mapper.toModel(request)), 0);
    }

    /** R4 · una categoria con funkos NO se borra */
    @Override
    @Transactional
    public void deleteById(Long id) {
        var categoria = repositorio.findById(id)
                .orElseThrow(() -> new CategoriaNotFoundException(id));

        long funkos = funkosRepository.countByCategoriaIdAndDeletedFalse(id);
        if (funkos > 0) {
            throw new CategoriaConflictException(
                    "No se puede borrar la categoría %s: tiene %d funkos"
                            .formatted(categoria.getNombre(), funkos));
        }

        repositorio.deleteById(id);
    }
}
```

!!! success "Las seis reglas, y dónde vive cada una"
    | | Regla | Dónde | Código |
    |:-:|---|---|:-:|
    | **R1** | Formato de los campos | **En el DTO**, con Bean Validation | 400 |
    | **R2** | El nombre del funko no se repite | Servicio, con `existsBy…` | 409 |
    | **R3** | La categoría tiene que existir | Servicio, en `buscarCategoria` | 400 |
    | **R4** | No se borra una categoría con funkos | Servicio de categorías | 409 |
    | **R5** | El borrado de funkos es lógico | Servicio + `@Modifying` | 204 |
    | **R6** | Un `id` que no existe | Servicio, con `orElseThrow` | 404 |

!!! danger "El detalle del PUT y el PATCH que casi nadie hace bien"
    ```java
    if (!funko.getNombre().equalsIgnoreCase(request.nombre()) && repositorio.existsBy…)
    ```

    Sin ese primer `&&`, **editar un funko sin cambiarle el nombre daría 409**: el nombre «ya existe»… porque es el suyo.

---

## Paso 10 · El controlador

```java title="funkos/controllers/FunkosRestController.java"
package es.iesx.funkos.funkos.controllers;

import es.iesx.funkos.funkos.dto.*;
import es.iesx.funkos.funkos.services.FunkosService;
import jakarta.validation.Valid;
import org.springframework.data.domain.*;
import org.springframework.data.web.PageableDefault;
import org.springframework.http.ResponseEntity;
import org.springframework.web.bind.annotation.*;

import java.net.URI;
import java.util.Set;

@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/funkos")
public class FunkosRestController {

    private final FunkosService servicio;

    public FunkosRestController(FunkosService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<FunkoResponse>> findAll(
            @PageableDefault(size = 20, sort = "id") Pageable pageable) {

        return ResponseEntity.ok(servicio.findAll(sanear(pageable)));
    }

    @GetMapping("/{id}")
    public ResponseEntity<FunkoResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<FunkoResponse> save(@Valid @RequestBody FunkoCreateRequest dto) {
        var creado = servicio.save(dto);
        return ResponseEntity
                .created(URI.create("/api/v1/funkos/" + creado.id()))
                .body(creado);
    }

    @PutMapping("/{id}")
    public ResponseEntity<FunkoResponse> replace(
            @PathVariable Long id, @Valid @RequestBody FunkoCreateRequest dto) {

        return ResponseEntity.ok(servicio.replace(id, dto));
    }

    @PatchMapping("/{id}")
    public ResponseEntity<FunkoResponse> update(
            @PathVariable Long id, @Valid @RequestBody FunkoUpdateRequest dto) {

        return ResponseEntity.ok(servicio.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable Long id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }

    /** Lista blanca de campos ordenables y tope de tamaño. */
    private Pageable sanear(Pageable p) {
        var permitidos = Set.of("id", "nombre", "precio", "cantidad", "createdAt");

        var orden = p.getSort().stream()
                .filter(o -> permitidos.contains(o.getProperty()))
                .toList();

        return PageRequest.of(
                p.getPageNumber(),
                Math.min(p.getPageSize(), 100),
                orden.isEmpty() ? Sort.by("id") : Sort.by(orden));
    }
}
```

```java title="categorias/controllers/CategoriasRestController.java"
@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/categorias")
public class CategoriasRestController {

    private final CategoriasService servicio;

    public CategoriasRestController(CategoriasService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<CategoriaResponse>> findAll(
            @PageableDefault(size = 20, sort = "nombre") Pageable pageable) {
        return ResponseEntity.ok(servicio.findAll(pageable));
    }

    @GetMapping("/{id}")
    public ResponseEntity<CategoriaResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<CategoriaResponse> save(
            @Valid @RequestBody CategoriaCreateRequest dto) {
        var creada = servicio.save(dto);
        return ResponseEntity
                .created(URI.create("/api/v1/categorias/" + creada.id()))
                .body(creada);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable Long id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

!!! success "Comprueba el paso 10 · el CRUD ya funciona entero"
    ```bash
    curl -s "localhost:8080/api/v1/funkos?size=3" | jq '{total: .totalElements, nombres: [.content[].nombre]}'
    curl -s localhost:8080/api/v1/funkos/1 | jq
    curl -i -X POST localhost:8080/api/v1/funkos -H "Content-Type: application/json" \
      -d '{"nombre":"Pikachu","precio":20.00,"cantidad":7,"categoria":"ANIME"}'
    curl -s -X PATCH localhost:8080/api/v1/funkos/7 -H "Content-Type: application/json" \
      -d '{"precio":18.00}' | jq '{nombre, precio, cantidad}'
    curl -i -X DELETE localhost:8080/api/v1/funkos/7
    ```

---

## Paso 11 · Paginación, ordenación y criterios

La paginación ya está desde el paso 10. **Falta el buscador con filtros opcionales.**

!!! success "De dónde sale cada pieza"
    | Lo que se escribe aquí | Dónde se explica |
    |---|---|
    | `Pageable` + `Page` en el repositorio | [2.1.1](02-resultados-avanzados.md#211-el-repositorio-no-hay-que-escribir-nada) |
    | `@PageableDefault` en el controlador | [2.1.2](02-resultados-avanzados.md#212-el-controlador-recibir-un-pageable) |
    | Qué trae el JSON de un `Page` | [2.1.3](02-resultados-avanzados.md#213-el-resultado-que-es-un-page) |
    | `.map(...)` y el `sanear(...)` | [2.1.4](02-resultados-avanzados.md#214-devolver-dtos-y-protegerse-de-lo-que-llega) |
    | `JpaSpecificationExecutor` | [2.2.1](02-resultados-avanzados.md#221-el-repositorio-una-interfaz-mas) |
    | Escribir una `Specification` | [2.2.2](02-resultados-avanzados.md#222-que-es-una-specification) |
    | **Un `if` por filtro** | [2.2.3](02-resultados-avanzados.md#223-combinar-filtros-opcionales) |
    | `findAll(spec, pageable)` | [2.2.4](02-resultados-avanzados.md#224-criterios-y-paginacion-a-la-vez) |

**1 · Un método más en la interfaz del servicio**, que queda así:

```java title="funkos/services/FunkosService.java"
public interface FunkosService {

    Page<FunkoResponse> findAll(Pageable pageable);

    /** NUEVO: el listado con filtros opcionales. */
    Page<FunkoResponse> buscar(Optional<String> categoria,
                               Optional<String> nombre,
                               Optional<BigDecimal> precioMax,
                               Pageable pageable);

    FunkoResponse findById(Long id);
    FunkoResponse save(FunkoCreateRequest request);
    FunkoResponse replace(Long id, FunkoCreateRequest request);
    FunkoResponse update(Long id, FunkoUpdateRequest request);
    void deleteById(Long id);
}
```

!!! info "`findAll` y `buscar` conviven"
    `findAll(pageable)` usa la consulta derivada con `@EntityGraph`; `buscar(...)` usa la `Specification`. **El controlador llama al segundo**, y el primero se queda por si lo necesitas desde otro sitio.

```java title="funkos/services/FunkosServiceImpl.java"
@Override
@Transactional(readOnly = true)
public Page<FunkoResponse> buscar(Optional<String> categoria,
                                  Optional<String> nombre,
                                  Optional<BigDecimal> precioMax,
                                  Pageable pageable) {

    // 1 · la condicion base: los no borrados. SIEMPRE se aplica
    Specification<Funko> spec = (root, query, cb) -> cb.isFalse(root.get("deleted"));

    // 2 · un if por filtro
    if (categoria.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.equal(cb.upper(root.get("categoria").get("nombre")),
                         categoria.get().toUpperCase()));
    }

    if (nombre.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.like(cb.lower(root.get("nombre")),
                        "%" + nombre.get().toLowerCase() + "%"));
    }

    if (precioMax.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.lessThanOrEqualTo(root.get("precio"), precioMax.get()));
    }

    // 3 · criterios Y paginacion, en la misma llamada
    return repositorio.findAll(spec, pageable).map(mapper::toResponse);
}
```

**2 · Y el controlador pasa a usarlo:**

```java title="funkos/controllers/FunkosRestController.java"
@GetMapping
public ResponseEntity<Page<FunkoResponse>> buscar(
        @RequestParam Optional<String> categoria,
        @RequestParam Optional<String> nombre,
        @RequestParam Optional<BigDecimal> precioMax,
        @PageableDefault(size = 20, sort = "id") Pageable pageable) {

    return ResponseEntity.ok(
            servicio.buscar(categoria, nombre, precioMax, sanear(pageable)));
}
```

!!! danger "El `deleted = false` va en la condición BASE"
    Si lo pusieras dentro de uno de los `if`, en cuanto el cliente no mandara ese filtro **los funkos borrados volverían a aparecer**. Por eso se escribe una vez, antes de todos los `if`.

!!! warning "El `@EntityGraph` NO se aplica a `findAll(spec, pageable)`"
    Ese método viene de `JpaSpecificationExecutor`, y no es tuyo: no puedes anotarlo. Como el mapeador lee `getCategoria()`, el buscador haría **1 + N consultas**.

    La forma limpia de arreglarlo es decirle a la `Specification` que haga el `JOIN` ella misma, **solo cuando no se está contando**:

    ```java
    Specification<Funko> spec = (root, query, cb) -> {
        // en la consulta del count no se puede hacer fetch
        if (query.getResultType() != Long.class && query.getResultType() != long.class) {
            root.fetch("categoria", JoinType.LEFT);
        }
        return cb.isFalse(root.get("deleted"));
    };
    ```

    Se comprueba contando las líneas `Hibernate:` del log: con `?size=20` tienen que salir **dos**.

---

## Paso 12 · Probarlo todo

```bash
./mvnw clean package
java -jar target/funkos-api-0.0.1-SNAPSHOT.jar
```

### 12.1 · El CRUD, lo que tiene que ir bien

```bash
# ── Listar, paginado ──────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/funkos?page=0&size=3" \
  | jq '{total: .totalElements, paginas: .totalPages, pagina: .number,
         nombres: [.content[].nombre]}'
# { "total": 6, "paginas": 2, "pagina": 0,
#   "nombres": ["Mickey Mouse","Stitch","Spider-Man"] }

curl -s "localhost:8080/api/v1/funkos?page=1&size=3" | jq '[.content[].nombre]'
# ["Iron Man","Goku","Naruto"]


# ── Ordenar ───────────────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/funkos?sort=precio,desc&size=3" \
  | jq '[.content[] | {nombre, precio}]'
# [ {"nombre":"Goku","precio":22.50}, {"nombre":"Iron Man","precio":21.50}, … ]

curl -s "localhost:8080/api/v1/funkos?sort=categoria.nombre,asc&sort=precio,desc&size=6" \
  | jq '[.content[] | {categoria, nombre}]'


# ── Uno solo ──────────────────────────────────────────────────────────────
curl -s localhost:8080/api/v1/funkos/1 | jq
# { "id":1, "nombre":"Mickey Mouse", "precio":15.99, "cantidad":10,
#   "categoria":"DISNEY", … }        ← el NOMBRE de la categoría


# ── Crear ─────────────────────────────────────────────────────────────────
curl -i -X POST localhost:8080/api/v1/funkos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Pikachu","precio":20.00,"cantidad":7,"categoria":"ANIME"}'
# HTTP/1.1 201
# Location: /api/v1/funkos/7


# ── Reemplazar (PUT): cambia TODO ─────────────────────────────────────────
curl -s -X PUT localhost:8080/api/v1/funkos/7 \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Pikachu XL","precio":29.90,"cantidad":3,"categoria":"ANIME"}' \
  | jq '{nombre, precio, cantidad}'


# ── Modificar (PATCH): solo lo enviado ────────────────────────────────────
curl -s -X PATCH localhost:8080/api/v1/funkos/7 \
  -H "Content-Type: application/json" -d '{"precio":24.90}' \
  | jq '{nombre, precio, cantidad}'
# { "nombre":"Pikachu XL", "precio":24.90, "cantidad":3 }
#    ↑ el nombre y la cantidad SE CONSERVAN


# ── Borrar (lógico) ───────────────────────────────────────────────────────
curl -i -X DELETE localhost:8080/api/v1/funkos/7
# HTTP/1.1 204

curl -s localhost:8080/api/v1/funkos | jq '[.content[].nombre] | index("Pikachu XL")'
# null                                   ← ya no aparece


# ── Categorías ────────────────────────────────────────────────────────────
curl -s localhost:8080/api/v1/categorias | jq '[.content[] | {nombre, numeroDeFunkos}]'
# [ {"nombre":"ANIME","numeroDeFunkos":2}, {"nombre":"DISNEY","numeroDeFunkos":2}, … ]

curl -i -X POST localhost:8080/api/v1/categorias \
  -H "Content-Type: application/json" -d '{"nombre":"videojuegos"}'
# 201, y el nombre se guarda en MAYÚSCULAS

curl -i -X DELETE localhost:8080/api/v1/categorias/5
# 204 · la acabamos de crear y no tiene funkos


# ── Persistencia ──────────────────────────────────────────────────────────
# Para la aplicación (Ctrl+C), arráncala de nuevo y repite el primer curl:
# los datos siguen ahí.
```

### 12.2 · Paginación, ordenación y criterios

```bash
# ── Filtros, por separado ─────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/funkos?categoria=anime" | jq '[.content[].nombre]'
# ["Goku","Naruto"]                      ← no distingue mayúsculas

curl -s "localhost:8080/api/v1/funkos?nombre=man" | jq '[.content[].nombre]'
# ["Spider-Man","Iron Man"]              ← contiene

curl -s "localhost:8080/api/v1/funkos?precioMax=18" | jq '[.content[] | {nombre, precio}]'


# ── Y combinados ──────────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/funkos?categoria=marvel&precioMax=20" \
  | jq '[.content[].nombre]'
# ["Spider-Man"]

curl -s "localhost:8080/api/v1/funkos?nombre=a&categoria=anime&precioMax=20&sort=precio,asc" \
  | jq '{total: .totalElements, nombres: [.content[].nombre]}'


# ── El total es el de LO FILTRADO ─────────────────────────────────────────
curl -s "localhost:8080/api/v1/funkos?categoria=anime&size=1" \
  | jq '{totalElements, totalPages}'
# { "totalElements": 2, "totalPages": 2 }     ← 2, no 6


# ── Los casos límite ──────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/funkos?page=500" | jq '{content, totalElements}'
# { "content": [], "totalElements": 6 }       ← 200 con lista vacía, NO 404

curl -s -o /dev/null -w "%{http_code}\n" "localhost:8080/api/v1/funkos?sort=inventado"
# 200                                          ← lo filtra el sanear

curl -s "localhost:8080/api/v1/funkos?size=99999" | jq '.pageable.pageSize'
# 100                                          ← recortado


# ── Contar consultas: que no haya N+1 ─────────────────────────────────────
curl -s "localhost:8080/api/v1/funkos?size=20" > /dev/null
# En el log tienen que salir DOS lineas "Hibernate:":
#   la de la pagina (con el join) y la del count.
# Si salen veintiuna, falta el fetch de la categoria.
```

### 12.3 · Lo que tiene que fallar

```bash
# ── 404 ───────────────────────────────────────────────────────────────────
curl -i localhost:8080/api/v1/funkos/9999            # 404
curl -i -X DELETE localhost:8080/api/v1/funkos/9999  # 404, NO 204
curl -i localhost:8080/api/v1/categorias/9999        # 404


# ── 400 · validación, con todos los campos a la vez ───────────────────────
curl -s -X POST localhost:8080/api/v1/funkos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"","precio":-1,"cantidad":-5,"categoria":""}' | jq
# {
#   "status": 400,
#   "error": "Datos de entrada inválidos",
#   "campos": {
#     "nombre":    "El nombre es obligatorio",
#     "precio":    "El precio tiene que ser mayor que 0",
#     "cantidad":  "La cantidad no puede ser negativa",
#     "categoria": "La categoría es obligatoria"
#   }
# }


# ── 400 · la categoría no existe ──────────────────────────────────────────
curl -i -X POST localhost:8080/api/v1/funkos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Totoro","precio":25.00,"cantidad":2,"categoria":"GHIBLI"}'
# 400 · "La categoría 'GHIBLI' no existe"


# ── 400 · el id no es un número ───────────────────────────────────────────
curl -i localhost:8080/api/v1/funkos/abc
# 400 · "El parámetro 'id' no tiene el tipo esperado"


# ── 400 · JSON roto ───────────────────────────────────────────────────────
curl -i -X POST localhost:8080/api/v1/funkos \
  -H "Content-Type: application/json" -d '{"nombre": }'
# 400 · "El cuerpo no es un JSON válido"


# ── 409 · nombre repetido ─────────────────────────────────────────────────
curl -i -X POST localhost:8080/api/v1/funkos \
  -H "Content-Type: application/json" \
  -d '{"nombre":"Goku","precio":30.00,"cantidad":1,"categoria":"ANIME"}'
# 409 · "Ya existe un funko llamado Goku"


# ── 409 · borrar una categoría con funkos ─────────────────────────────────
curl -i -X DELETE localhost:8080/api/v1/categorias/1
# 409 · "No se puede borrar la categoría DISNEY: tiene 2 funkos"


# ── Y el que NO falla: editar sin cambiar el nombre ───────────────────────
curl -s -o /dev/null -w "%{http_code}\n" -X PATCH localhost:8080/api/v1/funkos/5 \
  -H "Content-Type: application/json" -d '{"nombre":"Goku","precio":23.00}'
# 200                                    ← su propio nombre no es un conflicto
```

---

## Paso 13 · Con PostgreSQL, y el `.jar`

```bash
docker compose up -d
docker compose ps                                  # healthy

SPRING_PROFILES_ACTIVE=postgres ./mvnw spring-boot:run
```

```bash
# Las MISMAS peticiones, contra otro motor
curl -s "localhost:8080/api/v1/funkos?size=3" | jq '.totalElements'      # 6
curl -s "localhost:8080/api/v1/funkos?categoria=anime" | jq length        # 2
curl -i -X DELETE localhost:8080/api/v1/categorias/1                      # 409
```

```bash
# Y las tablas que ha creado Hibernate
docker compose exec postgres psql -U dwes -d funkos -c '\d funkos'
```

```bash
./mvnw clean package
java -jar target/funkos-api-0.0.1-SNAPSHOT.jar
java -jar target/funkos-api-0.0.1-SNAPSHOT.jar --spring.profiles.active=postgres
```

!!! success "`git diff src/main/java/` después de este paso: **vacío**"
    Eso es el resultado de aprendizaje de la unidad. **El mismo Java, dos motores**, y lo único que cambia es un fichero de propiedades y el `data.sql`.

!!! success "Comprueba el proyecto A"
    **El CRUD**

    - [ ] Los **diez endpoints** responden con el código correcto
    - [ ] El `FunkoResponse` lleva el **nombre** de la categoría, no su id
    - [ ] El PUT cambia todo; el **PATCH conserva** lo que no mandas
    - [ ] El DELETE es **lógico**: el funko desaparece de los listados pero sigue en la tabla
    - [ ] Editar un funko **sin cambiarle el nombre** devuelve 200, no 409

    **Paginación y criterios**

    - [ ] `?page=`, `?size=` y `?sort=` funcionan en los dos listados
    - [ ] La respuesta trae `content`, `totalElements`, `totalPages`, `number` y `size`
    - [ ] Los tres filtros funcionan **sueltos y combinados**
    - [ ] `totalElements` es el total **de lo filtrado**
    - [ ] `?page=500` → **200 con lista vacía** · `?sort=inventado` → **no 500** · `?size=99999` → recortado
    - [ ] Listar 20 funkos son **2 consultas**, no 21

    **Lo demás**

    - [ ] Los datos **sobreviven** a parar y arrancar, y arranca dos veces seguidas
    - [ ] Arranca **con H2 y con PostgreSQL**, y `git diff src/main/java/` sale vacío
    - [ ] `grep -rn "FetchType.EAGER" src/main/java/` → **vacío**
    - [ ] `grep -rn "ResponseEntity\|HttpStatus" src/main/java/**/services/` → **vacío**
    - [ ] `grep -rn "@Autowired" src/main/java/` → **vacío**
    - [ ] El `.jar` se genera y arranca

---

# Proyecto B · Discos

Una API de discos, donde **cada disco tiene un artista y un sello discográfico**. Son **dos relaciones 1:N sobre la misma entidad central**.

```
GET    /api/v1/discos?page=0&size=20&sort=anio,desc&artista=radiohead&sello=warner&titulo=ok&anioMin=2000
GET    /api/v1/discos/{id}
POST   /api/v1/discos
PUT    /api/v1/discos/{id}
PATCH  /api/v1/discos/{id}
DELETE /api/v1/discos/{id}     ← borrado lógico

GET    /api/v1/artistas?page=0&size=20&sort=nombre,asc&pais=espana
GET    /api/v1/artistas/{id}   · POST · DELETE

GET    /api/v1/sellos?page=0&size=20&sort=nombre,asc&activo=true
GET    /api/v1/sellos/{id}     · POST · DELETE
```

| Paso | Qué se hace | Lo nuevo frente al proyecto A |
|:-:|---|---|
| **1** | El proyecto y el modelo de datos | **Tres tablas** |
| **2** | Las entidades, con **dos `@ManyToOne`** | ✅ |
| **3** | Los datos de prueba | |
| **4** | Los repositorios, con **`@EntityGraph` doble** | ✅ |
| **5** | DTOs y mapeadores | |
| **6** | El servicio: CRUD y **dos relaciones que resolver** | ✅ |
| **7** | Los controladores | |
| **8** | **Cuatro filtros**, dos de ellos navegando relaciones | ✅ |
| **9** | Probarlo todo |  |
| **10** | PostgreSQL y el `.jar` | |

---

## Paso 1 · El proyecto y el modelo de datos

```bash
curl https://start.spring.io/starter.zip \
  -d dependencies=web,validation,data-jpa,h2,postgresql,devtools \
  -d type=maven-project -d javaVersion=25 -d bootVersion=3.5.6 \
  -d groupId=es.iesx -d artifactId=discos-api -d packageName=es.iesx.discos \
  -o discos-api.zip && unzip discos-api.zip -d discos-api && cd discos-api
```

**La configuración es la misma del proyecto A**, cambiando `funkos` por `discos` en la URL de la base de datos.

```mermaid
erDiagram
    ARTISTAS ||--o{ DISCOS : "graba"
    SELLOS   ||--o{ DISCOS : "edita"

    ARTISTAS {
        bigint id PK
        varchar_120 nombre "UNIQUE"
        varchar_60 pais
    }

    SELLOS {
        bigint id PK
        varchar_80 nombre "UNIQUE"
        boolean activo
    }

    DISCOS {
        bigint id PK
        varchar_200 titulo
        int anio
        decimal precio
        bigint artista_id FK
        bigint sello_id FK
        boolean is_deleted
        timestamp created_at
        timestamp updated_at
    }
```

!!! success "Dos 1:N, no una N:M"
    `discos` tiene **dos claves ajenas**, una a cada tabla. En las entidades eso son **dos `@ManyToOne`**, y ya está: no hay tabla intermedia ni `@ManyToMany`.

    | | |
    |---|---|
    | Un disco | tiene **un** artista y **un** sello |
    | Un artista | tiene **muchos** discos |
    | Un sello | tiene **muchos** discos |

---

## Paso 2 · Las entidades, con dos `@ManyToOne`

```java title="artistas/models/Artista.java"
package es.iesx.discos.artistas.models;

import jakarta.persistence.*;

@Entity
@Table(name = "artistas")
public class Artista {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 120)
    private String nombre;

    @Column(nullable = false, length = 60)
    private String pais;

    protected Artista() {}

    public Artista(String nombre, String pais) {
        this.nombre = nombre;
        this.pais = pais;
    }

    public Long getId()       { return id; }
    public String getNombre() { return nombre; }
    public String getPais()   { return pais; }

    public void setNombre(String nombre) { this.nombre = nombre; }
    public void setPais(String pais)     { this.pais = pais; }
}
```

```java title="sellos/models/Sello.java"
package es.iesx.discos.sellos.models;

import jakarta.persistence.*;

@Entity
@Table(name = "sellos")
public class Sello {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 80)
    private String nombre;

    @Column(nullable = false)
    private boolean activo = true;

    protected Sello() {}

    public Sello(String nombre) {
        this.nombre = nombre;
    }

    public Long getId()       { return id; }
    public String getNombre() { return nombre; }
    public boolean isActivo() { return activo; }

    public void setNombre(String nombre)   { this.nombre = nombre; }
    public void setActivo(boolean activo)  { this.activo = activo; }
}
```

```java title="discos/models/Disco.java"
package es.iesx.discos.discos.models;

import es.iesx.discos.artistas.models.Artista;
import es.iesx.discos.sellos.models.Sello;
import jakarta.persistence.*;
import java.math.BigDecimal;
import java.time.LocalDateTime;

@Entity
@Table(name = "discos", indexes = {
        @Index(name = "idx_disco_titulo",  columnList = "titulo"),
        @Index(name = "idx_disco_deleted", columnList = "is_deleted")
})
public class Disco {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 200)
    private String titulo;

    @Column(nullable = false)
    private Integer anio;

    @Column(nullable = false, precision = 10, scale = 2)
    private BigDecimal precio;

    /** RELACION 1 · el artista que lo graba. */
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "artista_id", nullable = false,
                foreignKey = @ForeignKey(name = "fk_disco_artista"))
    private Artista artista;

    /** RELACION 2 · el sello que lo edita. */
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "sello_id", nullable = false,
                foreignKey = @ForeignKey(name = "fk_disco_sello"))
    private Sello sello;

    @Column(name = "is_deleted", nullable = false)
    private boolean deleted = false;

    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "updated_at")
    private LocalDateTime updatedAt = LocalDateTime.now();

    protected Disco() {}

    public Disco(String titulo, Integer anio, BigDecimal precio,
                 Artista artista, Sello sello) {
        this.titulo = titulo;
        this.anio = anio;
        this.precio = precio;
        this.artista = artista;
        this.sello = sello;
    }

    @PreUpdate
    void alActualizar() { this.updatedAt = LocalDateTime.now(); }

    public Long getId()                 { return id; }
    public String getTitulo()           { return titulo; }
    public Integer getAnio()            { return anio; }
    public BigDecimal getPrecio()       { return precio; }
    public Artista getArtista()         { return artista; }
    public Sello getSello()             { return sello; }
    public boolean isDeleted()          { return deleted; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }

    public void setTitulo(String titulo)      { this.titulo = titulo; }
    public void setAnio(Integer anio)         { this.anio = anio; }
    public void setPrecio(BigDecimal precio)  { this.precio = precio; }
    public void setArtista(Artista artista)   { this.artista = artista; }
    public void setSello(Sello sello)         { this.sello = sello; }
    public void setDeleted(boolean borrado)   { this.deleted = borrado; }
}
```

!!! success "Es exactamente lo mismo que el proyecto A, dos veces"
    Dos `@ManyToOne`, los dos `LAZY`, los dos `optional = false`, cada uno con su `@JoinColumn` y su clave ajena con nombre.

    **El constructor ahora recibe las dos entidades ya resueltas**: el servicio busca el artista y el sello antes de construir el disco.

---

## Paso 3 · Los datos de prueba

```sql title="src/main/resources/data.sql — H2"
MERGE INTO artistas (id, nombre, pais) KEY(id) VALUES
  (1, 'Rosalía',          'España'),
  (2, 'Daft Punk',        'Francia'),
  (3, 'Radiohead',        'Reino Unido'),
  (4, 'Natalia Lafourcade','México');

MERGE INTO sellos (id, nombre, activo) KEY(id) VALUES
  (1, 'Sony Music',   true),
  (2, 'Warner',       true),
  (3, 'XL Recordings',true),
  (4, 'Sello Extinto',false);

MERGE INTO discos (id, titulo, anio, precio, artista_id, sello_id,
                   is_deleted, created_at, updated_at) KEY(id) VALUES
  (1, 'El Mal Querer',     2018, 18.90, 1, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (2, 'Motomami',          2022, 21.50, 1, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (3, 'Discovery',         2001, 24.00, 2, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (4, 'Random Access Memories', 2013, 27.90, 2, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (5, 'OK Computer',       1997, 22.00, 3, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (6, 'In Rainbows',       2007, 19.95, 3, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (7, 'Musas',             2017, 16.50, 4, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP);

ALTER TABLE artistas ALTER COLUMN id RESTART WITH 5;
ALTER TABLE sellos   ALTER COLUMN id RESTART WITH 5;
ALTER TABLE discos   ALTER COLUMN id RESTART WITH 8;
```

```sql title="src/main/resources/data-postgres.sql — PostgreSQL"
INSERT INTO artistas (id, nombre, pais) VALUES
  (1, 'Rosalía', 'España'), (2, 'Daft Punk', 'Francia'),
  (3, 'Radiohead', 'Reino Unido'), (4, 'Natalia Lafourcade', 'México')
ON CONFLICT (id) DO NOTHING;

INSERT INTO sellos (id, nombre, activo) VALUES
  (1, 'Sony Music', true), (2, 'Warner', true),
  (3, 'XL Recordings', true), (4, 'Sello Extinto', false)
ON CONFLICT (id) DO NOTHING;

INSERT INTO discos (id, titulo, anio, precio, artista_id, sello_id,
                    is_deleted, created_at, updated_at) VALUES
  (1, 'El Mal Querer', 2018, 18.90, 1, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (2, 'Motomami',      2022, 21.50, 1, 1, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (3, 'Discovery',     2001, 24.00, 2, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (4, 'Random Access Memories', 2013, 27.90, 2, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (5, 'OK Computer',   1997, 22.00, 3, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (6, 'In Rainbows',   2007, 19.95, 3, 3, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (7, 'Musas',         2017, 16.50, 4, 2, false, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP)
ON CONFLICT (id) DO NOTHING;

SELECT setval('artistas_id_seq', (SELECT COALESCE(MAX(id),0)+1 FROM artistas), false);
SELECT setval('sellos_id_seq',   (SELECT COALESCE(MAX(id),0)+1 FROM sellos),   false);
SELECT setval('discos_id_seq',   (SELECT COALESCE(MAX(id),0)+1 FROM discos),   false);
```

---

## Paso 4 · Los repositorios, con `@EntityGraph` doble

```java title="artistas/repositories/ArtistasRepository.java"
public interface ArtistasRepository extends JpaRepository<Artista, Long> {

    Optional<Artista> findByNombreIgnoreCase(String nombre);

    boolean existsByNombreIgnoreCase(String nombre);

    Page<Artista> findByPaisIgnoreCase(String pais, Pageable pageable);
}
```

```java title="sellos/repositories/SellosRepository.java"
public interface SellosRepository extends JpaRepository<Sello, Long> {

    Optional<Sello> findByNombreIgnoreCase(String nombre);

    boolean existsByNombreIgnoreCase(String nombre);

    Page<Sello> findByActivo(boolean activo, Pageable pageable);
}
```

```java title="discos/repositories/DiscosRepository.java"
public interface DiscosRepository
        extends JpaRepository<Disco, Long>,
                JpaSpecificationExecutor<Disco> {

    Optional<Disco> findByIdAndDeletedFalse(Long id);

    boolean existsByTituloIgnoreCaseAndArtistaIdAndDeletedFalse(String titulo, Long artistaId);

    long countByArtistaIdAndDeletedFalse(Long artistaId);

    long countBySelloIdAndDeletedFalse(Long selloId);

    /** Trae LAS DOS relaciones en la misma consulta. */
    @EntityGraph(attributePaths = {"artista", "sello"})
    Page<Disco> findByDeletedFalse(Pageable pageable);

    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
           UPDATE Disco d
              SET d.deleted = true, d.updatedAt = CURRENT_TIMESTAMP
            WHERE d.id = :id AND d.deleted = false
           """)
    int borradoLogico(@Param("id") Long id);
}
```

!!! danger "El `@EntityGraph` tiene que traer LAS DOS"
    El mapeador va a leer `getArtista().getNombre()` **y** `getSello().getNombre()`. Con 20 discos:

    | | Consultas |
    |---|:-:|
    | Sin `@EntityGraph` | **1 + 20 + 20 = 41** |
    | Con solo `{"artista"}` | 1 + 20 = **21** |
    | Con `{"artista", "sello"}` | **2** (la página y el `count`) |

    Se cuenta con `show-sql=true` y `?size=20`. **Es el ítem que más distingue este proyecto.**

!!! success "El nombre largo que parece raro"
    ```java
    boolean existsByTituloIgnoreCaseAndArtistaIdAndDeletedFalse(String titulo, Long artistaId);
    ```

    Se lee: *«existe algún disco con ese título, del artista con ese id, no borrado»*. **Dos artistas sí pueden tener un disco con el mismo título**; el mismo artista, no.

---

## Paso 5 · DTOs y mapeadores

```java title="discos/dto/"
public record DiscoResponse(
        Long id, String titulo, Integer anio, BigDecimal precio,
        String artista, String sello,
        LocalDateTime createdAt, LocalDateTime updatedAt) {}

public record DiscoCreateRequest(
        @NotBlank @Size(max = 200) String titulo,

        @NotNull @Min(value = 1900, message = "El año no puede ser anterior a 1900")
        @Max(value = 2100) Integer anio,

        @NotNull @DecimalMin(value = "0.0", inclusive = false) BigDecimal precio,

        @NotBlank(message = "El artista es obligatorio") String artista,
        @NotBlank(message = "El sello es obligatorio")   String sello) {}

public record DiscoUpdateRequest(
        @Size(max = 200) String titulo,
        @Min(1900) @Max(2100) Integer anio,
        @DecimalMin(value = "0.0", inclusive = false) BigDecimal precio,
        String artista,
        String sello) {}
```

```java title="artistas/dto/ y sellos/dto/"
public record ArtistaResponse(Long id, String nombre, String pais, long numeroDeDiscos) {}
public record ArtistaCreateRequest(
        @NotBlank @Size(max = 120) String nombre,
        @NotBlank @Size(max = 60)  String pais) {}

public record SelloResponse(Long id, String nombre, boolean activo, long numeroDeDiscos) {}
public record SelloCreateRequest(@NotBlank @Size(max = 80) String nombre) {}
```

```java title="discos/mappers/DiscoMapper.java"
@Component
public class DiscoMapper {

    /** Toca LAS DOS relaciones: se llama dentro de la transaccion. */
    public DiscoResponse toResponse(Disco d) {
        return new DiscoResponse(
                d.getId(), d.getTitulo(), d.getAnio(), d.getPrecio(),
                d.getArtista().getNombre(),
                d.getSello().getNombre(),
                d.getCreatedAt(), d.getUpdatedAt());
    }

    public List<DiscoResponse> toResponse(List<Disco> discos) {
        return discos.stream().map(this::toResponse).toList();
    }

    /** POST: el servicio ya ha resuelto el artista Y el sello. */
    public Disco toModel(DiscoCreateRequest r, Artista artista, Sello sello) {
        return new Disco(r.titulo().trim(), r.anio(), r.precio(), artista, sello);
    }

    /** PUT */
    public void reemplazar(Disco d, DiscoCreateRequest r, Artista artista, Sello sello) {
        d.setTitulo(r.titulo().trim());
        d.setAnio(r.anio());
        d.setPrecio(r.precio());
        d.setArtista(artista);
        d.setSello(sello);
    }

    /** PATCH: null significa "no lo cambies", tambien en las dos relaciones. */
    public void parchear(Disco d, DiscoUpdateRequest r, Artista artista, Sello sello) {
        if (r.titulo() != null) d.setTitulo(r.titulo().trim());
        if (r.anio()   != null) d.setAnio(r.anio());
        if (r.precio() != null) d.setPrecio(r.precio());
        if (artista    != null) d.setArtista(artista);
        if (sello      != null) d.setSello(sello);
    }
}
```

```java title="artistas/mappers/ y sellos/mappers/"
@Component
public class ArtistaMapper {
    public ArtistaResponse toResponse(Artista a, long numeroDeDiscos) {
        return new ArtistaResponse(a.getId(), a.getNombre(), a.getPais(), numeroDeDiscos);
    }
    public Artista toModel(ArtistaCreateRequest r) {
        return new Artista(r.nombre().trim(), r.pais().trim());
    }
}

@Component
public class SelloMapper {
    public SelloResponse toResponse(Sello s, long numeroDeDiscos) {
        return new SelloResponse(s.getId(), s.getNombre(), s.isActivo(), numeroDeDiscos);
    }
    public Sello toModel(SelloCreateRequest r) {
        return new Sello(r.nombre().trim());
    }
}
```

---

## Paso 6 · El servicio: dos relaciones que resolver

**Las reglas del proyecto B:**

| | Regla | Código |
|:-:|---|:-:|
| **R1** | `titulo` no vacío · `anio` entre 1900 y 2100 · `precio` > 0 · artista y sello obligatorios | **400** |
| **R2** | El mismo artista no puede tener **dos discos con el mismo título** | **409** |
| **R3** | El artista y el sello **tienen que existir** | **400** |
| **R4** | **No se puede publicar en un sello inactivo** | **409** |
| **R5** | No se borra un artista o un sello **que tenga discos** · el borrado de discos es **lógico** | **409** |
| **R6** | Un `id` que no existe | **404** |

```java title="discos/services/DiscosService.java"
public interface DiscosService {

    Page<DiscoResponse> findAll(Pageable pageable);

    /** El listado con los cuatro filtros opcionales (paso 8). */
    Page<DiscoResponse> buscar(Optional<String> artista,
                               Optional<String> sello,
                               Optional<String> titulo,
                               Optional<Integer> anioMin,
                               Pageable pageable);

    DiscoResponse findById(Long id);
    DiscoResponse save(DiscoCreateRequest request);
    DiscoResponse replace(Long id, DiscoCreateRequest request);
    DiscoResponse update(Long id, DiscoUpdateRequest request);
    void deleteById(Long id);
}
```

```java title="discos/services/DiscosServiceImpl.java"
package es.iesx.discos.discos.services;

import ...

@Service
public class DiscosServiceImpl implements DiscosService {

    private static final Logger log = LoggerFactory.getLogger(DiscosServiceImpl.class);

    private final DiscosRepository repositorio;
    private final ArtistasRepository artistasRepository;
    private final SellosRepository sellosRepository;
    private final DiscoMapper mapper;

    public DiscosServiceImpl(DiscosRepository repositorio,
                             ArtistasRepository artistasRepository,
                             SellosRepository sellosRepository,
                             DiscoMapper mapper) {
        this.repositorio = repositorio;
        this.artistasRepository = artistasRepository;
        this.sellosRepository = sellosRepository;
        this.mapper = mapper;
    }

    // ─────────────────────────── LECTURAS ───────────────────────────

    @Override
    @Transactional(readOnly = true)
    public Page<DiscoResponse> findAll(Pageable pageable) {
        return repositorio.findByDeletedFalse(pageable).map(mapper::toResponse);
    }

    @Override
    @Transactional(readOnly = true)
    public DiscoResponse findById(Long id) {
        return mapper.toResponse(repositorio.findByIdAndDeletedFalse(id)
                .orElseThrow(() -> new DiscoNotFoundException(id)));
    }

    // ─────────────────────────── ESCRITURAS ─────────────────────────

    /** POST */
    @Override
    @Transactional
    public DiscoResponse save(DiscoCreateRequest request) {

        // R3 · las DOS relaciones tienen que existir
        var artista = buscarArtista(request.artista());
        var sello   = buscarSello(request.sello());

        // R4 · el sello tiene que estar activo
        comprobarSelloActivo(sello);

        // R2 · ese artista no puede repetir titulo
        if (repositorio.existsByTituloIgnoreCaseAndArtistaIdAndDeletedFalse(
                request.titulo(), artista.getId())) {
            throw new DiscoConflictException(
                    "%s ya tiene un disco titulado %s"
                            .formatted(artista.getNombre(), request.titulo()));
        }

        var guardado = repositorio.save(mapper.toModel(request, artista, sello));

        log.info("Disco creado: {} ({})", guardado.getTitulo(), guardado.getId());
        return mapper.toResponse(guardado);
    }

    /** PUT */
    @Override
    @Transactional
    public DiscoResponse replace(Long id, DiscoCreateRequest request) {

        var disco   = buscarDisco(id);
        var artista = buscarArtista(request.artista());
        var sello   = buscarSello(request.sello());

        comprobarSelloActivo(sello);

        boolean cambiaDeTituloOArtista =
                !disco.getTitulo().equalsIgnoreCase(request.titulo())
                        || !disco.getArtista().getId().equals(artista.getId());

        if (cambiaDeTituloOArtista
                && repositorio.existsByTituloIgnoreCaseAndArtistaIdAndDeletedFalse(
                        request.titulo(), artista.getId())) {
            throw new DiscoConflictException(
                    "%s ya tiene un disco titulado %s"
                            .formatted(artista.getNombre(), request.titulo()));
        }

        mapper.reemplazar(disco, request, artista, sello);
        return mapper.toResponse(disco);           // dirty checking
    }

    /** PATCH: las dos relaciones son opcionales */
    @Override
    @Transactional
    public DiscoResponse update(Long id, DiscoUpdateRequest request) {

        var disco = buscarDisco(id);

        Artista artista = request.artista() == null ? null : buscarArtista(request.artista());
        Sello   sello   = request.sello()   == null ? null : buscarSello(request.sello());

        if (sello != null) comprobarSelloActivo(sello);

        mapper.parchear(disco, request, artista, sello);
        return mapper.toResponse(disco);
    }

    /** DELETE: borrado LOGICO */
    @Override
    @Transactional
    public void deleteById(Long id) {
        var disco = buscarDisco(id);
        repositorio.borradoLogico(disco.getId());
        log.info("Disco borrado (lógico): {}", id);
    }

    // ─────────────────────────── AUXILIARES ─────────────────────────

    private Disco buscarDisco(Long id) {
        return repositorio.findByIdAndDeletedFalse(id)
                .orElseThrow(() -> new DiscoNotFoundException(id));
    }

    private Artista buscarArtista(String nombre) {
        return artistasRepository.findByNombreIgnoreCase(nombre)
                .orElseThrow(() -> new DiscoBadRequestException(
                        "El artista '" + nombre + "' no existe"));
    }

    private Sello buscarSello(String nombre) {
        return sellosRepository.findByNombreIgnoreCase(nombre)
                .orElseThrow(() -> new DiscoBadRequestException(
                        "El sello '" + nombre + "' no existe"));
    }

    /** R4 · regla de negocio: no se publica en un sello cerrado. */
    private void comprobarSelloActivo(Sello sello) {
        if (!sello.isActivo()) {
            throw new DiscoConflictException(
                    "El sello " + sello.getNombre() + " ya no está activo");
        }
    }
}
```

```java title="artistas/services/ArtistasServiceImpl.java (el borrado, R5)"
@Override
@Transactional
public void deleteById(Long id) {
    var artista = repositorio.findById(id)
            .orElseThrow(() -> new ArtistaNotFoundException(id));

    long discos = discosRepository.countByArtistaIdAndDeletedFalse(id);
    if (discos > 0) {
        throw new ArtistaConflictException(
                "No se puede borrar a %s: tiene %d discos"
                        .formatted(artista.getNombre(), discos));
    }

    repositorio.deleteById(id);
}
```

!!! success "Lo que cambia respecto al proyecto A"
    | | Proyecto A | Proyecto B |
    |---|---|---|
    | Relaciones que resolver | Una (`buscarCategoria`) | **Dos** (`buscarArtista` y `buscarSello`) |
    | En el PATCH | Una puede venir `null` | **Las dos** pueden venir `null`, por separado |
    | Regla de unicidad | Un nombre global | **Título + artista**: dos campos a la vez |
    | Regla extra | — | **El sello tiene que estar activo** |

    **Y el patrón es idéntico:** buscar → comprobar reglas → mapear → dejar que Hibernate persista.

---

## Paso 7 · Los controladores

Mismos que el proyecto A, con un `sanear(...)` por controlador:

```java title="discos/controllers/DiscosRestController.java"
@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/discos")
public class DiscosRestController {

    private final DiscosService servicio;

    public DiscosRestController(DiscosService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<DiscoResponse>> buscar(
            @RequestParam Optional<String> artista,
            @RequestParam Optional<String> sello,
            @RequestParam Optional<String> titulo,
            @RequestParam Optional<Integer> anioMin,
            @PageableDefault(size = 20, sort = "id") Pageable pageable) {

        return ResponseEntity.ok(
                servicio.buscar(artista, sello, titulo, anioMin, sanear(pageable)));
    }

    @GetMapping("/{id}")
    public ResponseEntity<DiscoResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<DiscoResponse> save(@Valid @RequestBody DiscoCreateRequest dto) {
        var creado = servicio.save(dto);
        return ResponseEntity.created(URI.create("/api/v1/discos/" + creado.id())).body(creado);
    }

    @PutMapping("/{id}")
    public ResponseEntity<DiscoResponse> replace(
            @PathVariable Long id, @Valid @RequestBody DiscoCreateRequest dto) {
        return ResponseEntity.ok(servicio.replace(id, dto));
    }

    @PatchMapping("/{id}")
    public ResponseEntity<DiscoResponse> update(
            @PathVariable Long id, @Valid @RequestBody DiscoUpdateRequest dto) {
        return ResponseEntity.ok(servicio.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable Long id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }

    private Pageable sanear(Pageable p) {
        var permitidos = Set.of("id", "titulo", "anio", "precio", "createdAt");
        var orden = p.getSort().stream()
                .filter(o -> permitidos.contains(o.getProperty()))
                .toList();
        return PageRequest.of(p.getPageNumber(), Math.min(p.getPageSize(), 100),
                              orden.isEmpty() ? Sort.by("id") : Sort.by(orden));
    }
}
```

---

## Paso 8 · Cuatro filtros, dos navegando relaciones

```java title="discos/services/DiscosServiceImpl.java"
@Override
@Transactional(readOnly = true)
public Page<DiscoResponse> buscar(Optional<String> artista,
                                  Optional<String> sello,
                                  Optional<String> titulo,
                                  Optional<Integer> anioMin,
                                  Pageable pageable) {

    // 1 · base: los no borrados, y de paso traemos las dos relaciones
    Specification<Disco> spec = (root, query, cb) -> {
        // en la consulta del count no se puede hacer fetch
        if (query.getResultType() != Long.class && query.getResultType() != long.class) {
            root.fetch("artista", JoinType.LEFT);
            root.fetch("sello",   JoinType.LEFT);
        }
        return cb.isFalse(root.get("deleted"));
    };

    // 2 · un if por filtro. Los dos primeros NAVEGAN la relacion
    if (artista.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.equal(cb.upper(root.get("artista").get("nombre")),
                         artista.get().toUpperCase()));
    }

    if (sello.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.equal(cb.upper(root.get("sello").get("nombre")),
                         sello.get().toUpperCase()));
    }

    if (titulo.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.like(cb.lower(root.get("titulo")),
                        "%" + titulo.get().toLowerCase() + "%"));
    }

    if (anioMin.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.greaterThanOrEqualTo(root.get("anio"), anioMin.get()));
    }

    // 3 · criterios Y paginacion
    return repositorio.findAll(spec, pageable).map(mapper::toResponse);
}
```

!!! success "`root.get("artista").get("nombre")` genera el `JOIN` solo"
    No hay que escribir ningún `JOIN`: al navegar por la relación, Hibernate lo añade.

    ```sql
    select d.* from discos d
      join artistas a on a.id = d.artista_id
      join sellos   s on s.id = d.sello_id
     where d.is_deleted = false
       and upper(a.nombre) = ?
       and upper(s.nombre) = ?
    ```

!!! danger "El `if` del `getResultType()`"
    `Page` hace **dos** consultas: la de los datos y la del `count`. En la del `count` **no se puede hacer `fetch`**, y si lo intentas:

    ```
    org.hibernate.QueryException: query specified join fetching,
    but the owner of the fetched association was not present in the select list
    ```

    Por eso se comprueba el tipo de resultado antes de hacer el `fetch`. **Con 16 combinaciones de filtros, este `if` es lo único que hay que recordar.**

---

## Paso 9 · Probarlo todo

### 9.1 · El CRUD

```bash
# ── Listar, paginar y ordenar ─────────────────────────────────────────────
curl -s "localhost:8080/api/v1/discos?size=3" \
  | jq '{total: .totalElements, paginas: .totalPages, titulos: [.content[].titulo]}'
# { "total": 7, "paginas": 3, "titulos": ["El Mal Querer","Motomami","Discovery"] }

curl -s "localhost:8080/api/v1/discos?sort=anio,asc&size=3" \
  | jq '[.content[] | {titulo, anio}]'
# [ {"titulo":"OK Computer","anio":1997}, {"titulo":"Discovery","anio":2001}, … ]


# ── Uno: trae el NOMBRE del artista y del sello ───────────────────────────
curl -s localhost:8080/api/v1/discos/1 | jq
# { "id":1, "titulo":"El Mal Querer", "anio":2018, "precio":18.90,
#   "artista":"Rosalía", "sello":"Sony Music", … }


# ── Crear ─────────────────────────────────────────────────────────────────
curl -i -X POST localhost:8080/api/v1/discos \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Lux","anio":2025,"precio":22.90,"artista":"Rosalía","sello":"Sony Music"}'
# 201 + Location


# ── PUT: lo cambia todo ───────────────────────────────────────────────────
curl -s -X PUT localhost:8080/api/v1/discos/8 \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Lux (Deluxe)","anio":2025,"precio":28.00,"artista":"Rosalía","sello":"Warner"}' \
  | jq '{titulo, precio, sello}'


# ── PATCH: solo el precio, y CAMBIANDO SOLO UNA relación ──────────────────
curl -s -X PATCH localhost:8080/api/v1/discos/8 \
  -H "Content-Type: application/json" -d '{"precio":25.00}' \
  | jq '{titulo, precio, artista, sello}'
# el titulo, el artista y el sello SE CONSERVAN

curl -s -X PATCH localhost:8080/api/v1/discos/8 \
  -H "Content-Type: application/json" -d '{"sello":"XL Recordings"}' \
  | jq '{titulo, artista, sello}'
# solo cambia el sello


# ── Borrar (lógico) ───────────────────────────────────────────────────────
curl -i -X DELETE localhost:8080/api/v1/discos/8          # 204
curl -s localhost:8080/api/v1/discos | jq '.totalElements' # 7, otra vez


# ── Artistas y sellos ─────────────────────────────────────────────────────
curl -s localhost:8080/api/v1/artistas | jq '[.content[] | {nombre, numeroDeDiscos}]'
# [ {"nombre":"Rosalía","numeroDeDiscos":2}, {"nombre":"Daft Punk","numeroDeDiscos":2}, … ]

curl -s "localhost:8080/api/v1/artistas?pais=españa" | jq '[.content[].nombre]'
curl -s "localhost:8080/api/v1/sellos?activo=false"  | jq '[.content[].nombre]'
# ["Sello Extinto"]
```

### 9.2 · Paginación, ordenación y los cuatro filtros

```bash
# ── Sueltos ───────────────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/discos?artista=radiohead" | jq '[.content[].titulo]'
# ["OK Computer","In Rainbows"]

curl -s "localhost:8080/api/v1/discos?sello=warner" | jq '[.content[].titulo]'
# ["Discovery","Random Access Memories","Musas"]

curl -s "localhost:8080/api/v1/discos?titulo=mo" | jq '[.content[].titulo]'
# ["Motomami","OK Computer"]              ← "contiene", sin mayúsculas

curl -s "localhost:8080/api/v1/discos?anioMin=2013" | jq '[.content[] | {titulo, anio}]'


# ── Combinados: los cuatro a la vez ───────────────────────────────────────
curl -s "localhost:8080/api/v1/discos?artista=rosalía&sello=sony%20music&anioMin=2018" \
  | jq '{total: .totalElements, titulos: [.content[].titulo]}'
# { "total": 2, "titulos": ["El Mal Querer","Motomami"] }

curl -s "localhost:8080/api/v1/discos?sello=warner&anioMin=2010&sort=precio,desc" \
  | jq '[.content[] | {titulo, precio}]'
# [ {"titulo":"Random Access Memories","precio":27.90} ]


# ── Filtro + paginación: el total es el de LO FILTRADO ────────────────────
curl -s "localhost:8080/api/v1/discos?artista=daft%20punk&size=1" \
  | jq '{totalElements, totalPages}'
# { "totalElements": 2, "totalPages": 2 }


# ── Casos límite ──────────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/discos?page=500" | jq '{content, totalElements}'
curl -s -o /dev/null -w "%{http_code}\n" "localhost:8080/api/v1/discos?sort=inventado"
curl -s "localhost:8080/api/v1/discos?size=99999" | jq '.pageable.pageSize'


# ── Contar consultas: LAS DOS relaciones ──────────────────────────────────
curl -s "localhost:8080/api/v1/discos?size=20" > /dev/null
# DOS lineas "Hibernate:". Si salen 41, falta el EntityGraph;
# si salen 21, solo trae una de las dos relaciones.
```

### 9.3 · Lo que tiene que fallar

```bash
# ── 404 ───────────────────────────────────────────────────────────────────
curl -i localhost:8080/api/v1/discos/9999             # 404
curl -i -X DELETE localhost:8080/api/v1/discos/9999   # 404, NO 204


# ── 400 · validación ──────────────────────────────────────────────────────
curl -s -X POST localhost:8080/api/v1/discos \
  -H "Content-Type: application/json" \
  -d '{"titulo":"","anio":1500,"precio":0,"artista":"","sello":""}' | jq '.campos'
# {
#   "titulo":  "no debe estar vacío",
#   "anio":    "El año no puede ser anterior a 1900",
#   "precio":  "debe ser mayor que 0",
#   "artista": "El artista es obligatorio",
#   "sello":   "El sello es obligatorio"
# }


# ── 400 · el artista o el sello no existen ────────────────────────────────
curl -i -X POST localhost:8080/api/v1/discos \
  -H "Content-Type: application/json" \
  -d '{"titulo":"X","anio":2020,"precio":10,"artista":"Nadie","sello":"Warner"}'
# 400 · "El artista 'Nadie' no existe"

curl -i -X POST localhost:8080/api/v1/discos \
  -H "Content-Type: application/json" \
  -d '{"titulo":"X","anio":2020,"precio":10,"artista":"Rosalía","sello":"Nada"}'
# 400 · "El sello 'Nada' no existe"


# ── 409 · sello inactivo (R4) ─────────────────────────────────────────────
curl -i -X POST localhost:8080/api/v1/discos \
  -H "Content-Type: application/json" \
  -d '{"titulo":"X","anio":2020,"precio":10,"artista":"Rosalía","sello":"Sello Extinto"}'
# 409 · "El sello Sello Extinto ya no está activo"


# ── 409 · el mismo artista con el mismo título (R2) ───────────────────────
curl -i -X POST localhost:8080/api/v1/discos \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Motomami","anio":2024,"precio":20,"artista":"Rosalía","sello":"Warner"}'
# 409 · "Rosalía ya tiene un disco titulado Motomami"

# …pero OTRO artista sí puede: esto devuelve 201
curl -i -X POST localhost:8080/api/v1/discos \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Motomami","anio":2024,"precio":20,"artista":"Radiohead","sello":"Warner"}'


# ── 409 · borrar un artista o un sello con discos (R5) ────────────────────
curl -i -X DELETE localhost:8080/api/v1/artistas/1
# 409 · "No se puede borrar a Rosalía: tiene 2 discos"

curl -i -X DELETE localhost:8080/api/v1/sellos/2
# 409 · "No se puede borrar Warner: tiene 3 discos"
```

---

## Paso 10 · PostgreSQL y el `.jar`

```bash
docker compose up -d
SPRING_PROFILES_ACTIVE=postgres ./mvnw spring-boot:run

# Las mismas peticiones, y las tablas que ha creado Hibernate
docker compose exec postgres psql -U dwes -d discos -c '\d discos'
# Foreign-key constraints:
#     "fk_disco_artista" FOREIGN KEY (artista_id) REFERENCES artistas(id)
#     "fk_disco_sello"   FOREIGN KEY (sello_id)   REFERENCES sellos(id)
```

```bash
./mvnw clean package
java -jar target/discos-api-0.0.1-SNAPSHOT.jar
```

!!! success "Comprueba el proyecto B"
    **Las dos relaciones**

    - [ ] `Disco` tiene **dos `@ManyToOne`**, los dos `LAZY` y `optional = false`
    - [ ] El `DiscoResponse` lleva **el nombre del artista y el del sello**
    - [ ] Listar 20 discos son **2 consultas**, no 21 ni 41
    - [ ] El PATCH puede cambiar **solo una** de las dos relaciones

    **El CRUD y las reglas**

    - [ ] Los **doce endpoints** responden con el código correcto
    - [ ] 400 si el artista o el sello no existen · 409 si el sello está inactivo
    - [ ] 409 si el **mismo** artista repite título, y **201 si es otro artista**
    - [ ] 409 al borrar un artista o un sello con discos
    - [ ] El borrado de discos es **lógico**

    **Paginación y criterios**

    - [ ] `?page=`, `?size=` y `?sort=` en los tres listados
    - [ ] Los **cuatro filtros** funcionan sueltos y combinados
    - [ ] Los dos que navegan relaciones generan el `JOIN` solos
    - [ ] `?page=500` → 200 vacío · `?sort=inventado` → no 500 · `?size=99999` → recortado

    **Lo demás**

    - [ ] Arranca con **H2 y con PostgreSQL**, y `git diff src/main/java/` sale vacío
    - [ ] `grep -rn "FetchType.EAGER" src/main/java/` → **vacío**
    - [ ] El `.jar` se genera y arranca

---

## Lo que has construido

```mermaid
flowchart TB
    Cliente["curl / Bruno"] -->|"HTTP + JSON"| C["@RestController<br/>Pageable saneado"]
    C -->|DTOs| S["@Service<br/>@Transactional + reglas"]
    S --> SPEC["Specification<br/>filtros opcionales"]
    SPEC --> R["JpaRepository<br/>+ JpaSpecificationExecutor"]
    S --> R
    R --> H["Hibernate<br/>genera el SQL"]
    H --> BD[("H2 en fichero<br/>o PostgreSQL")]
    S -.->|"excepciones con @ResponseStatus"| G["@RestControllerAdvice"]
    G -.->|"400 / 404 / 409"| Cliente
```

| | Proyecto A | Proyecto B |
|---|---|---|
| Entidades | 2 | **3** |
| Relaciones | Una 1:N | **Dos 1:N** |
| Filtros | 3 | **4**, dos navegando relaciones |
| `@EntityGraph` | Una relación | **Dos** |
| Endpoints | 10 | **12** |

**Los dos tienen:** CRUD completo con PUT y PATCH, borrado lógico, paginación, ordenación saneada, criterios combinables, manejador global de errores y arranque con los dos motores.

!!! info "En la UT6 no se toca nada de esto"
    Los servicios y los repositorios que acabas de escribir atenderán también un **WebSocket** y una consulta **GraphQL**. El único cambio en el servicio será un `publishEvent`: **dos líneas**.
