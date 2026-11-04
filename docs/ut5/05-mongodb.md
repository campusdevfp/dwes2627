# 5. Ampliación · Spring Data MongoDB

!!! info "Esto es AMPLIACIÓN"
    **No entra en el examen, no hay ejercicios y no se evalúa.** Está aquí porque Spring Data no es solo JPA, y ver el mismo patrón sobre una base de datos **que no es relacional** es lo que hace que entiendas qué es realmente Spring Data.

    Lo que vas a comprobar: **el repositorio, el servicio y el controlador se escriben casi igual.** Lo único que cambia de verdad es cómo se modelan los datos.

---

## 5.1. Qué es MongoDB, en una página

MongoDB no guarda **filas en tablas**: guarda **documentos en colecciones**. Un documento es, básicamente, un JSON.

| | Base de datos relacional | MongoDB |
|---|---|---|
| Contenedor | **Tabla** | **Colección** |
| Registro | **Fila** | **Documento** (un JSON) |
| Columna | **Columna**, fija para toda la tabla | **Campo**, puede variar entre documentos |
| Clave primaria | `id BIGINT AUTO_INCREMENT` | **`_id`**, normalmente un `ObjectId` |
| Relación | Clave ajena + `JOIN` | **Se anida el dato dentro del documento** |
| Esquema | Lo impone la base de datos | **Lo impone tu aplicación** |

**La misma reseña, en los dos mundos:**

=== "En SQL: tres tablas y dos JOIN"

    ```sql
    SELECT r.*, a.nombre, a.email
      FROM resenas r
      JOIN autores a  ON a.id = r.autor_id
      LEFT JOIN resena_etiquetas e ON e.resena_id = r.id;
    ```

    | | |
    |---|---|
    | `resenas` | id, titulo, texto, puntuacion, autor_id |
    | `autores` | id, nombre, email |
    | `resena_etiquetas` | resena_id, etiqueta |

=== "En MongoDB: un documento"

    ```json
    {
      "_id": "6745f1a2b3c4d5e6f7890123",
      "titulo": "Un disco redondo",
      "texto": "Nueve canciones y ni una de relleno.",
      "puntuacion": 9,
      "autor": {
        "nombre": "Ana Ruiz",
        "email": "ana@correo.es"
      },
      "etiquetas": ["pop", "2024", "recomendado"],
      "createdAt": "2026-03-14T10:22:00"
    }
    ```

    **Una sola lectura, sin `JOIN`.** El autor y las etiquetas viven dentro.

!!! success "Cuándo encaja cada uno"
    | Usa **SQL** cuando | Usa **MongoDB** cuando |
    |---|---|
    | Los datos tienen una estructura fija y clara | Cada registro puede tener campos distintos |
    | Hay **muchas relaciones** entre entidades | Los datos se leen **siempre juntos** |
    | Necesitas transacciones sobre varias tablas | Necesitas escribir muchísimo y muy rápido |
    | Haces informes y agregados complejos | El documento entero es la unidad de trabajo |

    **No es «mejor» ni «peor»: es otra forma de modelar.** Y la decisión se toma mirando *cómo se van a leer los datos*, no cuál suena más moderno.

!!! danger "El error de principiante: traer el modelo relacional tal cual"
    Si creas una colección `autores`, otra `resenas` con un `autorId` dentro, y luego haces dos consultas para juntarlas… **has montado una base de datos relacional mala**.

    En MongoDB, si el autor se lee siempre con la reseña, **el autor va dentro de la reseña**.

---

## 5.2. Levantar MongoDB con Docker

```yaml title="compose.yaml"
services:
  mongo:
    image: mongo:8
    container_name: resenas-mongo
    environment:
      MONGO_INITDB_ROOT_USERNAME: dwes
      MONGO_INITDB_ROOT_PASSWORD: dwes2026
      MONGO_INITDB_DATABASE: resenas
    ports:
      - "27017:27017"
    volumes:
      - mongo-datos:/data/db
    healthcheck:
      test: ["CMD", "mongosh", "--eval", "db.adminCommand('ping')"]
      interval: 10s
      retries: 5

  # Interfaz web para mirar los datos, como el /h2-console
  mongo-express:
    image: mongo-express:1.0
    container_name: resenas-mongo-express
    restart: on-failure
    ports:
      - "8081:8081"
    environment:
      ME_CONFIG_MONGODB_URL: mongodb://dwes:dwes2026@mongo:27017/
      ME_CONFIG_BASICAUTH: "false"
    depends_on:
      mongo:
        condition: service_healthy

volumes:
  mongo-datos:
```

