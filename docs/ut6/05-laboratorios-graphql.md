# 5. Laboratorios de GraphQL

!!! abstract "Cómo trabajar estos laboratorios"
    Cada laboratorio es un **proyecto nuevo** creado en [start.spring.io](https://start.spring.io): **Maven**, **Java 21**, **Spring Boot 3.5.x**, grupo `es.dwes`, con las dependencias que indique. Los esquemas van en `src/main/resources/graphql/schema.graphqls`.

    En todos activa la consola **GraphiQL** en `application.properties`:

    ```properties
    spring.graphql.graphiql.enabled=true
    ```

    y abre `http://localhost:8080/graphiql`. Antes de empezar, repasa la [teoría de GraphQL](02-graphql.md).

| Lab | Nivel | Tiempo | Qué se practica |
|---|:-:|:-:|---|
| [G1 · Primer esquema y consultas](#g1-primer-esquema-y-consultas) | :material-signal-cellular-1: Sencillo | 1 h | Esquema, `@QueryMapping`, `@Argument`, GraphiQL, `curl`, `@GraphQlTest` |
| [G2 · Mutaciones y errores](#g2-mutaciones-y-errores) | :material-signal-cellular-1: Sencillo | 1 h | `input`, `@MutationMapping`, variables, errores con tipo |
| [G3 · Relaciones con JPA y el N+1](#g3-relaciones-con-jpa-y-el-n1) | :material-signal-cellular-2: Complicado | 2 h | `@SchemaMapping`, contar consultas, `@BatchMapping` |
| [G4 · Suscripciones y filtros](#g4-suscripciones-y-filtros) | :material-signal-cellular-2: Complicado | 2 h | `input` de filtro, `Sinks.Many`, `@SubscriptionMapping` |
| [GP1 · Películas y reseñas](#gp1-peliculas-y-resenas) | :material-signal-cellular-3: Propuesto | 2 h | Todo lo anterior, sin guía |
| [GP2 · Subasta en vivo](#gp2-subasta-en-vivo) | :material-signal-cellular-3: Propuesto | 2 h 30 | Todo lo anterior, sin guía |

---

## G1 · Primer esquema y consultas

**Objetivo:** una API GraphQL de solo lectura sobre un catálogo de libros en memoria.

**Dependencias:** *Spring Web*, *Spring for GraphQL*. **Artefacto:** `catalogo`.

### Paso 1 · El esquema

`src/main/resources/graphql/schema.graphqls`:

```graphql
type Query {
  libros: [Libro!]!
  libro(id: ID!): Libro
  librosPorGenero(genero: Genero!): [Libro!]!
}

type Libro {
  id: ID!
  titulo: String!
  autor: String!
  anio: Int!
  genero: Genero!
}

enum Genero { NOVELA ENSAYO POESIA }
```

### Paso 2 · El modelo y un servicio en memoria

```java
public enum Genero { NOVELA, ENSAYO, POESIA }

public record Libro(Long id, String titulo, String autor, int anio, Genero genero) {}
```

```java
@Service
public class LibroService {

    private final List<Libro> libros = List.of(
            new Libro(1L, "Nada", "Carmen Laforet", 1945, Genero.NOVELA),
            new Libro(2L, "La colmena", "Camilo José Cela", 1951, Genero.NOVELA),
            new Libro(3L, "Campos de Castilla", "Antonio Machado", 1912, Genero.POESIA),
            new Libro(4L, "Meditaciones del Quijote", "José Ortega y Gasset", 1914, Genero.ENSAYO));

    public List<Libro> todos() { return libros; }

    public Optional<Libro> porId(Long id) {
        return libros.stream().filter(l -> l.id().equals(id)).findFirst();
    }

    public List<Libro> porGenero(Genero g) {
        return libros.stream().filter(l -> l.genero() == g).toList();
    }
}
```

### Paso 3 · El controlador

```java
@Controller
public class LibroGraphQlController {

    private final LibroService service;

    public LibroGraphQlController(LibroService service) { this.service = service; }

    @QueryMapping
    public List<Libro> libros() { return service.todos(); }

    @QueryMapping
    public Libro libro(@Argument Long id) { return service.porId(id).orElse(null); }

    @QueryMapping
    public List<Libro> librosPorGenero(@Argument Genero genero) { return service.porGenero(genero); }
}
```

!!! note "`@Controller`, no `@RestController`"
    En GraphQL no hay rutas por método: hay **un** endpoint, `/graphql`, y Spring decide qué método llamar según el **campo** de la consulta.

### Paso 4 · Probarlo en GraphiQL

Arranca y abre `http://localhost:8080/graphiql`. Prueba, una a una:

```graphql
{ libros { titulo } }
```

```graphql
{ libro(id: 3) { titulo autor anio } }
```

```graphql
{ librosPorGenero(genero: NOVELA) { titulo anio } }
```

```graphql
{ libro(id: 99) { titulo } }
```

Fíjate en que **cada respuesta trae solo los campos pedidos**, y en que el libro 99 devuelve `"libro": null`. Pulsa el icono del libro (*Docs*) a la izquierda: GraphiQL **lee el esquema** y lo muestra documentado.

### Paso 5 · Probarlo con `curl`

```bash
curl -s -X POST http://localhost:8080/graphql \
  -H 'Content-Type: application/json' \
  -d '{"query":"{ libros { titulo anio } }"}'
```

Todo va por **`POST /graphql`**, con la consulta dentro de un JSON.

### Paso 6 · Un test

Añade al `pom.xml` (si no está) `spring-graphql-test` con `<scope>test</scope>`.

```java
@GraphQlTest(LibroGraphQlController.class)
@Import(LibroService.class)
class LibroGraphQlControllerTest {

    @Autowired GraphQlTester tester;

    @Test
    void listaLosTitulos() {
        tester.document("{ libros { titulo } }")
              .execute()
              .path("libros").entityList(Object.class).hasSize(4)
              .path("libros[0].titulo").entity(String.class).isEqualTo("Nada");
    }

    @Test
    void filtraPorGenero() {
        tester.document("{ librosPorGenero(genero: POESIA) { autor } }")
              .execute()
              .path("librosPorGenero[0].autor").entity(String.class).isEqualTo("Antonio Machado");
    }
}
```

!!! success "Comprobaciones del G1"
    - [ ] Las cuatro consultas del paso 4 funcionan en GraphiQL.
    - [ ] La pestaña *Docs* de GraphiQL muestra el esquema.
    - [ ] El `curl` devuelve un JSON con `data.libros`.
    - [ ] Los dos tests pasan.

---

## G2 · Mutaciones y errores

**Objetivo:** escribir datos con **mutaciones**, recibir los datos en un **`input`**, usar **variables** y devolver **errores con tipo**.

**Dependencias:** *Spring Web*, *Spring for GraphQL*. **Artefacto:** `tareas`.

### Paso 1 · El esquema

```graphql
type Query {
  tareas(pendientes: Boolean = false): [Tarea!]!
  tarea(id: ID!): Tarea!
}

type Mutation {
  crearTarea(entrada: TareaInput!): Tarea!
  completarTarea(id: ID!): Tarea!
  borrarTarea(id: ID!): Boolean!
}

type Tarea {
  id: ID!
  titulo: String!
  prioridad: Prioridad!
  hecha: Boolean!
}

input TareaInput {
  titulo: String!
  prioridad: Prioridad = MEDIA
}

enum Prioridad { BAJA MEDIA ALTA }
```

`pendientes: Boolean = false` y `prioridad: Prioridad = MEDIA` son **valores por defecto**: si el cliente no los envía, valen eso.

### Paso 2 · El modelo, el `input` y la excepción

```java
public enum Prioridad { BAJA, MEDIA, ALTA }

public record Tarea(Long id, String titulo, Prioridad prioridad, boolean hecha) {
    Tarea completada() { return new Tarea(id, titulo, prioridad, true); }
}

public record TareaInput(String titulo, Prioridad prioridad) {}

public class TareaNotFoundException extends RuntimeException {
    public TareaNotFoundException(Long id) { super("No existe la tarea " + id); }
}
```

### Paso 3 · El servicio

```java
@Service
public class TareaService {

    private final Map<Long, Tarea> tareas = new ConcurrentHashMap<>();
    private final AtomicLong secuencia = new AtomicLong();

    public List<Tarea> todas(boolean soloPendientes) {
        return tareas.values().stream()
                .filter(t -> !soloPendientes || !t.hecha())
                .sorted(Comparator.comparing(Tarea::id))
                .toList();
    }

    public Tarea porId(Long id) {
        Tarea t = tareas.get(id);
        if (t == null) throw new TareaNotFoundException(id);
        return t;
    }

    public Tarea crear(TareaInput e) {
        if (e.titulo() == null || e.titulo().isBlank() || e.titulo().length() > 80)
            throw new IllegalArgumentException("El título es obligatorio y tiene como mucho 80 caracteres");
        long id = secuencia.incrementAndGet();
        Tarea t = new Tarea(id, e.titulo().strip(), e.prioridad(), false);
        tareas.put(id, t);
        return t;
    }

    public Tarea completar(Long id) {
        Tarea t = porId(id).completada();
        tareas.put(id, t);
        return t;
    }

    public boolean borrar(Long id) { return tareas.remove(id) != null; }
}
```

### Paso 4 · El controlador

```java
@Controller
public class TareaGraphQlController {

    private final TareaService service;
    public TareaGraphQlController(TareaService service) { this.service = service; }

    @QueryMapping
    public List<Tarea> tareas(@Argument boolean pendientes) { return service.todas(pendientes); }

    @QueryMapping
    public Tarea tarea(@Argument Long id) { return service.porId(id); }

    @MutationMapping
    public Tarea crearTarea(@Argument TareaInput entrada) { return service.crear(entrada); }

    @MutationMapping
    public Tarea completarTarea(@Argument Long id) { return service.completar(id); }

    @MutationMapping
    public boolean borrarTarea(@Argument Long id) { return service.borrar(id); }
}
```

`@Argument TareaInput entrada`: Spring convierte el `input` del esquema en tu `record` **por nombre de campo**.

### Paso 5 · Probar con variables

En GraphiQL, escribe la operación:

```graphql
mutation Nueva($e: TareaInput!) {
  crearTarea(entrada: $e) { id titulo prioridad hecha }
}
```

y en el panel **Variables**, abajo:

```json
{ "e": { "titulo": "Repasar GraphQL", "prioridad": "ALTA" } }
```

Crea tres tareas, completa una y consulta `{ tareas(pendientes: true) { titulo } }`.

### Paso 6 · Errores con tipo

Pide `{ tarea(id: 99) { titulo } }`. Sale `INTERNAL_ERROR`: no dice qué ha pasado. Tradúcelo:

```java
@Component
public class ErroresGraphQl extends DataFetcherExceptionResolverAdapter {

    @Override
    protected GraphQLError resolveToSingleError(Throwable ex, DataFetchingEnvironment env) {
        ErrorType tipo = switch (ex) {
            case TareaNotFoundException e -> ErrorType.NOT_FOUND;
            case IllegalArgumentException e -> ErrorType.BAD_REQUEST;
            default -> null;
        };
        return tipo == null ? null
                : GraphqlErrorBuilder.newError(env).errorType(tipo).message(ex.getMessage()).build();
    }
}
```

Repite la consulta: ahora `errors[0].extensions.classification` es `NOT_FOUND` y el mensaje es el tuyo. Prueba también a crear una tarea con título vacío: `BAD_REQUEST`.

!!! danger "Mira el código HTTP"
    En la pestaña **Red** del navegador, la respuesta con error **sigue siendo `200`**. El error va en el cuerpo.

### Paso 7 · Tests

```java
@GraphQlTest(TareaGraphQlController.class)
@Import({TareaService.class, ErroresGraphQl.class})
class TareaGraphQlControllerTest {

    @Autowired GraphQlTester tester;

    @Test
    void creaYCompleta() {
        String id = tester.document("mutation { crearTarea(entrada: {titulo: \"A\"}) { id prioridad } }")
                .execute()
                .path("crearTarea.prioridad").entity(String.class).isEqualTo("MEDIA")
                .path("crearTarea.id").entity(String.class).get();

        tester.document("mutation($id: ID!) { completarTarea(id: $id) { hecha } }")
              .variable("id", id)
              .execute()
              .path("completarTarea.hecha").entity(Boolean.class).isEqualTo(true);
    }

    @Test
    void noEncontradaDaNotFound() {
        tester.document("{ tarea(id: 99) { titulo } }")
              .execute()
              .errors().expect(e -> e.getErrorType() == ErrorType.NOT_FOUND);
    }
}
```

!!! success "Comprobaciones del G2"
    - [ ] Las mutaciones crean, completan y borran.
    - [ ] Las variables funcionan en GraphiQL.
    - [ ] Una tarea inexistente da `NOT_FOUND` y un título vacío `BAD_REQUEST`, los dos con HTTP `200`.
    - [ ] Los tests pasan.

---

## G3 · Relaciones con JPA y el N+1

**Objetivo:** una relación **autor 1—N libros** en base de datos, resuelta con `@SchemaMapping`; **contar** las consultas SQL, ver el **N+1** y arreglarlo con `@BatchMapping`.

**Dependencias:** *Spring Web*, *Spring for GraphQL*, *Spring Data JPA*, *H2 Database*. **Artefacto:** `biblioteca`.

```mermaid
erDiagram
    AUTOR ||--o{ LIBRO : escribe
    AUTOR {
        bigint id
        string nombre
        string pais
    }
    LIBRO {
        bigint id
        string titulo
        int anio
        bigint autor_id
    }
```

### Paso 1 · Configuración y datos

```properties
spring.graphql.graphiql.enabled=true
spring.jpa.show-sql=true
spring.jpa.defer-datasource-initialization=true
```

`src/main/resources/data.sql`: **4 autores y 12 libros** (3 por autor). Por ejemplo:

```sql
INSERT INTO autor (nombre, pais) VALUES ('Carmen Laforet','España'), ('Julio Cortázar','Argentina'),
                                        ('Gabriela Mistral','Chile'), ('Antonio Machado','España');
INSERT INTO libro (titulo, anio, autor_id) VALUES
 ('Nada',1945,1), ('La isla y los demonios',1952,1), ('La mujer nueva',1955,1),
 ('Rayuela',1963,2), ('Bestiario',1951,2), ('Final del juego',1956,2),
 ('Desolación',1922,3), ('Ternura',1924,3), ('Tala',1938,3),
 ('Soledades',1903,4), ('Campos de Castilla',1912,4), ('Nuevas canciones',1924,4);
```

### Paso 2 · Entidades y repositorios

```java
@Entity
public class Autor {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    private String nombre;
    private String pais;
    // getters
}

@Entity
public class Libro {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY) private Long id;
    private String titulo;
    private int anio;
    @ManyToOne(fetch = FetchType.LAZY) @JoinColumn(name = "autor_id")
    private Autor autor;
    // getters
}

public interface AutorRepository extends JpaRepository<Autor, Long> {}

public interface LibroRepository extends JpaRepository<Libro, Long> {
    List<Libro> findByAutorId(Long autorId);
    List<Libro> findByAutorIdIn(Collection<Long> autorIds);
}
```

### Paso 3 · El esquema

```graphql
type Query {
  libros: [Libro!]!
  autores: [Autor!]!
}

type Libro {
  id: ID!
  titulo: String!
  anio: Int!
  autor: Autor!
}

type Autor {
  id: ID!
  nombre: String!
  pais: String!
  libros: [Libro!]!
}
```

`Libro.autor` y `Autor.libros` **no son atributos simples**: cada uno necesita un resolutor.

### Paso 4 · Resolutores uno a uno (`@SchemaMapping`)

```java
@Controller
public class BibliotecaController {

    private final LibroRepository libros;
    private final AutorRepository autores;

    public BibliotecaController(LibroRepository libros, AutorRepository autores) {
        this.libros = libros;
        this.autores = autores;
    }

    @QueryMapping public List<Libro> libros()  { return libros.findAll(); }
    @QueryMapping public List<Autor> autores() { return autores.findAll(); }

    @SchemaMapping(typeName = "Libro", field = "autor")
    public Autor autor(Libro libro) {
        return autores.findById(libro.getAutor().getId()).orElseThrow();   // una consulta POR libro
    }

    @SchemaMapping(typeName = "Autor", field = "libros")
    public List<Libro> libros(Autor autor) {
        return libros.findByAutorId(autor.getId());                         // una consulta POR autor
    }
}
```

!!! note "Por qué `getAutor().getId()` no hace consulta"
    El autor es `LAZY`: Hibernate guarda un *proxy* que **ya conoce su id**. Pedir el id no carga el autor; pedir el nombre, sí.

### Paso 5 · Contar las consultas

En GraphiQL lanza:

```graphql
{ libros { titulo autor { nombre } } }
```

Mira la consola y **cuenta las líneas `Hibernate:`**. Apunta el número en esta tabla. Haz lo mismo con `{ autores { nombre libros { titulo } } }`.

| Consulta GraphQL | Consultas SQL con `@SchemaMapping` | Con `@BatchMapping` |
|---|:-:|:-:|
| `libros { autor { nombre } }` | ____ | ____ |
| `autores { libros { titulo } }` | ____ | ____ |

Con 12 libros deberías ver **1 + 12 = 13** consultas: el **N+1**.

### Paso 6 · Arreglarlo con `@BatchMapping`

Sustituye los dos `@SchemaMapping` por:

```java
@BatchMapping(typeName = "Libro", field = "autor")
public Map<Libro, Autor> autor(List<Libro> lista) {
    Set<Long> ids = lista.stream().map(l -> l.getAutor().getId()).collect(Collectors.toSet());
    Map<Long, Autor> porId = autores.findAllById(ids).stream()
            .collect(Collectors.toMap(Autor::getId, a -> a));
    return lista.stream().collect(Collectors.toMap(l -> l, l -> porId.get(l.getAutor().getId())));
}

@BatchMapping(typeName = "Autor", field = "libros")
public Map<Autor, List<Libro>> libros(List<Autor> lista) {
    Map<Long, Autor> porId = lista.stream().collect(Collectors.toMap(Autor::getId, a -> a));
    Map<Long, List<Libro>> agrupados = libros.findByAutorIdIn(porId.keySet()).stream()
            .collect(Collectors.groupingBy(l -> l.getAutor().getId()));
    return lista.stream().collect(Collectors.toMap(a -> a, a -> agrupados.getOrDefault(a.getId(), List.of())));
}
```

Repite las dos consultas y completa la tabla. Tienen que salir **2** consultas en cada caso.

```mermaid
flowchart LR
    subgraph Antes["@SchemaMapping"]
        A1["SELECT libros"] --> A2["SELECT autor id=1"]
        A1 --> A3["SELECT autor id=1"]
        A1 --> A4["... ×12"]
    end
    subgraph Despues["@BatchMapping"]
        B1["SELECT libros"] --> B2["SELECT autores WHERE id IN (1,2,3,4)"]
    end
```

!!! warning "`equals` y `hashCode` en las entidades"
    El mapa que devuelve `@BatchMapping` usa la entidad como clave. Con las entidades sin `equals`/`hashCode` vale la identidad del objeto, que es justo lo que se necesita aquí (son los mismos objetos que te pasa Spring). **No** generes un `equals` con todos los campos.

### Paso 7 · Un test que cuenta

Añade `spring.jpa.properties.hibernate.generate_statistics=true` y escribe un `@SpringBootTest` con `HttpGraphQlTester` que lance `{ libros { autor { nombre } } }` y compruebe con `Statistics` de Hibernate que se han hecho **como mucho 2** consultas:

```java
@SpringBootTest
@AutoConfigureHttpGraphQlTester
class NmasUnoTest {

    @Autowired HttpGraphQlTester tester;
    @Autowired EntityManagerFactory emf;

    @Test
    void librosConAutorEnDosConsultas() {
        Statistics st = emf.unwrap(SessionFactory.class).getStatistics();
        st.clear();
        tester.document("{ libros { titulo autor { nombre } } }").execute()
              .path("libros").entityList(Object.class).hasSize(12);
        assertThat(st.getPrepareStatementCount()).isLessThanOrEqualTo(2);
    }
}
```

!!! success "Comprobaciones del G3"
    - [ ] Las dos consultas anidadas funcionan.
    - [ ] La tabla del paso 5 está completa: 13 → 2 y 5 → 2.
    - [ ] El test de estadísticas pasa con `@BatchMapping` y **falla** si vuelves a `@SchemaMapping`.

---

## G4 · Suscripciones y filtros

**Objetivo:** un gestor de **incidencias** con un **filtro** de entrada y una **suscripción** que avisa en tiempo real de las incidencias nuevas o cerradas, filtrando por prioridad.

**Dependencias:** *Spring Web*, *Spring for GraphQL*, *WebSocket*. **Artefacto:** `incidencias`.

```mermaid
flowchart LR
    M1["mutation abrirIncidencia"] --> S[IncidenciaService]
    M2["mutation cerrarIncidencia"] --> S
    S -- "emitir(cambio)" --> K(("Sinks.Many"))
    K -- "flujo().filter(prioridad)" --> C1["subscription ALTA"]
    K -- "flujo()" --> C2["subscription (todas)"]
```

### Paso 1 · Configuración

```properties
spring.graphql.graphiql.enabled=true
spring.graphql.websocket.path=/graphql
```

### Paso 2 · El esquema

```graphql
type Query {
  incidencias(filtro: FiltroIncidencias): [Incidencia!]!
}

type Mutation {
  abrirIncidencia(titulo: String!, prioridad: Prioridad!): Incidencia!
  cerrarIncidencia(id: ID!): Incidencia!
}

type Subscription {
  cambios(prioridad: Prioridad): Cambio!
}

type Incidencia {
  id: ID!
  titulo: String!
  prioridad: Prioridad!
  estado: Estado!
  abierta: String!          # fecha y hora, como texto ISO
}

type Cambio {
  tipo: TipoCambio!
  incidencia: Incidencia!
}

input FiltroIncidencias {
  prioridad: Prioridad
  estado: Estado
  texto: String
}

enum Prioridad { BAJA MEDIA ALTA }
enum Estado { ABIERTA CERRADA }
enum TipoCambio { ABIERTA CERRADA }
```

### Paso 3 · Modelo y «altavoz»

```java
public enum Prioridad { BAJA, MEDIA, ALTA }
public enum Estado { ABIERTA, CERRADA }
public enum TipoCambio { ABIERTA, CERRADA }

public record Incidencia(Long id, String titulo, Prioridad prioridad, Estado estado, String abierta) {}
public record Cambio(TipoCambio tipo, Incidencia incidencia) {}
public record FiltroIncidencias(Prioridad prioridad, Estado estado, String texto) {}
```

```java
@Component
public class AltavozIncidencias {

    private final Sinks.Many<Cambio> sink = Sinks.many().multicast().directBestEffort();

    public void emitir(Cambio c) { sink.tryEmitNext(c); }

    public Flux<Cambio> flujo() { return sink.asFlux(); }
}
```

`multicast` reparte cada valor a **todos** los suscritos; `directBestEffort` no guarda nada para quien se suscriba tarde.

### Paso 4 · El servicio

```java
@Service
public class IncidenciaService {

    private final Map<Long, Incidencia> datos = new ConcurrentHashMap<>();
    private final AtomicLong secuencia = new AtomicLong();
    private final AltavozIncidencias altavoz;

    public IncidenciaService(AltavozIncidencias altavoz) { this.altavoz = altavoz; }

    public List<Incidencia> buscar(FiltroIncidencias f) {
        return datos.values().stream()
                .filter(i -> f == null || f.prioridad() == null || i.prioridad() == f.prioridad())
                .filter(i -> f == null || f.estado() == null || i.estado() == f.estado())
                .filter(i -> f == null || f.texto() == null
                        || i.titulo().toLowerCase().contains(f.texto().toLowerCase()))
                .sorted(Comparator.comparing(Incidencia::id))
                .toList();
    }

    public Incidencia abrir(String titulo, Prioridad prioridad) {
        long id = secuencia.incrementAndGet();
        Incidencia i = new Incidencia(id, titulo, prioridad, Estado.ABIERTA, LocalDateTime.now().withNano(0).toString());
        datos.put(id, i);
        altavoz.emitir(new Cambio(TipoCambio.ABIERTA, i));
        return i;
    }

    public Incidencia cerrar(Long id) {
        Incidencia actual = datos.get(id);
        if (actual == null) throw new NoSuchElementException("No existe la incidencia " + id);
        Incidencia cerrada = new Incidencia(id, actual.titulo(), actual.prioridad(), Estado.CERRADA, actual.abierta());
        datos.put(id, cerrada);
        altavoz.emitir(new Cambio(TipoCambio.CERRADA, cerrada));
        return cerrada;
    }
}
```

!!! note "Reutilización"
    El servicio **emite** cambios; no sabe si los escucha una suscripción GraphQL, un WebSocket o un test.

### Paso 5 · El controlador

```java
@Controller
public class IncidenciaController {

    private final IncidenciaService service;
    private final AltavozIncidencias altavoz;

    public IncidenciaController(IncidenciaService service, AltavozIncidencias altavoz) {
        this.service = service;
        this.altavoz = altavoz;
    }

    @QueryMapping
    public List<Incidencia> incidencias(@Argument FiltroIncidencias filtro) { return service.buscar(filtro); }

    @MutationMapping
    public Incidencia abrirIncidencia(@Argument String titulo, @Argument Prioridad prioridad) {
        return service.abrir(titulo, prioridad);
    }

    @MutationMapping
    public Incidencia cerrarIncidencia(@Argument Long id) { return service.cerrar(id); }

    @SubscriptionMapping
    public Flux<Cambio> cambios(@Argument Prioridad prioridad) {
        return altavoz.flujo()
                .filter(c -> prioridad == null || c.incidencia().prioridad() == prioridad);
    }
}
```

### Paso 6 · Probar la suscripción

1. En GraphiQL, **pestaña 1**: `subscription { cambios(prioridad: ALTA) { tipo incidencia { id titulo } } }`. Pulsa ejecutar: se queda **esperando**.
2. **Pestaña 2**: `subscription { cambios { tipo incidencia { titulo prioridad } } }`.
3. **Pestaña 3**: abre una incidencia `BAJA` y otra `ALTA`, y cierra la `ALTA`.
4. La pestaña 1 solo recibe los cambios de la `ALTA`; la 2, todos.

Abre **Red → WS** en el navegador: la suscripción viaja por un **WebSocket** a `/graphql`.

### Paso 7 · Test de la suscripción

```java
@GraphQlTest(IncidenciaController.class)
@Import({IncidenciaService.class, AltavozIncidencias.class})
class SuscripcionTest {

    @Autowired GraphQlTester tester;
    @Autowired IncidenciaService service;

    @Test
    void soloLlegaLaPrioridadPedida() {
        Flux<String> titulos = tester.document("subscription { cambios(prioridad: ALTA) { incidencia { titulo } } }")
                .executeSubscription()
                .toFlux("cambios.incidencia.titulo", String.class);

        StepVerifier.create(titulos)
                .then(() -> { service.abrir("baja", Prioridad.BAJA); service.abrir("urgente", Prioridad.ALTA); })
                .expectNext("urgente")
                .thenCancel()
                .verify(Duration.ofSeconds(3));
    }
}
```

`StepVerifier` viene en `reactor-test`: añádelo con `<scope>test</scope>`.

!!! success "Comprobaciones del G4"
    - [ ] El filtro combina prioridad, estado y texto, y sin filtro devuelve todas.
    - [ ] La suscripción filtrada solo recibe su prioridad.
    - [ ] En **Red → WS** se ve el WebSocket de la suscripción.
    - [ ] El test de la suscripción pasa.

---

## GP1 · Películas y reseñas

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el G3.

Una web de cine quiere una API GraphQL para su catálogo.

**Requisitos**

1. JPA con H2: `Pelicula` (título, año, director, género) y `Resena` (autor, nota del 1 al 5, comentario, fecha), con relación **1—N**. Al menos 6 películas y 20 reseñas en `data.sql`.
2. `Query`: `peliculas(filtro: FiltroPeliculas)` con filtro opcional por género, año mínimo y texto en el título; `pelicula(id)`.
3. `Pelicula` tiene los campos `resenas` (todas), `ultimasResenas(n: Int!)` (las *n* más recientes) y **`notaMedia: Float`**, que **no está en la base de datos**: se calcula.
4. `Mutation`: `anadirResena(peliculaId, entrada: ResenaInput!)`. Nota fuera de 1–5 o comentario vacío → `BAD_REQUEST`; película inexistente → `NOT_FOUND`.
5. La consulta `{ peliculas { titulo notaMedia resenas { nota } } }` hace **como mucho 3** consultas SQL.
6. Tests con `GraphQlTester`: un filtro, una mutación correcta y los dos errores.

**Criterios de aceptación**

- [ ] `notaMedia` se actualiza al añadir una reseña.
- [ ] Los errores llegan con su tipo.
- [ ] El número de consultas del punto 5 está comprobado (con `show-sql` o con un test).

??? tip "Pistas"
    - `notaMedia` y `resenas` pueden resolverse con `@BatchMapping`, los dos a partir de una consulta de reseñas `findByPeliculaIdIn(...)`.
    - `@BatchMapping` no recibe argumentos del campo: `ultimasResenas(n)` va con `@SchemaMapping` y `@Argument int n`.

---

## GP2 · Subasta en vivo

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el G4.

Una casa de subastas quiere que los pujadores vean las pujas de los demás al momento.

**Requisitos**

1. `Subasta`: artículo, precio de salida, puja actual, mejor postor, incremento mínimo, fecha de cierre y estado (`ABIERTA`, `CERRADA`). En memoria o con JPA, como prefieras.
2. `Query`: `subastas(estado: EstadoSubasta)` y `subasta(id)` con sus pujas.
3. `Mutation`: `crearSubasta(entrada)` y **`pujar(subastaId, postor, cantidad)`**.
4. Reglas de `pujar`, con errores de tipo `BAD_REQUEST` o `NOT_FOUND`:
    - la subasta existe y está abierta;
    - la cantidad supera la puja actual en, al menos, el incremento mínimo;
    - el postor no puede pujar dos veces seguidas.
5. `Subscription`: `pujas(subastaId: ID!)` recibe cada puja válida de esa subasta; `subastaCerrada` avisa cuando una subasta cierra.
6. Un `@Scheduled` cierra las subastas cuya fecha de cierre ha pasado y emite `subastaCerrada` con el ganador.
7. Con dos pujas **a la vez** por la misma cantidad, solo una puede ganar.
8. Tests: reglas de `pujar` y una suscripción con `StepVerifier`.

**Criterios de aceptación**

- [ ] Dos pestañas de GraphiQL suscritas a la misma subasta reciben las pujas de una tercera.
- [ ] Una puja inválida da error y **no** llega a los suscritos.
- [ ] Al pasar la hora de cierre, llega `subastaCerrada` con el ganador.

??? tip "Pistas"
    - Un `Sinks.Many` para las pujas y otro para los cierres; la suscripción `pujas` filtra por `subastaId`.
    - Para el punto 7: `synchronized` en el método `pujar` del servicio, o un `ReentrantLock` por subasta.
