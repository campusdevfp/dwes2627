# 4. Tres proyectos paso a paso

Tres APIs REST **completas**, desde cero hasta el `.jar`, con **CRUD entero, paginación, ordenación y criterios de búsqueda**.

| | Proyecto | Entidades | Relaciones | Lo que añade |
|:-:|---|:-:|---|---|
| **A** | [Funkos](#proyecto-a-funkos) | 2 | **Una 1:N**: categoría → funkos | Las capas con JPA, paginación, ordenación y tres filtros |
| **B** | [Discos](#proyecto-b-discos) | 3 | **Dos 1:N**: artista → discos, sello → discos | Dos relaciones a la vez, `@EntityGraph` doble y cuatro filtros |
| **C** | [Instituto](#proyecto-c-instituto) | 3 | **Dos 1:N encadenadas**: curso → alumnos → notas | Una relación **en cadena**, un contador con `@Modifying` y agregados con `@Query` |

**Los tres se arrancan con H2 en fichero y con PostgreSQL**, sin cambiar una línea de Java.

!!! info "Cómo se trabaja"
    No se lee: **se teclea**. Cada paso deja el proyecto arrancando, y acaba diciendo qué comprobar.

    `git commit` al final de cada paso, que es la única forma de volver atrás cuando el paso 9 rompe algo del paso 4.

!!! success "Cómo usar los tres"
    | | |
    |---|---|
    | **A · Funkos** | **Hazlo entero y despacio.** Es donde se aprenden las capas con JPA |
    | **B · Discos** | Igual, pero con **dos relaciones**. Ya vas más rápido porque el patrón se repite |
    | **C · Instituto** | **Cadena de tres tablas**, un contador y consultas de agregado. **Es el más completo**: hazlo cuando A y B te salgan solos |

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

**Los paquetes, por capas y por recurso.** Este es el proyecto terminado, fichero a fichero: cada clase que escribas en los pasos siguientes va **exactamente aquí**.

```
src/main/java/es/iesx/funkos/
├── FunkosApiApplication.java
│
├── common/
│   └── GlobalExceptionHandler.java                  paso 8
│
├── categorias/
│   ├── models/        Categoria.java                paso 3
│   ├── repositories/  CategoriasRepository.java     paso 5
│   ├── dto/           CategoriaResponse.java        paso 6
│   │                  CategoriaCreateRequest.java
│   ├── mappers/       CategoriaMapper.java          paso 7
│   ├── exceptions/    CategoriaNotFoundException.java   paso 8
│   │                  CategoriaConflictException.java
│   ├── services/      CategoriasService.java        paso 9  ← la interfaz
│   │                  CategoriasServiceImpl.java          ← la implementación
│   └── controllers/   CategoriasRestController.java paso 10
│
└── funkos/
    ├── models/        Funko.java                    paso 3
    ├── repositories/  FunkosRepository.java         paso 5
    ├── dto/           FunkoResponse.java            paso 6
    │                  FunkoCreateRequest.java
    │                  FunkoUpdateRequest.java
    ├── mappers/       FunkoMapper.java              paso 7
    ├── exceptions/    FunkoNotFoundException.java   paso 8
    │                  FunkoConflictException.java
    │                  FunkoBadRequestException.java
    ├── services/      FunkosService.java            paso 9  ← la interfaz
    │                  FunkosServiceImpl.java              ← la implementación
    └── controllers/   FunkosRestController.java     paso 10

src/main/resources/
├── application.properties                           paso 2
├── application-dev.properties
├── application-postgres.properties
├── application-prod.properties
├── data.sql                                         paso 4
└── data-postgres.sql
```

**Son 24 clases.** Si al terminar te sobra o te falta alguna, o hay una en otra carpeta, es lo primero que hay que mirar.

!!! danger "Cada clase en el paquete de SU recurso"
    `Funko`, `FunkosRepository` y `FunkosService` van en **`funkos/`**; `Categoria`, `CategoriasRepository` y `CategoriasService` van en **`categorias/`**.

    Cruzarlas **compila igual**, así que nadie avisa. Y cuando el IDE crea una clase en el paquete equivocado —por ejemplo un `Categoria` vacío dentro de `funkos/models`— acabas con **dos clases con el mismo nombre**, y el día que un `import` apunte a la que no es, el error no se parecerá en nada a la causa.

!!! info "Si `start.spring.io` te da Spring Boot 4"
    El `curl` de arriba fija la **3.5.6**, que es con la que está escrito el material. Si creas el proyecto desde la web y te sale una **4.x**, todo funciona igual salvo **un import** del paso 8, que está avisado allí.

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
@Table(name = "funkos")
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
    @JoinColumn(name = "categoria_id", nullable = false)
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
import org.springframework.data.jpa.domain.Specification;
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

    /**
     * El buscador del paso 11. Este metodo YA lo trae JpaSpecificationExecutor:
     * lo volvemos a declarar SOLO para ponerle el @EntityGraph.
     */
    @Override
    @EntityGraph(attributePaths = {"categoria"})
    Page<Funko> findAll(Specification<Funko> spec, Pageable pageable);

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
    | `findAll(Specification, Pageable)` redeclarado | Ya existía; se repite **solo para ponerle el `@EntityGraph`** al buscador del paso 11 |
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

!!! danger "Cuidado con dos `import` de esta clase"
    **`PropertyReferenceException` cambió de paquete en Spring Boot 4.** Usa el de tu versión:

    | Tu proyecto | El import |
    |---|---|
    | **Spring Boot 3.x** *(el del `curl` del paso 1)* | `import org.springframework.data.mapping.PropertyReferenceException;` |
    | **Spring Boot 4.x** | `import org.springframework.data.core.PropertyReferenceException;` |

    Si pones el que no es, el error es `cannot find symbol` en ese import y nada más. La versión la ves en el `<parent>` del `pom.xml`.

    Y el otro de siempre:

    ```java
    import org.springframework.transaction.annotation.Transactional;      // ✅
    // NO: jakarta.transaction.Transactional  ← no tiene readOnly
    ```

!!! success "Tus excepciones NO van aquí"
    `FunkoNotFoundException` y las demás llevan su `@ResponseStatus` en la propia clase: **Spring las traduce solas**.

    En esta clase solo van los errores de **hablar HTTP**, que son los que no puedes anotar porque no son tus clases.

---

## Paso 9 · El servicio: el CRUD completo

!!! warning "Antes de empezar: cada clase, en SU paquete"
    Es el fallo de organización más repetido, y el proyecto **compila igual**, así que no avisa nada:

    ```
    funkos/services/FunkosService.java          ✅   categorias/services/CategoriasService.java      ✅
    funkos/services/FunkosServiceImpl.java      ✅   categorias/services/CategoriasServiceImpl.java  ✅

    categorias/services/FunkosServiceImpl.java  ❌   funkos/services/CategoriasService.java          ❌
    ```

    Y **no puede haber dos clases `Categoria`**. Si el IDE te ha creado una vacía en otro paquete, bórrala: el día que un `import` apunte a la que no es, el error no se parecerá en nada a la causa.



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

```java title="categorias/services/CategoriasService.java"
package es.iesx.funkos.categorias.services;

import es.iesx.funkos.categorias.dto.*;
import org.springframework.data.domain.*;

public interface CategoriasService {
    Page<CategoriaResponse> findAll(Pageable pageable);
    CategoriaResponse findById(Long id);
    CategoriaResponse save(CategoriaCreateRequest request);
    void deleteById(Long id);
}
```

!!! warning "`@Transactional`, en la implementación"
    La interfaz **solo declara los métodos**. `@Transactional` y `@Override` van en la clase que la implementa.

    Si lo pones también en la interfaz **funciona igual** —Spring lo encuentra en los dos sitios—, pero tenerlo en dos lugares es la forma más fácil de que un día no coincidan. **Un solo sitio, y siempre el mismo: la implementación.**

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

!!! danger "Los `@Transactional` no son decorativos: sin ellos, tres cosas se rompen"
    | Método | Si le falta `@Transactional` |
    |---|---|
    | `findById` | **`LazyInitializationException`**: el mapeador lee `getCategoria()` con la sesión ya cerrada |
    | `replace` y `update` | **El cambio no se guarda.** Devuelven 200, pero fuera de transacción no hay *dirty checking*: la entidad está *detached* y los `setters` no llegan a la base de datos |
    | `deleteById` | **`TransactionRequiredException`**: el `@Modifying` del repositorio exige transacción en quien lo llama |

    Los dos peores son los del medio, porque **la API responde 200 y parece que funciona**. Se detecta haciendo un PATCH y volviendo a pedir el recurso.

!!! danger "Si `@Transactional(readOnly = true)` no compila, es el `import`"
    Hay **dos** anotaciones que se llaman `@Transactional`, y el IDE propone antes la que no sirve:

    | Import | ¿Tiene `readOnly`? |
    |---|---|
    | `jakarta.transaction.Transactional` | ❌ **No** |
    | **`org.springframework.transaction.annotation.Transactional`** | ✅ **Sí** |

    ```
    error: annotation @Transactional does not have an attribute named readOnly
    ```

    Lo que despista es que **los métodos con `@Transactional` a secas sí compilan con las dos**, así que el error sale solo en los de lectura.

    En IntelliJ: borra el import, pon el cursor sobre la anotación y <kbd>Alt</kbd>+<kbd>Intro</kbd> → elige la de `org.springframework`.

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
                orden.isEmpty() ? Sort.by("id") : Sort.by(orden).and(Sort.by("id")));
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

**Y el método en la implementación.** Necesita tres `import` más en `FunkosServiceImpl`:

```java
import org.springframework.data.jpa.domain.Specification;
import java.math.BigDecimal;
import java.util.Optional;
```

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

**2 · Y en el controlador, este método SUSTITUYE al `findAll` del paso 10.** Borra aquel y pon este, con dos `import` más (`java.math.BigDecimal` y `java.util.Optional`):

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

!!! danger "No dejes los dos `@GetMapping` a la vez"
    `findAll` y `buscar` responden a **la misma ruta y el mismo verbo**, `GET /api/v1/funkos`. Si están los dos, la aplicación **no arranca**:

    ```
    Ambiguous mapping. Cannot map 'funkosRestController' method … to {GET [/api/v1/funkos]}:
    There is already 'funkosRestController' bean method … mapped.
    ```

    Sin filtros, `buscar` devuelve lo mismo que `findAll`, así que no se pierde nada.

!!! danger "El `deleted = false` va en la condición BASE"
    Si lo pusieras dentro de uno de los `if`, en cuanto el cliente no mandara ese filtro **los funkos borrados volverían a aparecer**. Por eso se escribe una vez, antes de todos los `if`.

!!! warning "Por qué el repositorio redeclara `findAll(spec, pageable)`"
    El mapeador lee `getCategoria().getNombre()`. Sin nada más, el buscador haría **una consulta para la página y otra por cada funko** para ir a buscar su categoría: el N+1.

    Por eso en el [paso 5](#paso-5-los-repositorios) el repositorio vuelve a declarar ese método **solo para ponerle el `@EntityGraph`**:

    ```java
    @Override
    @EntityGraph(attributePaths = {"categoria"})
    Page<Funko> findAll(Specification<Funko> spec, Pageable pageable);
    ```

    No hay que escribir nada más: la `Specification` del servicio no cambia. Se comprueba contando las líneas `Hibernate:` del log: con `?size=20` tienen que salir **dos**, la de la página y la del `count`.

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
# Si salen veintiuna, falta el @EntityGraph del findAll(spec, pageable).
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
| **6** | Las excepciones y el manejador de errores | |
| **7** | El servicio: CRUD y **dos relaciones que resolver** | ✅ |
| **8** | Los controladores, **los tres** | |
| **9** | **Cuatro filtros**, dos de ellos navegando relaciones | ✅ |
| **10** | Probarlo todo |  |
| **11** | PostgreSQL y el `.jar` | |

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

**Los paquetes.** El proyecto terminado, fichero a fichero: cada clase de los pasos siguientes va **exactamente aquí**.

```
src/main/java/es/iesx/discos/
├── DiscosApiApplication.java
│
├── common/
│   └── GlobalExceptionHandler.java                  paso 6
│
├── artistas/
│   ├── models/        Artista.java                  paso 2
│   ├── repositories/  ArtistasRepository.java       paso 4
│   ├── dto/           ArtistaResponse.java          paso 5
│   │                  ArtistaCreateRequest.java
│   ├── mappers/       ArtistaMapper.java            paso 5
│   ├── exceptions/    ArtistaNotFoundException.java paso 6
│   │                  ArtistaConflictException.java
│   ├── services/      ArtistasService.java          paso 7  ← la interfaz
│   │                  ArtistasServiceImpl.java            ← la implementación
│   └── controllers/   ArtistasRestController.java   paso 8
│
├── sellos/
│   ├── models/        Sello.java                    paso 2
│   ├── repositories/  SellosRepository.java         paso 4
│   ├── dto/           SelloResponse.java            paso 5
│   │                  SelloCreateRequest.java
│   ├── mappers/       SelloMapper.java              paso 5
│   ├── exceptions/    SelloNotFoundException.java   paso 6
│   │                  SelloConflictException.java
│   ├── services/      SellosService.java            paso 7
│   │                  SellosServiceImpl.java
│   └── controllers/   SellosRestController.java     paso 8
│
└── discos/
    ├── models/        Disco.java                    paso 2
    ├── repositories/  DiscosRepository.java         paso 4
    ├── dto/           DiscoResponse.java            paso 5
    │                  DiscoCreateRequest.java
    │                  DiscoUpdateRequest.java
    ├── mappers/       DiscoMapper.java              paso 5
    ├── exceptions/    DiscoNotFoundException.java   paso 6
    │                  DiscoConflictException.java
    │                  DiscoBadRequestException.java
    ├── services/      DiscosService.java            paso 7  (+ los filtros, paso 9)
    │                  DiscosServiceImpl.java
    └── controllers/   DiscosRestController.java     paso 8

src/main/resources/
├── application.properties  ·  application-dev.properties
├── application-postgres.properties  ·  application-prod.properties
├── data.sql                                         paso 3
└── data-postgres.sql
```

**Son 34 clases**: 10 en `artistas`, 10 en `sellos`, 12 en `discos` y las 2 de siempre. `Artista` y `Sello` son **idénticos en estructura**: escribe uno y copia el otro cambiando los nombres.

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
@Table(name = "discos")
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
    @JoinColumn(name = "artista_id", nullable = false)
    private Artista artista;

    /** RELACION 2 · el sello que lo edita. */
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "sello_id", nullable = false)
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
    Dos `@ManyToOne`, los dos `LAZY`, los dos `optional = false`, cada uno con su `@JoinColumn`.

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
// imports: los mismos del FunkosRepository del proyecto A, Specification incluido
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

    /** El buscador del paso 9: se redeclara SOLO para ponerle el @EntityGraph. */
    @Override
    @EntityGraph(attributePaths = {"artista", "sello"})
    Page<Disco> findAll(Specification<Disco> spec, Pageable pageable);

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

## Paso 6 · Las excepciones y el manejador de errores

**Tres por cada recurso, igual que en el proyecto A.**

```java title="discos/exceptions/"
@ResponseStatus(HttpStatus.NOT_FOUND)
public class DiscoNotFoundException extends RuntimeException {
    public DiscoNotFoundException(Long id) {
        super("No se ha encontrado el disco con id: " + id);
    }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class DiscoConflictException extends RuntimeException {
    public DiscoConflictException(String mensaje) { super(mensaje); }
}

@ResponseStatus(HttpStatus.BAD_REQUEST)
public class DiscoBadRequestException extends RuntimeException {
    public DiscoBadRequestException(String mensaje) { super(mensaje); }
}
```

```java title="artistas/exceptions/ y sellos/exceptions/"
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ArtistaNotFoundException extends RuntimeException {
    public ArtistaNotFoundException(Long id) {
        super("No se ha encontrado el artista con id: " + id);
    }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class ArtistaConflictException extends RuntimeException {
    public ArtistaConflictException(String mensaje) { super(mensaje); }
}

// Y los dos equivalentes para Sello:
//   SelloNotFoundException  ·  SelloConflictException
```

**El `GlobalExceptionHandler` es exactamente el mismo del proyecto A**, sin cambiar una línea: validación, JSON ilegible, tipo erróneo, `?sort=` inventado e integridad de la tabla.

!!! success "Comprueba el paso 6"
    `grep -rn "ResponseStatusException" src/main/java/` → **vacío**. Si aparece, es que alguna regla está devolviendo HTTP desde el servicio en vez de lanzar una excepción propia.

---

## Paso 7 · El servicio: dos relaciones que resolver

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

```java title="artistas/services/ArtistasService.java y sellos/services/SellosService.java"
public interface ArtistasService {
    Page<ArtistaResponse> findAll(Optional<String> pais, Pageable pageable);
    ArtistaResponse findById(Long id);
    ArtistaResponse save(ArtistaCreateRequest request);
    void deleteById(Long id);
}

public interface SellosService {
    Page<SelloResponse> findAll(Optional<Boolean> activo, Pageable pageable);
    SelloResponse findById(Long id);
    SelloResponse save(SelloCreateRequest request);
    void deleteById(Long id);
}
```

```java title="artistas/services/ArtistasServiceImpl.java"
@Service
public class ArtistasServiceImpl implements ArtistasService {

    private final ArtistasRepository repositorio;
    private final DiscosRepository discosRepository;
    private final ArtistaMapper mapper;

    public ArtistasServiceImpl(ArtistasRepository repositorio,
                               DiscosRepository discosRepository,
                               ArtistaMapper mapper) {
        this.repositorio = repositorio;
        this.discosRepository = discosRepository;
        this.mapper = mapper;
    }

    @Override
    @Transactional(readOnly = true)
    public Page<ArtistaResponse> findAll(Optional<String> pais, Pageable pageable) {
        var pagina = pais.isPresent()
                ? repositorio.findByPaisIgnoreCase(pais.get(), pageable)
                : repositorio.findAll(pageable);

        return pagina.map(a -> mapper.toResponse(
                a, discosRepository.countByArtistaIdAndDeletedFalse(a.getId())));
    }

    @Override
    @Transactional(readOnly = true)
    public ArtistaResponse findById(Long id) {
        var artista = repositorio.findById(id)
                .orElseThrow(() -> new ArtistaNotFoundException(id));

        return mapper.toResponse(
                artista, discosRepository.countByArtistaIdAndDeletedFalse(id));
    }

    @Override
    @Transactional
    public ArtistaResponse save(ArtistaCreateRequest request) {
        if (repositorio.existsByNombreIgnoreCase(request.nombre())) {
            throw new ArtistaConflictException("Ya existe el artista " + request.nombre());
        }
        return mapper.toResponse(repositorio.save(mapper.toModel(request)), 0);
    }

    /** R5 · un artista con discos NO se borra. */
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
}
```

```java title="sellos/services/SellosServiceImpl.java"
@Service
public class SellosServiceImpl implements SellosService {

    private final SellosRepository repositorio;
    private final DiscosRepository discosRepository;
    private final SelloMapper mapper;

    public SellosServiceImpl(SellosRepository repositorio,
                             DiscosRepository discosRepository,
                             SelloMapper mapper) {
        this.repositorio = repositorio;
        this.discosRepository = discosRepository;
        this.mapper = mapper;
    }

    @Override
    @Transactional(readOnly = true)
    public Page<SelloResponse> findAll(Optional<Boolean> activo, Pageable pageable) {
        var pagina = activo.isPresent()
                ? repositorio.findByActivo(activo.get(), pageable)
                : repositorio.findAll(pageable);

        return pagina.map(s -> mapper.toResponse(
                s, discosRepository.countBySelloIdAndDeletedFalse(s.getId())));
    }

    @Override
    @Transactional(readOnly = true)
    public SelloResponse findById(Long id) {
        var sello = repositorio.findById(id)
                .orElseThrow(() -> new SelloNotFoundException(id));

        return mapper.toResponse(sello, discosRepository.countBySelloIdAndDeletedFalse(id));
    }

    @Override
    @Transactional
    public SelloResponse save(SelloCreateRequest request) {
        if (repositorio.existsByNombreIgnoreCase(request.nombre())) {
            throw new SelloConflictException("Ya existe el sello " + request.nombre());
        }
        return mapper.toResponse(repositorio.save(mapper.toModel(request)), 0);
    }

    /** R5 · un sello con discos NO se borra. */
    @Override
    @Transactional
    public void deleteById(Long id) {
        var sello = repositorio.findById(id)
                .orElseThrow(() -> new SelloNotFoundException(id));

        long discos = discosRepository.countBySelloIdAndDeletedFalse(id);
        if (discos > 0) {
            throw new SelloConflictException(
                    "No se puede borrar %s: tiene %d discos"
                            .formatted(sello.getNombre(), discos));
        }

        repositorio.deleteById(id);
    }
}
```

!!! info "El `SelloMapper` y el `ArtistaMapper` necesitan el recuento"
    Los dos `toResponse` reciben el número de discos como segundo argumento, y **ese número lo calcula una consulta** (`countByArtistaIdAndDeletedFalse`), nunca un `stream` en Java.


!!! success "Lo que cambia respecto al proyecto A"
    | | Proyecto A | Proyecto B |
    |---|---|---|
    | Relaciones que resolver | Una (`buscarCategoria`) | **Dos** (`buscarArtista` y `buscarSello`) |
    | En el PATCH | Una puede venir `null` | **Las dos** pueden venir `null`, por separado |
    | Regla de unicidad | Un nombre global | **Título + artista**: dos campos a la vez |
    | Regla extra | — | **El sello tiene que estar activo** |

    **Y el patrón es idéntico:** buscar → comprobar reglas → mapear → dejar que Hibernate persista.

---

## Paso 8 · Los controladores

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
                              orden.isEmpty() ? Sort.by("id") : Sort.by(orden).and(Sort.by("id")));
    }
}
```

---

```java title="artistas/controllers/ArtistasRestController.java"
@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/artistas")
public class ArtistasRestController {

