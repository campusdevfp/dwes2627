# 6. Laboratorios de WebFlux

!!! abstract "Cómo trabajar estos laboratorios"
    Cada laboratorio es un **proyecto nuevo** creado en [start.spring.io](https://start.spring.io): **Maven**, **Java 21**, **Spring Boot 3.5.x**, grupo `es.dwes`. La dependencia base es siempre **Spring Reactive Web** (`spring-boot-starter-webflux`). **No añadas *Spring Web***: si están las dos, arranca Spring MVC.

    Al arrancar, la consola tiene que decir **`Netty started on port 8080`** (no Tomcat). Antes de empezar, repasa la [teoría de WebFlux](03-webflux.md).

| Lab | Nivel | Tiempo | Qué se practica |
|---|:-:|:-:|---|
| [F1 · `Mono`, `Flux` y operadores](#f1-mono-flux-y-operadores) | :material-signal-cellular-1: Sencillo | 1 h | Crear flujos, operadores, `StepVerifier`, «nada pasa sin suscripción» |
| [F2 · *Streaming* con SSE](#f2-streaming-con-sse) | :material-signal-cellular-1: Sencillo | 1 h | `Flux.interval`, `text/event-stream`, `EventSource`, cancelación |
| [F3 · CRUD reactivo con R2DBC](#f3-crud-reactivo-con-r2dbc) | :material-signal-cellular-2: Complicado | 2 h | `ReactiveCrudRepository`, `switchIfEmpty`, validación, `WebTestClient`, rutas funcionales |
| [F4 · `WebClient` en paralelo](#f4-webclient-en-paralelo) | :material-signal-cellular-2: Complicado | 2 h | Llamar a otros servicios, `Mono.zip`, `timeout`, `retry`, plan B |
| [FP1 · Cotizaciones en directo](#fp1-cotizaciones-en-directo) | :material-signal-cellular-3: Propuesto | 2 h | Todo lo anterior, sin guía |
| [FP2 · Agregador de viajes](#fp2-agregador-de-viajes) | :material-signal-cellular-3: Propuesto | 2 h 30 | Todo lo anterior, sin guía |

---

## F1 · `Mono`, `Flux` y operadores

**Objetivo:** manejar `Mono` y `Flux` con soltura **antes** de meterlos en un servidor. Casi todo el laboratorio son tests.

**Dependencias:** *Spring Reactive Web*. **Artefacto:** `reactor`. Añade también `reactor-test` con `<scope>test</scope>` (start.spring.io ya lo incluye con WebFlux).

### Paso 1 · Nada pasa hasta que alguien se suscribe

Crea un test y ejecútalo mirando la consola:

```java
class SuscripcionTest {

    @Test
    void sinSuscripcionNoSeEjecuta() {
        Flux<Integer> f = Flux.range(1, 3)
                .log()                                        // imprime cada señal en la consola
                .map(x -> x * 10);
        System.out.println("--- flujo descrito, todavía nada ---");
        f.subscribe(x -> System.out.println("recibo " + x));
    }
}
```

En la consola verás `onSubscribe`, `request(unbounded)`, tres `onNext` y `onComplete`, **todo después** de la línea `--- flujo descrito ---`.

### Paso 2 · Una clase de operaciones

```java
@Service
public class Operaciones {

    /** Los pares de 1..n, al cuadrado. */
    public Flux<Integer> paresAlCuadrado(int n) {
        return Flux.range(1, n).filter(x -> x % 2 == 0).map(x -> x * x);
    }

    /** Saludo, o error si el nombre está vacío. */
    public Mono<String> saludo(String nombre) {
        return Mono.justOrEmpty(nombre)
                .filter(s -> !s.isBlank())
                .map(s -> "Hola, " + s)
                .switchIfEmpty(Mono.error(new IllegalArgumentException("Nombre vacío")));
    }

    /** Busca una palabra; si no está, "desconocida". */
    public Mono<String> traducir(String palabra) {
        Map<String, String> dic = Map.of("hola", "hello", "adios", "bye");
        return Mono.justOrEmpty(dic.get(palabra)).defaultIfEmpty("desconocida");
    }

    /** Suma de una lista que llega poco a poco. */
    public Mono<Integer> suma(Flux<Integer> numeros) {
        return numeros.reduce(0, Integer::sum);
    }

    /** Una letra cada 200 ms. */
    public Flux<String> deletrear(String palabra) {
        return Flux.fromArray(palabra.split("")).delayElements(Duration.ofMillis(200));
    }
}
```

### Paso 3 · Comprobarlo con `StepVerifier`

```java
class OperacionesTest {

    Operaciones op = new Operaciones();

    @Test
    void pares() {
        StepVerifier.create(op.paresAlCuadrado(6))
                .expectNext(4, 16, 36)
                .verifyComplete();
    }

    @Test
    void saludoVacioEsError() {
        StepVerifier.create(op.saludo(""))
                .expectErrorMessage("Nombre vacío")
                .verify();
    }

    @Test
    void traduccionPorDefecto() {
        StepVerifier.create(op.traducir("gato")).expectNext("desconocida").verifyComplete();
    }

    @Test
    void suma() {
        StepVerifier.create(op.suma(Flux.just(1, 2, 3, 4))).expectNext(10).verifyComplete();
    }

    @Test
    void deletrearTardaLoQueDebe() {
        StepVerifier.create(op.deletrear("sol"))
                .expectNext("s", "o", "l")
                .expectComplete()
                .verify(Duration.ofSeconds(2));
    }
}
```

| Método de `StepVerifier` | Qué comprueba |
|---|---|
| `expectNext(a, b…)` | Que llegan esos valores, en ese orden |
| `expectNextCount(n)` | Que llegan *n* valores (sin mirar cuáles) |
| `verifyComplete()` | Que termina bien |
| `expectError(Clase.class)` / `expectErrorMessage("…")` | Que termina con error |
| `verify(Duration)` | Que todo ocurre antes de ese tiempo |

### Paso 4 · Exponerlo en un controlador

```java
@RestController
@RequestMapping("/api/reactor")
public class ReactorController {

    private final Operaciones op;
    public ReactorController(Operaciones op) { this.op = op; }

    @GetMapping("/pares/{n}")
    public Flux<Integer> pares(@PathVariable int n) { return op.paresAlCuadrado(n); }

    @GetMapping("/saludo")
    public Mono<String> saludo(@RequestParam(defaultValue = "") String nombre) { return op.saludo(nombre); }

    @GetMapping(value = "/deletrear/{p}", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<String> deletrear(@PathVariable String p) { return op.deletrear(p); }

    @ExceptionHandler(IllegalArgumentException.class)
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    public Map<String, String> error(IllegalArgumentException e) { return Map.of("error", e.getMessage()); }
}
```

### Paso 5 · Probar con `curl`

```bash
curl localhost:8080/api/reactor/pares/10                 # [4,16,36,64,100]
curl -i "localhost:8080/api/reactor/saludo?nombre=Ana"   # 200 Hola, Ana
curl -i localhost:8080/api/reactor/saludo                # 400 {"error":"Nombre vacío"}
curl -N localhost:8080/api/reactor/deletrear/reactivo     # una letra cada 200 ms
```

En la última, quita `produces = …` del método, reinicia y repite: ahora **espera al final** y lo manda todo junto.

!!! success "Comprobaciones del F1"
    - [ ] En el paso 1 entiendes por qué nada se imprime antes de `subscribe`.
    - [ ] Los cinco tests pasan.
    - [ ] Los cuatro `curl` responden lo indicado.
    - [ ] Sabes explicar qué cambia al quitar `produces = TEXT_EVENT_STREAM_VALUE`.

---

## F2 · *Streaming* con SSE

**Objetivo:** un servicio que **emite datos sin parar**: lecturas de sensores simuladas que el navegador recibe en directo con `EventSource`.

**Dependencias:** *Spring Reactive Web*. **Artefacto:** `sensores`.

```mermaid
sequenceDiagram
    participant N as Navegador (EventSource)
    participant W as WebFlux
    participant S as SensorService
    N->>W: GET /api/sensores/aula-1/stream
    W->>S: lecturas("aula-1")
    loop cada segundo
        S-->>W: Lectura
        W-)N: event: lectura / data: {...}
    end
    N--xW: cierra la pestaña
    W->>S: cancel (doOnCancel)
```

### Paso 1 · La lectura y el servicio

```java
public record Lectura(String sensor, double temperatura, double humedad, Instant hora) {}
```

```java
@Service
public class SensorService {

    private static final Logger log = LoggerFactory.getLogger(SensorService.class);

    public Flux<Lectura> lecturas(String sensor) {
        return Flux.interval(Duration.ofSeconds(1))
                .map(n -> new Lectura(sensor,
                        redondea(20 + ThreadLocalRandom.current().nextDouble(-2, 2)),
                        redondea(45 + ThreadLocalRandom.current().nextDouble(-5, 5)),
                        Instant.now()))
                .doOnSubscribe(s -> log.info("Alguien escucha {}", sensor))
                .doOnCancel(() -> log.info("Ya nadie escucha {}", sensor));
    }

    private static double redondea(double x) { return Math.round(x * 10) / 10.0; }
}
```

### Paso 2 · El endpoint SSE

```java
@RestController
@RequestMapping("/api/sensores")
public class SensorController {

    private final SensorService service;
    public SensorController(SensorService service) { this.service = service; }

    @GetMapping(value = "/{id}/stream", produces = MediaType.TEXT_EVENT_STREAM_VALUE)
    public Flux<ServerSentEvent<Lectura>> stream(@PathVariable String id) {
        return service.lecturas(id)
                .map(l -> ServerSentEvent.<Lectura>builder()
                        .event("lectura")
                        .id(String.valueOf(l.hora().toEpochMilli()))
                        .data(l)
                        .build());
    }

    @GetMapping(value = "/{id}/ultimas/{n}")
    public Flux<Lectura> ultimas(@PathVariable String id, @PathVariable int n) {
        return service.lecturas(id).take(n);          // termina tras n lecturas
    }
}
```

`ServerSentEvent` permite poner **nombre de evento** e **id**, además de los datos.

**Comprueba:**

```bash
curl -N localhost:8080/api/sensores/aula-1/stream
```

```text
id:1764670261004
event:lectura
data:{"sensor":"aula-1","temperatura":20.7,"humedad":47.1,"hora":"2026-12-02T10:31:01.004Z"}
```

Pulsa `Ctrl+C`: en la consola de Spring aparece «Ya nadie escucha aula-1». **El servidor deja de trabajar en cuanto el cliente se va.**

Y `curl localhost:8080/api/sensores/aula-1/ultimas/3` tarda 3 segundos y devuelve una lista de 3: el `take` hace que termine.

### Paso 3 · La página

`src/main/resources/static/index.html`:

```html
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Sensores</title></head>
<body>
  <h1>Sensor <input id="sensor" value="aula-1"> <button onclick="escuchar()">Escuchar</button>
      <button onclick="parar()">Parar</button></h1>
  <p>Temperatura: <b id="t">–</b> °C · Humedad: <b id="h">–</b> %</p>
  <ol id="log" reversed></ol>
  <script>
    let fuente = null;
    function escuchar() {
      parar();
      const id = document.getElementById("sensor").value;
      fuente = new EventSource(`/api/sensores/${id}/stream`);
      fuente.addEventListener("lectura", (e) => {
        const l = JSON.parse(e.data);
        document.getElementById("t").textContent = l.temperatura;
        document.getElementById("h").textContent = l.humedad;
        const li = document.createElement("li");
        li.textContent = `${l.hora} · ${l.temperatura} °C`;
        document.getElementById("log").prepend(li);
      });
    }
    function parar() { if (fuente) { fuente.close(); fuente = null; } }
  </script>
</body>
</html>
```

**Comprueba:** abre dos pestañas con sensores distintos. Pulsa *Parar* en una: en la consola del servidor aparece su cancelación.

!!! note "`addEventListener("lectura")` y no `onmessage`"
    Como el servidor pone `event: lectura`, el navegador lo entrega a ese *listener*. `onmessage` solo recibe los eventos **sin nombre**.

### Paso 4 · Avisos de temperatura alta

Añade `GET /api/sensores/{id}/alertas` (SSE) que emita **solo** las lecturas con temperatura mayor de 21,5 °C, con `event: alerta`. Usa `filter` sobre el mismo flujo del servicio.

### Paso 5 · Un test del *stream*

```java
@WebFluxTest(SensorController.class)
@Import(SensorService.class)
class SensorControllerTest {

    @Autowired WebTestClient web;

    @Test
    void emiteLecturasDelSensorPedido() {
        Flux<Lectura> cuerpo = web.get().uri("/api/sensores/lab/ultimas/3")
                .exchange()
                .expectStatus().isOk()
                .returnResult(Lectura.class)
                .getResponseBody();

        StepVerifier.create(cuerpo)
                .expectNextMatches(l -> l.sensor().equals("lab"))
                .expectNextCount(2)
                .verifyComplete();
    }
}
```

!!! success "Comprobaciones del F2"
    - [ ] `curl -N` muestra una lectura por segundo con `event` e `id`.
    - [ ] Al cortar el cliente, el servidor registra la cancelación.
    - [ ] La página muestra los datos en directo y se puede parar.
    - [ ] `/alertas` solo emite temperaturas altas.
    - [ ] El test pasa.

---

## F3 · CRUD reactivo con R2DBC

**Objetivo:** una API REST **completamente reactiva**, del controlador a la base de datos, con validación, errores y tests.

**Dependencias:** *Spring Reactive Web*, *Spring Data R2DBC*, *H2 Database*, *Validation*. **Artefacto:** `productos`. (start.spring.io añade solo el *driver* `r2dbc-h2`.)

```mermaid
flowchart LR
    C["ProductoController<br/>Mono / Flux"] --> S["ProductoService<br/>switchIfEmpty, map"]
    S --> R["ProductoRepository<br/>ReactiveCrudRepository"]
    R --> DB[("H2 (R2DBC)<br/>sin bloquear")]
```

### Paso 1 · Base de datos

`application.properties`:

```properties
spring.r2dbc.url=r2dbc:h2:mem:///productos
logging.level.org.springframework.r2dbc=DEBUG
```

`src/main/resources/schema.sql` (R2DBC **no** crea las tablas):

```sql
CREATE TABLE IF NOT EXISTS productos (
  id BIGINT AUTO_INCREMENT PRIMARY KEY,
  nombre VARCHAR(100) NOT NULL,
  categoria VARCHAR(40) NOT NULL,
  precio DECIMAL(10,2) NOT NULL,
  stock INT NOT NULL
);
```

`src/main/resources/data.sql`: 8 productos de 3 categorías.

### Paso 2 · Entidad, DTO y repositorio

```java
@Table("productos")
public record Producto(@Id Long id, String nombre, String categoria, BigDecimal precio, int stock) {

    Producto conDatos(ProductoRequest r) { return new Producto(id, r.nombre(), r.categoria(), r.precio(), r.stock()); }
}

public record ProductoRequest(
        @NotBlank @Size(max = 100) String nombre,
        @NotBlank String categoria,
        @NotNull @Positive BigDecimal precio,
        @PositiveOrZero int stock) {

    Producto nuevo() { return new Producto(null, nombre, categoria, precio, stock); }
}

public interface ProductoRepository extends ReactiveCrudRepository<Producto, Long> {
    Flux<Producto> findByCategoria(String categoria);
    Flux<Producto> findByPrecioLessThanEqualOrderByPrecio(BigDecimal max);
}
```

!!! note "`id` a `null` = insertar"
    Spring Data R2DBC hace `INSERT` si el `@Id` es `null` y `UPDATE` si tiene valor.

### Paso 3 · El servicio

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class ProductoNotFoundException extends RuntimeException {
    public ProductoNotFoundException(Long id) { super("No existe el producto " + id); }
}
```

```java
@Service
public class ProductoService {

    private final ProductoRepository repo;
    public ProductoService(ProductoRepository repo) { this.repo = repo; }

    public Flux<Producto> buscar(String categoria, BigDecimal precioMax) {
        if (categoria != null) return repo.findByCategoria(categoria);
        if (precioMax != null) return repo.findByPrecioLessThanEqualOrderByPrecio(precioMax);
        return repo.findAll();
    }

    public Mono<Producto> porId(Long id) {
        return repo.findById(id).switchIfEmpty(Mono.error(new ProductoNotFoundException(id)));
    }

    public Mono<Producto> crear(ProductoRequest r) { return repo.save(r.nuevo()); }

    public Mono<Producto> actualizar(Long id, ProductoRequest r) {
        return porId(id).map(p -> p.conDatos(r)).flatMap(repo::save);
    }

    public Mono<Void> borrar(Long id) {
        return porId(id).flatMap(repo::delete);
    }
}
```

Fíjate en **`flatMap(repo::save)`**: `save` devuelve un `Mono`, así que va con `flatMap`, no con `map`.

### Paso 4 · El controlador

```java
@RestController
@RequestMapping("/api/v1/productos")
public class ProductoController {

    private final ProductoService service;
    public ProductoController(ProductoService service) { this.service = service; }

    @GetMapping
    public Flux<Producto> buscar(@RequestParam(required = false) String categoria,
                                 @RequestParam(required = false) BigDecimal precioMax) {
        return service.buscar(categoria, precioMax);
    }

    @GetMapping("/{id}")
    public Mono<Producto> porId(@PathVariable Long id) { return service.porId(id); }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public Mono<Producto> crear(@Valid @RequestBody ProductoRequest r) { return service.crear(r); }

    @PutMapping("/{id}")
    public Mono<Producto> actualizar(@PathVariable Long id, @Valid @RequestBody ProductoRequest r) {
        return service.actualizar(id, r);
    }

    @DeleteMapping("/{id}")
    @ResponseStatus(HttpStatus.NO_CONTENT)
    public Mono<Void> borrar(@PathVariable Long id) { return service.borrar(id); }
}
```

**Comprueba con `curl` o Postman:** listar, filtrar (`?categoria=…`, `?precioMax=…`), crear (`201`), crear inválido (`400`), pedir uno que no existe (`404`), actualizar y borrar (`204`). En la consola, el `DEBUG` de R2DBC muestra cada SQL.

### Paso 5 · Tests con `WebTestClient`

```java
@WebFluxTest(ProductoController.class)
class ProductoControllerTest {

    @Autowired WebTestClient web;
    @MockitoBean ProductoService service;

    @Test
    void listar() {
        when(service.buscar(null, null)).thenReturn(Flux.just(
                new Producto(1L, "Teclado", "perifericos", new BigDecimal("25.00"), 10)));
        web.get().uri("/api/v1/productos").exchange()
           .expectStatus().isOk()
           .expectBodyList(Producto.class).hasSize(1);
    }

    @Test
    void noExisteDa404() {
        when(service.porId(9L)).thenReturn(Mono.error(new ProductoNotFoundException(9L)));
        web.get().uri("/api/v1/productos/9").exchange().expectStatus().isNotFound();
    }

    @Test
    void crearInvalidoDa400() {
        web.post().uri("/api/v1/productos")
           .bodyValue(Map.of("nombre", "", "categoria", "x", "precio", -1, "stock", 1))
           .exchange()
           .expectStatus().isBadRequest();
    }
}
```

Y un test del repositorio, con la base de datos real:

```java
@DataR2dbcTest
class ProductoRepositoryTest {
    @Autowired ProductoRepository repo;

    @Test
    void filtraPorPrecio() {
        StepVerifier.create(repo.findByPrecioLessThanEqualOrderByPrecio(new BigDecimal("20")))
                .thenConsumeWhile(p -> p.precio().compareTo(new BigDecimal("20")) <= 0)
                .verifyComplete();
    }
}
```

### Paso 6 · Las mismas rutas, en estilo funcional

Añade un `ProductoHandler` y un `RouterFunction` que publiquen **solo las lecturas** en `/api/v2/productos` y `/api/v2/productos/{id}`, reutilizando el **mismo servicio** (consulta la [teoría §3.4](03-webflux.md#34-dos-estilos-de-controlador)). El `404` se hace con `.switchIfEmpty(ServerResponse.notFound().build())` o capturando la excepción con `onErrorResume`.

!!! success "Comprobaciones del F3"
    - [ ] Arranca con Netty y la consola muestra el SQL de R2DBC.
    - [ ] Los siete casos del paso 4 responden con su código.
    - [ ] Los tests del controlador y del repositorio pasan.
    - [ ] `/api/v2/productos` funciona con el mismo servicio.
    - [ ] En todo el proyecto no hay ningún `block()`.

---

## F4 · `WebClient` en paralelo

**Objetivo:** llamar a **otros servicios** sin bloquear, **en paralelo**, y protegerse de los que son lentos o fallan.

Este laboratorio son **dos proyectos**:

| Proyecto | Puerto | Qué hace |
|---|:-:|---|
| `simulador` | 8081 | Finge ser tres servicios externos, lentos a propósito |
| `viajes` | 8080 | Los llama con `WebClient` y junta las respuestas |

**Dependencias de los dos:** *Spring Reactive Web*.

```mermaid
flowchart LR
    U["GET /api/viajes/Roma"] --> V["viajes :8080<br/>ViajeService"]
    V -- "1 s" --> SV["simulador :8081<br/>/vuelos/Roma"]
    V -- "1,5 s" --> SH["/hoteles/Roma"]
    V -- "a veces falla" --> ST["/tiempo/Roma"]
```

### Paso 1 · El simulador (proyecto `simulador`)

`application.properties`: `server.port=8081`.

```java
@RestController
public class SimuladorController {

    public record Vuelo(String destino, String compania, int precio) {}
    public record Hotel(String destino, String nombre, int estrellas, int precioNoche) {}
    public record Tiempo(String destino, int grados, String cielo) {}

    @GetMapping("/vuelos/{destino}")
    public Mono<Vuelo> vuelo(@PathVariable String destino) {
        return Mono.just(new Vuelo(destino, "Iberia", 180)).delayElement(Duration.ofMillis(1000));
    }

    @GetMapping("/hoteles/{destino}")
    public Mono<Hotel> hotel(@PathVariable String destino) {
        return Mono.just(new Hotel(destino, "Hotel Centro", 4, 95)).delayElement(Duration.ofMillis(1500));
    }

    @GetMapping("/tiempo/{destino}")
    public Mono<Tiempo> tiempo(@PathVariable String destino) {
        if (ThreadLocalRandom.current().nextInt(3) == 0)               // 1 de cada 3 veces, error
            return Mono.error(new ResponseStatusException(HttpStatus.SERVICE_UNAVAILABLE, "caído"));
        long espera = ThreadLocalRandom.current().nextLong(200, 4000);  // a veces, muy lento
        return Mono.just(new Tiempo(destino, 24, "despejado")).delayElement(Duration.ofMillis(espera));
    }
}
```

Arráncalo y prueba los tres con `curl`.

### Paso 2 · Configurar el `WebClient` (proyecto `viajes`)

```properties
simulador.url=http://localhost:8081
```

```java
@Configuration
public class ClientesConfig {
    @Bean
    WebClient simulador(WebClient.Builder builder, @Value("${simulador.url}") String url) {
        return builder.baseUrl(url).build();
    }
}
```

### Paso 3 · Los tipos y las tres llamadas

```java
public record Vuelo(String destino, String compania, int precio) {}
public record Hotel(String destino, String nombre, int estrellas, int precioNoche) {}
public record Tiempo(String destino, int grados, String cielo) {
    static Tiempo desconocido(String d) { return new Tiempo(d, 0, "sin datos"); }
}
public record Viaje(Vuelo vuelo, Hotel hotel, Tiempo tiempo, long milisegundos) {}
```

```java
@Service
public class ViajeService {

    private final WebClient cliente;
    public ViajeService(WebClient cliente) { this.cliente = cliente; }

    Mono<Vuelo> vuelo(String d)   { return cliente.get().uri("/vuelos/{d}", d).retrieve().bodyToMono(Vuelo.class); }
    Mono<Hotel> hotel(String d)   { return cliente.get().uri("/hoteles/{d}", d).retrieve().bodyToMono(Hotel.class); }
    Mono<Tiempo> tiempo(String d) { return cliente.get().uri("/tiempo/{d}", d).retrieve().bodyToMono(Tiempo.class); }
```

### Paso 4 · En secuencia y en paralelo

Sigue en `ViajeService`:

```java
    /** Uno detrás de otro: ~2,5 s + lo que tarde el tiempo. */
    public Mono<Viaje> secuencial(String d) {
        long ini = System.currentTimeMillis();
        return vuelo(d).flatMap(v ->
               hotel(d).flatMap(h ->
               tiempo(d).map(t -> new Viaje(v, h, t, System.currentTimeMillis() - ini))));
    }

    /** Los tres a la vez: lo que tarde el más lento. */
    public Mono<Viaje> paralelo(String d) {
        long ini = System.currentTimeMillis();
        return Mono.zip(vuelo(d), hotel(d), tiempo(d))
                   .map(t -> new Viaje(t.getT1(), t.getT2(), t.getT3(), System.currentTimeMillis() - ini));
    }
}
```

Y el controlador:

```java
@RestController
@RequestMapping("/api/viajes")
public class ViajeController {
    private final ViajeService service;
    public ViajeController(ViajeService service) { this.service = service; }

    @GetMapping("/{destino}/secuencial") public Mono<Viaje> secuencial(@PathVariable String destino) { return service.secuencial(destino); }
    @GetMapping("/{destino}")            public Mono<Viaje> paralelo(@PathVariable String destino)   { return service.paralelo(destino); }
}
```

**Comprueba:** llama varias veces a cada uno y anota el campo `milisegundos`. También verás que, cuando el tiempo falla, **falla todo** (`500`).

| Llamada | Tiempo medido 1 | 2 | 3 |
|---|:-:|:-:|:-:|
| `/Roma/secuencial` | | | |
| `/Roma` (paralelo) | | | |

### Paso 5 · Protegerse del servicio que falla o tarda

El tiempo no es imprescindible: si falla o tarda más de **1,5 s**, el viaje se devuelve igual, con «sin datos». Cambia `tiempo`:

```java
    Mono<Tiempo> tiempo(String d) {
        return cliente.get().uri("/tiempo/{d}", d).retrieve().bodyToMono(Tiempo.class)
                .timeout(Duration.ofMillis(1500))                                   // si tarda, error
                .retryWhen(Retry.backoff(2, Duration.ofMillis(100))                 // reintenta 2 veces
                        .filter(e -> e instanceof WebClientResponseException.ServiceUnavailable))
                .onErrorResume(e -> Mono.just(Tiempo.desconocido(d)));              // plan B
    }
```

```mermaid
flowchart LR
    A[llamada] --> B{¿responde en 1,5 s?}
    B -- sí --> OK[Tiempo real]
    B -- no --> PB[Tiempo «sin datos»]
    A --> C{¿503?}
    C -- sí --> R[reintento ×2] --> B
```

**Comprueba:** llama 10 veces a `/api/viajes/Roma`. Siempre responde `200`, nunca tarda mucho más de 1,5 s y, a veces, el tiempo dice «sin datos».

### Paso 6 · Un test sin el simulador

Para probar `ViajeService` sin arrancar el simulador, se usa un servidor HTTP falso: añade `com.squareup.okhttp3:mockwebserver` (versión `4.12.0`) con `<scope>test</scope>`.

```java
class ViajeServiceTest {

    MockWebServer falso;
    ViajeService service;

    @BeforeEach
    void inicio() throws IOException {
        falso = new MockWebServer();
        falso.start();
        service = new ViajeService(WebClient.create(falso.url("/").toString()));
    }

    @AfterEach
    void fin() throws IOException { falso.shutdown(); }

    @Test
    void siElTiempoFallaElViajeLlegaIgual() {
        falso.setDispatcher(new Dispatcher() {
            @Override public MockResponse dispatch(RecordedRequest r) {
                String p = r.getPath();
                if (p.startsWith("/vuelos")) return json("{\"destino\":\"Roma\",\"compania\":\"X\",\"precio\":100}");
                if (p.startsWith("/hoteles")) return json("{\"destino\":\"Roma\",\"nombre\":\"H\",\"estrellas\":3,\"precioNoche\":60}");
                return new MockResponse().setResponseCode(503);
            }
        });

        StepVerifier.create(service.paralelo("Roma"))
                .expectNextMatches(v -> v.tiempo().cielo().equals("sin datos") && v.vuelo().precio() == 100)
                .verifyComplete();
    }

    static MockResponse json(String cuerpo) {
        return new MockResponse().setHeader("Content-Type", "application/json").setBody(cuerpo);
    }
}
```

!!! success "Comprobaciones del F4"
    - [ ] La tabla del paso 4 muestra que el paralelo tarda lo del más lento.
    - [ ] Con el paso 5, el viaje responde siempre, aunque el tiempo falle o tarde.
    - [ ] El test pasa sin el simulador arrancado.
    - [ ] No hay ningún `block()` en `viajes`.

---

## FP1 · Cotizaciones en directo

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el F3.

Una aplicación de bolsa muestra precios que cambian cada segundo.

**Requisitos**

1. Un generador simula **5 valores** (por ejemplo `ITX`, `SAN`, `BBVA`, `IBE`, `TEF`) cuyo precio cambia cada segundo un ±1 % aleatorio.
2. **Un solo generador para todos los clientes**: si hay diez navegadores conectados, los precios se calculan **una vez** por segundo, no diez. Cuando no queda nadie conectado, el generador se para.
3. `GET /api/cotizaciones/stream` (SSE) con todos los valores, y `GET /api/cotizaciones/{simbolo}/stream` con uno solo.
4. Cada cotización se guarda en una tabla `historico` con **R2DBC**, sin bloquear el *stream*.
5. `GET /api/cotizaciones/{simbolo}/historico?desde=…` devuelve las cotizaciones guardadas desde esa hora; `404` si el símbolo no existe.
6. Una página con una tabla que cambia de color cuando un precio sube o baja.
7. Tests: el filtro por símbolo con `WebTestClient` + `StepVerifier`, y el repositorio con `@DataR2dbcTest`.

**Criterios de aceptación**

- [ ] Dos navegadores ven **los mismos** precios en el mismo segundo.
- [ ] Con todos los clientes cerrados, el log muestra que el generador se detiene.
- [ ] El histórico devuelve lo guardado mientras había clientes conectados.

??? tip "Pistas"
    - Un solo flujo compartido: `Flux.interval(...).map(...).share()` (o `publish().refCount()`).
    - Para guardar sin cortar el *stream*: `.flatMap(c -> repo.save(c).thenReturn(c))` o un `doOnNext` que se suscribe al guardado.

---

## FP2 · Agregador de viajes

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el F4.

Una agencia quiere un único endpoint que compare ofertas de varios proveedores.

**Requisitos**

1. Reutiliza el `simulador` del F4 y añádele **tres proveedores de vuelos** (`/proveedores/{p}/vuelos/{destino}`) con retrasos distintos (0,5 s, 1 s y 3 s). Uno de ellos falla el 30 % de las veces.
2. El agregador se escribe en **estilo funcional** (`RouterFunction` + *handler*), no con `@RestController`.
3. `GET /api/ofertas/{destino}` consulta los tres proveedores **en paralelo** y devuelve los vuelos ordenados por precio. Un proveedor que tarde más de 2 s o falle se ignora, y la respuesta indica **qué proveedores han respondido**.
4. `GET /api/ofertas/{destino}/mejor` devuelve **la primera** oferta que llegue por debajo de un precio máximo (`?max=`), sin esperar a los demás; `404` si ninguna lo cumple.
5. `GET /api/ofertas/{destino}/stream` (SSE) va enviando cada oferta **según llega**.
6. El tiempo total de `/api/ofertas/{destino}` nunca pasa de ~2,2 s.
7. Tests con `MockWebServer`: un proveedor caído, un proveedor lento y el caso de `/mejor` sin resultados.

**Criterios de aceptación**

- [ ] Con un proveedor caído, la respuesta llega con los otros dos y lo indica.
- [ ] `/mejor` responde antes de que lleguen los proveedores lentos.
- [ ] El SSE muestra las ofertas en el orden en que llegan.

??? tip "Pistas"
    - `Flux.merge(p1, p2, p3)` emite según llega; `collectSortedList(...)` las ordena al final.
    - Para `/mejor`: `Flux.merge(...).filter(...).next()`.
    - Cada proveedor con su `.timeout(...)` y `.onErrorResume(e -> Flux.empty())`.