```bash
docker compose up -d
docker compose ps                  # los dos, healthy
```

| Dónde | Para qué |
|---|---|
| `http://localhost:8081` | **Mongo Express**: ver colecciones y documentos desde el navegador |
| `docker compose exec mongo mongosh -u dwes -p dwes2026` | La consola de Mongo |

---

## 5.3. El proyecto y la configuración

```bash
curl https://start.spring.io/starter.zip \
  -d dependencies=web,validation,data-mongodb,devtools \
  -d type=maven-project -d javaVersion=25 -d bootVersion=3.5.6 \
  -d groupId=es.iesx -d artifactId=resenas-api -d packageName=es.iesx.resenas \
  -o resenas-api.zip && unzip resenas-api.zip -d resenas-api && cd resenas-api
```

```xml title="pom.xml — la única dependencia nueva"
<dependency>
  <groupId>org.springframework.boot</groupId>
  <artifactId>spring-boot-starter-data-mongodb</artifactId>
</dependency>
```

```properties title="application.properties"
spring.application.name=resenas-api

spring.data.mongodb.uri=${MONGO_URI:mongodb://dwes:dwes2026@localhost:27017/resenas?authSource=admin}
spring.data.mongodb.auto-index-creation=true

server.error.include-message=always
server.error.include-binding-errors=always

logging.level.org.springframework.data.mongodb.core.MongoTemplate=DEBUG
```

!!! success "Compara con la configuración de JPA"
    | | JPA | MongoDB |
    |---|---|---|
    | Dependencia | `spring-boot-starter-data-jpa` | `spring-boot-starter-data-mongodb` |
    | Conexión | `spring.datasource.url` + usuario + contraseña | **Una sola línea**: `spring.data.mongodb.uri` |
    | Esquema | `ddl-auto` | **No hay**: la colección se crea sola al insertar |
    | Ver el SQL | `spring.jpa.show-sql=true` | `logging.level.…MongoTemplate=DEBUG` |

    **Y no hay `open-in-view`, ni `LAZY`, ni N+1**, porque no hay relaciones que cargar: el documento viene entero.

!!! warning "El `?authSource=admin` del final"
    El usuario se ha creado en la base `admin` (es lo que hace `MONGO_INITDB_ROOT_USERNAME`), así que hay que decirle a Mongo **dónde autenticarse**. Sin eso:

    ```
    com.mongodb.MongoSecurityException: Exception authenticating
    ```

---

## 5.4. El documento

```java title="resenas/models/Resena.java"
package es.iesx.resenas.resenas.models;

import org.springframework.data.annotation.Id;
import org.springframework.data.mongodb.core.index.Indexed;
import org.springframework.data.mongodb.core.mapping.Document;
import org.springframework.data.mongodb.core.mapping.Field;

import java.time.LocalDateTime;
import java.util.ArrayList;
import java.util.List;

@Document(collection = "resenas")          // ← el @Entity de Mongo
public class Resena {

    @Id                                     // ← de org.springframework.data.annotation
    private String id;                      // ← String, NO Long: es un ObjectId

    @Indexed
    private String titulo;

    private String texto;

    private Integer puntuacion;

    /** Objeto ANIDADO: viaja dentro del documento, no en otra coleccion. */
    private Autor autor;

    /** Una lista, directamente dentro del documento. */
    private List<String> etiquetas = new ArrayList<>();

    @Field("creada_en")                     // ← el @Column de Mongo
    private LocalDateTime createdAt = LocalDateTime.now();

    private boolean publicada = true;

    protected Resena() {}

    public Resena(String titulo, String texto, Integer puntuacion,
                  Autor autor, List<String> etiquetas) {
        this.titulo = titulo;
        this.texto = texto;
        this.puntuacion = puntuacion;
        this.autor = autor;
        this.etiquetas = etiquetas == null ? new ArrayList<>() : etiquetas;
    }

    public String getId()               { return id; }
    public String getTitulo()           { return titulo; }
    public String getTexto()            { return texto; }
    public Integer getPuntuacion()      { return puntuacion; }
    public Autor getAutor()             { return autor; }
    public List<String> getEtiquetas()  { return etiquetas; }
    public LocalDateTime getCreatedAt() { return createdAt; }
    public boolean isPublicada()        { return publicada; }

    public void setTitulo(String titulo)              { this.titulo = titulo; }
    public void setTexto(String texto)                { this.texto = texto; }
    public void setPuntuacion(Integer puntuacion)     { this.puntuacion = puntuacion; }
    public void setAutor(Autor autor)                 { this.autor = autor; }
    public void setEtiquetas(List<String> etiquetas)  { this.etiquetas = etiquetas; }
    public void setPublicada(boolean publicada)       { this.publicada = publicada; }
}
```