    private final ArtistasService servicio;

    public ArtistasRestController(ArtistasService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<ArtistaResponse>> findAll(
            @RequestParam Optional<String> pais,
            @PageableDefault(size = 20, sort = "nombre") Pageable pageable) {

        return ResponseEntity.ok(servicio.findAll(pais, sanear(pageable)));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ArtistaResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<ArtistaResponse> save(@Valid @RequestBody ArtistaCreateRequest dto) {
        var creado = servicio.save(dto);
        return ResponseEntity
                .created(URI.create("/api/v1/artistas/" + creado.id()))
                .body(creado);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable Long id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }

    private Pageable sanear(Pageable p) {
        var permitidos = Set.of("id", "nombre", "pais");
        var orden = p.getSort().stream()
                .filter(o -> permitidos.contains(o.getProperty()))
                .toList();
        return PageRequest.of(p.getPageNumber(), Math.min(p.getPageSize(), 100),
                              orden.isEmpty() ? Sort.by("nombre") : Sort.by(orden).and(Sort.by("id")));
    }
}
```

```java title="sellos/controllers/SellosRestController.java"
@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/sellos")
public class SellosRestController {

    private final SellosService servicio;

    public SellosRestController(SellosService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<SelloResponse>> findAll(
            @RequestParam Optional<Boolean> activo,
            @PageableDefault(size = 20, sort = "nombre") Pageable pageable) {

        return ResponseEntity.ok(servicio.findAll(activo, sanear(pageable)));
    }

    @GetMapping("/{id}")
    public ResponseEntity<SelloResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<SelloResponse> save(@Valid @RequestBody SelloCreateRequest dto) {
        var creado = servicio.save(dto);
        return ResponseEntity
                .created(URI.create("/api/v1/sellos/" + creado.id()))
                .body(creado);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable Long id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }

    private Pageable sanear(Pageable p) {
        var permitidos = Set.of("id", "nombre", "activo");
        var orden = p.getSort().stream()
                .filter(o -> permitidos.contains(o.getProperty()))
                .toList();
        return PageRequest.of(p.getPageNumber(), Math.min(p.getPageSize(), 100),
                              orden.isEmpty() ? Sort.by("nombre") : Sort.by(orden).and(Sort.by("id")));
    }
}
```

!!! success "Comprueba el paso 8 · los tres controladores"
    ```bash
    curl -s "localhost:8080/api/v1/discos?size=2"    | jq '.totalElements'
    curl -s "localhost:8080/api/v1/artistas?size=2"  | jq '.totalElements'
    curl -s "localhost:8080/api/v1/sellos?size=2"    | jq '.totalElements'
    ```

    **Los tres devuelven un `Page`.** Un listado que devuelva una `List` suelta es el error que se penaliza en el examen.

---

## Paso 9 · Cuatro filtros, dos navegando relaciones

```java title="discos/services/DiscosServiceImpl.java"
@Override
@Transactional(readOnly = true)
public Page<DiscoResponse> buscar(Optional<String> artista,
                                  Optional<String> sello,
                                  Optional<String> titulo,
                                  Optional<Integer> anioMin,
                                  Pageable pageable) {

    // 1 · base: los no borrados. SIEMPRE se aplica
    Specification<Disco> spec = (root, query, cb) -> cb.isFalse(root.get("deleted"));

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

    // 3 · criterios Y paginacion. El @EntityGraph del repositorio trae
    //     el artista y el sello en la misma consulta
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

!!! danger "El N+1 del buscador, y por qué no aparece aquí"
    El mapeador lee `getArtista().getNombre()` **y** `getSello().getNombre()`. Sin nada más, con 20 discos el buscador haría **41 consultas**.

    No aparece porque en el paso 4 el repositorio **redeclara `findAll(Specification, Pageable)` solo para ponerle el `@EntityGraph`** con las dos relaciones. La `Specification` no tiene que saber nada de eso: solo filtra.

    Se comprueba con el log: con `?size=20` salen **dos** líneas `Hibernate:`, la de la página y la del `count`.

---

## Paso 10 · Probarlo todo

### 10.1 · El CRUD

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

### 10.2 · Paginación, ordenación y los cuatro filtros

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

### 10.3 · Lo que tiene que fallar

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

## Paso 11 · PostgreSQL y el `.jar`

```bash
docker compose up -d
SPRING_PROFILES_ACTIVE=postgres ./mvnw spring-boot:run

# Las mismas peticiones, y las tablas que ha creado Hibernate
docker compose exec postgres psql -U dwes -d discos -c '\d discos'
# Foreign-key constraints:            ← los nombres los pone Hibernate
#     "fkXXXX…" FOREIGN KEY (artista_id) REFERENCES artistas(id)
#     "fkYYYY…" FOREIGN KEY (sello_id)   REFERENCES sellos(id)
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

# Proyecto C · Instituto

**Tres tablas en cadena**: un curso tiene alumnos, y cada alumno tiene notas.

```
curso ──1:N──> alumno ──1:N──> nota
```

Es la forma más común en una aplicación real: una entidad que cuelga de otra, que a su vez cuelga de una tercera.

```
GET    /api/v1/alumnos?page=0&size=20&sort=apellidos,asc&curso=2DAW&apellidos=gar&notaMin=5
GET    /api/v1/alumnos/{id}
POST   /api/v1/alumnos
PUT    /api/v1/alumnos/{id}
PATCH  /api/v1/alumnos/{id}
DELETE /api/v1/alumnos/{id}          ← baja lógica

POST   /api/v1/alumnos/{id}/notas    ← añade una nota al alumno
GET    /api/v1/alumnos/{id}/notas

GET    /api/v1/cursos?page=0&size=20&sort=codigo,asc
GET    /api/v1/cursos/{id}
POST   /api/v1/cursos
DELETE /api/v1/cursos/{id}
GET    /api/v1/cursos/estadisticas   ← nota media y recuento POR CURSO
```

| Paso | Qué se hace | Lo nuevo |
|:-:|---|---|
| **1** | El modelo de datos: tres tablas en cadena | **La cadena** |
| **2** | Las entidades | Un `@ManyToOne` **en cada eslabón** |
| **3** | Los datos de prueba | |
| **4** | Los repositorios | **Un `@Query` de agregado** y un `@Modifying` de contador |
| **5** | DTOs y mapeadores | Un DTO que **no viene de una entidad** |
| **6** | Excepciones y manejador | |
| **7** | El servicio: CRUD, reglas y **el contador de matriculados** | ✅ |
| **8** | Los controladores | |
| **9** | **Filtros, uno de ellos sobre el curso** | ✅ |
| **10** | Probarlo todo | |
| **11** | PostgreSQL y el `.jar` | |

---

## Paso 1 · El modelo de datos

```mermaid
erDiagram
    CURSOS  ||--o{ ALUMNOS : "matricula a"
    ALUMNOS ||--o{ NOTAS   : "tiene"

    CURSOS {
        bigint id PK
        varchar_10 codigo "UNIQUE"
        varchar_120 nombre
        int plazas
        int matriculados "contador"
    }

    ALUMNOS {
        bigint id PK
        varchar_12 expediente "UNIQUE"
        varchar_80 nombre
        varchar_120 apellidos
        bigint curso_id FK
        boolean activo
        timestamp created_at
        timestamp updated_at
    }

    NOTAS {
        bigint id PK
        varchar_60 asignatura
        double valor "de 0 a 10"
        date fecha
        bigint alumno_id FK
    }
```

!!! success "La cadena, explicada"
    | | Mira hacia | Por qué |
    |---|---|---|
    | `Alumno` | **`@ManyToOne` a `Curso`** | La clave ajena está en `alumnos` |
    | `Nota` | **`@ManyToOne` a `Alumno`** | La clave ajena está en `notas` |

    **Para llegar del curso a las notas hay dos saltos.** Eso significa que, si un listado de alumnos quisiera mostrar las notas, serías tú quien decide cuándo traerlas: es el caso donde más fácil es provocar un N+1 sin darse cuenta.

    Por eso aquí **las notas se piden aparte**, en su propio endpoint, y el listado de alumnos solo trae el curso.

```bash
curl https://start.spring.io/starter.zip \
  -d dependencies=web,validation,data-jpa,h2,postgresql,devtools \
  -d type=maven-project -d javaVersion=25 -d bootVersion=3.5.6 \
  -d groupId=es.iesx -d artifactId=instituto-api -d packageName=es.iesx.instituto \
  -o instituto-api.zip && unzip instituto-api.zip -d instituto-api && cd instituto-api
```

**La configuración es la misma del proyecto A**, cambiando el nombre de la base de datos por `instituto`.

**Los paquetes.** El proyecto terminado, fichero a fichero:

```
src/main/java/es/iesx/instituto/
├── InstitutoApiApplication.java
│
├── common/
│   └── GlobalExceptionHandler.java                  paso 6
│
├── cursos/
│   ├── models/        Curso.java                    paso 2
│   ├── repositories/  CursosRepository.java         paso 4
│   ├── dto/           CursoResponse.java            paso 5
│   │                  CursoCreateRequest.java
│   │                  EstadisticaResponse.java      ← no viene de ninguna entidad
│   ├── mappers/       CursoMapper.java              paso 5
│   ├── exceptions/    CursoNotFoundException.java   paso 6
│   │                  CursoConflictException.java
│   ├── services/      CursosService.java            paso 7  ← la interfaz
│   │                  CursosServiceImpl.java              ← la implementación
│   └── controllers/   CursosRestController.java     paso 8
│
├── alumnos/
│   ├── models/        Alumno.java                   paso 2
│   ├── repositories/  AlumnosRepository.java        paso 4
│   ├── dto/           AlumnoResponse.java           paso 5
│   │                  AlumnoCreateRequest.java
│   │                  AlumnoUpdateRequest.java
│   ├── mappers/       AlumnoMapper.java             paso 5
│   ├── exceptions/    AlumnoNotFoundException.java  paso 6
│   │                  AlumnoConflictException.java
│   │                  AlumnoBadRequestException.java
│   ├── services/      AlumnosService.java           paso 7  (+ los filtros, paso 9)
│   │                  AlumnosServiceImpl.java
│   └── controllers/   AlumnosRestController.java    paso 8  ← también las rutas /{id}/notas
│
└── notas/                                           ← sin servicio ni controlador
    ├── models/        Nota.java                     paso 2
    ├── repositories/  NotasRepository.java          paso 4
    ├── dto/           NotaResponse.java             paso 5
    │                  NotaCreateRequest.java
    └── mappers/       NotaMapper.java               paso 5

src/main/resources/
├── application.properties  ·  application-dev.properties
├── application-postgres.properties  ·  application-prod.properties
├── data.sql                                         paso 3
└── data-postgres.sql
```

**Son 30 clases**: 11 en `cursos`, 12 en `alumnos`, 5 en `notas` y las 2 de siempre.

!!! info "`notas` no tiene servicio ni controlador propios"
    Una nota **no existe sin su alumno**: se crea desde `POST /alumnos/{id}/notas` y se consulta desde `GET /alumnos/{id}/notas`.

    Es una decisión de diseño que se ve mucho: la entidad «débil» de una cadena se gestiona **desde su padre**.

---

## Paso 2 · Las entidades

```java title="cursos/models/Curso.java"
package es.iesx.instituto.cursos.models;

import jakarta.persistence.*;

@Entity
@Table(name = "cursos")
public class Curso {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 10)
    private String codigo;

    @Column(nullable = false, length = 120)
    private String nombre;

    @Column(nullable = false)
    private Integer plazas;

    /** Contador: lo lleva una @Query, no un setter. */
    @Column(nullable = false)
    private Integer matriculados = 0;

    protected Curso() {}

    public Curso(String codigo, String nombre, Integer plazas) {
        this.codigo = codigo;
        this.nombre = nombre;
        this.plazas = plazas;
    }

    public Long getId()             { return id; }
    public String getCodigo()       { return codigo; }
    public String getNombre()       { return nombre; }
    public Integer getPlazas()      { return plazas; }
    public Integer getMatriculados(){ return matriculados; }

    public void setNombre(String nombre)   { this.nombre = nombre; }
    public void setPlazas(Integer plazas)  { this.plazas = plazas; }
}
```

```java title="alumnos/models/Alumno.java"
package es.iesx.instituto.alumnos.models;

import es.iesx.instituto.cursos.models.Curso;
import jakarta.persistence.*;
import java.time.LocalDateTime;

@Entity
@Table(name = "alumnos")
public class Alumno {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 12)
    private String expediente;

    @Column(nullable = false, length = 80)
    private String nombre;

    @Column(nullable = false, length = 120)
    private String apellidos;

    /** ESLABON 1 de la cadena. */
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "curso_id", nullable = false)
    private Curso curso;

    @Column(nullable = false)
    private boolean activo = true;

    @Column(name = "created_at", updatable = false)
    private LocalDateTime createdAt = LocalDateTime.now();

    @Column(name = "updated_at")
    private LocalDateTime updatedAt = LocalDateTime.now();

    protected Alumno() {}

    public Alumno(String expediente, String nombre, String apellidos, Curso curso) {
        this.expediente = expediente;
        this.nombre = nombre;
        this.apellidos = apellidos;
        this.curso = curso;
    }

    @PreUpdate
    void alActualizar() { this.updatedAt = LocalDateTime.now(); }

    public Long getId()                 { return id; }
    public String getExpediente()       { return expediente; }
    public String getNombre()           { return nombre; }
    public String getApellidos()        { return apellidos; }
    public Curso getCurso()             { return curso; }
    public boolean isActivo()           { return activo; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public LocalDateTime getUpdatedAt() { return updatedAt; }

    public void setNombre(String nombre)        { this.nombre = nombre; }
    public void setApellidos(String apellidos)  { this.apellidos = apellidos; }
    public void setCurso(Curso curso)           { this.curso = curso; }
    public void setActivo(boolean activo)       { this.activo = activo; }
}
```

```java title="notas/models/Nota.java"
package es.iesx.instituto.notas.models;

import es.iesx.instituto.alumnos.models.Alumno;
import jakarta.persistence.*;
import java.time.LocalDate;

@Entity
@Table(name = "notas")
public class Nota {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, length = 60)
    private String asignatura;

    @Column(nullable = false)
    private Double valor;

    @Column(nullable = false)
    private LocalDate fecha;

    /** ESLABON 2 de la cadena. */
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "alumno_id", nullable = false)
    private Alumno alumno;

    protected Nota() {}

    public Nota(String asignatura, Double valor, LocalDate fecha, Alumno alumno) {
        this.asignatura = asignatura;
        this.valor = valor;
        this.fecha = fecha;
        this.alumno = alumno;
    }

    public Long getId()          { return id; }
    public String getAsignatura(){ return asignatura; }
    public Double getValor()     { return valor; }
    public LocalDate getFecha()  { return fecha; }
    public Alumno getAlumno()    { return alumno; }

    public void setAsignatura(String asignatura) { this.asignatura = asignatura; }
    public void setValor(Double valor)           { this.valor = valor; }
}
```

!!! success "Tres entidades, dos `@ManyToOne`, ningún `@OneToMany`"
    Igual que en los proyectos A y B: **la relación se declara en el lado que tiene la clave ajena**, y el lado inverso no hace falta porque para contar o listar se pregunta al repositorio del otro.

!!! warning "`Double` para la nota, no `double`"
    Una nota puede no existir todavía. Con el tipo primitivo `double`, un valor ausente sería `0.0` — y un 0 no es lo mismo que «sin calificar».

---

## Paso 3 · Los datos de prueba

```sql title="src/main/resources/data.sql — H2"
MERGE INTO cursos (id, codigo, nombre, plazas, matriculados) KEY(id) VALUES
  (1, '1DAW', 'Primero de DAW', 30, 0),
  (2, '2DAW', 'Segundo de DAW', 25, 0),
  (3, '1ASIR','Primero de ASIR', 30, 0);

MERGE INTO alumnos (id, expediente, nombre, apellidos, curso_id,
                    activo, created_at, updated_at) KEY(id) VALUES
  (1, 'EXP-0001', 'Lucía', 'García Soto',   2, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (2, 'EXP-0002', 'Marc',  'Puig Ferrer',   2, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (3, 'EXP-0003', 'Aitor', 'Gaztelu Mendi', 1, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (4, 'EXP-0004', 'Sara',  'Nieto Ramos',   3, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP);

MERGE INTO notas (id, asignatura, valor, fecha, alumno_id) KEY(id) VALUES
  (1, 'DWES', 8.5, '2026-01-20', 1),
  (2, 'DWEC', 7.0, '2026-01-21', 1),
  (3, 'DWES', 5.5, '2026-01-20', 2),
  (4, 'DWES', 9.0, '2026-01-20', 3);

UPDATE cursos SET matriculados =
  (SELECT count(*) FROM alumnos a WHERE a.curso_id = cursos.id AND a.activo = true);

ALTER TABLE cursos  ALTER COLUMN id RESTART WITH 4;
ALTER TABLE alumnos ALTER COLUMN id RESTART WITH 5;
ALTER TABLE notas   ALTER COLUMN id RESTART WITH 5;
```

```sql title="src/main/resources/data-postgres.sql — PostgreSQL"
INSERT INTO cursos (id, codigo, nombre, plazas, matriculados) VALUES
  (1, '1DAW', 'Primero de DAW', 30, 0),
  (2, '2DAW', 'Segundo de DAW', 25, 0),
  (3, '1ASIR','Primero de ASIR', 30, 0)
ON CONFLICT (id) DO NOTHING;

INSERT INTO alumnos (id, expediente, nombre, apellidos, curso_id,
                     activo, created_at, updated_at) VALUES
  (1, 'EXP-0001', 'Lucía', 'García Soto',   2, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (2, 'EXP-0002', 'Marc',  'Puig Ferrer',   2, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (3, 'EXP-0003', 'Aitor', 'Gaztelu Mendi', 1, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP),
  (4, 'EXP-0004', 'Sara',  'Nieto Ramos',   3, true, CURRENT_TIMESTAMP, CURRENT_TIMESTAMP)
ON CONFLICT (id) DO NOTHING;

INSERT INTO notas (id, asignatura, valor, fecha, alumno_id) VALUES
  (1, 'DWES', 8.5, '2026-01-20', 1),
  (2, 'DWEC', 7.0, '2026-01-21', 1),
  (3, 'DWES', 5.5, '2026-01-20', 2),
  (4, 'DWES', 9.0, '2026-01-20', 3)
ON CONFLICT (id) DO NOTHING;

UPDATE cursos c SET matriculados =
  (SELECT count(*) FROM alumnos a WHERE a.curso_id = c.id AND a.activo = true);

SELECT setval('cursos_id_seq',  (SELECT COALESCE(MAX(id),0)+1 FROM cursos),  false);
SELECT setval('alumnos_id_seq', (SELECT COALESCE(MAX(id),0)+1 FROM alumnos), false);
SELECT setval('notas_id_seq',   (SELECT COALESCE(MAX(id),0)+1 FROM notas),   false);
```

!!! info "El `UPDATE cursos SET matriculados = (SELECT count…)` del final"
    Deja el contador cuadrado con los alumnos que acabas de insertar. **Sin él arrancarías con los tres cursos a 0** y la regla de las plazas dejaría matricular de más.

---

## Paso 4 · Los repositorios

```java title="cursos/repositories/CursosRepository.java"
public interface CursosRepository extends JpaRepository<Curso, Long> {

    Optional<Curso> findByCodigoIgnoreCase(String codigo);

    boolean existsByCodigoIgnoreCase(String codigo);

    /** Suma o resta uno al contador, sin leer la entidad. */
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("UPDATE Curso c SET c.matriculados = c.matriculados + :incremento WHERE c.id = :id")
    int cambiarMatriculados(@Param("id") Long id, @Param("incremento") int incremento);
}
```

```java title="alumnos/repositories/AlumnosRepository.java"
// imports: los mismos del FunkosRepository del proyecto A, Specification incluido
public interface AlumnosRepository
        extends JpaRepository<Alumno, Long>,
                JpaSpecificationExecutor<Alumno> {

    Optional<Alumno> findByIdAndActivoTrue(Long id);

    boolean existsByExpedienteIgnoreCase(String expediente);

    long countByCursoIdAndActivoTrue(Long cursoId);

    /** Listado paginado trayendo el curso en la MISMA consulta. */
    @EntityGraph(attributePaths = {"curso"})
    Page<Alumno> findByActivoTrue(Pageable pageable);

    /** El buscador del paso 9: se redeclara SOLO para ponerle el @EntityGraph. */
    @Override
    @EntityGraph(attributePaths = {"curso"})
    Page<Alumno> findAll(Specification<Alumno> spec, Pageable pageable);
}
```

```java title="notas/repositories/NotasRepository.java"
public interface NotasRepository extends JpaRepository<Nota, Long> {

    List<Nota> findByAlumnoIdOrderByFechaDesc(Long alumnoId);

    long countByAlumnoId(Long alumnoId);

    /** Nota media de UN alumno. Devuelve null si no tiene notas. */
    @Query("SELECT avg(n.valor) FROM Nota n WHERE n.alumno.id = :alumnoId")
    Double mediaDe(@Param("alumnoId") Long alumnoId);

    /**
     * Las medias de VARIOS alumnos de una vez: para el listado paginado.
     * Cada fila es [ id del alumno, su media ].
     */
    @Query("""
           SELECT n.alumno.id, avg(n.valor)
             FROM Nota n
            WHERE n.alumno.id IN :ids
            GROUP BY n.alumno.id
           """)
    List<Object[]> mediasDe(@Param("ids") List<Long> ids);

    /**
     * ESTADISTICAS POR CURSO: lo calcula la base de datos, no Java.
     * Devuelve, por cada curso: codigo, nº de notas y nota media.
     */
    @Query("""
           SELECT n.alumno.curso.codigo, count(n), avg(n.valor)
             FROM Nota n
            WHERE n.alumno.activo = true
            GROUP BY n.alumno.curso.codigo
            ORDER BY n.alumno.curso.codigo
           """)
    List<Object[]> estadisticasPorCurso();
}
```

!!! success "El `@Query` de estadísticas es lo más interesante del proyecto"
    ```java
    SELECT n.alumno.curso.codigo, count(n), avg(n.valor)
    ```

    **`n.alumno.curso.codigo` recorre la cadena entera** —nota → alumno → curso— y Hibernate escribe los dos `JOIN` solo:

    ```sql
    select c.codigo, count(n.id), avg(n.valor)
      from notas n
      join alumnos a on a.id = n.alumno_id
      join cursos  c on c.id = a.curso_id
     where a.activo = true
     group by c.codigo
    ```

    Hacer esto en Java sería traerse las tres tablas enteras a memoria.

!!! danger "Lo que NO hay que hacer con las estadísticas"
    ```java
    var notas = notasRepository.findAll();                  // ❌ la tabla entera
    var media = notas.stream()
            .collect(groupingBy(n -> n.getAlumno().getCurso().getCodigo(),
                     averagingDouble(Nota::getValor)));     // ❌ y dos N+1 de propina
    ```

    Con 5.000 notas eso son **más de 10.000 consultas** y toda la tabla en memoria, para devolver tres números.

---

## Paso 5 · DTOs y mapeadores

```java title="alumnos/dto/"
public record AlumnoResponse(
        Long id, String expediente, String nombre, String apellidos,
        String cursoCodigo, String cursoNombre,
        Double notaMedia, boolean activo) {}

public record AlumnoCreateRequest(
        @NotBlank @Size(min = 4, max = 12) String expediente,
        @NotBlank @Size(max = 80)  String nombre,
        @NotBlank @Size(max = 120) String apellidos,
        @NotBlank(message = "El curso es obligatorio") String curso) {}

public record AlumnoUpdateRequest(
        @Size(max = 80)  String nombre,
        @Size(max = 120) String apellidos,
        String curso) {}
```

```java title="notas/dto/"
public record NotaResponse(Long id, String asignatura, Double valor, LocalDate fecha) {}

public record NotaCreateRequest(
        @NotBlank @Size(max = 60) String asignatura,
        @NotNull @DecimalMin("0.0") @DecimalMax("10.0") Double valor,
        @NotNull @PastOrPresent LocalDate fecha) {}
```

```java title="cursos/dto/"
public record CursoResponse(
        Long id, String codigo, String nombre,
        Integer plazas, Integer matriculados, Integer libres) {}

public record CursoCreateRequest(
        @NotBlank @Size(max = 10) String codigo,
        @NotBlank @Size(max = 120) String nombre,
        @NotNull @Positive Integer plazas) {}

/** NO viene de una entidad: lo monta el servicio desde el @Query de agregado. */
public record EstadisticaResponse(String curso, long notas, Double media) {}
```

```java title="alumnos/mappers/AlumnoMapper.java"
@Component
public class AlumnoMapper {

    /** La nota media llega calculada: la pide el servicio al repositorio de notas. */
    public AlumnoResponse toResponse(Alumno a, Double notaMedia) {
        return new AlumnoResponse(
                a.getId(), a.getExpediente(), a.getNombre(), a.getApellidos(),
                a.getCurso().getCodigo(), a.getCurso().getNombre(),
                notaMedia, a.isActivo());
    }

    public Alumno toModel(AlumnoCreateRequest r, Curso curso) {
        return new Alumno(r.expediente().trim().toUpperCase(),
                          r.nombre().trim(), r.apellidos().trim(), curso);
    }

    public void reemplazar(Alumno alumno, AlumnoCreateRequest r, Curso curso) {
        alumno.setNombre(r.nombre().trim());
        alumno.setApellidos(r.apellidos().trim());
        alumno.setCurso(curso);
    }

    public void parchear(Alumno alumno, AlumnoUpdateRequest r, Curso curso) {
        if (r.nombre()    != null) alumno.setNombre(r.nombre().trim());
        if (r.apellidos() != null) alumno.setApellidos(r.apellidos().trim());
        if (curso         != null) alumno.setCurso(curso);
    }
}
```

```java title="notas/mappers/NotaMapper.java y cursos/mappers/CursoMapper.java"
@Component
public class NotaMapper {

    public NotaResponse toResponse(Nota n) {
        return new NotaResponse(n.getId(), n.getAsignatura(), n.getValor(), n.getFecha());
    }

    public List<NotaResponse> toResponse(List<Nota> notas) {
        return notas.stream().map(this::toResponse).toList();
    }

    public Nota toModel(NotaCreateRequest r, Alumno alumno) {
        return new Nota(r.asignatura().trim().toUpperCase(), r.valor(), r.fecha(), alumno);
    }
}

@Component
public class CursoMapper {

    public CursoResponse toResponse(Curso c) {
        return new CursoResponse(c.getId(), c.getCodigo(), c.getNombre(),
                c.getPlazas(), c.getMatriculados(),
                c.getPlazas() - c.getMatriculados());      // plazas libres, calculado
    }

    public Curso toModel(CursoCreateRequest r) {
        return new Curso(r.codigo().trim().toUpperCase(), r.nombre().trim(), r.plazas());
    }

    /** La fila del @Query de agregado -> DTO. */
    public EstadisticaResponse toEstadistica(Object[] fila) {
        return new EstadisticaResponse(
                (String) fila[0],
                ((Number) fila[1]).longValue(),
                fila[2] == null ? null : ((Number) fila[2]).doubleValue());
    }
}
```

!!! success "Dos DTOs que no son un reflejo de la entidad"
    **`CursoResponse` lleva `libres`**, que no existe en la tabla: se calcula al mapear. Un dato derivado no se guarda.

    **`EstadisticaResponse` no viene de ninguna entidad**: lo monta el mapeador a partir del `Object[]` que devuelve el `@Query`. Es la forma normal de devolver un agregado.

---

## Paso 6 · Excepciones y manejador

```java title="alumnos/exceptions/"
@ResponseStatus(HttpStatus.NOT_FOUND)
public class AlumnoNotFoundException extends RuntimeException {
    public AlumnoNotFoundException(Long id) {
        super("No se ha encontrado el alumno con id: " + id);
    }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class AlumnoConflictException extends RuntimeException {
    public AlumnoConflictException(String mensaje) { super(mensaje); }
}

@ResponseStatus(HttpStatus.BAD_REQUEST)
public class AlumnoBadRequestException extends RuntimeException {
    public AlumnoBadRequestException(String mensaje) { super(mensaje); }
}

```

```java title="cursos/exceptions/"
@ResponseStatus(HttpStatus.NOT_FOUND)
public class CursoNotFoundException extends RuntimeException {
    public CursoNotFoundException(Long id) {
        super("No se ha encontrado el curso con id: " + id);
    }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class CursoConflictException extends RuntimeException {
    public CursoConflictException(String mensaje) { super(mensaje); }
}
```

**El `GlobalExceptionHandler` es el mismo de los proyectos A y B**, sin cambiar nada.

---

## Paso 7 · El servicio

```java title="alumnos/services/AlumnosService.java"
public interface AlumnosService {
    Page<AlumnoResponse> buscar(Optional<String> curso,
                                Optional<String> apellidos,
                                Optional<Double> notaMin,
                                Pageable pageable);
    AlumnoResponse findById(Long id);
    AlumnoResponse save(AlumnoCreateRequest request);
    AlumnoResponse replace(Long id, AlumnoCreateRequest request);
    AlumnoResponse update(Long id, AlumnoUpdateRequest request);
    void deleteById(Long id);

    List<NotaResponse> notasDe(Long alumnoId);
    NotaResponse anadirNota(Long alumnoId, NotaCreateRequest request);
}
```

```java title="alumnos/services/AlumnosServiceImpl.java"
@Service
public class AlumnosServiceImpl implements AlumnosService {

    private static final Logger log = LoggerFactory.getLogger(AlumnosServiceImpl.class);

    private final AlumnosRepository repositorio;
    private final CursosRepository cursosRepository;
    private final NotasRepository notasRepository;
    private final AlumnoMapper mapper;
    private final NotaMapper notaMapper;

    public AlumnosServiceImpl(AlumnosRepository repositorio,
                              CursosRepository cursosRepository,
                              NotasRepository notasRepository,
                              AlumnoMapper mapper,
                              NotaMapper notaMapper) {
        this.repositorio = repositorio;
        this.cursosRepository = cursosRepository;
        this.notasRepository = notasRepository;
        this.mapper = mapper;
        this.notaMapper = notaMapper;
    }

    // ─────────────────────────── LECTURAS ───────────────────────────

    @Override
    @Transactional(readOnly = true)
    public AlumnoResponse findById(Long id) {
        var alumno = buscarAlumno(id);
        return mapper.toResponse(alumno, notasRepository.mediaDe(id));
    }

    @Override
    @Transactional(readOnly = true)
    public List<NotaResponse> notasDe(Long alumnoId) {
        buscarAlumno(alumnoId);                   // 404 si no existe
        return notaMapper.toResponse(
                notasRepository.findByAlumnoIdOrderByFechaDesc(alumnoId));
    }

    // ─────────────────────────── ESCRITURAS ─────────────────────────

    /** POST · R2, R3 y R4 */
    @Override
    @Transactional
    public AlumnoResponse save(AlumnoCreateRequest request) {

        // R2 · el expediente no se repite
        if (repositorio.existsByExpedienteIgnoreCase(request.expediente())) {
            throw new AlumnoConflictException(
                    "Ya existe el expediente " + request.expediente());
        }

        // R3 · el curso tiene que existir
        var curso = buscarCurso(request.curso());

        // R4 · y tiene que quedar sitio
        if (curso.getMatriculados() >= curso.getPlazas()) {
            throw new AlumnoConflictException(
                    "El curso %s está completo: %d de %d plazas"
                            .formatted(curso.getCodigo(), curso.getMatriculados(),
                                       curso.getPlazas()));
        }

        var guardado = repositorio.save(mapper.toModel(request, curso));

        // el contador sube: las dos cosas, o ninguna
        cursosRepository.cambiarMatriculados(curso.getId(), +1);

        log.info("Alumno matriculado: {} en {}", guardado.getExpediente(), curso.getCodigo());
        return mapper.toResponse(guardado, null);     // recien matriculado: sin notas
    }

    /** PUT · el expediente NO se cambia: el mapeador lo ignora */
    @Override
    @Transactional
    public AlumnoResponse replace(Long id, AlumnoCreateRequest request) {

        var alumno = buscarAlumno(id);
        var cursoAnterior = alumno.getCurso();
        var cursoNuevo = buscarCurso(request.curso());

        comprobarPlazaSiCambia(cursoAnterior, cursoNuevo);    // R4 · antes de tocar nada

        mapper.reemplazar(alumno, request, cursoNuevo);       // 1 · primero, los cambios
        moverContadorSiCambia(cursoAnterior, cursoNuevo);     // 2 · el @Modifying, AL FINAL

        return mapper.toResponse(alumno, notasRepository.mediaDe(id));
    }

    /** PATCH · el curso puede venir o no */
    @Override
    @Transactional
    public AlumnoResponse update(Long id, AlumnoUpdateRequest request) {

        var alumno = buscarAlumno(id);
        var cursoAnterior = alumno.getCurso();
        Curso cursoNuevo = request.curso() == null ? null : buscarCurso(request.curso());

        if (cursoNuevo != null) comprobarPlazaSiCambia(cursoAnterior, cursoNuevo);

        mapper.parchear(alumno, request, cursoNuevo);         // 1 · primero, los cambios
        if (cursoNuevo != null) moverContadorSiCambia(cursoAnterior, cursoNuevo);   // 2 · al final

        return mapper.toResponse(alumno, notasRepository.mediaDe(id));
    }

    /** DELETE · baja logica, y el contador baja */
    @Override
    @Transactional
    public void deleteById(Long id) {
        var alumno = buscarAlumno(id);

        alumno.setActivo(false);                                    // dirty checking
        cursosRepository.cambiarMatriculados(alumno.getCurso().getId(), -1);

        log.info("Alumno dado de baja: {}", id);
    }

    /** POST /alumnos/{id}/notas · R5 */
    @Override
    @Transactional
    public NotaResponse anadirNota(Long alumnoId, NotaCreateRequest request) {

        var alumno = buscarAlumno(alumnoId);

        var guardada = notasRepository.save(notaMapper.toModel(request, alumno));

        return notaMapper.toResponse(guardada);
    }

    // ─────────────────────────── AUXILIARES ─────────────────────────

    private Alumno buscarAlumno(Long id) {
        return repositorio.findByIdAndActivoTrue(id)
                .orElseThrow(() -> new AlumnoNotFoundException(id));
    }

    private Curso buscarCurso(String codigo) {
        return cursosRepository.findByCodigoIgnoreCase(codigo)
                .orElseThrow(() -> new AlumnoBadRequestException(
                        "El curso '" + codigo + "' no existe"));
    }

    /** R4 · si cambia de curso, el nuevo tiene que tener sitio. */
    private void comprobarPlazaSiCambia(Curso anterior, Curso nuevo) {
        if (anterior.getId().equals(nuevo.getId())) return;

        if (nuevo.getMatriculados() >= nuevo.getPlazas()) {
            throw new AlumnoConflictException(
                    "El curso %s está completo".formatted(nuevo.getCodigo()));
        }
    }

    /** Si cambia de curso, el contador de los DOS cursos se mueve. */
    private void moverContadorSiCambia(Curso anterior, Curso nuevo) {
        if (anterior.getId().equals(nuevo.getId())) return;

        cursosRepository.cambiarMatriculados(anterior.getId(), -1);
        cursosRepository.cambiarMatriculados(nuevo.getId(), +1);
    }
}
```

```java title="cursos/services/CursosService.java"
package es.iesx.instituto.cursos.services;

import es.iesx.instituto.cursos.dto.*;
import org.springframework.data.domain.*;

import java.util.List;

public interface CursosService {
    Page<CursoResponse> findAll(Pageable pageable);
    CursoResponse findById(Long id);
    CursoResponse save(CursoCreateRequest request);
    void deleteById(Long id);

    /** Nota media y recuento de notas POR CURSO. */
    List<EstadisticaResponse> estadisticas();
}
```

```java title="cursos/services/CursosServiceImpl.java"
package es.iesx.instituto.cursos.services;

import es.iesx.instituto.alumnos.repositories.AlumnosRepository;
import es.iesx.instituto.cursos.dto.*;
import es.iesx.instituto.cursos.exceptions.*;
import es.iesx.instituto.cursos.mappers.CursoMapper;
import es.iesx.instituto.cursos.repositories.CursosRepository;
import es.iesx.instituto.notas.repositories.NotasRepository;
import org.springframework.data.domain.*;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

@Service
public class CursosServiceImpl implements CursosService {

    private final CursosRepository repositorio;
    private final AlumnosRepository alumnosRepository;
    private final NotasRepository notasRepository;
    private final CursoMapper mapper;

    public CursosServiceImpl(CursosRepository repositorio,
                             AlumnosRepository alumnosRepository,
                             NotasRepository notasRepository,
                             CursoMapper mapper) {
        this.repositorio = repositorio;
        this.alumnosRepository = alumnosRepository;
        this.notasRepository = notasRepository;
        this.mapper = mapper;
    }

    // ─────────────────────────── LECTURAS ───────────────────────────

    @Override
    @Transactional(readOnly = true)
    public Page<CursoResponse> findAll(Pageable pageable) {
        return repositorio.findAll(pageable).map(mapper::toResponse);
    }

    @Override
    @Transactional(readOnly = true)
    public CursoResponse findById(Long id) {
        return mapper.toResponse(repositorio.findById(id)
                .orElseThrow(() -> new CursoNotFoundException(id)));
    }

    /** Lo calcula la base de datos: aqui solo se convierte cada fila en un DTO. */
    @Override
    @Transactional(readOnly = true)
    public List<EstadisticaResponse> estadisticas() {
        return notasRepository.estadisticasPorCurso().stream()
                .map(mapper::toEstadistica)
                .toList();
    }

    // ─────────────────────────── ESCRITURAS ─────────────────────────

    /** R2 · el codigo del curso no se repite */
    @Override
    @Transactional
    public CursoResponse save(CursoCreateRequest request) {
        if (repositorio.existsByCodigoIgnoreCase(request.codigo())) {
            throw new CursoConflictException("Ya existe el curso " + request.codigo());
        }
        return mapper.toResponse(repositorio.save(mapper.toModel(request)));
    }

    /** R6 · un curso con alumnos activos NO se borra */
    @Override
    @Transactional
    public void deleteById(Long id) {
        var curso = repositorio.findById(id)
                .orElseThrow(() -> new CursoNotFoundException(id));

        long alumnos = alumnosRepository.countByCursoIdAndActivoTrue(id);
        if (alumnos > 0) {
            throw new CursoConflictException(
                    "No se puede borrar %s: tiene %d alumnos matriculados"
                            .formatted(curso.getCodigo(), alumnos));
        }

        repositorio.deleteById(id);
    }
}
```

!!! success "Las seis reglas del proyecto C"
    | | Regla | Código |
    |:-:|---|:-:|
    | **R1** | `expediente` de 4 a 12 caracteres · `nombre` y `apellidos` no vacíos · `plazas` > 0 · la nota entre 0 y 10 y la fecha no futura | **400** |
    | **R2** | El `expediente` y el `codigo` del curso no se repiten | **409** |
    | **R3** | El curso que manda el cliente tiene que existir | **400** |
    | **R4** | **No se puede matricular en un curso completo** | **409** |
    | **R5** | Una nota siempre pertenece a un alumno **activo** | **404** si no existe |
    | **R6** | Un curso con alumnos activos no se borra · la baja del alumno es **lógica** | **409** |

!!! danger "Por qué el contador se toca SIEMPRE al final"
    `cambiarMatriculados` es un `@Modifying(clearAutomatically = true, flushAutomatically = true)`, y esas dos opciones hacen esto, por este orden:

    | | Qué hace | Consecuencia |
    |:-:|---|---|
    | 1 | **`flush`**: manda a la base de datos los cambios pendientes | Lo que ya habías cambiado con `setters` **se guarda** |
    | 2 | Ejecuta el `UPDATE` del contador | |
    | 3 | **`clear`**: vacía el contexto de persistencia | Las entidades que tenías cargadas **dejan de estar gestionadas** |

    Así que si llamas al `@Modifying` **antes** de los `setters`, el alumno ya está desconectado cuando le cambias el nombre o el curso, y **esos cambios no se guardan**. La API responde 200 con los datos nuevos, y en la tabla siguen los viejos.

    **La regla: primero los cambios con el mapeador, y el `@Modifying` en la última línea antes del `return`.** Por eso hay dos métodos auxiliares: uno que comprueba la plaza *antes* de tocar nada, y otro que mueve el contador *después*.

!!! danger "El contador: tres sitios y un `@Modifying`"
    `matriculados` cambia en **tres** operaciones, y por eso lleva una consulta propia en vez de un `setter`:

    | Operación | Qué hace |
    |---|---|
    | Matricular | `cambiarMatriculados(curso, +1)` |
    | Dar de baja | `cambiarMatriculados(curso, -1)` |
    | **Cambiar de curso** | `-1` en el viejo y `+1` en el nuevo |

    El tercero es el que se olvida, y deja los dos contadores mal **sin ningún error**. Se comprueba moviendo a un alumno de curso y mirando los dos números.

    Y las dos escrituras del cambio de curso van dentro del mismo método `@Transactional`: **o las dos, o ninguna**.

---

## Paso 8 · Los controladores

```java title="alumnos/controllers/AlumnosRestController.java"
@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/alumnos")
public class AlumnosRestController {

    private final AlumnosService servicio;

    public AlumnosRestController(AlumnosService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<AlumnoResponse>> buscar(
            @RequestParam Optional<String> curso,
            @RequestParam Optional<String> apellidos,
            @RequestParam Optional<Double> notaMin,
            @PageableDefault(size = 20, sort = "apellidos") Pageable pageable) {

        return ResponseEntity.ok(
                servicio.buscar(curso, apellidos, notaMin, sanear(pageable)));
    }

    @GetMapping("/{id}")
    public ResponseEntity<AlumnoResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<AlumnoResponse> save(@Valid @RequestBody AlumnoCreateRequest dto) {
        var creado = servicio.save(dto);
        return ResponseEntity
                .created(URI.create("/api/v1/alumnos/" + creado.id()))
                .body(creado);
    }

    @PutMapping("/{id}")
    public ResponseEntity<AlumnoResponse> replace(
            @PathVariable Long id, @Valid @RequestBody AlumnoCreateRequest dto) {
        return ResponseEntity.ok(servicio.replace(id, dto));
    }

    @PatchMapping("/{id}")
    public ResponseEntity<AlumnoResponse> update(
            @PathVariable Long id, @Valid @RequestBody AlumnoUpdateRequest dto) {
        return ResponseEntity.ok(servicio.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable Long id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }

    // ───────── las notas, colgando del alumno ─────────

    @GetMapping("/{id}/notas")
    public ResponseEntity<List<NotaResponse>> notas(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.notasDe(id));
    }

    @PostMapping("/{id}/notas")
    public ResponseEntity<NotaResponse> anadirNota(
            @PathVariable Long id, @Valid @RequestBody NotaCreateRequest dto) {

        var creada = servicio.anadirNota(id, dto);
        return ResponseEntity
                .created(URI.create("/api/v1/alumnos/" + id + "/notas/" + creada.id()))
                .body(creada);
    }

    private Pageable sanear(Pageable p) {
        var permitidos = Set.of("id", "expediente", "nombre", "apellidos", "createdAt");
        var orden = p.getSort().stream()
                .filter(o -> permitidos.contains(o.getProperty()))
                .toList();
        return PageRequest.of(p.getPageNumber(), Math.min(p.getPageSize(), 100),
                              orden.isEmpty() ? Sort.by("apellidos") : Sort.by(orden).and(Sort.by("id")));
    }
}
```

```java title="cursos/controllers/CursosRestController.java"
@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/cursos")
public class CursosRestController {

    private final CursosService servicio;

    public CursosRestController(CursosService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<CursoResponse>> findAll(
            @PageableDefault(size = 20, sort = "codigo") Pageable pageable) {
        return ResponseEntity.ok(servicio.findAll(sanear(pageable)));
    }

    /** OJO: va ANTES que /{id}, o Spring intenta convertir "estadisticas" en Long. */
    @GetMapping("/estadisticas")
    public ResponseEntity<List<EstadisticaResponse>> estadisticas() {
        return ResponseEntity.ok(servicio.estadisticas());
    }

    @GetMapping("/{id}")
    public ResponseEntity<CursoResponse> findById(@PathVariable Long id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<CursoResponse> save(@Valid @RequestBody CursoCreateRequest dto) {
        var creado = servicio.save(dto);
        return ResponseEntity
                .created(URI.create("/api/v1/cursos/" + creado.id()))
                .body(creado);
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable Long id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }

    private Pageable sanear(Pageable p) {
        var permitidos = Set.of("id", "codigo", "nombre", "plazas", "matriculados");
        var orden = p.getSort().stream()
                .filter(o -> permitidos.contains(o.getProperty()))
                .toList();
        return PageRequest.of(p.getPageNumber(), Math.min(p.getPageSize(), 100),
                              orden.isEmpty() ? Sort.by("codigo") : Sort.by(orden).and(Sort.by("id")));
    }
}
```

!!! danger "`/estadisticas` tiene que ir ANTES que `/{id}`"
    Si lo pones después, Spring intenta casar `/cursos/estadisticas` con `/{id}`, convertir `"estadisticas"` en `Long` y devuelve un **400**.

    Es un fallo que no se ve leyendo el código: solo aparece al llamar al endpoint.

---

## Paso 9 · Los filtros

Tres filtros sobre el listado de alumnos, **los tres en la base de datos**:

| Filtro | Qué hace | Cómo |
|---|---|---|
| `?curso=2DAW` | Los del curso con ese código | Navega la relación: `root.get("curso").get("codigo")` |
| `?apellidos=gar` | Los apellidos **contienen** el texto | `like`, como en los proyectos A y B |
| `?notaMin=5` | La **media de sus notas** es al menos esa | **Una subconsulta**: lo nuevo de este proyecto |

```java title="alumnos/services/AlumnosServiceImpl.java · imports que añade este paso"
import es.iesx.instituto.notas.models.Nota;
import jakarta.persistence.criteria.Root;
import jakarta.persistence.criteria.Subquery;
import org.springframework.data.jpa.domain.Specification;

import java.util.HashMap;
import java.util.Map;
import java.util.Optional;
```

```java title="alumnos/services/AlumnosServiceImpl.java"
@Override
@Transactional(readOnly = true)
public Page<AlumnoResponse> buscar(Optional<String> curso,
                                   Optional<String> apellidos,
                                   Optional<Double> notaMin,
                                   Pageable pageable) {

    // 1 · base: los activos. SIEMPRE se aplica
    Specification<Alumno> spec = (root, query, cb) -> cb.isTrue(root.get("activo"));

    // 2 · por el CODIGO del curso: navega la relacion
    if (curso.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.equal(cb.upper(root.get("curso").get("codigo")),
                         curso.get().toUpperCase()));
    }

    // 3 · por apellidos: contiene
    if (apellidos.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.like(cb.lower(root.get("apellidos")),
                        "%" + apellidos.get().toLowerCase() + "%"));
    }

    // 4 · por nota media: una SUBCONSULTA dentro del WHERE
    if (notaMin.isPresent()) {
        spec = spec.and((root, query, cb) -> {
            Subquery<Double> media = query.subquery(Double.class);
            Root<Nota> nota = media.from(Nota.class);
            media.select(cb.avg(nota.<Double>get("valor")))
                 .where(cb.equal(nota.get("alumno"), root));    // las notas de ESTE alumno
            return cb.greaterThanOrEqualTo(media, notaMin.get());
        });
    }

    // 5 · la pagina, con el curso ya traido (@EntityGraph del repositorio)
    Page<Alumno> pagina = repositorio.findAll(spec, pageable);

    // 6 · las medias de los alumnos de ESTA pagina, en UNA sola consulta
    Map<Long, Double> medias = new HashMap<>();
    var ids = pagina.getContent().stream().map(Alumno::getId).toList();
    if (!ids.isEmpty()) {
        for (Object[] fila : notasRepository.mediasDe(ids)) {
            medias.put((Long) fila[0], ((Number) fila[1]).doubleValue());
        }
    }

    // 7 · y cada alumno, con su media
    return pagina.map(a -> mapper.toResponse(a, medias.get(a.getId())));
}
```

!!! success "La subconsulta, traducida a SQL"
    ```java
    media.select(cb.avg(nota.<Double>get("valor")))
         .where(cb.equal(nota.get("alumno"), root));
    return cb.greaterThanOrEqualTo(media, notaMin.get());
    ```

    ```sql
    WHERE a.activo = true
      AND (SELECT avg(n.valor) FROM notas n WHERE n.alumno_id = a.id) >= 5
    ```

    Por cada alumno, la base de datos calcula la media de **sus** notas y la compara. **El filtro se aplica antes de paginar**, así que `totalElements` es el de los que cumplen.

    Un alumno **sin notas** tiene media `NULL`, y `NULL >= 5` no es verdad: no aparece. Es lo que se espera de «nota mínima».

!!! danger "Lo que NO hay que hacer con la media"
    ```java
    var pagina = repositorio.findAll(spec, pageable);
    return pagina.getContent().stream()
            .map(a -> mapper.toResponse(a, notasRepository.mediaDe(a.getId())))   // ❌ 1 consulta por alumno
            .filter(r -> r.notaMedia() != null && r.notaMedia() >= notaMin.get())  // ❌ filtra en Java
            ...
    ```

    Tiene **dos fallos que no dan ningún error**:

    | | |
    |---|---|
    | El filtro va **después** de paginar | Pides 20 y te llegan 4, y `totalElements` cuenta a todos: **la paginación miente** |
    | Una consulta de media **por alumno** | Con `?size=20`, 22 consultas en vez de 3 |

    Los pasos 4 y 6 del método de arriba son los que lo arreglan: el filtro **dentro de la consulta**, y las medias **de una vez**.

!!! info "¿Cuántas consultas hace el listado?"
    | | |
    |:-:|---|
    | 1 | La página de alumnos, con su curso (`@EntityGraph`) |
    | 2 | El `count` del total |
    | 3 | Las medias de los alumnos de esa página (`mediasDe`) |

    **Tres, pase lo que pase.** Con `?size=20` y el log de Hibernate se comprueba.

---

## Paso 10 · Probarlo todo

### 10.1 · El CRUD y la cadena

```bash
# ── Listar alumnos con su curso ───────────────────────────────────────────
curl -s "localhost:8080/api/v1/alumnos?size=3" \
  | jq '[.content[] | {apellidos, cursoCodigo, notaMedia}]'
# [ {"apellidos":"García Soto","cursoCodigo":"2DAW","notaMedia":7.75}, … ]


# ── Un alumno, con su media calculada ─────────────────────────────────────
curl -s localhost:8080/api/v1/alumnos/1 | jq
# { "id":1, "expediente":"EXP-0001", "nombre":"Lucía",
#   "cursoCodigo":"2DAW", "cursoNombre":"Segundo de DAW", "notaMedia":7.75 }


# ── Sus notas, por el endpoint anidado ────────────────────────────────────
curl -s localhost:8080/api/v1/alumnos/1/notas | jq
# [ {"asignatura":"DWEC","valor":7.0,"fecha":"2026-01-21"},
#   {"asignatura":"DWES","valor":8.5,"fecha":"2026-01-20"} ]


# ── Añadir una nota ───────────────────────────────────────────────────────
curl -i -X POST localhost:8080/api/v1/alumnos/1/notas \
  -H "Content-Type: application/json" \
  -d '{"asignatura":"DIW","valor":6.0,"fecha":"2026-02-10"}'
# 201 + Location

curl -s localhost:8080/api/v1/alumnos/1 | jq '.notaMedia'
# 7.166666666666667                       ← la media se recalcula sola


# ── Matricular ────────────────────────────────────────────────────────────
curl -s localhost:8080/api/v1/cursos | jq '[.content[] | {codigo, matriculados, libres}]'
# [ {"codigo":"1ASIR","matriculados":1,"libres":29}, … ]

curl -i -X POST localhost:8080/api/v1/alumnos \
  -H "Content-Type: application/json" \
  -d '{"expediente":"EXP-0005","nombre":"Iker","apellidos":"Lasa Otaegi","curso":"2DAW"}'
# 201

curl -s localhost:8080/api/v1/cursos/2 | jq '{codigo, matriculados, libres}'
# { "codigo":"2DAW", "matriculados":3, "libres":22 }    ← el contador SUBE


# ── Cambiar de curso: el contador se mueve en los DOS ─────────────────────
curl -s -X PATCH localhost:8080/api/v1/alumnos/5 \
  -H "Content-Type: application/json" -d '{"curso":"1DAW"}' | jq '.cursoCodigo'

curl -s localhost:8080/api/v1/cursos | jq '[.content[] | {codigo, matriculados}]'
# 1DAW sube a 2 y 2DAW baja a 2


# ── Baja lógica ───────────────────────────────────────────────────────────
curl -i -X DELETE localhost:8080/api/v1/alumnos/5         # 204
curl -s localhost:8080/api/v1/alumnos | jq '.totalElements'
# 4                                       ← ya no aparece
curl -s localhost:8080/api/v1/cursos/1 | jq '.matriculados'
# el contador vuelve a bajar


# ── Las estadísticas: lo calcula la base de datos ─────────────────────────
curl -s localhost:8080/api/v1/cursos/estadisticas | jq
# [ {"curso":"1DAW","notas":1,"media":9.0},
#   {"curso":"2DAW","notas":4,"media":6.75} ]
```

### 10.2 · Paginación, ordenación y filtros

```bash
curl -s "localhost:8080/api/v1/alumnos?sort=apellidos,desc&size=2" \
  | jq '[.content[].apellidos]'

curl -s "localhost:8080/api/v1/alumnos?curso=2DAW" | jq '[.content[].apellidos]'
curl -s "localhost:8080/api/v1/alumnos?apellidos=ga" | jq '[.content[].apellidos]'
# ["García Soto","Gaztelu Mendi"]

curl -s "localhost:8080/api/v1/alumnos?curso=2DAW&apellidos=gar" \
  | jq '{total: .totalElements, alumnos: [.content[].apellidos]}'

curl -s "localhost:8080/api/v1/alumnos?notaMin=7" | jq '[.content[] | {apellidos, notaMedia}]'

# Casos límite
curl -s "localhost:8080/api/v1/alumnos?page=500" | jq '.content'
curl -s -o /dev/null -w "%{http_code}\n" "localhost:8080/api/v1/alumnos?sort=inventado"
curl -s "localhost:8080/api/v1/alumnos?size=99999" | jq '.pageable.pageSize'

# Contar consultas del listado: DOS, la página y el count
curl -s "localhost:8080/api/v1/alumnos?size=20" > /dev/null
```

### 10.3 · Lo que tiene que fallar

```bash
# 404
curl -i localhost:8080/api/v1/alumnos/9999                      # 404
curl -i localhost:8080/api/v1/alumnos/9999/notas                # 404

# 400 · validación
curl -s -X POST localhost:8080/api/v1/alumnos \
  -H "Content-Type: application/json" \
  -d '{"expediente":"X","nombre":"","apellidos":"","curso":""}' | jq '.campos'

# 400 · nota fuera de rango o fecha futura
curl -s -X POST localhost:8080/api/v1/alumnos/1/notas \
  -H "Content-Type: application/json" \
  -d '{"asignatura":"DWES","valor":15,"fecha":"2030-01-01"}' | jq '.campos'
# { "valor":"...", "fecha":"..." }

# 400 · el curso no existe
curl -i -X POST localhost:8080/api/v1/alumnos \
  -H "Content-Type: application/json" \
  -d '{"expediente":"EXP-0099","nombre":"A","apellidos":"B","curso":"3DAW"}'
# 400 · "El curso '3DAW' no existe"

# 409 · expediente repetido
curl -i -X POST localhost:8080/api/v1/alumnos \
  -H "Content-Type: application/json" \
  -d '{"expediente":"EXP-0001","nombre":"A","apellidos":"B","curso":"1DAW"}'
# 409

# 409 · curso completo  (crea uno de 1 plaza y mete dos)
curl -s -X POST localhost:8080/api/v1/cursos -H "Content-Type: application/json" \
  -d '{"codigo":"TEST","nombre":"Curso de prueba","plazas":1}' > /dev/null
curl -s -X POST localhost:8080/api/v1/alumnos -H "Content-Type: application/json" \
  -d '{"expediente":"EXP-1001","nombre":"A","apellidos":"Uno","curso":"TEST"}' > /dev/null
curl -i -X POST localhost:8080/api/v1/alumnos -H "Content-Type: application/json" \
  -d '{"expediente":"EXP-1002","nombre":"B","apellidos":"Dos","curso":"TEST"}'
# 409 · "El curso TEST está completo: 1 de 1 plazas"

# 409 · borrar un curso con alumnos
curl -i -X DELETE localhost:8080/api/v1/cursos/2
# 409 · "No se puede borrar 2DAW: tiene N alumnos matriculados"
```

---

## Paso 11 · PostgreSQL y el `.jar`

```bash
docker compose up -d
SPRING_PROFILES_ACTIVE=postgres ./mvnw spring-boot:run

docker compose exec postgres psql -U dwes -d instituto -c '\d alumnos'
docker compose exec postgres psql -U dwes -d instituto \
  -c 'SELECT c.codigo, count(n.id), round(avg(n.valor),2)
        FROM notas n JOIN alumnos a ON a.id = n.alumno_id
                     JOIN cursos  c ON c.id = a.curso_id
       GROUP BY c.codigo'
```

**Esa última consulta es la que genera tu `@Query` de estadísticas.** Compara su salida con la del endpoint: tienen que coincidir.

```bash
./mvnw clean package
java -jar target/instituto-api-0.0.1-SNAPSHOT.jar
```

!!! success "Comprueba el proyecto C"
    **La cadena**

    - [ ] `Alumno` mira a `Curso` y `Nota` mira a `Alumno`, los dos `@ManyToOne` `LAZY`
    - [ ] El `AlumnoResponse` lleva el **código y el nombre del curso**, no el id
    - [ ] Las notas se piden por `/alumnos/{id}/notas`, no tienen controlador propio
    - [ ] Listar 20 alumnos son **2 consultas** más las de las medias

    **El contador**

    - [ ] Matricular **sube** `matriculados` · dar de baja lo **baja**
    - [ ] **Cambiar de curso mueve los DOS contadores**
    - [ ] No se puede matricular en un curso completo
    - [ ] `libres` sale calculado y **no existe en la tabla**

    **Las estadísticas**

    - [ ] `/cursos/estadisticas` devuelve una fila **por curso**
    - [ ] Lo calcula el `@Query` con `count` y `avg`, **no un `stream`**
    - [ ] `/estadisticas` está declarado **antes** que `/{id}`

    **Lo demás**

    - [ ] CRUD completo, con PUT y PATCH, y baja lógica
    - [ ] Paginación y ordenación saneadas en los dos listados
    - [ ] Los filtros funcionan sueltos y combinados
    - [ ] Arranca con **H2 y con PostgreSQL**
    - [ ] `grep -rn "FetchType.EAGER" src/main/java/` → **vacío**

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

| | A · Funkos | B · Discos | C · Instituto |
|---|---|---|---|
| Entidades | 2 | 3 | **3 en cadena** |
| Relaciones | Una 1:N | **Dos 1:N** a la misma entidad | **Dos 1:N encadenadas** |
| Filtros | 3 | **4**, dos navegando relaciones | 3, uno navegando |
| `@EntityGraph` | Una relación | **Dos** | Una |
| Lo propio | Las capas con JPA | El N+1 por partida doble | **Contador con `@Modifying` y agregados con `@Query`** |
| Endpoints | 10 | 12 | **13** |

**Los tres tienen:** CRUD completo con PUT y PATCH, borrado lógico, paginación, ordenación saneada, criterios combinables, manejador global de errores y arranque con los dos motores.

!!! info "En la UT6 no se toca nada de esto"
    Los servicios y los repositorios que acabas de escribir atenderán también un **WebSocket** y una consulta **GraphQL**. El único cambio en el servicio será un `publishEvent`: **dos líneas**.
