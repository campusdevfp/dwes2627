# 4. Laboratorios de GraphQL

## Cómo se trabajan

Igual que en WebSockets: **seis laboratorios**, alternando uno que hace el profesor en clase con uno que haces tú. Lo **imprescindible** de cada uno está marcado y lo demás son **ampliaciones**; en el **G5** partes de un **proyecto base**, y el **G6** es **opcional**.

| Lab | Quién lo hace | Nivel | Qué se practica |
|---|---|:-:|---|
| [G1 · Primer esquema y consultas](#g1-primer-esquema-y-consultas) | :material-presentation: El profesor, en clase | Sencillo | El esquema, `@QueryMapping`, `@Argument`, GraphiQL |
| [G2 · Mutaciones y errores](#g2-mutaciones-y-errores) | :material-account: **Tú** | Sencillo | `input`, `@MutationMapping`, variables, errores con tipo |
| [G3 · Relaciones con JPA y el N+1](#g3-relaciones-con-jpa-y-el-n1) | :material-presentation: El profesor, en clase | Medio | `@SchemaMapping`, contar consultas, `@BatchMapping` · **H2 y PostgreSQL** |
| [G4 · Suscripciones y filtros](#g4-suscripciones-y-filtros) | :material-account: **Tú** | Medio | `input` de filtro, `Sinks.Many`, `@SubscriptionMapping` |
| [G5 · Películas y reseñas](#g5-peliculas-y-resenas) | :material-account: **Tú**, con proyecto base | Medio | Lo del G3 con un campo calculado · **H2 y PostgreSQL** |
| [G6 · Subasta en vivo](#g6-subasta-en-vivo) | :material-star-outline: **Opcional** | Avanzado | Lo del G4 con reglas de negocio y un reloj |

!!! abstract "Antes de empezar cada laboratorio"
    1. Crea el proyecto en [start.spring.io](https://start.spring.io): **Maven**, **Java 21**, **Spring Boot 3.5.x**, grupo `es.dwes`, el artefacto y las dependencias que indique el laboratorio. La de GraphQL se llama **Spring for GraphQL**.
    2. El esquema va en **`src/main/resources/graphql/schema.graphqls`** (crea la carpeta `graphql`).
    3. En `application.properties`, activa siempre la consola GraphiQL:

        ```properties
        spring.graphql.graphiql.enabled=true
        ```

    Repasa antes la [teoría de GraphQL](02-graphql.md).

---

## Cómo se prueba GraphQL

En GraphQL **no hay una URL por recurso**: todo va por **`POST /graphql`**, y lo que cambia es la **operación** que se envía dentro.

### GraphiQL: la consola en el navegador

Abre `http://localhost:8080/graphiql`. Tiene tres zonas:

| Zona | Para qué |
|---|---|
| Izquierda, arriba | Escribes la operación (`query`, `mutation` o `subscription`). **Ctrl+Espacio** autocompleta con lo que hay en el esquema |
| Izquierda, abajo: **Variables** | El JSON de las variables, si la operación las usa |
| Derecha | La respuesta. El botón ▶ (o **Ctrl+Intro**) ejecuta |
| Icono del libro (**Docs**) | El esquema documentado: qué se puede pedir y de qué tipo es cada campo |

Es la única herramienta de estos laboratorios que abre **suscripciones** (van por WebSocket): se escribe la `subscription`, se ejecuta y se queda esperando.

### Bruno: la batería de pruebas

En Bruno crea una petición de tipo **GraphQL** (*New Request → GraphQL*), con URL `{{baseUrl}}/graphql`:

- pestaña **Query**: la operación;
- pestaña **Variables**: el JSON de las variables.

Guarda las peticiones de cada laboratorio en una colección, **en orden**: es tu batería de pruebas y la puedes repetir cuando cambies algo. Bruno no abre suscripciones: déjalas escuchando en GraphiQL y lanza las mutaciones desde Bruno.

### Cómo leer una respuesta

```json
{
  "data":   { "tarea": null },
  "errors": [ { "message": "No existe la tarea 99",
                "path": ["tarea"],
                "extensions": { "classification": "NOT_FOUND" } } ]
}
```

- **`data`** trae lo que has pedido, con la **misma forma** que la consulta.
- **`errors`** solo aparece si algo ha fallado. `classification` dice el tipo: `NOT_FOUND`, `BAD_REQUEST`, `INTERNAL_ERROR`… o `ValidationError` si la consulta no cumple el esquema (un campo que no existe, un tipo equivocado).
- El código HTTP es **`200` aunque haya errores**. Mira siempre `errors`.

### Bases de datos

Los laboratorios con base de datos (**G3** y **G5**) funcionan con **H2** (por defecto) y, como ampliación, con **PostgreSQL** (perfil `postgres`), exactamente igual que el W4: mira [Bases de datos: H2 y PostgreSQL](03-laboratorios-websockets.md#bases-de-datos-h2-y-postgresql). La diferencia es que aquí hay un `data.sql` con datos de ejemplo, así que en el perfil `postgres` se usa `ddl-auto=create` (las tablas se recrean en cada arranque y `data.sql` no duplica filas) y `spring.sql.init.mode=always` (para que `data.sql` se ejecute también en PostgreSQL).

---

## G1 · Primer esquema y consultas

:material-presentation: **Lo hace el profesor en clase.**

**Objetivo:** una API GraphQL de **solo lectura** sobre un catálogo de libros en memoria.

**Qué vas a aprender:** las dos piezas de toda API GraphQL en Spring (el **esquema** y el **controlador**) y a consultarla con GraphiQL y con Bruno.

**Proyecto:** artefacto `catalogo` · dependencias *Spring Web* y *Spring for GraphQL*.

```mermaid
flowchart LR
    C["Cliente<br/>POST /graphql<br/>{ libros { titulo } }"] --> G["Spring for GraphQL<br/>lee el esquema"]
    G -- "campo libros" --> M["@QueryMapping libros()"]
    M --> S[LibroService]
```

Al terminar tendrás:

```text
src/main/java/es/dwes/catalogo/
├── CatalogoApplication.java
├── Genero.java · Libro.java          Paso 2
├── LibroService.java                 Paso 2
└── LibroGraphQlController.java       Paso 3
src/main/resources/
├── application.properties
└── graphql/schema.graphqls           Paso 1
```

### Paso 1 · El esquema: el contrato

El esquema dice **qué se puede pedir** y **de qué tipo es cada cosa**. Es lo primero que se escribe.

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

| Lo que ves | Qué significa |
|---|---|
| `type Query { ... }` | Los **puntos de entrada** de lectura: lo que el cliente puede pedir |
| `libro(id: ID!): Libro` | Un campo con un **argumento** `id` obligatorio que devuelve un `Libro`… **o `null`** (no lleva `!`) |
| `[Libro!]!` | Una lista que nunca es `null` de libros que nunca son `null` |
| `type Libro` | Un tipo de **salida**, con sus campos |
| `enum Genero` | Valores cerrados |

### Paso 2 · El modelo y el servicio

```java
public enum Genero {
    NOVELA, ENSAYO, POESIA
}
```

```java
/** Los componentes del record se llaman como los campos del esquema. */
public record Libro(Long id, String titulo, String autor, int anio, Genero genero) {
}
```

Los nombres de los componentes del `record` son **los mismos** que los campos del `type Libro`: así GraphQL sabe leerlos solo.

```java
import org.springframework.stereotype.Service;

import java.util.List;
import java.util.Optional;

@Service
public class LibroService {

    private final List<Libro> libros = List.of(
            new Libro(1L, "Nada", "Carmen Laforet", 1945, Genero.NOVELA),
            new Libro(2L, "La colmena", "Camilo José Cela", 1951, Genero.NOVELA),
            new Libro(3L, "Campos de Castilla", "Antonio Machado", 1912, Genero.POESIA),
            new Libro(4L, "Meditaciones del Quijote", "José Ortega y Gasset", 1914, Genero.ENSAYO));

    public List<Libro> todos() {
        return libros;
    }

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
import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.stereotype.Controller;

import java.util.List;

@Controller
public class LibroGraphQlController {

    private final LibroService service;

    public LibroGraphQlController(LibroService service) {
        this.service = service;
    }

    @QueryMapping
    public List<Libro> libros() {
        return service.todos();
    }

    @QueryMapping
    public Libro libro(@Argument Long id) {
        return service.porId(id).orElse(null);        // el esquema dice "Libro" (sin !): puede ser null
    }

    @QueryMapping
    public List<Libro> librosPorGenero(@Argument Genero genero) {
        return service.porGenero(genero);
    }
}
```

- **`@Controller`, no `@RestController`**: no hay rutas. Hay **un** endpoint, `/graphql`, y Spring llama al método según el **campo** pedido.
- **`@QueryMapping`**: este método resuelve el campo de `Query` **que se llama igual**. `libros()` resuelve `Query.libros`.
- **`@Argument`**: recoge un argumento del esquema por su nombre. Spring convierte el `ID` (que llega como texto) en `Long` y el `enum` del esquema en el `enum` de Java.
- Los campos de cada `Libro` (`titulo`, `autor`…) **no** necesitan método: GraphQL los lee del `record`.

### Paso 4 · Probarlo en GraphiQL

Arranca y abre `http://localhost:8080/graphiql`. Prueba, una a una:

```graphql
{ libros { titulo } }
```

```graphql
{ libros { titulo autor anio genero } }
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

Fíjate en tres cosas:

1. **Cada respuesta trae solo los campos pedidos**: la primera y la segunda consulta llaman al mismo método, pero devuelven cosas distintas.
2. El libro 99 devuelve `"libro": null` **sin error**: el esquema permite `null` (`Libro`, sin `!`).
3. Pulsa **Docs**: GraphiQL **lee el esquema** y lo muestra documentado. Con **Ctrl+Espacio** dentro de las llaves te propone los campos.

### Paso 5 · Pruébalo con Bruno

Crea una colección `G1` con una petición GraphQL por cada consulta del paso 4, y añade estas, que enseñan cosas nuevas:

| Petición | Qué enseña |
|---|---|
| `{ novelas: librosPorGenero(genero: NOVELA) { titulo } poesia: librosPorGenero(genero: POESIA) { titulo } }` | Los **alias**: el mismo campo dos veces con argumentos distintos, en una sola petición |
| `query PorGenero($g: Genero!) { librosPorGenero(genero: $g) { titulo autor } }` con variables `{"g": "ENSAYO"}` | Las **variables**: la consulta es fija y lo que cambia va aparte |
| `{ libros { titulo editorial } }` | Error de **validación**: `editorial` no existe en el esquema y no se llega a ejecutar Java |
| `{ librosPorGenero(genero: TEATRO) { titulo } }` | Error de validación: `TEATRO` no es un valor del `enum` |

!!! success "Comprobaciones del G1"
    - [ ] Las cinco consultas del paso 4 funcionan en GraphiQL.
    - [ ] La pestaña *Docs* de GraphiQL muestra el esquema.
    - [ ] La colección de Bruno responde lo esperado, incluidos los dos errores de validación.
    - [ ] Sabes explicar por qué el libro 99 da `null` y no un error.

---

## G2 · Mutaciones y errores

:material-account: **Lo haces tú.** Tienes todo el código: lee la explicación de cada paso antes de copiarlo.

**Objetivo:** una lista de tareas en la que, además de leer, se **escriben** datos con **mutaciones**. Los datos de entrada llegan en un **`input`**, se usan **variables** y los errores llegan **con tipo** (`NOT_FOUND`, `BAD_REQUEST`).

**Qué cambia respecto al G1:**

| G1 | G2 |
|---|---|
| Solo `type Query` | `type Query` **y** `type Mutation` |
| Argumentos sueltos (`id`, `genero`) | Un **`input`** con varios campos para crear |
| Datos fijos | Datos que cambian, en memoria |
| Un libro que no existe da `null` | Una tarea que no existe da un **error `NOT_FOUND`** |

**Proyecto:** artefacto `tareas` · dependencias *Spring Web* y *Spring for GraphQL*.

Al terminar tendrás:

```text
src/main/java/es/dwes/tareas/
├── TareasApplication.java
├── Prioridad.java · Tarea.java · TareaInput.java     Paso 2
├── TareaNotFoundException.java                        Paso 2
├── TareaService.java                                  Paso 3
├── TareaGraphQlController.java                        Paso 4
└── ErroresGraphQl.java                                Paso 6
src/main/resources/graphql/schema.graphqls             Paso 1
```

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

- **`type Mutation`**: los puntos de entrada que **cambian** datos.
- **`input TareaInput`**: un tipo de **entrada**. Los `type` solo sirven para devolver; para recibir un objeto como argumento hace falta un `input`.
- **Valores por defecto**: `pendientes: Boolean = false` y `prioridad: Prioridad = MEDIA`. Si el cliente no los envía, valen eso.
- **`tarea(id: ID!): Tarea!`** ahora lleva `!`: una tarea que no existe **no** puede ser `null`; será un error.

### Paso 2 · El modelo, el `input` y la excepción

```java
public enum Prioridad {
    BAJA, MEDIA, ALTA
}
```

```java
public record Tarea(Long id, String titulo, Prioridad prioridad, boolean hecha) {

    Tarea completada() {
        return new Tarea(id, titulo, prioridad, true);
    }
}
```

Un `record` no se puede modificar. Para completar una tarea, `completada()` devuelve **otra** tarea igual pero con `hecha = true`.

```java
/** Si el cliente no envía la prioridad, el esquema pone MEDIA. */
public record TareaInput(String titulo, Prioridad prioridad) {
}
```

```java
public class TareaNotFoundException extends RuntimeException {

    public TareaNotFoundException(Long id) {
        super("No existe la tarea " + id);
    }
}
```

### Paso 3 · El servicio

```java
import org.springframework.stereotype.Service;

import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/** Las tareas viven en memoria. synchronized: dos peticiones a la vez no se pisan. */
@Service
public class TareaService {

    private final Map<Long, Tarea> tareas = new LinkedHashMap<>();   // id → tarea, en orden de creación
    private long siguienteId = 1;

    public synchronized List<Tarea> todas(boolean soloPendientes) {
        return tareas.values().stream()
                .filter(t -> !soloPendientes || !t.hecha())
                .toList();
    }

    public synchronized Tarea porId(Long id) {
        Tarea t = tareas.get(id);
        if (t == null) {
            throw new TareaNotFoundException(id);
        }
        return t;
    }

    public synchronized Tarea crear(TareaInput e) {
        if (e.titulo() == null || e.titulo().isBlank() || e.titulo().length() > 80) {
            throw new IllegalArgumentException("El título es obligatorio y tiene como mucho 80 caracteres");
        }
        Tarea t = new Tarea(siguienteId++, e.titulo().strip(), e.prioridad(), false);
        tareas.put(t.id(), t);
        return t;
    }

    public synchronized Tarea completar(Long id) {
        Tarea t = porId(id).completada();    // los record no cambian: se crea uno nuevo y se sustituye
        tareas.put(id, t);
        return t;
    }

    public synchronized boolean borrar(Long id) {
        return tareas.remove(id) != null;
    }
}
```

- Un `LinkedHashMap` (un `HashMap` que recuerda el orden de inserción) con id → tarea, y un contador para el siguiente id.
- **`synchronized`** en todos los métodos: si llegan dos peticiones a la vez (cada una en su hilo), la segunda espera a que acabe la primera. Así no pueden salir dos tareas con el mismo id ni romperse el mapa.
- Los errores son **excepciones**: `TareaNotFoundException` si no existe, `IllegalArgumentException` si el título no vale.

### Paso 4 · El controlador

```java
import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.MutationMapping;
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.stereotype.Controller;

import java.util.List;

@Controller
public class TareaGraphQlController {

    private final TareaService service;

    public TareaGraphQlController(TareaService service) {
        this.service = service;
    }

    @QueryMapping
    public List<Tarea> tareas(@Argument boolean pendientes) {
        return service.todas(pendientes);
    }

    @QueryMapping
    public Tarea tarea(@Argument Long id) {
        return service.porId(id);
    }

    @MutationMapping
    public Tarea crearTarea(@Argument TareaInput entrada) {      // el input se convierte en el record por nombre de campo
        return service.crear(entrada);
    }

    @MutationMapping
    public Tarea completarTarea(@Argument Long id) {
        return service.completar(id);
    }

    @MutationMapping
    public boolean borrarTarea(@Argument Long id) {
        return service.borrar(id);
    }
}
```

- **`@MutationMapping`** es como `@QueryMapping`, pero para los campos de `Mutation`.
- **`@Argument TareaInput entrada`**: Spring convierte el `input` del esquema en tu `record` **por nombre de campo** (`titulo` → `titulo()`, `prioridad` → `prioridad()`).

### Paso 5 · Probar con variables

En GraphiQL, escribe la operación (con nombre, `Nueva`, y una variable `$e`):

```graphql
mutation Nueva($e: TareaInput!) {
  crearTarea(entrada: $e) { id titulo prioridad hecha }
}
```

y en el panel **Variables**:

```json
{ "e": { "titulo": "Repasar GraphQL", "prioridad": "ALTA" } }
```

Crea tres tareas (una **sin** prioridad: saldrá `MEDIA`), completa una con `mutation { completarTarea(id: 1) { hecha } }` y consulta `{ tareas(pendientes: true) { titulo } }`.

### Paso 6 · Errores con tipo

Pide `{ tarea(id: 99) { titulo } }`. Sale un error `INTERNAL_ERROR` con un mensaje genérico: no dice qué ha pasado. Para traducir **nuestras** excepciones a errores con tipo se escribe un **resolutor de excepciones**:

```java
import graphql.GraphQLError;
import graphql.GraphqlErrorBuilder;
import graphql.schema.DataFetchingEnvironment;
import org.springframework.graphql.execution.DataFetcherExceptionResolverAdapter;
import org.springframework.graphql.execution.ErrorType;
import org.springframework.stereotype.Component;

/**
 * Traduce nuestras excepciones a errores GraphQL con tipo.
 * La respuesta HTTP sigue siendo 200: el error va en la lista "errors" del cuerpo.
 */
@Component
public class ErroresGraphQl extends DataFetcherExceptionResolverAdapter {

    @Override
    protected GraphQLError resolveToSingleError(Throwable ex, DataFetchingEnvironment env) {
        ErrorType tipo;
        if (ex instanceof TareaNotFoundException) {
            tipo = ErrorType.NOT_FOUND;
        } else if (ex instanceof IllegalArgumentException) {
            tipo = ErrorType.BAD_REQUEST;
        } else {
            return null;                       // null: lo trata Spring como INTERNAL_ERROR
        }
        return GraphqlErrorBuilder.newError(env).errorType(tipo).message(ex.getMessage()).build();
    }
}
```

- Spring lo llama **cada vez** que un método del controlador lanza una excepción.
- Los `if` miran **de qué clase** es la excepción con `instanceof` y eligen el `ErrorType`. Si no es ninguna nuestra, se devuelve `null` y Spring hace lo de siempre (`INTERNAL_ERROR`).
- `GraphqlErrorBuilder` construye el error con el tipo y **nuestro** mensaje.

Repite la consulta: ahora `errors[0].extensions.classification` es `NOT_FOUND` y el mensaje es el tuyo. Crea una tarea con título vacío: `BAD_REQUEST`.

!!! danger "Mira el código HTTP"
    En Bruno (o en **F12 → Red**), la respuesta con error **sigue siendo `200`**. El error va dentro, en `errors`.

### Paso 7 · Pruébalo con Bruno

Colección `G2`, lanzada **en orden** (las tareas viven en memoria: si reinicias, empiezan de cero):

| # | Operación | Variables | Resultado esperado |
|:-:|---|---|---|
| 1 | `crearTarea` | `{"e": {"titulo": "Repasar GraphQL", "prioridad": "ALTA"}}` | Tarea 1, `ALTA` |
| 2 | `crearTarea` | `{"e": {"titulo": "Hacer el G2"}}` | Tarea 2, `MEDIA` (valor por defecto) |
| 3 | `crearTarea` | `{"e": {"titulo": "Ordenar apuntes", "prioridad": "BAJA"}}` | Tarea 3 |
| 4 | `tareas` | — | Las tres |
| 5 | `completarTarea(id: 1)` | — | `hecha: true` |
| 6 | `tareas(pendientes: true)` | — | Solo la 2 y la 3 |
| 7 | `tarea(id: 99)` | — | `NOT_FOUND` |
| 8 | `crearTarea` | `{"e": {"titulo": "  "}}` | `BAD_REQUEST` |
| 9 | `crearTarea` | `{"e": {"titulo": "X", "prioridad": "URGENTE"}}` | Error de validación de la variable |
| 10 | `borrarTarea(id: 3)` | — | `true`; si la repites, `false` |

!!! success "Comprobaciones del G2"
    - [ ] Las mutaciones crean, completan y borran.
    - [ ] Las variables funcionan en GraphiQL y en Bruno.
    - [ ] Una tarea inexistente da `NOT_FOUND` y un título vacío `BAD_REQUEST`, los dos con HTTP `200`.
    - [ ] Sabes explicar para qué sirve `ErroresGraphQl` y qué pasa si lo quitas.

---

## G3 · Relaciones con JPA y el N+1

:material-presentation: **Lo hace el profesor en clase.**

**Objetivo:** una relación **autor 1—N libros** en base de datos. Primero se resuelve **uno a uno** (`@SchemaMapping`) y se **cuentan** las consultas SQL: aparece el **N+1**. Después se arregla **por lotes** (`@BatchMapping`) y se vuelven a contar.

**Proyecto:** artefacto `biblioteca` · dependencias *Spring Web*, *Spring for GraphQL*, *Spring Data JPA*, *H2 Database* y *PostgreSQL Driver*.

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

Al terminar tendrás:

```text
compose.yaml                               (PostgreSQL con Docker)
src/main/java/es/dwes/biblioteca/
├── BibliotecaApplication.java
├── Autor.java · Libro.java                Paso 2
├── AutorRepository.java · LibroRepository.java   Paso 2
├── BibliotecaController.java              Paso 4 · las consultas
├── ResolutoresUnoAUno.java                Paso 5 · @SchemaMapping
└── ResolutoresPorLotes.java               Paso 7 · @BatchMapping
src/main/resources/
├── application.properties                 Paso 1 (H2)
├── application-postgres.properties        Ampliación (PostgreSQL)
├── data.sql                               Paso 1
└── graphql/schema.graphqls                Paso 3
```

### Paso 1 · Configuración y datos

```properties
spring.application.name=biblioteca
server.port=8080
# Consola web para escribir consultas: http://localhost:8080/graphiql
spring.graphql.graphiql.enabled=true
spring.jpa.open-in-view=false
# Muestra cada consulta SQL: así se cuentan y se ve el N+1
spring.jpa.show-sql=true
# data.sql se ejecuta después de que Hibernate cree las tablas
spring.jpa.defer-datasource-initialization=true
spring.h2.console.enabled=true
spring.datasource.url=jdbc:h2:mem:biblioteca

# Qué resolutores se cargan para Libro.autor y Autor.libros:
#   lotes      -> @BatchMapping   (2 consultas SQL)
#   uno-a-uno  -> @SchemaMapping  (N+1 consultas SQL)
biblioteca.resolutores=lotes
```

- **`show-sql=true`** escribe en la consola cada consulta SQL que se lanza: es lo que vamos a contar.
- **`defer-datasource-initialization=true`**: `data.sql` se ejecuta **después** de que Hibernate cree las tablas.
- **`biblioteca.resolutores`** es una propiedad **nuestra**: elige qué versión de los resolutores se carga (paso 8).

`src/main/resources/data.sql`: 4 autores y 12 libros (3 por autor).

```sql
INSERT INTO autor (nombre, pais) VALUES ('Carmen Laforet', 'España'), ('Julio Cortázar', 'Argentina'),
                                        ('Gabriela Mistral', 'Chile'), ('Antonio Machado', 'España');

INSERT INTO libro (titulo, anio, autor_id) VALUES
  ('Nada', 1945, 1), ('La isla y los demonios', 1952, 1), ('La mujer nueva', 1955, 1),
  ('Rayuela', 1963, 2), ('Bestiario', 1951, 2), ('Final del juego', 1956, 2),
  ('Desolación', 1922, 3), ('Ternura', 1924, 3), ('Tala', 1938, 3),
  ('Soledades', 1903, 4), ('Campos de Castilla', 1912, 4), ('Nuevas canciones', 1924, 4);
```

### Paso 2 · Entidades y repositorios

```java
import jakarta.persistence.Entity;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

/** Sin equals/hashCode: @BatchMapping usa estos mismos objetos como claves del mapa. */
@Entity
public class Autor {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String nombre;
    private String pais;

    protected Autor() {
    }

    public Long getId() { return id; }
    public String getNombre() { return nombre; }
    public String getPais() { return pais; }
}
```

```java
import jakarta.persistence.Entity;
import jakarta.persistence.FetchType;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;
import jakarta.persistence.JoinColumn;
import jakarta.persistence.ManyToOne;

@Entity
public class Libro {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String titulo;
    private int anio;
    @ManyToOne(fetch = FetchType.LAZY)          // un proxy que YA conoce el id del autor
    @JoinColumn(name = "autor_id")
    private Autor autor;

    protected Libro() {
    }

    public Long getId() { return id; }
    public String getTitulo() { return titulo; }
    public int getAnio() { return anio; }
    public Autor getAutor() { return autor; }
}
```

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface AutorRepository extends JpaRepository<Autor, Long> {
}
```

```java
import org.springframework.data.jpa.repository.JpaRepository;

import java.util.Collection;
import java.util.List;

public interface LibroRepository extends JpaRepository<Libro, Long> {

    List<Libro> findByAutorId(Long autorId);                    // uno a uno
    List<Libro> findByAutorIdIn(Collection<Long> autorIds);     // por lotes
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
  autor: Autor!          # no es un atributo simple: necesita resolutor
}

type Autor {
  id: ID!
  nombre: String!
  pais: String!
  libros: [Libro!]!      # tampoco
}
```

`titulo`, `anio`, `nombre`… son atributos: GraphQL los lee con los *getters*. Pero **`Libro.autor`** y **`Autor.libros`** no se pueden leer así: hay que ir a la base de datos. Cada uno necesita un **resolutor**: un método que diga cómo se obtiene ese campo.

### Paso 4 · Las consultas

```java
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.stereotype.Controller;

import java.util.List;

/** Los puntos de entrada. Los campos Libro.autor y Autor.libros van en otra clase. */
@Controller
public class BibliotecaController {

    private final LibroRepository libros;
    private final AutorRepository autores;

    public BibliotecaController(LibroRepository libros, AutorRepository autores) {
        this.libros = libros;
        this.autores = autores;
    }

    @QueryMapping
    public List<Libro> libros() {
        return libros.findAll();
    }

    @QueryMapping
    public List<Autor> autores() {
        return autores.findAll();
    }
}
```

### Paso 5 · Resolutores uno a uno (`@SchemaMapping`)

```java
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.graphql.data.method.annotation.SchemaMapping;
import org.springframework.stereotype.Controller;

import java.util.List;

/**
 * Pasos 4 y 5 del laboratorio: un resolutor que se llama UNA VEZ POR ELEMENTO.
 * Con 12 libros: 1 consulta de libros + 12 de autores = 13 (el N+1).
 * Se activa con biblioteca.resolutores=uno-a-uno
 */
@Controller
@ConditionalOnProperty(name = "biblioteca.resolutores", havingValue = "uno-a-uno")
public class ResolutoresUnoAUno {

    private final LibroRepository libros;
    private final AutorRepository autores;

    public ResolutoresUnoAUno(LibroRepository libros, AutorRepository autores) {
        this.libros = libros;
        this.autores = autores;
    }

    @SchemaMapping(typeName = "Libro", field = "autor")
    public Autor autor(Libro libro) {
        return autores.findById(libro.getAutor().getId()).orElseThrow();     // una consulta POR libro
    }

    @SchemaMapping(typeName = "Autor", field = "libros")
    public List<Libro> libros(Autor autor) {
        return libros.findByAutorId(autor.getId());                          // una consulta POR autor
    }
}
```

- **`@SchemaMapping(typeName = "Libro", field = "autor")`**: este método resuelve el campo `autor` del tipo `Libro`. Recibe **el libro** y devuelve su autor.
- GraphQL lo llama **una vez por cada libro** de la respuesta.
- `libro.getAutor().getId()` **no** lanza consulta: la relación es `LAZY` y Hibernate guarda un objeto «de mentira» (*proxy*) que ya conoce el id del autor. Pedir el id no lo carga; pedir el nombre, sí.
- **`@ConditionalOnProperty`**: esta clase solo se carga si `biblioteca.resolutores=uno-a-uno` (paso 8).

### Paso 6 · Contar las consultas

Pon `biblioteca.resolutores=uno-a-uno`, arranca y lanza en GraphiQL:

```graphql
{ libros { titulo autor { nombre } } }
```

Mira la consola y **cuenta las líneas `Hibernate:`**. Haz lo mismo con `{ autores { nombre libros { titulo } } }` y con `{ libros { titulo anio } }`.

| Consulta GraphQL | `uno-a-uno` (`@SchemaMapping`) | `lotes` (`@BatchMapping`) |
|---|:-:|:-:|
| `libros { titulo anio }` | ____ | ____ |
| `libros { titulo autor { nombre } }` | ____ | ____ |
| `autores { nombre libros { titulo } }` | ____ | ____ |

Con 12 libros deberías ver **1 + 12 = 13**: una consulta para la lista y **una más por cada libro**. Eso es el **N+1**. Con 2000 libros serían 2001. Y la primera consulta, la que no pide el autor, hace **1**: si no se pide un campo, no se resuelve.

### Paso 7 · Resolutores por lotes (`@BatchMapping`)

```java
import org.springframework.boot.autoconfigure.condition.ConditionalOnProperty;
import org.springframework.graphql.data.method.annotation.BatchMapping;
import org.springframework.stereotype.Controller;

import java.util.List;
import java.util.Map;
import java.util.Set;
import java.util.function.Function;
import java.util.stream.Collectors;

/**
 * Paso 6 del laboratorio: Spring junta TODOS los elementos y llama UNA vez.
 * Con 12 libros o con 2000: 2 consultas.
 * Es la opción por defecto (biblioteca.resolutores=lotes).
 */
@Controller
@ConditionalOnProperty(name = "biblioteca.resolutores", havingValue = "lotes", matchIfMissing = true)
public class ResolutoresPorLotes {

    private final LibroRepository libros;
    private final AutorRepository autores;

    public ResolutoresPorLotes(LibroRepository libros, AutorRepository autores) {
        this.libros = libros;
        this.autores = autores;
    }

    @BatchMapping(typeName = "Libro", field = "autor")
    public Map<Libro, Autor> autor(List<Libro> lista) {
        Set<Long> ids = lista.stream().map(l -> l.getAutor().getId()).collect(Collectors.toSet());
        Map<Long, Autor> porId = autores.findAllById(ids).stream()                   // WHERE id IN (...)
                .collect(Collectors.toMap(Autor::getId, Function.identity()));
        return lista.stream().collect(Collectors.toMap(l -> l, l -> porId.get(l.getAutor().getId())));
    }

    @BatchMapping(typeName = "Autor", field = "libros")
    public Map<Autor, List<Libro>> libros(List<Autor> lista) {
        Map<Long, Autor> porId = lista.stream().collect(Collectors.toMap(Autor::getId, a -> a));
        Map<Long, List<Libro>> agrupados = libros.findByAutorIdIn(porId.keySet()).stream()   // WHERE autor_id IN (...)
                .collect(Collectors.groupingBy(l -> l.getAutor().getId()));
        return lista.stream().collect(Collectors.toMap(a -> a, a -> agrupados.getOrDefault(a.getId(), List.of())));
    }
}
```

- **`@BatchMapping`** recibe la **lista entera** de libros (o autores) de la respuesta, no uno.
- Con todos los ids hace **una sola** consulta (`findAllById` → `WHERE id IN (...)`, o `findByAutorIdIn`).
- Devuelve un **`Map`**: para cada libro, su autor. Spring reparte cada valor a su libro.
- Las entidades **no** tienen `equals`/`hashCode`: el mapa usa los mismos objetos que entrega Spring, y así vale.

### Paso 8 · Comparar las dos versiones

Cambia a `biblioteca.resolutores=lotes`, reinicia y repite las tres consultas. Completa la tabla del paso 6: tienen que salir **2** consultas en las dos últimas, haya 12 libros o 2000.

No puede haber **dos** resolutores para el mismo campo: por eso `@ConditionalOnProperty` carga solo una de las dos clases.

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

### Ampliación · Con PostgreSQL

Añade `application-postgres.properties` y `compose.yaml` como en el W4, con la base de datos `biblioteca`, pero con `ddl-auto=create` y `spring.sql.init.mode=always` (hay `data.sql`):

```properties
# ------------------------------------------------------------------
# Perfil "postgres": los datos se guardan en PostgreSQL en vez de en H2.
#   1. Arranca PostgreSQL:        docker compose up -d
#   2. Arranca la aplicación:     mvn spring-boot:run -Dspring-boot.run.profiles=postgres
#      (en IntelliJ: Run > Edit Configurations > Active profiles: postgres)
# Este fichero se SUMA a application.properties y gana en lo que repite.
# ------------------------------------------------------------------
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/biblioteca}
spring.datasource.username=${DB_USER:dwes}
spring.datasource.password=${DB_PASSWORD:dwes}

# En H2 (en memoria) Spring crea las tablas solo; en PostgreSQL hay que decirlo.
# create: borra y crea las tablas en cada arranque (así data.sql no duplica filas)
spring.jpa.hibernate.ddl-auto=create
# data.sql solo se ejecuta sola en bases de datos en memoria (H2). En PostgreSQL hay que pedirlo:
spring.sql.init.mode=always

# La consola de H2 no tiene sentido con PostgreSQL
spring.h2.console.enabled=false
```

Arranca PostgreSQL (`docker compose up -d`) y la aplicación con el perfil `postgres`. Repite las consultas del paso 6: el número de consultas es **el mismo**. El N+1 no depende de la base de datos, sino de cómo se escriben los resolutores.

### Paso 9 · Pruébalo con Bruno

Colección `G3` con las tres consultas del paso 6 y esta otra, de ida y vuelta: `{ libros { titulo autor { nombre libros { titulo } } } }` (con lotes, **3** consultas). Lánzalas con cada valor de `biblioteca.resolutores`, mirando la consola.

!!! success "Comprobaciones del G3"
    - [ ] Las consultas anidadas funcionan.
    - [ ] La tabla del paso 6 está completa: 13 → 2 y 5 → 2.
    - [ ] Cambiando `biblioteca.resolutores` se pasa de una versión a otra sin tocar el código.
    - [ ] Funciona igual con H2 y con PostgreSQL.

---

## G4 · Suscripciones y filtros

:material-account: **Lo haces tú.** Tienes todo el código: lee la explicación de cada paso antes de copiarlo.

**Objetivo:** un gestor de **incidencias** con un **filtro** de búsqueda y una **suscripción** que avisa **en tiempo real** de las incidencias que se abren o se cierran, filtrando por prioridad.

**Qué es nuevo:**

- Un **`input` de filtro** con campos opcionales.
- Una **suscripción**: el cliente no recibe **una** respuesta, sino **un flujo** de respuestas, una cada vez que pasa algo. Viaja por **WebSocket**.
- Un **«altavoz»** (`Sinks.Many`) que conecta «se ha abierto una incidencia» con «los suscritos se enteran».

**Proyecto:** artefacto `incidencias` · dependencias *Spring Web*, *Spring for GraphQL* y *WebSocket*.

```mermaid
flowchart LR
    M1["mutation abrirIncidencia"] --> S[IncidenciaService]
    M2["mutation cerrarIncidencia"] --> S
    S -- "emitir(cambio)" --> K(("AltavozIncidencias<br/>Sinks.Many"))
    K -- "flujo().filter(ALTA)" --> C1["subscription cambios(prioridad: ALTA)"]
    K -- "flujo()" --> C2["subscription cambios"]
```

Al terminar tendrás:

```text
src/main/java/es/dwes/incidencias/
├── IncidenciasApplication.java
├── Prioridad.java · Estado.java · TipoCambio.java                 Paso 3
├── Incidencia.java · Cambio.java · FiltroIncidencias.java         Paso 3
├── IncidenciaNotFoundException.java · ErroresGraphQl.java         Paso 3
├── AltavozIncidencias.java                                        Paso 4
├── IncidenciaService.java                                         Paso 5
└── IncidenciaController.java                                      Paso 6
src/main/resources/graphql/schema.graphqls                         Paso 2
```

### Paso 1 · Configuración

```properties
spring.application.name=incidencias
server.port=8080
# Consola web para escribir consultas: http://localhost:8080/graphiql
spring.graphql.graphiql.enabled=true
# Suscripciones por WebSocket en la misma ruta
spring.graphql.websocket.path=/graphql
```

**`spring.graphql.websocket.path=/graphql`** abre un WebSocket en `/graphql` para las suscripciones (las consultas y mutaciones siguen yendo por `POST /graphql`). Sin esta línea, o sin la dependencia *WebSocket*, las suscripciones no funcionan.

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

- **`type Subscription`**: los campos a los que el cliente se **suscribe**. `cambios(prioridad: Prioridad)` tiene el argumento **opcional** (sin `!`): sin él, recibes todos los cambios.
- **`input FiltroIncidencias`**: todos sus campos son opcionales. El cliente envía solo los que le interesan.

### Paso 3 · El modelo y los errores

```java
public record Incidencia(Long id, String titulo, Prioridad prioridad, Estado estado, String abierta) {
}
```

```java
public record Cambio(TipoCambio tipo, Incidencia incidencia) {
}
```

```java
/** Todos los campos son opcionales: null significa «no filtres por esto». */
public record FiltroIncidencias(Prioridad prioridad, Estado estado, String texto) {
}
```

Los tres `enum` (`Prioridad`, `Estado`, `TipoCambio`) son como en el esquema. `IncidenciaNotFoundException` y `ErroresGraphQl`, como en el G2 (con `IncidenciaNotFoundException` → `NOT_FOUND`).

### Paso 4 · El altavoz

```java
import org.springframework.stereotype.Component;
import reactor.core.publisher.Flux;
import reactor.core.publisher.Sinks;

@Component
public class AltavozIncidencias {

    // multicast: cada cambio llega a TODOS los suscritos. directBestEffort: no guarda nada para quien llegue tarde.
    private final Sinks.Many<Cambio> sink = Sinks.many().multicast().directBestEffort();

    public void emitir(Cambio c) {
        sink.tryEmitNext(c);
    }

    public Flux<Cambio> flujo() {
        return sink.asFlux();
    }
}
```

- Un **`Sinks.Many`** es un «altavoz»: por un lado se **emite** (`tryEmitNext`), y por el otro cualquiera puede **escuchar** (`asFlux()`).
- **`Flux`** es un flujo de valores en el tiempo (de la librería *Reactor*, que trae Spring). Una suscripción GraphQL devuelve un `Flux`: cada valor que emite es un mensaje para el cliente.
- **`multicast`**: cada cambio llega a **todos** los que escuchan. **`directBestEffort`**: no guarda nada para quien se suscriba tarde.

### Paso 5 · El servicio

```java
import org.springframework.stereotype.Service;

import java.time.LocalDateTime;
import java.util.LinkedHashMap;
import java.util.List;
import java.util.Map;

/**
 * Guarda las incidencias en memoria y EMITE cada cambio por el altavoz.
 * No sabe si lo escucha una suscripción GraphQL o nadie.
 * synchronized: dos peticiones a la vez no se pisan (y el altavoz no admite dos emisiones a la vez).
 */
@Service
public class IncidenciaService {

    private final Map<Long, Incidencia> datos = new LinkedHashMap<>();
    private long siguienteId = 1;
    private final AltavozIncidencias altavoz;

    public IncidenciaService(AltavozIncidencias altavoz) {
        this.altavoz = altavoz;
    }

    /** Cada parte del filtro es opcional: si viene a null, no filtra por eso. */
    public synchronized List<Incidencia> buscar(FiltroIncidencias f) {
        return datos.values().stream()
                .filter(i -> f == null || f.prioridad() == null || i.prioridad() == f.prioridad())
                .filter(i -> f == null || f.estado() == null || i.estado() == f.estado())
                .filter(i -> f == null || f.texto() == null
                        || i.titulo().toLowerCase().contains(f.texto().toLowerCase()))
                .toList();
    }

    public synchronized Incidencia abrir(String titulo, Prioridad prioridad) {
        if (titulo == null || titulo.isBlank()) {
            throw new IllegalArgumentException("El título es obligatorio");
        }
        Incidencia i = new Incidencia(siguienteId++, titulo.strip(), prioridad, Estado.ABIERTA,
                LocalDateTime.now().withNano(0).toString());
        datos.put(i.id(), i);
        altavoz.emitir(new Cambio(TipoCambio.ABIERTA, i));        // se avisa DESPUÉS de guardar
        return i;
    }

    public synchronized Incidencia cerrar(Long id) {
        Incidencia actual = datos.get(id);
        if (actual == null) {
            throw new IncidenciaNotFoundException(id);
        }
        if (actual.estado() == Estado.CERRADA) {
            throw new IllegalArgumentException("La incidencia " + id + " ya está cerrada");
        }
        Incidencia cerrada = new Incidencia(id, actual.titulo(), actual.prioridad(), Estado.CERRADA, actual.abierta());
        datos.put(id, cerrada);
        altavoz.emitir(new Cambio(TipoCambio.CERRADA, cerrada));
        return cerrada;
    }
}
```

- **`buscar`**: cada `filter` deja pasar la incidencia si esa parte del filtro no viene (`null`) o si coincide.
- **`abrir`** y **`cerrar`** guardan y **después** emiten el cambio. Si una validación falla, se lanza la excepción **antes** de emitir: a los suscritos no les llega nada.
- **`synchronized`**, como en el G2: dos peticiones a la vez no se pisan. Además, el altavoz no admite dos emisiones exactamente a la vez, y así nunca ocurre.

### Paso 6 · El controlador

```java
import org.springframework.graphql.data.method.annotation.Argument;
import org.springframework.graphql.data.method.annotation.MutationMapping;
import org.springframework.graphql.data.method.annotation.QueryMapping;
import org.springframework.graphql.data.method.annotation.SubscriptionMapping;
import org.springframework.stereotype.Controller;
import reactor.core.publisher.Flux;

import java.util.List;

@Controller
public class IncidenciaController {

    private final IncidenciaService service;
    private final AltavozIncidencias altavoz;

    public IncidenciaController(IncidenciaService service, AltavozIncidencias altavoz) {
        this.service = service;
        this.altavoz = altavoz;
    }

    @QueryMapping
    public List<Incidencia> incidencias(@Argument FiltroIncidencias filtro) {
        return service.buscar(filtro);
    }

    @MutationMapping
    public Incidencia abrirIncidencia(@Argument String titulo, @Argument Prioridad prioridad) {
        return service.abrir(titulo, prioridad);
    }

    @MutationMapping
    public Incidencia cerrarIncidencia(@Argument Long id) {
        return service.cerrar(id);
    }

    /** Cada suscriptor recibe su propio flujo, filtrado por la prioridad que pidió (o todo, si no pidió ninguna). */
    @SubscriptionMapping
    public Flux<Cambio> cambios(@Argument Prioridad prioridad) {
        return altavoz.flujo()
                .filter(c -> prioridad == null || c.incidencia().prioridad() == prioridad);
    }
}
```

**`@SubscriptionMapping`** resuelve un campo de `Subscription` y devuelve un `Flux`. Cada cliente que se suscribe recibe **su propio** flujo: el del altavoz, filtrado por la prioridad que pidió.

### Paso 7 · Probar la suscripción en GraphiQL

1. **Pestaña 1** de GraphiQL: `subscription { cambios(prioridad: ALTA) { tipo incidencia { id titulo } } }`. Ejecuta: se queda **esperando**.
2. **Pestaña 2**: `subscription { cambios { tipo incidencia { titulo prioridad } } }`.
3. **Pestaña 3**: abre una incidencia `BAJA` y otra `ALTA`, y cierra la `ALTA`:

    ```graphql
    mutation { abrirIncidencia(titulo: "El proyector parpadea", prioridad: BAJA) { id } }
    ```

4. La pestaña 1 solo recibe los cambios de la `ALTA`; la 2, todos.
5. **F12 → Red → WS**: la suscripción viaja por un **WebSocket** a `/graphql`.

### Paso 8 · Pruébalo con Bruno (y GraphiQL)

Deja las dos suscripciones abiertas en GraphiQL y lanza las mutaciones desde Bruno. Así ves que una petición HTTP normal acaba llegando, por WebSocket, a quien escucha.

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

## G5 · Películas y reseñas

:material-account: **Lo haces tú, con menos ayuda.** Es el G3 aplicado a otro caso, con **una idea nueva**: un campo que **no está en la base de datos** y se calcula. Partes de un proyecto base con todo lo demás hecho.

### El encargo

Una web de cine está rehaciendo su aplicación móvil. La pantalla del catálogo muestra el título y la **nota media** de cada película. Condición: esa pantalla no puede lanzar más de **3 consultas SQL**, haya 7 películas o 700.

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

!!! info "Lo imprescindible y las ampliaciones"
    **Imprescindible:** pasos 1 a 3 (`resenas` y `notaMedia` por lotes, y contar las consultas). **Ampliaciones:** `ultimasResenas(n)` (A1) y PostgreSQL (A2).

### Paso 0 · El proyecto base

Descarga **[ut6-g5-peliculas-base.zip](../archivos/ut6/ut6-g5-peliculas-base.zip)**. Ya tiene:

- Las entidades `Pelicula` y `Resena` (la relación está en `Resena`, `@ManyToOne` `LAZY`), sus repositorios y `data.sql` con 7 películas y 20 reseñas («El hoyo» no tiene ninguna).
- El **esquema** completo:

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
      resenas: [Resena!]!                 # todas (por lotes)
      ultimasResenas(n: Int!): [Resena!]! # las n más recientes (lleva argumento)
      notaMedia: Float                    # calculada, no está en la base de datos; null si no hay reseñas
    }

    type Resena {
      id: ID!
      autor: String!
      nota: Int!
      comentario: String!
      fecha: String!
    }

    input FiltroPeliculas {
      genero: Genero
      anioMinimo: Int
      texto: String
    }

    input ResenaInput {
      autor: String!
      nota: Int!
      comentario: String!
    }

    enum Genero { DRAMA COMEDIA TERROR ANIMACION CIENCIA_FICCION }
    ```

- El servicio (filtro, buscar por id y `anadirResena` con sus validaciones) y `ErroresGraphQl`.
- En `PeliculaGraphQlController`, las consultas `peliculas` y `pelicula` y la mutación `anadirResena`, y tres `TODO G5`.
- El repositorio de reseñas, con las dos consultas que vas a necesitar:

    ```java
    import org.springframework.data.domain.Limit;
    import org.springframework.data.jpa.repository.JpaRepository;

    import java.util.Collection;
    import java.util.List;

    public interface ResenaRepository extends JpaRepository<Resena, Long> {

        /** Las reseñas de VARIAS películas en una sola consulta (para @BatchMapping). */
        List<Resena> findByPeliculaIdIn(Collection<Long> peliculaIds);

        /** Las n más recientes de UNA película. */
        List<Resena> findByPeliculaIdOrderByFechaDesc(Long peliculaId, Limit limite);
    }
    ```

Arráncalo y prueba en GraphiQL `{ peliculas { titulo anio } }`: funciona. Pide `{ peliculas { titulo resenas { nota } } }`: da error, porque `resenas` no tiene resolutor. Es lo que vas a hacer.

### Paso 1 · `resenas` por lotes

Igual que `Autor.libros` en el G3: un `@BatchMapping` que recibe **todas** las películas de la respuesta, carga sus reseñas en **una** consulta y las reparte. Como `notaMedia` (paso 2) necesitará lo mismo, la carga va en un método aparte:

```java
/** Las reseñas de TODAS las películas pedidas, agrupadas por el id de su película. UNA consulta. */
private Map<Long, List<Resena>> cargar(List<Pelicula> pelis) {
    Set<Long> ids = pelis.stream().map(Pelicula::getId).collect(Collectors.toSet());
    return resenas.findByPeliculaIdIn(ids).stream()
            .collect(Collectors.groupingBy(r -> r.getPelicula().getId()));
}

@BatchMapping(typeName = "Pelicula", field = "resenas")
public Map<Pelicula, List<Resena>> resenas(List<Pelicula> pelis) {
    Map<Long, List<Resena>> porPeli = cargar(pelis);
    Map<Pelicula, List<Resena>> resultado = new HashMap<>();
    for (Pelicula p : pelis) {
        resultado.put(p, porPeli.getOrDefault(p.getId(), List.of()));   // sin reseñas: lista vacía
    }
    return resultado;
}
```

- **`groupingBy`** convierte la lista de reseñas en un mapa *id de película → sus reseñas*.
- El resultado es otro mapa, *película → sus reseñas*, que es lo que Spring necesita para repartir.

### Paso 2 · `notaMedia`: el campo calculado

`notaMedia` **no** es una columna: se calcula a partir de las reseñas. También por lotes:

```java
@BatchMapping(typeName = "Pelicula", field = "notaMedia")
public Map<Pelicula, Double> notaMedia(List<Pelicula> pelis) {
    Map<Long, List<Resena>> porPeli = cargar(pelis);
    Map<Pelicula, Double> medias = new HashMap<>();
    for (Pelicula p : pelis) {
        List<Resena> lista = porPeli.get(p.getId());
        if (lista != null) {                                     // sin reseñas: no se pone → llega null
            double suma = 0;
            for (Resena r : lista) {
                suma += r.getNota();
            }
            medias.put(p, Math.round(suma / lista.size() * 10) / 10.0);   // un decimal: 4.25 → 4.3
        }
    }
    return medias;
}
```

Una película que **no** está en el mapa recibe `null`, que es lo que pide el esquema (`notaMedia: Float`, sin `!`).

### Paso 3 · Contar las consultas

Lanza `{ peliculas { titulo notaMedia resenas { nota } } }` y cuenta las líneas `Hibernate:` en la consola. Tienen que ser **3**: películas, reseñas para `resenas` y reseñas para `notaMedia`. Añade una reseña a «El hoyo» (id 7) y vuelve a pedir su `notaMedia`:

```graphql
mutation { anadirResena(peliculaId: 7, entrada: { autor: "Iván", nota: 4, comentario: "Inquietante." }) { id } }
```

### Ampliación 1 · Las últimas reseñas

`ultimasResenas(n)` lleva un **argumento**, y **`@BatchMapping` no recibe argumentos** del campo. Por eso va con `@SchemaMapping` (una consulta por película, como en la primera versión del G3):

```java
@SchemaMapping(typeName = "Pelicula", field = "ultimasResenas")
public List<Resena> ultimasResenas(Pelicula p, @Argument int n) {
    if (n < 1 || n > 50) throw new IllegalArgumentException("n va de 1 a 50");
    return resenas.findByPeliculaIdOrderByFechaDesc(p.getId(), Limit.of(n));
}
```

`Limit.of(n)` le dice a la consulta cuántas filas como mucho. Prueba `{ pelicula(id: 6) { titulo notaMedia ultimasResenas(n: 2) { autor nota fecha } } }`:

```json
{ "data": { "pelicula": {
    "titulo": "Mar adentro", "notaMedia": 4.0,
    "ultimasResenas": [
      { "autor": "Rubén", "nota": 3, "fecha": "2025-06-01T17:10" },
      { "autor": "Paula", "nota": 4, "fecha": "2025-04-02T21:00" } ] } } }
```

### Ampliación 2 · Con PostgreSQL

El proyecto base ya trae el perfil `postgres` (base de datos `peliculas`, `ddl-auto=create` y `spring.sql.init.mode=always`) y `compose.yaml`. El número de consultas es el mismo.

### Pruébalo con Bruno

La colección `bruno/g5-peliculas.json` del proyecto base trae: catálogo con `notaMedia`; catálogo con reseñas; filtros; una película con `ultimasResenas`; añadir una reseña; y los errores (nota 7, comentario vacío, película inexistente).

### Criterios de aceptación

- [ ] `{ peliculas { titulo resenas { nota } } }` funciona.
- [ ] `notaMedia` tiene un decimal, se actualiza al añadir una reseña y es `null` en la película sin reseñas.
- [ ] `{ peliculas { titulo notaMedia resenas { nota } } }` hace **como mucho 3** consultas SQL.
- [ ] *(Ampliación 1)* `ultimasResenas(n)` devuelve las `n` más recientes, y `n = 0` da `BAD_REQUEST`.

---

## G6 · Subasta en vivo

!!! tip "Laboratorio opcional"
    Para quien haya terminado el G5 y quiera más: reglas de negocio, dos suscripciones, un reloj y pujas simultáneas.

:material-star-outline: **Opcional.** Es el G4 con reglas de negocio de verdad y un reloj que cierra las subastas solo. Sin base de datos: en memoria.

**Proyecto:** artefacto `subasta` · dependencias *Spring Web*, *Spring for GraphQL* y *WebSocket*.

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
  cerrarSubasta(id: ID!): Subasta!              # cierre manual (útil para probar sin esperar)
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
  cierre: String!
  estado: EstadoSubasta!
  pujas: [Puja!]!
}

type Puja {
  subastaId: ID!
  postor: String!
  cantidad: Int!
  hora: String!
}

input SubastaInput {
  articulo: String!
  precioSalida: Int!
  incrementoMinimo: Int!
  minutos: Int!               # duración: cierra sola al pasar este tiempo
}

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
| El postor es el `mejorPostor` actual | `BAD_REQUEST` («No puedes pujar dos veces seguidas») |
| Todo correcto | Se registra la puja, se actualizan `pujaActual` y `mejorPostor`, y se emite a los suscritos |

`pujaMinima` = `precioSalida` si nadie ha pujado; si no, `pujaActual + incrementoMinimo`.

**Cerrar:** a mano con `cerrarSubasta` (`BAD_REQUEST` si ya estaba cerrada) o solo, cuando un **reloj** ve que ha pasado su hora. En los dos casos se emite por `subastaCerrada`.

**A la vez:** si dos postores pujan **a la vez** la misma cantidad, **solo una** puja se acepta.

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

### Los pasos

1. **`application.properties`** como el del G4 (GraphiQL y `spring.graphql.websocket.path=/graphql`) y **`@EnableScheduling`** en la aplicación.
2. **El modelo.** `Puja` y `SubastaInput` son `record`. **`Subasta` también**: cuando llega una puja o se cierra, se crea una subasta **nueva** con los datos cambiados y se guarda en lugar de la vieja (como la `Tarea` del G2). El método `pujaMinima()` del `record` resuelve solo el campo `pujaMinima` del esquema:

    ```java
    import java.time.LocalDateTime;
    import java.util.ArrayList;
    import java.util.List;

    /**
     * Una subasta. Es un record: no cambia nunca. Cuando llega una puja o se cierra,
     * se crea una subasta NUEVA con los datos actualizados y se guarda en lugar de la vieja.
     */
    public record Subasta(Long id, String articulo, int precioSalida, int incrementoMinimo, LocalDateTime cierre,
                          int pujaActual, String mejorPostor, EstadoSubasta estado, List<Puja> pujas) {

        static Subasta nueva(Long id, SubastaInput e) {
            return new Subasta(id, e.articulo().strip(), e.precioSalida(), e.incrementoMinimo(),
                    LocalDateTime.now().withNano(0).plusMinutes(e.minutos()),
                    e.precioSalida(), null, EstadoSubasta.ABIERTA, List.of());
        }

        /** Campo pujaMinima del esquema: la primera puja puede ser el precio de salida; después, actual + incremento. */
        public int pujaMinima() {
            return mejorPostor == null ? precioSalida : pujaActual + incrementoMinimo;
        }

        boolean abierta() {
            return estado == EstadoSubasta.ABIERTA;
        }

        Subasta conPuja(Puja p) {
            List<Puja> nuevas = new ArrayList<>(pujas);
            nuevas.add(p);
            return new Subasta(id, articulo, precioSalida, incrementoMinimo, cierre,
                    p.cantidad(), p.postor(), estado, List.copyOf(nuevas));
        }

        Subasta cerrada() {
            return new Subasta(id, articulo, precioSalida, incrementoMinimo, cierre,
                    pujaActual, mejorPostor, EstadoSubasta.CERRADA, pujas);
        }
    }
    ```

3. **Errores:** `SubastaNotFoundException` y `ErroresGraphQl` como en el G2.
4. **El servicio**, en memoria, con **dos altavoces** (uno para pujas y otro para cierres) y **todos sus métodos `synchronized`**: así, si dos postores pujan a la vez, la segunda puja espera y se comprueba con la subasta ya actualizada. El método clave:

    ```java
    public synchronized Puja pujar(Long id, String postor, int cantidad) {
        Subasta s = porId(id);                                       // NOT_FOUND
        if (!s.abierta()) throw new IllegalArgumentException("La subasta " + id + " está cerrada");
        if (cantidad < s.pujaMinima()) throw new IllegalArgumentException("La puja mínima es " + s.pujaMinima());
        if (postor.equals(s.mejorPostor())) throw new IllegalArgumentException("No puedes pujar dos veces seguidas");
        Puja p = new Puja(id, postor, cantidad, LocalDateTime.now().withNano(0).toString());
        subastas.put(id, s.conPuja(p));
        pujas.tryEmitNext(p);              // se emite DESPUÉS de validar: las inválidas no llegan a nadie
        return p;
    }
    ```

    Las pujas de **una** subasta son las del altavoz filtradas: `pujas.asFlux().filter(p -> p.subastaId().equals(id))`.
5. **El reloj**, como el del W5 pero cada segundo (`@Scheduled(fixedRate = 1000)`), llamando a un `cerrarVencidas()` del servicio que cierra y emite las que hayan pasado su hora.
6. **El controlador**: dos `@QueryMapping`, tres `@MutationMapping` y dos `@SubscriptionMapping`.

### Pruébalo

- **GraphiQL**: dos pestañas con `subscription { pujas(subastaId: 1) { postor cantidad } }` y otra con `subscription { subastaCerrada { articulo mejorPostor pujaActual } }`.
- **Bruno**: una colección con la creación, la partida del ejemplo (en ese orden), la subasta con sus pujas, `subastas(estado: CERRADA)`, una subasta inexistente y una creación inválida.

### Criterios de aceptación

- [ ] El esquema es exactamente el del enunciado.
- [ ] Las dos pestañas suscritas a la subasta 1 reciben las pujas válidas lanzadas desde Bruno, y **ninguna** inválida.
- [ ] La partida del ejemplo da exactamente esos resultados.
- [ ] Al cerrar (a mano o al pasar la hora) llega `subastaCerrada` con el ganador.
- [ ] Los métodos del servicio están protegidos frente a pujas simultáneas.