```java title="resenas/models/Autor.java"
package es.iesx.resenas.resenas.models;

/**
 * NO lleva @Document: no es una coleccion propia.
 * Se guarda DENTRO del documento de la resena.
 */
public class Autor {

    private String nombre;
    private String email;

    protected Autor() {}

    public Autor(String nombre, String email) {
        this.nombre = nombre;
        this.email = email;
    }

    public String getNombre() { return nombre; }
    public String getEmail()  { return email; }

    public void setNombre(String nombre) { this.nombre = nombre; }
    public void setEmail(String email)   { this.email = email; }
}
```

!!! success "Las anotaciones, comparadas con JPA"
    | JPA | MongoDB | Qué hace |
    |---|---|---|
    | `@Entity` | **`@Document(collection = "…")`** | Esta clase es una colección |
    | `@Id` *(de `jakarta.persistence`)* | **`@Id`** *(de `org.springframework.data.annotation`)* | La clave |
    | `@Column(name = "…")` | **`@Field("…")`** | Cómo se llama el campo guardado |
    | `@Index` | **`@Indexed`** | Un índice |
    | `@ManyToOne` + `@JoinColumn` | **Nada: se pone el objeto dentro** | La «relación» |
    | `@ElementCollection` | **Nada: una `List` normal** | Una lista de valores |

!!! danger "El `id` es `String`, no `Long`"
    Mongo genera un **`ObjectId`** de 24 caracteres hexadecimales: `6745f1a2b3c4d5e6f7890123`. En Java se maneja como `String`.

    Consecuencias prácticas: en la URL el id es largo y feo, y **no se puede `GET /resenas/1`**. En los `curl` hay que copiar el id que devolvió el `POST`.

!!! warning "Cuidado con los dos `@Id`"
    Si importas `jakarta.persistence.Id` en lugar de `org.springframework.data.annotation.Id`, **el documento se guarda sin clave propia** y Mongo le pone otra. El IDE propone los dos: mira el `import`.

---

## 5.5. El repositorio

```java title="resenas/repositories/ResenasRepository.java"
package es.iesx.resenas.resenas.repositories;

import es.iesx.resenas.resenas.models.Resena;
import org.springframework.data.domain.*;
import org.springframework.data.mongodb.repository.MongoRepository;
import org.springframework.data.mongodb.repository.Query;

import java.util.List;
import java.util.Optional;

public interface ResenasRepository extends MongoRepository<Resena, String> {

    // ── derivadas del nombre: EXACTAMENTE igual que en JPA ──────────────
    Optional<Resena> findByIdAndPublicadaTrue(String id);

    Page<Resena> findByPublicadaTrue(Pageable pageable);

    Page<Resena> findByTituloContainingIgnoreCaseAndPublicadaTrue(String texto, Pageable pageable);

    List<Resena> findByPuntuacionGreaterThanEqual(Integer minima);

    // ── navegar al objeto anidado: con un punto ─────────────────────────
    Page<Resena> findByAutorNombreIgnoreCase(String nombre, Pageable pageable);

    // ── buscar DENTRO del array: Mongo lo hace solo ─────────────────────
    Page<Resena> findByEtiquetasContaining(String etiqueta, Pageable pageable);

    boolean existsByTituloIgnoreCase(String titulo);

    long countByAutorEmailIgnoreCase(String email);

    // ── @Query, pero con JSON en vez de JPQL ────────────────────────────
    @Query("{ 'puntuacion': { $gte: ?0 }, 'publicada': true }")
    Page<Resena> destacadas(Integer minima, Pageable pageable);

    /** Solo devuelve algunos campos: el segundo JSON es la proyeccion. */
    @Query(value = "{ 'etiquetas': ?0 }", fields = "{ 'titulo': 1, 'puntuacion': 1 }")
    List<Resena> resumenPorEtiqueta(String etiqueta);
}
```

