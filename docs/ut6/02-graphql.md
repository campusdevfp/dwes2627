# 2. GraphQL con Spring Boot

!!! abstract "En esta página"
    Qué es GraphQL y en qué se diferencia de REST, cómo se escribe un **esquema**, los tres tipos de operación (**query**, **mutation** y **subscription**), cómo los resuelve **Spring for GraphQL**, y el problema más importante de GraphQL: el **N+1**. Los [laboratorios](05-laboratorios-graphql.md) lo llevan a código paso a paso.

---

## 2.1 El problema que resuelve

Una pantalla necesita «los libros, con el nombre de su autor y el título de sus dos últimas reseñas». Con REST:

```mermaid
sequenceDiagram
    participant C as Cliente
    participant API as API REST
    C->>API: GET /libros
    API-->>C: 20 libros (con 15 campos cada uno)
    loop por cada libro
        C->>API: GET /autores/{id}
        API-->>C: autor completo
        C->>API: GET /libros/{id}/resenas
        API-->>C: todas las reseñas
    end
    Note over C,API: 41 peticiones y muchos campos que no se usan
```

Son los dos problemas típicos de REST:

| Problema | Qué pasa |
|---|---|
| **Over-fetching** | Te llegan más datos de los que necesitas (15 campos cuando usas 2) |
| **Under-fetching** | Una petición no basta y hay que encadenar varias |

Con GraphQL, **el cliente describe exactamente lo que quiere** en una sola petición:

```graphql
query {
  libros {
    titulo
    autor { nombre }
    resenas(ultimas: 2) { titulo }
  }
}
```

```mermaid
sequenceDiagram
    participant C as Cliente
    participant G as API GraphQL
    C->>G: POST /graphql { query: "libros { titulo autor { nombre } ... }" }
    G-->>C: 200 { data: { libros: [ ...solo los campos pedidos... ] } }
```

### REST frente a GraphQL

| | REST | GraphQL |
|---|---|---|
| **URL** | Muchas: `/libros`, `/autores/{id}`… | **Una**: `/graphql` |
| **Método HTTP** | GET, POST, PUT, DELETE… | Casi siempre **POST** |
| **Qué campos vuelven** | Los que decide el servidor | **Los que pide el cliente** |
| **Contrato** | OpenAPI (opcional) | **El esquema**, obligatorio y tipado |
| **Errores** | Código HTTP (404, 409…) | **`200`** con una lista `errors` en el cuerpo |
| **Caché HTTP** | Fácil (GET por URL) | Difícil (todo es POST a la misma URL) |
| **Tiempo real** | No (hace falta WebSocket o SSE) | **Suscripciones**, en el propio lenguaje |
| **Cuándo encaja** | Recursos sencillos, APIs públicas, caché | Pantallas que combinan muchos datos, apps móviles |

!!! warning "GraphQL no sustituye a REST"
    Es **otro transporte** sobre los mismos servicios. Lo normal en una empresa es tener los dos: REST para integraciones y GraphQL para el *front*.

---

## 2.2 El esquema: el contrato

El esquema se escribe en **SDL** (*Schema Definition Language*) en ficheros `.graphqls`. En Spring Boot van en **`src/main/resources/graphql/`**.

```graphql
type Query {                                  # lo que se puede LEER
  libros: [Libro!]!
  libro(id: ID!): Libro
}

type Mutation {                               # lo que se puede CAMBIAR
  crearLibro(entrada: LibroInput!): Libro!
  borrarLibro(id: ID!): Boolean!
}

type Subscription {                           # lo que se puede ESCUCHAR
  libroCreado: Libro!
}

type Libro {
  id: ID!
  titulo: String!
  anio: Int
  genero: Genero!
  autor: Autor!
}

type Autor {
  id: ID!
  nombre: String!
  libros: [Libro!]!
}

input LibroInput {                            # los datos de ENTRADA van en "input"
  titulo: String!
  anio: Int
  genero: Genero!
  autorId: ID!
}

enum Genero { NOVELA ENSAYO POESIA }
```

