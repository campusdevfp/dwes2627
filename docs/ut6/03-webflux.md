# 3. WebFlux con Spring Boot

!!! abstract "En esta página"
    Qué es la programación **reactiva**, por qué existe un segundo modelo de servidor en Spring (**WebFlux**, frente a Spring MVC), qué son **`Mono`** y **`Flux`**, los operadores que vas a usar, cómo se hace *streaming* con **SSE**, cómo se guardan datos sin bloquear (**R2DBC**) y cómo se llama a otros servicios con **`WebClient`**. Los [laboratorios](06-laboratorios-webflux.md) lo llevan a código paso a paso.

---

## 3.1 El problema: hilos esperando

Spring MVC, lo que has usado hasta ahora, funciona con **un hilo por petición**. Mientras la base de datos o un servicio externo responden, **ese hilo se queda parado esperando**.

```mermaid
flowchart LR
    subgraph MVC["Spring MVC · un hilo por petición"]
        P1[Petición 1] --> H1["Hilo 1<br/>⏳ espera a la BD"]
        P2[Petición 2] --> H2["Hilo 2<br/>⏳ espera a otra API"]
        P3[Petición 3] --> H3["Hilo 3<br/>⏳ espera"]
        P4[Petición 201] --> X["❌ no quedan hilos<br/>(se encola)"]
    end
```

Con 200 hilos y peticiones que tardan un segundo esperando a otra API, el servidor atiende **200 peticiones por segundo**, aunque la CPU esté casi sin hacer nada.

WebFlux usa **pocos hilos que nunca esperan**: cuando una operación tiene que esperar, el hilo **deja una nota** («cuando llegue la respuesta, sigue por aquí») y se va a atender otra petición. Es el **bucle de eventos** (*event loop*), el mismo modelo que Node.js.

```mermaid
flowchart LR
    subgraph WF["WebFlux · pocos hilos que no esperan"]
        direction LR
        E["Bucle de eventos<br/>(1 hilo por núcleo)"]
        P1[Petición 1] --> E
        P2[Petición 2] --> E
        P3[Petición 3] --> E
        E -- "pide y NO espera" --> IO[(BD / API externa)]
        IO -- "aviso: ya está" --> E
    end
```

| | **Spring MVC** | **Spring WebFlux** |
|---|---|---|
| Modelo | Bloqueante, un hilo por petición | **No bloqueante**, bucle de eventos |
| Servidor | Tomcat | **Netty** |
| Lo que devuelve un controlador | `T`, `List<T>`, `ResponseEntity<T>` | **`Mono<T>`**, **`Flux<T>`** |
| Acceso a datos | JPA / JDBC (bloqueantes) | **R2DBC**, MongoDB reactivo |
| Llamar a otra API | `RestClient` | **`WebClient`** |
| *Streaming* | Posible, pero no es lo natural | Natural (SSE, NDJSON) |
| Depurar | Fácil (pila de llamadas clara) | Más difícil |
| Cuándo | **La mayoría de APIs CRUD** | Mucha concurrencia esperando E/S, *streaming*, pasarelas |

!!! warning "Reactivo no es «más rápido»"
    Una petición sola **no** va más deprisa con WebFlux. Lo que mejora es **cuántas peticiones a la vez aguanta el servidor** cuando la mayor parte del tiempo se espera a E/S. Para un CRUD normal, MVC es más sencillo y suficiente.

---

## 3.2 `Mono` y `Flux`

WebFlux se basa en **Project Reactor**. Todo lo que antes era un valor pasa a ser un **publicador** de valores:

| Tipo | Emite | Equivale a | Ejemplo |
|---|---|---|---|
| **`Mono<T>`** | **0 o 1** valor, y termina | `Optional<T>` que llega más tarde | Buscar un usuario por id |
| **`Flux<T>`** | **0 a N** valores, y termina (o nunca) | `List<T>` / `Stream<T>` que llega poco a poco | Listar productos; un precio cada segundo |

Un flujo se dibuja con un **diagrama de canicas**: el tiempo va de izquierda a derecha, cada círculo es un valor y la barra final es el fin.

```text
Flux.just(1, 2, 3)               ──①──②──③──|
.map(x -> x * 10)                ──⑩──⑳──㉚──|
.filter(x -> x > 10)             ──────⑳──㉚──|

Mono.just("hola")                ──(hola)──|
Mono.empty()                     ──|
Mono.error(new Ex())             ──✕
```