!!! success "Es el mismo Spring Data que ya conoces"
    | | JPA | MongoDB |
    |---|---|---|
    | Interfaz base | `JpaRepository<T, Long>` | **`MongoRepository<T, String>`** |
    | Derivadas del nombre | ✅ | ✅ **iguales** |
    | `Pageable` y `Page` | ✅ | ✅ **iguales** |
    | `Sort` | ✅ | ✅ |
    | Consulta propia | `@Query` con **JPQL** | `@Query` con **JSON de Mongo** |
    | Filtros combinables | `Specification` | `Query` / `Criteria`, o `Example` |

    **`findBy…`, `existsBy…`, `countBy…`, `Containing`, `IgnoreCase`, `GreaterThanEqual`… todo se escribe igual.** Lo que cambia es lo que hay debajo.

!!! info "Dos cosas que Mongo hace y SQL no, sin esfuerzo"
    ```java
    Page<Resena> findByAutorNombreIgnoreCase(String nombre, Pageable pageable);
    ```
    **Navega dentro del objeto anidado** con `AutorNombre`. En SQL esto sería un `JOIN`; aquí es mirar un campo del mismo documento.

    ```java
    Page<Resena> findByEtiquetasContaining(String etiqueta, Pageable pageable);
    ```
    **Busca dentro del array.** En SQL harían falta una tabla intermedia y un `JOIN`.

!!! warning "El `@Query` de Mongo es JSON, y los parámetros son `?0`, `?1`"
    ```java
    @Query("{ 'puntuacion': { $gte: ?0 }, 'publicada': true }")
    ```

    Aquí **sí** se usa la numeración por posición: es la sintaxis del driver de Mongo, no JPQL. `?0` es el primer argumento del método.

---

## 5.6. DTOs, mapeador y datos de prueba

```java title="resenas/dto/"
public record ResenaResponse(
        String id, String titulo, String texto, Integer puntuacion,
        String autorNombre, String autorEmail,
        List<String> etiquetas, LocalDateTime createdAt) {}

public record ResenaCreateRequest(
        @NotBlank @Size(max = 150) String titulo,
        @NotBlank @Size(max = 2000) String texto,
        @NotNull @Min(0) @Max(10) Integer puntuacion,
        @NotBlank String autorNombre,
        @NotBlank @Email String autorEmail,
        List<String> etiquetas) {}

public record ResenaUpdateRequest(
        @Size(max = 150) String titulo,
        @Size(max = 2000) String texto,
        @Min(0) @Max(10) Integer puntuacion,
        List<String> etiquetas) {}
```

```java title="resenas/mappers/ResenaMapper.java"
@Component
public class ResenaMapper {

    public ResenaResponse toResponse(Resena r) {
        return new ResenaResponse(
                r.getId(), r.getTitulo(), r.getTexto(), r.getPuntuacion(),
                r.getAutor().getNombre(), r.getAutor().getEmail(),
                r.getEtiquetas(), r.getCreatedAt());
    }

    public List<ResenaResponse> toResponse(List<Resena> resenas) {
        return resenas.stream().map(this::toResponse).toList();
    }

    public Resena toModel(ResenaCreateRequest r) {
        return new Resena(
                r.titulo().trim(), r.texto().trim(), r.puntuacion(),
                new Autor(r.autorNombre().trim(), r.autorEmail().trim().toLowerCase()),
                r.etiquetas());
    }

    public void parchear(Resena resena, ResenaUpdateRequest r) {
        if (r.titulo()     != null) resena.setTitulo(r.titulo().trim());
        if (r.texto()      != null) resena.setTexto(r.texto().trim());
        if (r.puntuacion() != null) resena.setPuntuacion(r.puntuacion());
        if (r.etiquetas()  != null) resena.setEtiquetas(r.etiquetas());
    }
}
```

!!! danger "El `autor` NO se lee con `getAutor().getNombre()` arriesgándose a un `null`"
    En JPA, `getCategoria()` podía ser un proxy perezoso. **Aquí no hay proxies**: el autor viene dentro del documento, ya cargado. Si es `null`, es que no se guardó.