| Elemento | Significado |
|---|---|
| `String`, `Int`, `Float`, `Boolean`, `ID` | Tipos escalares de serie |
| `!` | **No nulo**. `String!` siempre trae valor |
| `[Libro!]!` | Una lista **no nula** de libros **no nulos** |
| `type` | Un tipo de **salida** |
| `input` | Un tipo de **entrada** (para los argumentos) |
| `enum` | Valores cerrados |
| `Query`, `Mutation`, `Subscription` | Los tres **puntos de entrada** del esquema |

```mermaid
classDiagram
    class Query {
      libros() [Libro]
      libro(id) Libro
    }
    class Libro {
      ID id
      String titulo
      Int anio
      Genero genero
      Autor autor
    }
    class Autor {
      ID id
      String nombre
      libros() [Libro]
    }
    Query --> Libro
    Libro --> Autor
    Autor --> Libro
```

---

## 2.3 Las tres operaciones

=== "Query (leer)"

    ```graphql
    query {
      libro(id: 3) {
        titulo
        autor { nombre }
      }
    }
    ```

    ```json
    { "data": { "libro": { "titulo": "Nada", "autor": { "nombre": "Carmen Laforet" } } } }
    ```

=== "Mutation (cambiar)"

    ```graphql
    mutation {
      crearLibro(entrada: { titulo: "Tiempo de silencio", genero: NOVELA, autorId: 2 }) {
        id
        titulo
      }
    }
    ```

    ```json
    { "data": { "crearLibro": { "id": "9", "titulo": "Tiempo de silencio" } } }
    ```

=== "Subscription (escuchar)"

    ```graphql
    subscription {
      libroCreado { titulo }
    }
    ```

    La respuesta no es una: es **un flujo**. Cada vez que alguien crea un libro, llega un mensaje por **WebSocket**.

=== "Con variables"

    ```graphql
    query Uno($id: ID!) {
      libro(id: $id) { titulo }
    }
    ```

    ```json
    { "variables": { "id": 3 } }
    ```

    Así la consulta es fija y solo cambian los datos, igual que un `PreparedStatement`.

### Un error en GraphQL

```json
{
  "data": { "libro": null },
  "errors": [
    {
      "message": "No existe el libro 99",
      "path": ["libro"],
      "extensions": { "classification": "NOT_FOUND" }
    }
  ]
}
```

!!! danger "El `200` que es un error"
    En GraphQL la respuesta HTTP es casi siempre **`200`**, aunque haya fallado. **El error va dentro**, en `errors`. Un cliente que solo mire el código HTTP se cree que todo fue bien.

---

## 2.4 Spring for GraphQL

Dependencias: **`spring-boot-starter-graphql`** y **`spring-boot-starter-web`** (el endpoint `/graphql` va por HTTP). Para las suscripciones, además, **`spring-boot-starter-websocket`**.

```properties
spring.graphql.graphiql.enabled=true        # consola web en /graphiql
spring.graphql.websocket.path=/graphql      # suscripciones por WebSocket
```

Cada campo del esquema se **resuelve** con un método de un `@Controller`:

| Anotación | Resuelve | Ejemplo |
|---|---|---|
| `@QueryMapping` | Un campo de `Query` | `libros()`, `libro(id)` |
| `@MutationMapping` | Un campo de `Mutation` | `crearLibro(entrada)` |
| `@SubscriptionMapping` | Un campo de `Subscription` (devuelve `Flux`) | `libroCreado()` |
| `@SchemaMapping` | Un campo de **otro tipo** | `Libro.autor`, `Autor.libros` |
| `@BatchMapping` | Un campo de otro tipo, **por lotes** (evita el N+1) | `Libro.autor` para todos los libros a la vez |
| `@Argument` | Un argumento del esquema | `@Argument Long id` |

```java
@Controller
public class LibroGraphQlController {

    private final LibroService service;
    public LibroGraphQlController(LibroService service) { this.service = service; }

    @QueryMapping
    public List<Libro> libros() { return service.findAll(); }

    @QueryMapping
    public Libro libro(@Argument Long id) { return service.findById(id); }

    @MutationMapping
    public Libro crearLibro(@Argument LibroInput entrada) { return service.crear(entrada); }

    @SchemaMapping(typeName = "Libro", field = "autor")
    public Autor autor(Libro libro) { return libro.getAutor(); }
}
```