### Las tres señales

Un publicador solo puede emitir tres cosas:

```mermaid
stateDiagram-v2
    [*] --> Emitiendo: subscribe()
    Emitiendo --> Emitiendo: onNext(valor)
    Emitiendo --> Completo: onComplete()
    Emitiendo --> Fallido: onError(excepción)
    Completo --> [*]
    Fallido --> [*]
```

### Nada pasa hasta que alguien se suscribe

```java
Flux<String> f = Flux.just("a", "b", "c")
        .map(s -> { System.out.println("transformo " + s); return s.toUpperCase(); });
// Aquí NO se ha impreso nada: solo se ha DESCRITO el flujo.

f.subscribe(s -> System.out.println("recibo " + s));
// Ahora sí: transformo a, recibo A, transformo b, recibo B...
```

En un controlador **no te suscribes tú**: devuelves el `Mono` o el `Flux` y **WebFlux se suscribe** cuando escribe la respuesta.

### *Backpressure*

El suscriptor puede decir **cuántos** elementos quiere (`request(n)`): así un productor rápido no ahoga a un consumidor lento. Es la diferencia de fondo entre un `Flux` y un `Stream` de Java.

---

## 3.3 Los operadores que más se usan

| Operador | Qué hace | Ejemplo |
|---|---|---|
| `map` | Transforma cada valor (síncrono) | `.map(Producto::nombre)` |
| `filter` | Deja pasar los que cumplen | `.filter(p -> p.precio() < 20)` |
| `flatMap` | Transforma cada valor en **otro publicador** (asíncrono) | `.flatMap(id -> repo.findById(id))` |
| `switchIfEmpty` | Alternativa si no llega nada | `.switchIfEmpty(Mono.error(new NotFound(id)))` |
| `defaultIfEmpty` | Valor por defecto si no llega nada | `.defaultIfEmpty(0)` |
| `zip` | Junta varios publicadores cuando **todos** han emitido | `Mono.zip(vuelo, hotel)` |
| `take` | Se queda con los N primeros | `.take(5)` |
| `delayElements` | Retrasa cada elemento | `.delayElements(Duration.ofSeconds(1))` |
| `timeout` | Error si tarda más de lo indicado | `.timeout(Duration.ofSeconds(2))` |
| `retry` | Reintenta si falla | `.retry(2)` |
| `onErrorResume` | Plan B si hay error | `.onErrorResume(e -> Mono.just(valorPorDefecto))` |
| `collectList` | `Flux<T>` → `Mono<List<T>>` | `.collectList()` |
| `doOnNext` | Efecto lateral (registrar, depurar) sin cambiar el valor | `.doOnNext(p -> log.info("{}", p))` |

!!! danger "`map` o `flatMap`"
    Si la función devuelve un **valor**, `map`. Si devuelve un **`Mono` o `Flux`** (otra llamada asíncrona), **`flatMap`**. Con `map` te quedaría un `Mono<Mono<T>>`, que no se resuelve nunca.

!!! danger "Nunca `block()` dentro de WebFlux"
    `block()` espera parado al resultado: **convierte el código reactivo en bloqueante** y, dentro de un hilo del bucle de eventos, lanza una excepción. Solo se usa en tests o en código que no es reactivo.

---

## 3.4 Dos estilos de controlador

Dependencia: **`spring-boot-starter-webflux`** (en start.spring.io: *Spring Reactive Web*). **No** pongas a la vez `spring-boot-starter-web`: si están las dos, gana MVC.

=== "Anotado (como en MVC)"

    ```java
    @RestController
    @RequestMapping("/api/v1/productos")
    public class ProductoController {

        private final ProductoService service;
        public ProductoController(ProductoService service) { this.service = service; }

        @GetMapping
        public Flux<Producto> todos() { return service.findAll(); }

        @GetMapping("/{id}")
        public Mono<Producto> uno(@PathVariable Long id) { return service.findById(id); }

        @PostMapping
        @ResponseStatus(HttpStatus.CREATED)
        public Mono<Producto> crear(@Valid @RequestBody Mono<ProductoRequest> req) {
            return req.flatMap(service::crear);
        }
    }
    ```