```java title="ResenasApiApplication.java — datos de prueba"
@Bean
CommandLineRunner datosIniciales(ResenasRepository repositorio) {
    return args -> {
        if (repositorio.count() > 0) return;      // solo la primera vez

        repositorio.saveAll(List.of(
            new Resena("Un disco redondo",
                       "Nueve canciones y ni una de relleno.", 9,
                       new Autor("Ana Ruiz", "ana@correo.es"),
                       List.of("pop", "2024", "recomendado")),

            new Resena("Correcto sin más",
                       "Se deja escuchar, pero no sorprende.", 6,
                       new Autor("Luis Gil", "luis@correo.es"),
                       List.of("rock", "2023")),

            new Resena("La sorpresa del año",
                       "Nadie lo esperaba y ha salido redondo.", 10,
                       new Autor("Ana Ruiz", "ana@correo.es"),
                       List.of("electronica", "2024", "recomendado"))
        ));
    };
}
```

!!! info "No hay `data.sql`"
    No existe un `schema.sql` ni un `data.sql`: **la colección se crea sola** al guardar el primer documento. Para los datos de prueba se usa un `CommandLineRunner`, que es Java normal.

---

## 5.7. El servicio y el controlador

**Prácticamente idénticos a los de JPA.** Estas son las únicas diferencias:

```java title="resenas/services/ResenasServiceImpl.java"
@Service
public class ResenasServiceImpl implements ResenasService {

    private final ResenasRepository repositorio;
    private final ResenaMapper mapper;

    public ResenasServiceImpl(ResenasRepository repositorio, ResenaMapper mapper) {
        this.repositorio = repositorio;
        this.mapper = mapper;
    }

    @Override
    public Page<ResenaResponse> findAll(Pageable pageable) {
        return repositorio.findByPublicadaTrue(pageable).map(mapper::toResponse);
    }

    @Override
    public ResenaResponse findById(String id) {                 // ← String, no Long
        return mapper.toResponse(repositorio.findByIdAndPublicadaTrue(id)
                .orElseThrow(() -> new ResenaNotFoundException(id)));
    }

    @Override
    public ResenaResponse save(ResenaCreateRequest request) {
        if (repositorio.existsByTituloIgnoreCase(request.titulo())) {
            throw new ResenaConflictException("Ya hay una reseña titulada " + request.titulo());
        }
        return mapper.toResponse(repositorio.save(mapper.toModel(request)));
    }

    @Override
    public ResenaResponse update(String id, ResenaUpdateRequest request) {
        var resena = repositorio.findByIdAndPublicadaTrue(id)
                .orElseThrow(() -> new ResenaNotFoundException(id));

        mapper.parchear(resena, request);

        return mapper.toResponse(repositorio.save(resena));      // ← AQUI SI hace falta save()
    }

    @Override
    public void deleteById(String id) {
        var resena = repositorio.findByIdAndPublicadaTrue(id)
                .orElseThrow(() -> new ResenaNotFoundException(id));

        resena.setPublicada(false);
        repositorio.save(resena);
    }

    @Override
    public Page<ResenaResponse> buscar(Optional<String> titulo,
                                       Optional<String> autor,
                                       Optional<String> etiqueta,
                                       Pageable pageable) {

        if (autor.isPresent())    return repositorio.findByAutorNombreIgnoreCase(autor.get(), pageable)
                                                    .map(mapper::toResponse);
        if (etiqueta.isPresent()) return repositorio.findByEtiquetasContaining(etiqueta.get(), pageable)
                                                    .map(mapper::toResponse);
        if (titulo.isPresent())   return repositorio
                .findByTituloContainingIgnoreCaseAndPublicadaTrue(titulo.get(), pageable)
                .map(mapper::toResponse);

        return findAll(pageable);
    }
}
```

!!! danger "Las dos diferencias que importan"
    **1 · No hay *dirty checking*.** En JPA, dentro de una transacción bastaba con un `setter`. **Aquí hay que llamar a `save()` siempre**, o el cambio no se guarda. Es el fallo número uno al venir de JPA.

    **2 · `@Transactional` casi no se usa.** Mongo garantiza que **un documento se escribe entero o no se escribe**, y como aquí el autor y las etiquetas van dentro del mismo documento, no hace falta nada más. *(Mongo sí tiene transacciones entre documentos, pero requieren configuración de réplica y quedan fuera de esta ampliación.)*