!!! tip "El nombre manda"
    Si el método se llama igual que el campo del esquema, no hace falta indicar nada más. `@QueryMapping libros()` resuelve `Query.libros`. Si los nombres no coinciden: `@QueryMapping(name = "libros")`.

### Cómo se resuelve una consulta

GraphQL recorre la consulta **como un árbol** y llama a un resolutor por cada campo que no sea un simple atributo:

```mermaid
flowchart TD
    Q["query { libros { titulo autor { nombre } } }"] --> R1["@QueryMapping libros()<br/>→ 20 libros"]
    R1 --> T["titulo<br/>(atributo: getTitulo())"]
    R1 --> R2["@SchemaMapping autor(libro)<br/>→ se llama 20 veces"]
    R2 --> N["nombre<br/>(atributo: getNombre())"]
```

---

## 2.5 El problema del N+1

Mira el árbol de arriba: `autor(libro)` se llama **una vez por libro**. Si cada llamada hace una consulta a la base de datos:

```mermaid
sequenceDiagram
    participant G as GraphQL
    participant DB as Base de datos
    G->>DB: SELECT * FROM libros              (1)
    loop 20 libros
        G->>DB: SELECT * FROM autores WHERE id = ?   (N)
    end
    Note over G,DB: 1 + 20 = 21 consultas
```

Con `@BatchMapping`, Spring junta **todos** los libros y llama **una sola vez**:

```java
@BatchMapping(typeName = "Libro", field = "autor")
public Map<Libro, Autor> autor(List<Libro> libros) {
    List<Long> ids = libros.stream().map(l -> l.getAutor().getId()).distinct().toList();
    Map<Long, Autor> porId = autorRepository.findAllById(ids).stream()
            .collect(Collectors.toMap(Autor::getId, a -> a));
    return libros.stream().collect(Collectors.toMap(l -> l, l -> porId.get(l.getAutor().getId())));
}
```

```mermaid
sequenceDiagram
    participant G as GraphQL
    participant DB as Base de datos
    G->>DB: SELECT * FROM libros                          (1)
    G->>DB: SELECT * FROM autores WHERE id IN (1,2,3,…)   (1)
    Note over G,DB: 2 consultas, haya 20 libros o 2000
```

| | Consultas con 20 libros | Con 2000 libros |
|---|:-:|:-:|
| `@SchemaMapping` (uno a uno) | 21 | 2001 |
| `@BatchMapping` (por lotes) | **2** | **2** |

!!! note "Cómo se ve"
    Activa `spring.jpa.show-sql=true`, lanza la consulta y **cuenta las líneas `Hibernate:`** en la consola. Es la forma de comprobar que el `@BatchMapping` funciona.

---

## 2.6 Errores con significado

Por defecto, una excepción tuya sale como `INTERNAL_ERROR`. Para que salga `NOT_FOUND`, `BAD_REQUEST`…, se traduce con un **resolutor de excepciones**:

```java
@Component
public class ErroresGraphQl extends DataFetcherExceptionResolverAdapter {

    @Override
    protected GraphQLError resolveToSingleError(Throwable ex, DataFetchingEnvironment env) {
        ErrorType tipo = switch (ex) {
            case LibroNotFoundException e -> ErrorType.NOT_FOUND;
            case IllegalArgumentException e -> ErrorType.BAD_REQUEST;
            default -> null;                       // null: lo trata Spring (INTERNAL_ERROR)
        };
        if (tipo == null) return null;
        return GraphqlErrorBuilder.newError(env).errorType(tipo).message(ex.getMessage()).build();
    }
}
```

`ErrorType` es `org.springframework.graphql.execution.ErrorType`: `BAD_REQUEST`, `UNAUTHORIZED`, `FORBIDDEN`, `NOT_FOUND`, `INTERNAL_ERROR`.

---

## 2.7 Suscripciones

Una suscripción devuelve un **`Flux`**: un flujo de valores en el tiempo (lo verás a fondo en [WebFlux](03-webflux.md)). La pieza que conecta «alguien crea un libro» con «los suscritos se enteran» es un **`Sinks.Many`**, una especie de altavoz:

```mermaid
flowchart LR
    M["mutation crearLibro"] --> S["LibroService"]
    S -- "sink.tryEmitNext(libro)" --> K(("Sinks.Many<br/>multicast"))
    K -- "asFlux()" --> F1["subscription (cliente 1)"]
    K -- "asFlux()" --> F2["subscription (cliente 2)"]
```

```java
@Component
public class AltavozLibros {
    private final Sinks.Many<Libro> sink = Sinks.many().multicast().onBackpressureBuffer();
    public void emitir(Libro libro) { sink.tryEmitNext(libro); }
    public Flux<Libro> flujo() { return sink.asFlux(); }
}
```

```java
@SubscriptionMapping
public Flux<Libro> libroCreado() { return altavoz.flujo(); }
```

Las suscripciones viajan por **WebSocket** (protocolo `graphql-transport-ws`) en la ruta de `spring.graphql.websocket.path`. **GraphiQL** las soporta: abre una pestaña con la suscripción y otra con la mutación.

---

## 2.8 Cómo se prueba

| Herramienta | Para qué |
|---|---|
| **GraphiQL** (`/graphiql`) | Escribir consultas con autocompletado y ver el esquema |
| **`curl`** | `curl -X POST localhost:8080/graphql -H 'Content-Type: application/json' -d '{"query":"{ libros { titulo } }"}'` |
| **Postman** → *New* → *GraphQL* | Lee el esquema y autocompleta |
| **`@GraphQlTest` + `GraphQlTester`** | Test del controlador, sin servidor |
| **`@SpringBootTest` + `HttpGraphQlTester`** | Test de extremo a extremo |

```java
@GraphQlTest(LibroGraphQlController.class)
class LibroGraphQlControllerTest {
    @Autowired GraphQlTester tester;
    @MockitoBean LibroService service;

    @Test
    void listaLosTitulos() {
        when(service.findAll()).thenReturn(List.of(new Libro(1L, "Nada")));
        tester.document("{ libros { titulo } }")
              .execute()
              .path("libros[0].titulo").entity(String.class).isEqualTo("Nada");
    }
}
```

---

## 2.9 Errores frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| Al arrancar: `... is not mapped to a data fetcher` (aviso) | Un campo del esquema sin resolutor | Añade el `@QueryMapping`/`@SchemaMapping`, o revisa el nombre |
| `null` en un campo que existe en Java | El nombre del getter no coincide con el del esquema | Igualar nombres o añadir un `@SchemaMapping` |
| Error `Variable 'entrada' has an invalid value` | El JSON de entrada no cumple el `input` (falta un `!`) | Revisa tipos y obligatorios |
| 21 consultas para 20 libros | N+1 | `@BatchMapping` |
| `INTERNAL_ERROR` para un «no encontrado» | No hay resolutor de excepciones | `DataFetcherExceptionResolverAdapter` |
| La suscripción no recibe nada | Falta la dependencia de WebSocket o `spring.graphql.websocket.path` | Añadir ambas |

---

## Comprueba que lo has entendido

1. ¿Qué son el *over-fetching* y el *under-fetching*? Pon un ejemplo de cada uno.
2. ¿Qué diferencia hay entre `type` e `input` en el esquema?
3. ¿Qué devuelve el servidor (código HTTP y cuerpo) si pides un libro que no existe?
4. Una consulta de 50 libros con su autor hace 51 consultas SQL. ¿Cómo se llama el problema y cómo se arregla?
5. ¿Qué tipo de Java devuelve un `@SubscriptionMapping` y por qué?

??? success "Respuestas"
    1. *Over*: recibir 15 campos cuando necesitas 2. *Under*: necesitar 20 peticiones más para tener el autor de cada libro.
    2. `type` describe datos de **salida**; `input`, datos de **entrada** para los argumentos.
    3. `200`, con `data.libro = null` y un elemento en `errors` (por ejemplo, con `NOT_FOUND`).
    4. N+1. Con `@BatchMapping`, que carga los autores de todos los libros en una sola consulta.
    5. Un `Flux`: un flujo de valores en el tiempo, no un único valor.
