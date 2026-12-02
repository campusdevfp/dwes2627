# 4. Laboratorios de WebSockets

!!! abstract "Cómo trabajar estos laboratorios"
    Cada laboratorio es un **proyecto nuevo**. Créalo en [start.spring.io](https://start.spring.io) con **Maven**, **Java 21**, **Spring Boot 3.5.x**, grupo `es.dwes` y las dependencias que indique. Sigue los pasos **en orden** y no pases al siguiente hasta que la comprobación del paso funcione.

    Antes de empezar, repasa la [teoría de WebSockets](01-websockets.md).

| Lab | Nivel | Tiempo | Qué se practica |
|---|:-:|:-:|---|
| [W1 · Eco](#w1-eco) | :material-signal-cellular-1: Sencillo | 45 min | `TextWebSocketHandler`, registro, cliente en el navegador |
| [W2 · Chat con difusión](#w2-chat-con-difusion) | :material-signal-cellular-1: Sencillo | 1 h | Varias sesiones a la vez, difusión, JSON, concurrencia |
| [W3 · Chat por salas con STOMP](#w3-chat-por-salas-con-stomp) | :material-signal-cellular-2: Complicado | 1 h 30 | STOMP, `@MessageMapping`, destinos variables, historial |
| [W4 · Avisos en vivo de una API REST](#w4-avisos-en-vivo-de-una-api-rest) | :material-signal-cellular-2: Complicado | 2 h | Eventos, `AFTER_COMMIT`, `SimpMessagingTemplate`, test de integración |
| [WP1 · Marcador en directo](#wp1-marcador-en-directo) | :material-signal-cellular-3: Propuesto | 2 h | Todo lo anterior, sin guía |
| [WP2 · Votación en directo](#wp2-votacion-en-directo) | :material-signal-cellular-3: Propuesto | 2 h | Todo lo anterior, sin guía |

---

## W1 · Eco

**Objetivo:** el WebSocket más pequeño posible. El cliente envía un texto y el servidor se lo devuelve.

**Dependencias:** *Spring Web*, *WebSocket*. **Artefacto:** `eco`.

```mermaid
sequenceDiagram
    participant N as Navegador
    participant H as EcoHandler
    N->>H: conectar ws://localhost:8080/ws/eco
    H-->>N: "Conectado. Escribe algo."
    N->>H: "hola"
    H-->>N: "eco: hola"
```

### Paso 1 · El *handler*

Crea `es.dwes.eco.EcoHandler`:

```java
package es.dwes.eco;

import org.springframework.stereotype.Component;
import org.springframework.web.socket.*;
import org.springframework.web.socket.handler.TextWebSocketHandler;

@Component
public class EcoHandler extends TextWebSocketHandler {

    @Override
    public void afterConnectionEstablished(WebSocketSession session) throws Exception {
        session.sendMessage(new TextMessage("Conectado. Escribe algo."));
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws Exception {
        String texto = message.getPayload();
        session.sendMessage(new TextMessage("eco: " + texto));
    }
}
```

`getPayload()` es el texto que ha llegado. `sendMessage` envía por **la misma** conexión.

### Paso 2 · Publicarlo en una URL

```java
package es.dwes.eco;

import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.config.annotation.*;

@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    private final EcoHandler eco;

    public WebSocketConfig(EcoHandler eco) { this.eco = eco; }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(eco, "/ws/eco").setAllowedOrigins("*");
    }
}
```

**Comprueba:** arranca la aplicación. En Postman, *New → WebSocket*, conecta a `ws://localhost:8080/ws/eco` y envía `hola`. Tiene que aparecer `eco: hola`.

### Paso 3 · Un cliente en el navegador

Crea `src/main/resources/static/index.html`:

```html
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Eco</title></head>
<body>
  <h1>Eco</h1>
  <input id="texto" placeholder="Escribe y pulsa Enviar">
  <button onclick="enviar()">Enviar</button>
  <ul id="log"></ul>
  <script>
    const log = (t) => { const li = document.createElement("li"); li.textContent = t; document.getElementById("log").append(li); };
    const ws = new WebSocket(`ws://${location.host}/ws/eco`);
    ws.onopen    = () => log("[abierto]");
    ws.onmessage = (e) => log("← " + e.data);
    ws.onclose   = () => log("[cerrado]");
    function enviar() {
      const t = document.getElementById("texto").value;
      ws.send(t); log("→ " + t);
    }
  </script>
</body>
</html>
```

**Comprueba:** abre `http://localhost:8080`, envía tres mensajes. Abre las herramientas de desarrollo → **Red → WS**: verás la petición con **`101`** y, en **Mensajes**, las tramas en los dos sentidos.

### Paso 4 · Un comando

Haz que, si el texto es `/hora`, el servidor responda con la hora en vez del eco:

```java
String respuesta = texto.equals("/hora")
        ? "son las " + java.time.LocalTime.now().withNano(0)
        : "eco: " + texto;
session.sendMessage(new TextMessage(respuesta));
```

!!! success "Comprobaciones del W1"
    - [ ] Postman y el navegador reciben `Conectado. Escribe algo.` al conectar.
    - [ ] Cada mensaje vuelve con `eco: `.
    - [ ] `/hora` devuelve la hora.
    - [ ] En **Red → WS** se ve el `101 Switching Protocols`.

---

## W2 · Chat con difusión

**Objetivo:** que **todos** los conectados reciban lo que escribe cualquiera, con su nombre.

**Dependencias:** *Spring Web*, *WebSocket*. **Artefacto:** `chat`.

```mermaid
flowchart LR
    A["Ana<br/>?nombre=Ana"] -- "hola" --> H["ChatHandler<br/>sesiones: {Ana, Luis, Eva}"]
    H -- "{autor: Ana, texto: hola}" --> A
    H -- "{autor: Ana, texto: hola}" --> L[Luis]
    H -- "{autor: Ana, texto: hola}" --> E[Eva]
```

### Paso 1 · El mensaje en JSON

```java
package es.dwes.chat;

import java.time.LocalTime;

public record MensajeChat(String tipo, String autor, String texto, String hora) {

    public static MensajeChat de(String autor, String texto) {
        return new MensajeChat("MENSAJE", autor, texto, LocalTime.now().withNano(0).toString());
    }

    public static MensajeChat sistema(String texto) {
        return new MensajeChat("SISTEMA", "sistema", texto, LocalTime.now().withNano(0).toString());
    }
}
```

### Paso 2 · Guardar las sesiones (concurrente)

```java
package es.dwes.chat;

import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.stereotype.Component;
import org.springframework.web.socket.*;
import org.springframework.web.socket.handler.ConcurrentWebSocketSessionDecorator;
import org.springframework.web.socket.handler.TextWebSocketHandler;
import org.springframework.web.util.UriComponentsBuilder;

import java.io.IOException;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

@Component
public class ChatHandler extends TextWebSocketHandler {

    private final Map<String, WebSocketSession> sesiones = new ConcurrentHashMap<>();   // id → sesión
    private final ObjectMapper json;

    public ChatHandler(ObjectMapper json) { this.json = json; }

    private String nombreDe(WebSocketSession s) {
        String n = UriComponentsBuilder.fromUri(s.getUri()).build().getQueryParams().getFirst("nombre");
        return (n == null || n.isBlank()) ? "anónimo" : n;
    }
```

!!! note "Por qué `ConcurrentHashMap` y el decorador"
    Cada cliente es un hilo entrando en el mismo `ChatHandler`: la colección tiene que ser concurrente. Y al difundir, varios hilos pueden escribir en **la misma** sesión a la vez: el decorador lo ordena.

### Paso 3 · Conectar, recibir y desconectar

Sigue dentro de `ChatHandler`:

```java
    @Override
    public void afterConnectionEstablished(WebSocketSession session) throws IOException {
        WebSocketSession segura = new ConcurrentWebSocketSessionDecorator(session, 5_000, 64 * 1024);
        segura.getAttributes().put("nombre", nombreDe(session));
        sesiones.put(session.getId(), segura);
        difundir(MensajeChat.sistema(nombreDe(session) + " se ha unido (" + sesiones.size() + " conectados)"));
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws IOException {
        String nombre = (String) sesiones.get(session.getId()).getAttributes().get("nombre");
        difundir(MensajeChat.de(nombre, message.getPayload()));
    }

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) throws IOException {
        WebSocketSession s = sesiones.remove(session.getId());
        if (s != null) difundir(MensajeChat.sistema(s.getAttributes().get("nombre") + " se ha ido"));
    }

    private void difundir(MensajeChat m) throws IOException {
        TextMessage trama = new TextMessage(json.writeValueAsString(m));
        for (WebSocketSession s : sesiones.values()) {
            if (s.isOpen()) s.sendMessage(trama);
        }
    }
}
```

### Paso 4 · Configuración

Igual que en el W1, registrando `ChatHandler` en **`/ws/chat`**.

### Paso 5 · La página

`static/index.html`: pide el nombre, conecta con `?nombre=` y pinta cada mensaje según su `tipo`.

```html
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Chat</title>
<style>.SISTEMA{color:#888;font-style:italic}</style></head>
<body>
  <h1>Chat</h1>
  <input id="texto" placeholder="Mensaje"> <button onclick="enviar()">Enviar</button>
  <ul id="log"></ul>
  <script>
    const nombre = prompt("¿Cómo te llamas?") || "anónimo";
    const ws = new WebSocket(`ws://${location.host}/ws/chat?nombre=${encodeURIComponent(nombre)}`);
    ws.onmessage = (e) => {
      const m = JSON.parse(e.data);
      const li = document.createElement("li");
      li.className = m.tipo;
      li.textContent = m.tipo === "SISTEMA" ? `${m.hora} · ${m.texto}` : `${m.hora} · ${m.autor}: ${m.texto}`;
      document.getElementById("log").append(li);
    };
    function enviar() { const i = document.getElementById("texto"); ws.send(i.value); i.value = ""; }
  </script>
</body>
</html>
```

**Comprueba:** abre **tres pestañas** con nombres distintos. Lo que escribe una llega a las tres; al cerrar una, las otras ven «X se ha ido».

### Paso 6 · Mensajes vacíos

Haz que un mensaje vacío o de más de 200 caracteres **no se difunda**, y que solo quien lo envió reciba un aviso de tipo `SISTEMA` explicando por qué.

!!! success "Comprobaciones del W2"
    - [ ] Tres pestañas a la vez se ven entre sí, con nombre y hora.
    - [ ] Al entrar y al salir llega un aviso con el número de conectados.
    - [ ] Los mensajes vacíos o demasiado largos no se difunden.
    - [ ] Si recargas una pestaña muchas veces seguidas no aparece ninguna excepción en la consola.

---

## W3 · Chat por salas con STOMP

**Objetivo:** varias **salas**, con el *broker* de Spring repartiendo los mensajes, y el **historial** de cada sala al entrar.

**Dependencias:** *Spring Web*, *WebSocket*. **Artefacto:** `salas`.

```mermaid
sequenceDiagram
    participant A as Ana (sala java)
    participant S as Spring
    participant B as Luis (sala java)
    participant C as Eva (sala spring)
    A->>S: SUBSCRIBE /topic/sala.java
    B->>S: SUBSCRIBE /topic/sala.java
    C->>S: SUBSCRIBE /topic/sala.spring
    A->>S: SUBSCRIBE /app/sala.java.historial
    S-->>A: [últimos 20 mensajes de java]
    A->>S: SEND /app/sala.java {"autor":"Ana","texto":"hola"}
    S-->>A: MESSAGE /topic/sala.java
    S-->>B: MESSAGE /topic/sala.java
    Note over C: Eva no recibe nada: está en otra sala
```

### Paso 1 · Configurar STOMP

```java
package es.dwes.salas;

import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.*;

@Configuration
@EnableWebSocketMessageBroker
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOriginPatterns("*");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");
        registry.enableSimpleBroker("/topic");
    }
}
```

### Paso 2 · El mensaje y el historial

```java
public record Entrada(String autor, String texto) {}

public record Mensaje(String sala, String autor, String texto, Instant hora) {}
```

```java
package es.dwes.salas;

import org.springframework.stereotype.Service;
import java.util.*;
import java.util.concurrent.*;

@Service
public class HistorialService {

    private static final int MAX = 20;
    private final Map<String, Deque<Mensaje>> porSala = new ConcurrentHashMap<>();

    public void guardar(Mensaje m) {
        Deque<Mensaje> cola = porSala.computeIfAbsent(m.sala(), k -> new ConcurrentLinkedDeque<>());
        cola.addLast(m);
        while (cola.size() > MAX) cola.pollFirst();
    }

    public List<Mensaje> ultimos(String sala) {
        return List.copyOf(porSala.getOrDefault(sala, new ConcurrentLinkedDeque<>()));
    }
}
```

### Paso 3 · El controlador STOMP

```java
package es.dwes.salas;

import org.springframework.messaging.handler.annotation.*;
import org.springframework.messaging.simp.annotation.SubscribeMapping;
import org.springframework.stereotype.Controller;
import java.time.Instant;
import java.util.List;

@Controller
public class SalaController {

    private final HistorialService historial;

    public SalaController(HistorialService historial) { this.historial = historial; }

    @MessageMapping("/sala.{sala}")                 // el cliente envía a /app/sala.{sala}
    @SendTo("/topic/sala.{sala}")                   // y se difunde a los suscritos de esa sala
    public Mensaje enviar(@DestinationVariable String sala, Entrada entrada) {
        if (entrada.texto() == null || entrada.texto().isBlank())
            throw new IllegalArgumentException("Mensaje vacío");
        Mensaje m = new Mensaje(sala, entrada.autor(), entrada.texto().strip(), Instant.now());
        historial.guardar(m);
        return m;
    }

    @SubscribeMapping("/sala.{sala}.historial")      // respuesta directa SOLO a quien se suscribe
    public List<Mensaje> historial(@DestinationVariable String sala) {
        return historial.ultimos(sala);
    }
}
```

| Anotación | Quién recibe la respuesta |
|---|---|
| `@MessageMapping` + `@SendTo("/topic/…")` | **Todos** los suscritos al destino |
| `@SubscribeMapping` | **Solo** el cliente que se acaba de suscribir (una vez) |

!!! note "Los `Instant` en JSON"
    Spring Boot ya registra el soporte de fechas de Jackson: `hora` sale como `"2026-12-02T10:31:00Z"`.

### Paso 4 · La página con `stompjs`

```html
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Salas</title>
<script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script></head>
<body>
  <h1>Salas</h1>
  Sala: <select id="sala"><option>java</option><option>spring</option><option>general</option></select>
  <button onclick="entrar()">Entrar</button>
  <input id="texto" placeholder="Mensaje"> <button onclick="enviar()">Enviar</button>
  <ul id="log"></ul>
  <script>
    const autor = prompt("¿Nombre?") || "anónimo";
    const log = (t) => { const li = document.createElement("li"); li.textContent = t; document.getElementById("log").append(li); };
    const cliente = new StompJs.Client({ brokerURL: `ws://${location.host}/ws` });
    let sala = null, suscripcion = null;

    cliente.onConnect = () => log("[conectado]");
    cliente.activate();

    function entrar() {
      if (suscripcion) suscripcion.unsubscribe();
      sala = document.getElementById("sala").value;
      document.getElementById("log").innerHTML = "";
      cliente.subscribe(`/app/sala.${sala}.historial`, (m) =>
        JSON.parse(m.body).forEach(x => log(`(historial) ${x.autor}: ${x.texto}`)));
      suscripcion = cliente.subscribe(`/topic/sala.${sala}`, (m) => {
        const x = JSON.parse(m.body);
        log(`${x.autor}: ${x.texto}`);
      });
    }

    function enviar() {
      const i = document.getElementById("texto");
      cliente.publish({ destination: `/app/sala.${sala}`, body: JSON.stringify({ autor, texto: i.value }) });
      i.value = "";
    }
  </script>
</body>
</html>
```

**Comprueba:** dos pestañas en `java` y una en `spring`. Los mensajes solo llegan a su sala. Cierra una pestaña de `java`, vuelve a abrirla y entra en `java`: aparece el historial.

### Paso 5 · Errores al cliente

Cuando `enviar` lanza la excepción del mensaje vacío, nadie se entera. Añade al controlador:

```java
@MessageExceptionHandler
@SendToUser("/queue/errores")                     // solo a quien envió
public String error(IllegalArgumentException e) { return e.getMessage(); }
```

Habilita `/queue` en el broker (`enableSimpleBroker("/topic", "/queue")`) y suscríbete en la página a `/user/queue/errores` para mostrar el error.

!!! success "Comprobaciones del W3"
    - [ ] Los mensajes de una sala no llegan a otra.
    - [ ] Al entrar en una sala aparecen sus últimos mensajes (como mucho 20).
    - [ ] Un mensaje vacío solo produce un error **en la pestaña que lo envió**.
    - [ ] En **Red → WS → Mensajes** se ven las tramas `CONNECT`, `SUBSCRIBE`, `SEND` y `MESSAGE`.

---

## W4 · Avisos en vivo de una API REST

**Objetivo:** una API REST de pedidos donde **cada alta o cambio de estado se avisa al momento** a un panel, **sin que el servicio sepa nada del WebSocket**. Con un test de integración que lo demuestra.

**Dependencias:** *Spring Web*, *WebSocket*, *Spring Data JPA*, *H2 Database*, *Validation*. **Artefacto:** `pedidos`.

```mermaid
flowchart LR
    P["POST /api/v1/pedidos<br/>PATCH /api/v1/pedidos/{id}/estado"] --> C[PedidoController]
    C --> S["PedidoService<br/>@Transactional"]
    S --> R[(H2)]
    S -. "publishEvent(PedidoEvento)" .-> N["NotificadorPedidos<br/>@TransactionalEventListener(AFTER_COMMIT)"]
    N -- "/topic/pedidos" --> Panel[Panel en el navegador]
```

### Paso 1 · Entidad, repositorio y DTO

```java
@Entity
@Getter @Setter @NoArgsConstructor           // o escribe los getters/setters
public class Pedido {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String cliente;
    private BigDecimal total;
    @Enumerated(EnumType.STRING)
    private Estado estado = Estado.RECIBIDO;

    public Pedido(String cliente, BigDecimal total) { this.cliente = cliente; this.total = total; }
}

public enum Estado { RECIBIDO, PREPARANDO, ENVIADO, ENTREGADO }

public interface PedidoRepository extends JpaRepository<Pedido, Long> {}

public record PedidoRequest(@NotBlank String cliente, @NotNull @Positive BigDecimal total) {}
public record PedidoResponse(Long id, String cliente, BigDecimal total, Estado estado) {
    static PedidoResponse of(Pedido p) { return new PedidoResponse(p.getId(), p.getCliente(), p.getTotal(), p.getEstado()); }
}
```

!!! note "Sin Lombok"
    Si no añadiste Lombok en start.spring.io, genera los getters, setters y el constructor vacío con el IDE (*Alt+Insert*).

### Paso 2 · Las excepciones y el evento

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class PedidoNotFoundException extends RuntimeException {
    public PedidoNotFoundException(Long id) { super("No existe el pedido " + id); }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class TransicionInvalidaException extends RuntimeException {
    public TransicionInvalidaException(Estado nuevo) { super("Un pedido no puede volver a " + nuevo); }
}
```


```java
public record PedidoEvento(String tipo, Long id, String cliente, BigDecimal total, Estado estado) {
    static PedidoEvento creado(Pedido p)  { return new PedidoEvento("CREADO", p.getId(), p.getCliente(), p.getTotal(), p.getEstado()); }
    static PedidoEvento cambiado(Pedido p){ return new PedidoEvento("ESTADO", p.getId(), p.getCliente(), p.getTotal(), p.getEstado()); }
}
```

### Paso 3 · El servicio publica, no notifica

```java
@Service
public class PedidoService {

    private final PedidoRepository repo;
    private final ApplicationEventPublisher eventos;

    public PedidoService(PedidoRepository repo, ApplicationEventPublisher eventos) {
        this.repo = repo;
        this.eventos = eventos;
    }

    @Transactional
    public PedidoResponse crear(PedidoRequest req) {
        Pedido p = repo.save(new Pedido(req.cliente(), req.total()));
        eventos.publishEvent(PedidoEvento.creado(p));
        return PedidoResponse.of(p);
    }

    @Transactional
    public PedidoResponse cambiarEstado(Long id, Estado nuevo) {
        Pedido p = repo.findById(id)
                .orElseThrow(() -> new PedidoNotFoundException(id));
        if (nuevo.ordinal() <= p.getEstado().ordinal())
            throw new TransicionInvalidaException(nuevo);
        p.setEstado(nuevo);
        eventos.publishEvent(PedidoEvento.cambiado(p));
        return PedidoResponse.of(p);
    }

    @Transactional(readOnly = true)
    public List<PedidoResponse> todos() { return repo.findAll().stream().map(PedidoResponse::of).toList(); }
}
```

!!! note "El servicio no sabe de HTTP"
    Lanza excepciones **suyas**; el código HTTP lo pone la anotación `@ResponseStatus` de cada excepción. Así el mismo servicio sirve para REST, WebSocket o un test.

### Paso 4 · El controlador REST

```java
@RestController
@RequestMapping("/api/v1/pedidos")
public class PedidoController {
    private final PedidoService service;
    public PedidoController(PedidoService service) { this.service = service; }

    @GetMapping
    public List<PedidoResponse> todos() { return service.todos(); }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public PedidoResponse crear(@Valid @RequestBody PedidoRequest req) { return service.crear(req); }

    @PatchMapping("/{id}/estado")
    public PedidoResponse estado(@PathVariable Long id, @RequestParam Estado valor) {
        return service.cambiarEstado(id, valor);
    }
}
```

**Comprueba:** `curl -i -X POST localhost:8080/api/v1/pedidos -H 'Content-Type: application/json' -d '{"cliente":"Ana","total":25.5}'` devuelve `201`.

### Paso 5 · STOMP y el notificador

`StompConfig` igual que en el W3 (endpoint `/ws`, prefijo `/app`, broker `/topic`). Y el notificador:

```java
@Component
public class NotificadorPedidos {

    private final SimpMessagingTemplate stomp;

    public NotificadorPedidos(SimpMessagingTemplate stomp) { this.stomp = stomp; }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void avisar(PedidoEvento e) {
        stomp.convertAndSend("/topic/pedidos", e);
        stomp.convertAndSend("/topic/pedidos." + e.id(), e);       // canal de un pedido concreto
    }
}
```

### Paso 6 · El panel

`static/index.html`: una tabla que se actualiza sola.

```html
<!doctype html>
<html lang="es">
<head><meta charset="utf-8"><title>Panel de pedidos</title>
<script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script></head>
<body>
  <h1>Pedidos en vivo</h1>
  <table border="1"><thead><tr><th>Id</th><th>Cliente</th><th>Total</th><th>Estado</th></tr></thead>
  <tbody id="filas"></tbody></table>
  <script>
    const pinta = (p) => {
      let tr = document.getElementById("p" + p.id);
      if (!tr) { tr = document.createElement("tr"); tr.id = "p" + p.id; document.getElementById("filas").append(tr); }
      tr.innerHTML = `<td>${p.id}</td><td>${p.cliente}</td><td>${p.total}</td><td>${p.estado}</td>`;
    };
    fetch("/api/v1/pedidos").then(r => r.json()).then(l => l.forEach(pinta));   // estado inicial por REST
    const c = new StompJs.Client({ brokerURL: `ws://${location.host}/ws` });
    c.onConnect = () => c.subscribe("/topic/pedidos", m => pinta(JSON.parse(m.body)));
    c.activate();
  </script>
</body>
</html>
```

**Comprueba:** con el panel abierto, crea pedidos y cambia estados con `curl` o Postman: la tabla se actualiza sin recargar. Prueba a cambiar un pedido a un estado anterior: `409` y **ningún aviso** en el panel.

### Paso 7 · El test de integración

```java
@SpringBootTest(webEnvironment = SpringBootTest.WebEnvironment.RANDOM_PORT)
class AvisosPedidosTest {

    @LocalServerPort int puerto;
    @Autowired TestRestTemplate rest;

    @Test
    void alCrearUnPedidoLlegaElAvisoPorWebSocket() throws Exception {
        WebSocketStompClient stomp = new WebSocketStompClient(new StandardWebSocketClient());
        MappingJackson2MessageConverter conversor = new MappingJackson2MessageConverter();
        conversor.getObjectMapper().findAndRegisterModules();
        stomp.setMessageConverter(conversor);

        BlockingQueue<PedidoEvento> recibidos = new LinkedBlockingQueue<>();
        StompSession sesion = stomp.connectAsync("ws://localhost:" + puerto + "/ws",
                new StompSessionHandlerAdapter() {}).get(5, TimeUnit.SECONDS);

        sesion.subscribe("/topic/pedidos", new StompFrameHandler() {
            @Override public Type getPayloadType(StompHeaders h) { return PedidoEvento.class; }
            @Override public void handleFrame(StompHeaders h, Object payload) { recibidos.add((PedidoEvento) payload); }
        });
        Thread.sleep(300);                                   // margen para que la suscripción llegue al broker

        rest.postForEntity("/api/v1/pedidos", new PedidoRequest("Ana", new BigDecimal("25.50")), String.class);

        PedidoEvento aviso = recibidos.poll(5, TimeUnit.SECONDS);
        assertThat(aviso).isNotNull();
        assertThat(aviso.tipo()).isEqualTo("CREADO");
        assertThat(aviso.cliente()).isEqualTo("Ana");
    }
}
```

Añade un segundo test: un `PATCH` que acaba en `409` **no** debe producir aviso (`recibidos.poll(1, SECONDS)` devuelve `null`).

### Paso 8 · El criterio de reutilización

```bash
grep -rn "Simp\|WebSocket\|stomp\|ResponseEntity\|HttpStatus" src/main/java/es/dwes/pedidos/PedidoService.java
```

Tiene que **no devolver nada**: el servicio solo conoce el repositorio y `ApplicationEventPublisher`.

!!! success "Comprobaciones del W4"
    - [ ] El panel se actualiza solo al crear y al cambiar de estado.
    - [ ] Un cambio que falla (`404` o `409`) no produce aviso.
    - [ ] El test de integración pasa.
    - [ ] El servicio no menciona nada de WebSocket.

---

## WP1 · Marcador en directo

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el W4.

Un club quiere mostrar en una pantalla el marcador de los partidos que se están jugando.

**Requisitos**

1. API REST `/api/v1/partidos`: crear un partido (`local`, `visitante`), listar, y `POST /{id}/goles` con el equipo que marca (`LOCAL` o `VISITANTE`). Un partido `FINALIZADO` no admite goles (`409`).
2. `POST /{id}/finalizar` cierra el partido.
3. Cada gol y cada final se avisa por STOMP en `/topic/partidos` y en `/topic/partidos.{id}`, **solo después del *commit***.
4. Un reloj: cada partido en juego emite su minuto (`/topic/partidos.{id}.minuto`) **cada 5 segundos**, que equivalen a un minuto de partido, con `@Scheduled`. Al llegar al minuto 90 se finaliza solo.
5. Una página «pantalla» con todos los partidos y otra «partido» que se suscribe a uno solo.
6. El servicio no conoce el WebSocket.
7. Un test de integración que comprueba que, al marcar un gol, llega el aviso con el marcador actualizado.

**Criterios de aceptación**

- [ ] Dos pantallas abiertas ven el mismo marcador al mismo tiempo.
- [ ] Marcar en un partido finalizado da `409` y no avisa.
- [ ] El minuto avanza solo y el partido termina en el 90.
- [ ] El test pasa.

??? tip "Pistas (ábrelas solo si te atascas)"
    - `@EnableScheduling` en la aplicación y un `@Scheduled(fixedRate = 5000)` que recorra los partidos en juego.
    - El minuto puede ser un campo del partido que el servicio incrementa.

---

## WP2 · Votación en directo

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el W4.

Una profesora lanza una pregunta en clase y los resultados se ven al momento en el proyector.

**Requisitos**

1. REST: crear una votación con su pregunta y sus opciones; abrirla y cerrarla.
2. Los alumnos votan por **STOMP** (`SEND /app/votaciones.{id}.votar` con la opción). **Un voto por conexión**: si la misma sesión vota dos veces, el segundo voto no cuenta y solo esa sesión recibe un error en `/user/queue/errores`.
3. No se puede votar en una votación cerrada ni una opción que no existe.
4. Tras cada voto válido, todos los suscritos a `/topic/votaciones.{id}` reciben el **recuento actualizado** (votos y porcentaje por opción).
5. Al suscribirse, cada cliente recibe el recuento actual con `@SubscribeMapping`.
6. Página «alumno» (votar) y página «proyector» (barras de resultados).
7. El recuento debe ser correcto aunque voten muchos a la vez.

**Criterios de aceptación**

- [ ] Con cinco pestañas votando, el proyector muestra el total correcto.
- [ ] Votar dos veces desde la misma pestaña solo cuenta una vez.
- [ ] Votar en una votación cerrada da error solo al que vota.
- [ ] Al abrir el proyector tarde, aparece el recuento actual.

??? tip "Pistas (ábrelas solo si te atascas)"
    - El identificador de la sesión STOMP está en la cabecera `simpSessionId` (`@Header("simpSessionId") String sesion`).
    - Para contar sin perder votos: `ConcurrentHashMap<String, AtomicInteger>` o `merge`.