```java title="resenas/controllers/ResenasRestController.java"
@RestController
@RequestMapping("/api/v1/resenas")
public class ResenasRestController {

    private final ResenasService servicio;

    public ResenasRestController(ResenasService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<ResenaResponse>> buscar(
            @RequestParam Optional<String> titulo,
            @RequestParam Optional<String> autor,
            @RequestParam Optional<String> etiqueta,
            @PageableDefault(size = 10, sort = "createdAt") Pageable pageable) {

        return ResponseEntity.ok(servicio.buscar(titulo, autor, etiqueta, pageable));
    }

    @GetMapping("/{id}")
    public ResponseEntity<ResenaResponse> findById(@PathVariable String id) {
        return ResponseEntity.ok(servicio.findById(id));
    }

    @PostMapping
    public ResponseEntity<ResenaResponse> save(@Valid @RequestBody ResenaCreateRequest dto) {
        var creada = servicio.save(dto);
        return ResponseEntity
                .created(URI.create("/api/v1/resenas/" + creada.id()))
                .body(creada);
    }

    @PatchMapping("/{id}")
    public ResponseEntity<ResenaResponse> update(
            @PathVariable String id, @Valid @RequestBody ResenaUpdateRequest dto) {
        return ResponseEntity.ok(servicio.update(id, dto));
    }

    @DeleteMapping("/{id}")
    public ResponseEntity<Void> deleteById(@PathVariable String id) {
        servicio.deleteById(id);
        return ResponseEntity.noContent().build();
    }
}
```

!!! success "El controlador es EXACTAMENTE el mismo que con JPA"
    Cambia `Long id` por `String id`, y nada más. Ni el `@PageableDefault`, ni el `@Valid`, ni el `ResponseEntity`, ni el manejador de errores: **todo igual**.

    Y eso es justo lo que se quería enseñar con esta ampliación: **las capas de arriba no saben qué hay debajo.**

---

## 5.8. Probarlo

```bash
docker compose up -d
./mvnw spring-boot:run
```

### Las peticiones

```bash
# ── Listar, paginado ──────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/resenas?page=0&size=2" \
  | jq '{total: .totalElements, titulos: [.content[].titulo]}'
# { "total": 3, "titulos": ["La sorpresa del año","Correcto sin más"] }


# ── Crear, y guardar el id que devuelve ───────────────────────────────────
ID=$(curl -s -X POST localhost:8080/api/v1/resenas \
  -H "Content-Type: application/json" \
  -d '{"titulo":"Directo impecable","texto":"Mejor en vivo que en estudio.",
       "puntuacion":8,"autorNombre":"Ana Ruiz","autorEmail":"ana@correo.es",
       "etiquetas":["directo","2026"]}' | jq -r '.id')

echo $ID
# 6745f1a2b3c4d5e6f7890123          ← un ObjectId, no un 4


# ── Buscar por ese id ─────────────────────────────────────────────────────
curl -s localhost:8080/api/v1/resenas/$ID | jq
# { "id":"6745f…", "titulo":"Directo impecable", …,
#   "autorNombre":"Ana Ruiz", "etiquetas":["directo","2026"] }


# ── Filtrar: por el objeto anidado ────────────────────────────────────────
curl -s "localhost:8080/api/v1/resenas?autor=ana%20ruiz" | jq '[.content[].titulo]'
# ["Un disco redondo","La sorpresa del año","Directo impecable"]


# ── Filtrar: DENTRO del array de etiquetas ────────────────────────────────
curl -s "localhost:8080/api/v1/resenas?etiqueta=recomendado" | jq '[.content[].titulo]'
# ["Un disco redondo","La sorpresa del año"]


# ── Ordenar ───────────────────────────────────────────────────────────────
curl -s "localhost:8080/api/v1/resenas?sort=puntuacion,desc&size=3" \
  | jq '[.content[] | {titulo, puntuacion}]'


# ── Modificar ─────────────────────────────────────────────────────────────
curl -s -X PATCH localhost:8080/api/v1/resenas/$ID \
  -H "Content-Type: application/json" -d '{"puntuacion":9}' \
  | jq '{titulo, puntuacion}'


# ── Borrar ────────────────────────────────────────────────────────────────
curl -i -X DELETE localhost:8080/api/v1/resenas/$ID      # 204


# ── Y lo que tiene que fallar ─────────────────────────────────────────────
curl -i localhost:8080/api/v1/resenas/000000000000000000000000      # 404
curl -s -X POST localhost:8080/api/v1/resenas \
  -H "Content-Type: application/json" \
  -d '{"titulo":"","texto":"x","puntuacion":15,"autorNombre":"A","autorEmail":"no-es-email"}' \
  | jq '.campos'
# { "titulo":"...", "puntuacion":"...", "autorEmail":"..." }      ← 400
```

