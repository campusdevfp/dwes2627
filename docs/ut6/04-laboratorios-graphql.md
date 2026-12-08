# 4. Laboratorios de GraphQL

!!! abstract "Cómo trabajar estos laboratorios"
    Cada laboratorio es un **proyecto nuevo** creado en [start.spring.io](https://start.spring.io): **Maven**, **Java 21**, **Spring Boot 3.5.x**, grupo `es.dwes`, con las dependencias que indique. Los esquemas van en `src/main/resources/graphql/schema.graphqls`.

    En todos activa la consola **GraphiQL** en `application.properties`:

    ```properties
    spring.graphql.graphiql.enabled=true
    ```

    y abre `http://localhost:8080/graphiql`. Antes de empezar, repasa la [teoría de GraphQL](02-graphql.md).

!!! info "Cómo se prueban"
    - **GraphiQL** (`/graphiql`): para escribir consultas con autocompletado y para las **suscripciones**.
    - **Bruno**: crea una petición de tipo **GraphQL** (*New Request → GraphQL*), con URL `{{baseUrl}}/graphql`. En la pestaña *Query* va la operación y en *Variables* el JSON de las variables. Guarda las peticiones de cada laboratorio en una colección: es tu batería de pruebas.
    - Recuerda: en GraphQL un error **no** cambia el código HTTP. Mira siempre `errors` en la respuesta.

| Lab | Nivel | Tiempo | Qué se practica |
|---|:-:|:-:|---|
| [G1 · Primer esquema y consultas](#g1-primer-esquema-y-consultas) | :material-signal-cellular-1: Sencillo | 1 h | Esquema, `@QueryMapping`, `@Argument`, GraphiQL, Bruno |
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

### Paso 6 · Pruébalo con Bruno

Crea una colección `G1` con una petición GraphQL por consulta. Añade además estas, que enseñan cosas nuevas:

| Petición | Qué enseña |
|---|---|
| `{ novelas: librosPorGenero(genero: NOVELA) { titulo } poesia: librosPorGenero(genero: POESIA) { titulo } }` | Los **alias**: el mismo campo dos veces con argumentos distintos |
| `query PorGenero($g: Genero!) { librosPorGenero(genero: $g) { titulo } }` con variables `{"g": "ENSAYO"}` | Las **variables** |
| `{ libros { titulo editorial } }` | Error de **validación**: el campo no existe en el esquema y no se llega a Java |
| `{ librosPorGenero(genero: TEATRO) { titulo } }` | Error de validación: `TEATRO` no es un valor del `enum` |

!!! success "Comprobaciones del G1"
    - [ ] Las cuatro consultas del paso 4 funcionan en GraphiQL.
    - [ ] La pestaña *Docs* de GraphiQL muestra el esquema.
    - [ ] El `curl` devuelve un JSON con `data.libros`.
    - [ ] La colección de Bruno tiene las consultas del paso 4 y las del paso 6, y todas responden lo esperado.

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

### Paso 7 · Pruébalo con Bruno

Colección `G2`, lanzada **en orden** (las tareas viven en memoria: si reinicias, empiezan de cero):

| # | Operación | Variables | Resultado esperado |
|:-:|---|---|---|
| 1 | `crearTarea` | `{"e": {"titulo": "Repasar GraphQL", "prioridad": "ALTA"}}` | Tarea 1, `ALTA` |
| 2 | `crearTarea` | `{"e": {"titulo": "Hacer el G2"}}` | Tarea 2, `MEDIA` (valor por defecto) |
| 3 | `crearTarea` | `{"e": {"titulo": "Ordenar apuntes", "prioridad": "BAJA"}}` | Tarea 3 |
| 4 | `completarTarea(id: 1)` | — | `hecha: true` |
| 5 | `tareas(pendientes: true)` | — | Solo la 2 y la 3 |
| 6 | `tarea(id: 99)` | — | `NOT_FOUND` |
| 7 | `crearTarea` | `{"e": {"titulo": "  "}}` | `BAD_REQUEST` |
| 8 | `crearTarea` | `{"e": {"titulo": "X", "prioridad": "URGENTE"}}` | Error de validación de la variable |
| 9 | `borrarTarea(id: 3)` | — | `true`; si la repites, `false` |

En todas, el código HTTP es **`200`**.

!!! success "Comprobaciones del G2"
    - [ ] Las mutaciones crean, completan y borran.
    - [ ] Las variables funcionan en GraphiQL.
    - [ ] Una tarea inexistente da `NOT_FOUND` y un título vacío `BAD_REQUEST`, los dos con HTTP `200`.
    - [ ] Las nueve peticiones de Bruno responden lo esperado.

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

### Paso 7 · Las dos versiones en el mismo proyecto

Para comparar sin borrar código, deja los dos juegos de resolutores en **dos clases** y elige cuál se carga con una propiedad:

```java
@Controller
@ConditionalOnProperty(name = "biblioteca.resolutores", havingValue = "uno-a-uno")
public class ResolutoresUnoAUno { /* los dos @SchemaMapping del paso 4 */ }

@Controller
@ConditionalOnProperty(name = "biblioteca.resolutores", havingValue = "lotes", matchIfMissing = true)
public class ResolutoresPorLotes { /* los dos @BatchMapping del paso 6 */ }
```

```properties
biblioteca.resolutores=lotes        # o uno-a-uno
```

No puede haber **dos** resolutores para el mismo campo: por eso solo se carga una de las dos clases. Las consultas (`libros`, `autores`) se quedan en `BibliotecaController`.

**Pruébalo con Bruno:** guarda en una colección `{ libros { titulo anio } }`, `{ libros { titulo autor { nombre } } }` y `{ autores { nombre libros { titulo } } }`. Lánzalas con cada valor de la propiedad y rellena la tabla del paso 5 mirando la consola. La primera hace **1** consulta en los dos casos: si no pides el autor, no se resuelve.

!!! success "Comprobaciones del G3"
    - [ ] Las dos consultas anidadas funcionan.
    - [ ] La tabla del paso 5 está completa: 13 → 2 y 5 → 2.
    - [ ] Cambiando `biblioteca.resolutores` se pasa de una versión a otra sin tocar el código.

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
        if (actual == null) throw new IncidenciaNotFoundException(id);
        if (actual.estado() == Estado.CERRADA) throw new IllegalArgumentException("La incidencia " + id + " ya está cerrada");
        Incidencia cerrada = new Incidencia(id, actual.titulo(), actual.prioridad(), Estado.CERRADA, actual.abierta());
        datos.put(id, cerrada);
        altavoz.emitir(new Cambio(TipoCambio.CERRADA, cerrada));
        return cerrada;
    }
}
```

!!! note "Reutilización"
    El servicio **emite** cambios; no sabe si los escucha una suscripción GraphQL, un WebSocket o nadie.

Para los errores, `IncidenciaNotFoundException` (como la `TareaNotFoundException` del G2) y el mismo `ErroresGraphQl`: `NOT_FOUND` y `BAD_REQUEST`. Añade también al principio de `abrir` la comprobación de que el título no está vacío.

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

### Paso 7 · Pruébalo con Bruno (y GraphiQL)

Bruno **no** abre suscripciones: déjalas abiertas en GraphiQL (pasos 6.1 y 6.2) y lanza las mutaciones desde Bruno. Así ves que una petición HTTP normal acaba llegando, por WebSocket, a quien escucha.

| # | Operación | Qué tiene que pasar |
|:-:|---|---|
| 1 | `abrirIncidencia` con prioridad `BAJA` | Llega solo a la suscripción sin filtro |
| 2 | `abrirIncidencia` con prioridad `ALTA` | Llega a las dos |
| 3 | `abrirIncidencia` con prioridad `MEDIA` | Llega solo a la suscripción sin filtro |
| 4 | `incidencias(filtro: $f)` con `{"f": {"prioridad": "ALTA"}}` | Solo la 2 |
| 5 | `incidencias(filtro: $f)` con `{"f": {"texto": "aula"}}` | Las que contienen «aula» |
| 6 | `cerrarIncidencia(id: 2)` | Las dos suscripciones reciben un cambio `CERRADA` |
| 7 | `cerrarIncidencia(id: 2)` otra vez | `BAD_REQUEST` y **ningún** aviso |
| 8 | `cerrarIncidencia(id: 99)` | `NOT_FOUND` |

!!! success "Comprobaciones del G4"
    - [ ] El filtro combina prioridad, estado y texto, y sin filtro devuelve todas.
    - [ ] La suscripción filtrada solo recibe su prioridad.
    - [ ] En **Red → WS** se ve el WebSocket de la suscripción.
    - [ ] Una mutación que falla no llega a ninguna suscripción.

---

## GP1 · Películas y reseñas

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el G3. **Artefacto:** `peliculas`. **Dependencias:** *Spring Web*, *Spring for GraphQL*, *Spring Data JPA*, *H2 Database*.

### El encargo

Una web de cine está rehaciendo su aplicación móvil. La pantalla del catálogo muestra el título y la **nota media** de cada película; la ficha de una película muestra sus **últimas reseñas**. Cada pantalla necesita datos distintos, así que la web quiere una **API GraphQL** en lugar de varios endpoints REST. Hay una condición: la pantalla del catálogo no puede lanzar más de **3 consultas SQL**, tenga 7 películas o 700.

### El modelo

```mermaid
erDiagram
    PELICULA ||--o{ RESENA : tiene
    PELICULA {
        bigint id
        string titulo
        int anio
        string director
        string genero
    }
    RESENA {
        bigint id
        bigint pelicula_id
        string autor
        int nota
        string comentario
        timestamp fecha
    }
```

- `Genero`: `DRAMA`, `COMEDIA`, `TERROR`, `ANIMACION`, `CIENCIA_FICCION`.
- La relación se guarda en `Resena` (`@ManyToOne(fetch = LAZY)`); `Pelicula` **no** necesita una lista de reseñas.
- `data.sql` con **al menos 7 películas y 20 reseñas**. Una de las películas **sin reseñas** (para ver `notaMedia: null`).

### El esquema (obligatorio, tal cual)

```graphql
type Query {
  peliculas(filtro: FiltroPeliculas): [Pelicula!]!
  pelicula(id: ID!): Pelicula!
}

type Mutation {
  anadirResena(peliculaId: ID!, entrada: ResenaInput!): Resena!
}

type Pelicula {
  id: ID!
  titulo: String!
  anio: Int!
  director: String!
  genero: Genero!
  resenas: [Resena!]!                 # todas
  ultimasResenas(n: Int!): [Resena!]! # las n más recientes
  notaMedia: Float                    # calculada; null si no hay reseñas
}

type Resena { id: ID! autor: String! nota: Int! comentario: String! fecha: String! }

input FiltroPeliculas { genero: Genero anioMinimo: Int texto: String }
input ResenaInput { autor: String! nota: Int! comentario: String! }

enum Genero { DRAMA COMEDIA TERROR ANIMACION CIENCIA_FICCION }
```

### Qué tiene que hacer cada campo

| Campo | Comportamiento |
|---|---|
| `peliculas(filtro)` | Sin filtro, todas. Cada campo del filtro es **opcional** y se combinan con «y»: `genero` exacto, `anio >= anioMinimo`, `texto` contenido en el título sin distinguir mayúsculas |
| `pelicula(id)` | La película, o `NOT_FOUND` |
| `Pelicula.resenas` | Todas sus reseñas |
| `Pelicula.ultimasResenas(n)` | Las `n` más recientes, de la más nueva a la más antigua. `n` entre 1 y 50; si no, `BAD_REQUEST` |
| `Pelicula.notaMedia` | Media de las notas con **un decimal** (4.25 → 4.3). `null` si no tiene reseñas. **No** es una columna |
| `anadirResena` | Guarda la reseña con la fecha y hora actuales |

### Reglas de `anadirResena`

| Situación | Error |
|---|---|
| La película no existe | `NOT_FOUND` |
| `nota` fuera de 1–5 | `BAD_REQUEST` |
| `autor` o `comentario` vacíos (o solo espacios) | `BAD_REQUEST` |

Las validaciones van en el **servicio**, no en el controlador GraphQL.

### Ejemplo

```graphql
{ pelicula(id: 6) { titulo notaMedia ultimasResenas(n: 2) { autor nota fecha } } }
```

```json
{ "data": { "pelicula": {
    "titulo": "Mar adentro", "notaMedia": 4.0,
    "ultimasResenas": [
      { "autor": "Rubén", "nota": 3, "fecha": "2025-06-01T17:10" },
      { "autor": "Paula", "nota": 4, "fecha": "2025-04-02T21:00" } ] } } }
```

### Pruébalo con Bruno

Colección con: catálogo con `notaMedia`; catálogo con `notaMedia` y `resenas { nota }` (cuenta las consultas en la consola); filtro por género; filtro combinado (`anioMinimo` + `texto`); una película con `ultimasResenas(n: 2)`; añadir una reseña a la película sin reseñas y volver a pedir su `notaMedia`; y los cuatro errores (nota 7, comentario vacío, película inexistente al reseñar y al consultar).

### Criterios de aceptación

- [ ] El esquema es exactamente el del enunciado.
- [ ] Los filtros funcionan por separado y combinados.
- [ ] `notaMedia` se actualiza al añadir una reseña y es `null` en la película sin reseñas.
- [ ] `{ peliculas { titulo notaMedia resenas { nota } } }` hace **como mucho 3** consultas SQL (compruébalo con `spring.jpa.show-sql=true`).
- [ ] Los errores llegan con su tipo y HTTP `200`.

??? tip "Pistas (ábrelas solo si te atascas)"
    - `resenas` y `notaMedia` con `@BatchMapping`, los dos a partir de `findByPeliculaIdIn(ids)` agrupado por película.
    - `@BatchMapping` **no recibe argumentos** del campo: `ultimasResenas(n)` va con `@SchemaMapping` y `@Argument int n`. En el repositorio, `findByPeliculaIdOrderByFechaDesc(Long id, Limit limite)`.
    - En un `@BatchMapping` que devuelve un `Map`, una película que **no** está en el mapa recibe `null`.
    - Los errores, con un `DataFetcherExceptionResolverAdapter` como en el G2.

---

## GP2 · Subasta en vivo

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el G4. **Artefacto:** `subasta`. **Dependencias:** *Spring Web*, *Spring for GraphQL*, *WebSocket*. Los datos se guardan **en memoria**.

### El encargo

Una casa de subastas por internet quiere que quien está pujando vea **al momento** las pujas de los demás, y que todos se enteren de **quién gana** cuando la subasta se cierra. Cada subasta dura unos minutos y se cierra **sola** al llegar su hora; el subastador también puede cerrarla a mano.

```mermaid
flowchart LR
    B["Pujadores<br/>mutation pujar"] --> S[SubastaService]
    R["Reloj<br/>@Scheduled cada segundo"] -- "cerrarVencidas()" --> S
    S -- "puja válida" --> K1(("Sinks<br/>pujas"))
    S -- "subasta cerrada" --> K2(("Sinks<br/>cierres"))
    K1 -- "filtra por subastaId" --> C1["subscription pujas(subastaId)"]
    K2 --> C2["subscription subastaCerrada"]
```

### El esquema (obligatorio, tal cual)

```graphql
type Query {
  subastas(estado: EstadoSubasta): [Subasta!]!
  subasta(id: ID!): Subasta!
}

type Mutation {
  crearSubasta(entrada: SubastaInput!): Subasta!
  pujar(subastaId: ID!, postor: String!, cantidad: Int!): Puja!
  cerrarSubasta(id: ID!): Subasta!
}

type Subscription {
  pujas(subastaId: ID!): Puja!
  subastaCerrada: Subasta!
}

type Subasta {
  id: ID!
  articulo: String!
  precioSalida: Int!
  pujaActual: Int!            # al principio, el precio de salida
  mejorPostor: String         # null mientras nadie puje; al cerrar, el ganador
  incrementoMinimo: Int!
  pujaMinima: Int!            # lo mínimo que hay que ofrecer ahora mismo
  cierre: String!             # fecha y hora de cierre
  estado: EstadoSubasta!
  pujas: [Puja!]!             # en orden de llegada
}

type Puja { subastaId: ID! postor: String! cantidad: Int! hora: String! }

input SubastaInput { articulo: String! precioSalida: Int! incrementoMinimo: Int! minutos: Int! }

enum EstadoSubasta { ABIERTA CERRADA }
```

### Reglas

**Crear** (`BAD_REQUEST` si no se cumple): artículo no vacío; precio de salida e incremento mínimo positivos; duración entre 1 y 1440 minutos. La subasta nace `ABIERTA`, con `pujaActual = precioSalida`, sin `mejorPostor` y con `cierre = ahora + minutos`.

**Pujar:**

| Situación | Resultado |
|---|---|
| La subasta no existe | `NOT_FOUND` |
| La subasta está cerrada | `BAD_REQUEST` |
| `cantidad < pujaMinima` | `BAD_REQUEST`, con la puja mínima en el mensaje |
| El postor es el `mejorPostor` actual (pujaría contra sí mismo) | `BAD_REQUEST` |
| Todo correcto | Se registra la puja, se actualizan `pujaActual` y `mejorPostor`, y se emite a los suscritos |

`pujaMinima` = `precioSalida` si nadie ha pujado todavía; si no, `pujaActual + incrementoMinimo`.

**Cerrar:** a mano con `cerrarSubasta` (`BAD_REQUEST` si ya estaba cerrada) o automáticamente, cuando un **reloj** (`@Scheduled`, cada segundo) ve que ha pasado su hora de cierre. En los dos casos se emite la subasta por `subastaCerrada`.

**Concurrencia:** si dos postores pujan **a la vez** la misma cantidad válida, **solo una** de las dos pujas puede aceptarse; la otra recibe `BAD_REQUEST`.

**Suscripciones:** `pujas(subastaId)` recibe solo las pujas **válidas** de esa subasta; `subastaCerrada` recibe todas las subastas que se cierran.

### Ejemplo de una partida

Subasta 1: precio de salida 100, incremento 10.

| Puja | Resultado | `pujaActual` / `mejorPostor` / `pujaMinima` |
|---|---|---|
| Ana, 100 | ✔ | 100 / Ana / 110 |
| Ana, 150 | ✘ «No puedes pujar dos veces seguidas» | sin cambios |
| Luis, 105 | ✘ «La puja mínima es 110» | sin cambios |
| Luis, 110 | ✔ | 110 / Luis / 120 |
| Ana, 130 | ✔ | 130 / Ana / 140 |
| `cerrarSubasta(id: 1)` | `subastaCerrada` con Ana, 130 | — |
| Luis, 200 | ✘ «La subasta 1 está cerrada» | — |

### Pruébalo

- **GraphiQL**: dos pestañas con `subscription { pujas(subastaId: 1) { postor cantidad } }` y otra con `subscription { subastaCerrada { articulo mejorPostor pujaActual } }`.
- **Bruno**: una colección con la creación, la partida del ejemplo (en ese orden), la consulta de la subasta con sus pujas, `subastas(estado: CERRADA)`, una subasta inexistente y una creación inválida.

### Criterios de aceptación

- [ ] El esquema es exactamente el del enunciado.
- [ ] Las dos pestañas suscritas a la subasta 1 reciben las pujas válidas lanzadas desde Bruno, y **ninguna** inválida.
- [ ] La partida del ejemplo da exactamente esos resultados.
- [ ] Al cerrar (a mano o al pasar la hora) llega `subastaCerrada` con el ganador.
- [ ] La comprobación y el registro de una puja están protegidos frente a pujas simultáneas.

??? tip "Pistas (ábrelas solo si te atascas)"
    - Dos `Sinks.many().multicast().directBestEffort()`: uno para pujas y otro para cierres. La suscripción `pujas` filtra con `.filter(p -> p.subastaId().equals(id))`.
    - Emite la puja **después** de validarla y registrarla: así una puja inválida nunca llega a nadie.
    - Concurrencia: `synchronized (subasta) { comprobar y registrar }`, o un `ReentrantLock` por subasta.
    - `@EnableScheduling` en la aplicación; el reloj, en una clase aparte que llama al servicio.