=== "Funcional (rutas + manejadores)"

    ```java
    @Configuration
    public class Rutas {
        @Bean
        RouterFunction<ServerResponse> rutasProducto(ProductoHandler h) {
            return RouterFunctions.route()
                    .GET("/api/v1/productos", h::todos)
                    .GET("/api/v1/productos/{id}", h::uno)
                    .build();
        }
    }

    @Component
    public class ProductoHandler {
        private final ProductoService service;
        public ProductoHandler(ProductoService service) { this.service = service; }

        public Mono<ServerResponse> todos(ServerRequest req) {
            return ServerResponse.ok().body(service.findAll(), Producto.class);
        }

        public Mono<ServerResponse> uno(ServerRequest req) {
            Long id = Long.valueOf(req.pathVariable("id"));
            return service.findById(id)
                    .flatMap(p -> ServerResponse.ok().bodyValue(p))
                    .switchIfEmpty(ServerResponse.notFound().build());
        }
    }
    ```

| | Anotado | Funcional |
|---|---|---|
| Se parece a | Spring MVC | Express (Node), Ktor |
| Rutas | En anotaciones, repartidas | **En un solo sitio**, como código |
| Cuándo | Equipos que vienen de MVC | APIs pequeñas, rutas dinámicas |

---

## 3.5 *Streaming*: Server-Sent Events

Un `Flux` que **no termina** se puede enviar como **SSE**: una respuesta HTTP que se queda abierta y va mandando eventos. Solo hay que decir el tipo de contenido.

```java
@GetMapping(value = "/reloj", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
public Flux<String> reloj() {
    return Flux.interval(Duration.ofSeconds(1))
               .map(n -> LocalTime.now().toString());
}
```

```text
$ curl -N http://localhost:8080/reloj
data:10:31:01.004

data:10:31:02.003

data:10:31:03.002
```

```mermaid
sequenceDiagram
    participant C as Cliente (EventSource / curl -N)
    participant S as WebFlux
    C->>S: GET /reloj (Accept: text/event-stream)
    S-->>C: 200 Content-Type: text/event-stream
    loop cada segundo
        S-)C: data: 10:31:0X
    end
    C--xS: el cliente cierra
    Note over S: WebFlux cancela el Flux (onCancel)
```

En el navegador: `new EventSource("/reloj").onmessage = e => console.log(e.data);`.

| Formato | `produces` | Uso |
|---|---|---|
| **JSON normal** | `application/json` | Espera al final y manda la lista entera |
| **SSE** | `text/event-stream` | Navegadores (`EventSource`), un evento por elemento |
| **NDJSON** | `application/x-ndjson` | Un JSON por línea, entre servidores |

---

## 3.6 Datos sin bloquear: R2DBC

JPA y JDBC **bloquean** el hilo mientras esperan a la base de datos. En WebFlux se usa **R2DBC** (*Reactive Relational Database Connectivity*) con **Spring Data R2DBC**.

| | Spring Data JPA | **Spring Data R2DBC** |
|---|---|---|
| Repositorio | `JpaRepository<T, ID>` | **`ReactiveCrudRepository<T, ID>`** |
| `findById` devuelve | `Optional<T>` | **`Mono<T>`** |
| `findAll` devuelve | `List<T>` | **`Flux<T>`** |
| Entidad | `@Entity`, relaciones, *lazy* | `@Table`, **sin relaciones** ni *lazy* |
| Esquema | Lo genera Hibernate | Lo creas tú (`schema.sql`) |
| Driver H2 | `jdbc:h2:...` | `r2dbc:h2:mem:///...` (`io.r2dbc:r2dbc-h2`) |

```java
@Table("productos")
public record Producto(@Id Long id, String nombre, BigDecimal precio) {}

public interface ProductoRepository extends ReactiveCrudRepository<Producto, Long> {
    Flux<Producto> findByPrecioLessThanEqual(BigDecimal max);      // métodos derivados: igual que en JPA
}
```

```java
public Mono<Producto> findById(Long id) {
    return repo.findById(id)
               .switchIfEmpty(Mono.error(new ProductoNotFoundException(id)));
}
```

---

## 3.7 Llamar a otros servicios: `WebClient`

`WebClient` es el cliente HTTP reactivo. Su ventaja de verdad: **lanzar varias llamadas en paralelo** sin crear hilos.

```java
WebClient cliente = WebClient.create("http://localhost:8081");

Mono<Vuelo> vuelo = cliente.get().uri("/vuelos/{id}", id).retrieve().bodyToMono(Vuelo.class);
Mono<Hotel> hotel = cliente.get().uri("/hoteles/{id}", id).retrieve().bodyToMono(Hotel.class);

Mono<Viaje> viaje = Mono.zip(vuelo, hotel)
        .map(t -> new Viaje(t.getT1(), t.getT2()));
```