### Ver los documentos por dentro

```bash
docker compose exec mongo mongosh -u dwes -p dwes2026 --authenticationDatabase admin
```

```javascript
use resenas

db.resenas.find().pretty()                          // todos
db.resenas.countDocuments()                          // cuántos

db.resenas.find({ "autor.nombre": "Ana Ruiz" })      // por el objeto anidado
db.resenas.find({ etiquetas: "recomendado" })        // dentro del array
db.resenas.find({ puntuacion: { $gte: 9 } })         // comparación

db.resenas.getIndexes()                              // los índices que creó @Indexed
```

!!! success "Compara esto con lo que hace Spring Data"
    ```java
    Page<Resena> findByAutorNombreIgnoreCase(String nombre, Pageable pageable);
    ```

    ```javascript
    db.resenas.find({ "autor.nombre": /^Ana Ruiz$/i }).skip(0).limit(10)
    ```

    **Es exactamente lo mismo que viste en JPA con el SQL**: escribes el nombre del método y Spring Data construye la consulta. Solo cambia el idioma en el que la escribe.

**O con Mongo Express**, en `http://localhost:8081`: base `resenas` → colección `resenas`.

---

## 5.9. Lo que cambia y lo que no

!!! success "Lo que NO cambia · el 80 % del código"
    - El **controlador**, salvo `Long` → `String`
    - El **servicio**: mismas reglas, mismas excepciones, mismo mapeador
    - Los **DTOs** y la **validación** con Bean Validation
    - El **`@RestControllerAdvice`** y los códigos de estado
    - Las **consultas derivadas del nombre**: `findBy…`, `existsBy…`, `countBy…`
    - **`Pageable`, `Page` y `Sort`**, idénticos

!!! danger "Lo que SÍ cambia"
    | | JPA | MongoDB |
    |---|---|---|
    | El id | `Long` autoincremental | **`String`** con un `ObjectId` |
    | La relación | `@ManyToOne` + `JOIN` | **El objeto va dentro** del documento |
    | Las listas | Otra tabla | **Una `List` dentro** del documento |
    | Guardar un cambio | *Dirty checking*: basta un `setter` | **Hay que llamar a `save()`** |
    | `@Query` | JPQL con `:nombre` | **JSON de Mongo con `?0`** |
    | Filtros combinables | `Specification` | `Criteria` o `Example` |
    | Esquema | `ddl-auto` lo crea y lo valida | **No hay esquema**: lo impone tu aplicación |
    | Transacciones | `@Transactional` natural | Solo dentro de un documento, salvo configuración extra |

!!! warning "El precio de no tener esquema"
    En SQL, meter texto en una columna `INT` **falla**. En Mongo, si mañana guardas `puntuacion: "nueve"`, se guarda tan contento, y revienta al leerlo:

    ```
    org.springframework.core.convert.ConverterNotFoundException
    ```

    **La única defensa es tu aplicación:** Bean Validation en los DTOs y disciplina en el modelo. Lo que en JPA te vigilaba la base de datos, aquí lo vigilas tú.

!!! info "Para seguir tirando del hilo"
    - **`MongoTemplate`** para consultas que no caben en una derivada: `Criteria.where("puntuacion").gte(8).and("etiquetas").is("pop")`
    - **El *framework* de agregación** (`$group`, `$match`, `$sort`), que es el equivalente a `GROUP BY`
    - **`@DBRef`**, para referenciar otro documento en vez de anidarlo. Existe, pero **se desaconseja**: no hay integridad referencial y cada acceso es otra consulta. Si necesitas eso, probablemente querías una base de datos relacional
    - Y los demás módulos de la misma familia: **Spring Data Redis**, **Elasticsearch**, **Cassandra**… todos con el mismo patrón de repositorios

!!! success "Lo que había que llevarse de esta ampliación"
    **Spring Data no es JPA.** JPA es una de sus implementaciones.

    Si has entendido los repositorios de la UT5, ya sabes trabajar con MongoDB: lo que has tenido que aprender aquí no es Spring, es **cómo se modelan los datos cuando no hay tablas**.