```text
Secuencial (bloqueante)   vuelo ████████████
                          hotel             ████████████        → 2 s
En paralelo (Mono.zip)    vuelo ████████████
                          hotel ████████████                    → 1 s
                                0 s        1 s        2 s
```

| Situación | Operador |
|---|---|
| Esperar a **todas** las respuestas | `Mono.zip(a, b, c)` |
| La **primera** que llegue | `Mono.firstWithValue(a, b)` |
| Si tarda demasiado | `.timeout(Duration.ofSeconds(2))` |
| Si falla, reintentar | `.retry(2)` o `.retryWhen(Retry.backoff(3, Duration.ofMillis(200)))` |
| Si al final falla, valor por defecto | `.onErrorResume(e -> Mono.just(Hotel.SIN_DATOS))` |

---

## 3.8 Cómo se prueba

| Herramienta | Para qué |
|---|---|
| **`StepVerifier`** (`reactor-test`) | Comprobar un `Mono`/`Flux` paso a paso: qué valores, en qué orden y cómo termina |
| **`WebTestClient`** | Probar los endpoints, como `MockMvc` pero reactivo |
| **`curl -N`** | Ver un SSE en la consola (`-N` desactiva el búfer) |

```java
@Test
void filtraYMultiplica() {
    Flux<Integer> f = Flux.just(1, 2, 3).map(x -> x * 10).filter(x -> x > 10);
    StepVerifier.create(f)
            .expectNext(20, 30)
            .verifyComplete();
}
```

```java
@WebFluxTest(ProductoController.class)
class ProductoControllerTest {
    @Autowired WebTestClient web;
    @MockitoBean ProductoService service;

    @Test
    void devuelve404SiNoExiste() {
        when(service.findById(9L)).thenReturn(Mono.error(new ProductoNotFoundException(9L)));
        web.get().uri("/api/v1/productos/9").exchange().expectStatus().isNotFound();
    }
}
```

---

## 3.9 Errores frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| Arranca Tomcat, no Netty | Están `starter-web` y `starter-webflux` a la vez | Deja solo `starter-webflux` |
| `block()/blockFirst() ... not supported in thread reactor-http-nio` | Un `block()` dentro del flujo | Encadenar con `flatMap`, nunca bloquear |
| El controlador devuelve `{}` o `Mono<Mono<…>>` | `map` donde hacía falta `flatMap` | `flatMap` si la función devuelve `Mono`/`Flux` |
| No pasa nada al llamar a un método | Nadie se suscribe al `Mono` | Devolverlo, o encadenarlo al flujo que se devuelve |
| Un SSE llega de golpe al final | Falta `produces = TEXT_EVENT_STREAM_VALUE`, o `curl` sin `-N` | Añadir `produces` y usar `curl -N` |
| `404` vacío cuando no existe | `findById` devuelve `Mono.empty()` | `switchIfEmpty(Mono.error(...))` y un `@ExceptionHandler` o `@ResponseStatus` |
| Usar JPA en WebFlux | JPA bloquea | R2DBC |

---

## Comprueba que lo has entendido

1. ¿Por qué un servidor WebFlux aguanta más peticiones simultáneas que uno MVC cuando las peticiones esperan a otra API?
2. ¿Qué diferencia hay entre `Mono` y `Flux`? Pon un ejemplo de cada uno.
3. ¿Qué imprime `Flux.just(1, 2).map(x -> { System.out.println(x); return x; });` si nadie se suscribe?
4. ¿Cuándo usas `flatMap` en vez de `map`?
5. ¿Qué cabecera de tipo de contenido convierte un `Flux` en un SSE?
6. Tienes que llamar a tres servicios que tardan un segundo cada uno. ¿Cuánto tarda con `Mono.zip` y cuánto en secuencial?

??? success "Respuestas"
    1. Porque sus hilos no se quedan parados esperando: mientras llega la respuesta, atienden otras peticiones.
    2. `Mono`: 0 o 1 valor (buscar por id). `Flux`: 0 a N valores (listar, un precio cada segundo).
    3. Nada: sin suscripción no se ejecuta.
    4. Cuando la función devuelve otro `Mono` o `Flux` (una llamada asíncrona).
    5. `text/event-stream`.
    6. Unos 1 s en paralelo con `Mono.zip`, unos 3 s en secuencial.
