# 3. Laboratorios de WebSockets

!!! abstract "Cómo trabajar estos laboratorios"
    Cada laboratorio es un **proyecto nuevo**. Créalo en [start.spring.io](https://start.spring.io) con **Maven**, **Java 21**, **Spring Boot 3.5.x**, grupo `es.dwes` y las dependencias que indique. Sigue los pasos **en orden** y no pases al siguiente hasta que la comprobación del paso funcione.

    Antes de empezar, repasa la [teoría de WebSockets](01-websockets.md).

!!! info "Cómo se prueban"
    La parte de **tiempo real** se prueba con las páginas HTML de cada laboratorio, abiertas en **varias pestañas** y con las herramientas de desarrollo del navegador (**Red → WS**). Cada laboratorio tiene, además, unos endpoints **REST** que se prueban con **Bruno**: así ves cómo una petición HTTP normal acaba llegando a los clientes conectados por WebSocket.

| Lab | Nivel | Tiempo | Qué se practica |
|---|:-:|:-:|---|
| [W1 · Eco](#w1-eco) | :material-signal-cellular-1: Sencillo | 45 min | `TextWebSocketHandler`, registro, cliente en el navegador |
| [W2 · Chat con difusión](#w2-chat-con-difusion) | :material-signal-cellular-1: Sencillo | 1 h | Varias sesiones a la vez, difusión, JSON, concurrencia |
| [W3 · Chat por salas con STOMP](#w3-chat-por-salas-con-stomp) | :material-signal-cellular-2: Complicado | 1 h 30 | STOMP, `@MessageMapping`, destinos variables, historial |
| [W4 · Avisos en vivo de una API REST](#w4-avisos-en-vivo-de-una-api-rest) | :material-signal-cellular-2: Complicado | 2 h | Eventos, `AFTER_COMMIT`, `SimpMessagingTemplate`, panel en vivo |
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

**Comprueba:** arranca la aplicación. Con un cliente WebSocket (por ejemplo, Postman: *New → WebSocket*), conecta a `ws://localhost:8080/ws/eco` y envía `hola`. Tiene que aparecer `eco: hola`.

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

### Paso 5 · Un endpoint REST para ver el estado

Cuenta los clientes conectados y los mensajes recibidos. Como varios clientes escriben a la vez, usa contadores **atómicos** en el *handler*:

```java
private final AtomicInteger conectados = new AtomicInteger();
private final AtomicLong mensajes = new AtomicLong();

// afterConnectionEstablished → conectados.incrementAndGet();
// handleTextMessage          → mensajes.incrementAndGet();
// afterConnectionClosed      → conectados.decrementAndGet();

public int conectados() { return conectados.get(); }
public long mensajes()  { return mensajes.get(); }
```

```java
@RestController
public class EstadoController {

    private final EcoHandler eco;

    public EstadoController(EcoHandler eco) { this.eco = eco; }

    @GetMapping("/api/estado")
    public Map<String, Number> estado() {
        return Map.of("conectados", eco.conectados(), "mensajes", eco.mensajes());
    }
}
```

`EcoHandler` es un `@Component`: Spring inyecta **la misma instancia** en la configuración del WebSocket y en el controlador REST.

**Pruébalo con Bruno:** abre dos pestañas de la página, envía unos mensajes y lanza `GET {{baseUrl}}/api/estado`. Cierra una pestaña y repítelo.

!!! success "Comprobaciones del W1"
    - [ ] El cliente WebSocket y el navegador reciben `Conectado. Escribe algo.` al conectar.
    - [ ] Cada mensaje vuelve con `eco: `.
    - [ ] `/hora` devuelve la hora.
    - [ ] En **Red → WS** se ve el `101 Switching Protocols`.
    - [ ] `GET /api/estado` cuenta bien los conectados y los mensajes.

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

### Paso 7 · REST: quién está y avisos del sistema

Añade al *handler* un método que devuelva los nombres conectados (`nombres()`) y haz público `difundir(...)`. Después, un controlador REST que use el mismo *handler*:

```java
@RestController
@RequestMapping("/api/chat")
public class ChatRestController {

    private final ChatHandler chat;

    public ChatRestController(ChatHandler chat) { this.chat = chat; }

    @GetMapping("/conectados")
    public Map<String, Object> conectados() {
        List<String> nombres = chat.nombres();
        return Map.of("total", nombres.size(), "nombres", nombres);
    }

    @PostMapping("/aviso")
    public Map<String, Object> aviso(@RequestBody Map<String, String> cuerpo) throws IOException {
        String texto = cuerpo.get("texto");
        if (texto == null || texto.isBlank())
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "El texto es obligatorio");
        chat.difundir(MensajeChat.sistema(texto));
        return Map.of("texto", texto, "destinatarios", chat.nombres().size());
    }
}
```

**Pruébalo con Bruno**, con tres pestañas de chat abiertas:

| Petición | Qué tiene que pasar |
|---|---|
| `GET {{baseUrl}}/api/chat/conectados` | `total: 3` y los tres nombres |
| `POST {{baseUrl}}/api/chat/aviso` con `{"texto": "La clase acaba en 5 minutos"}` | Las tres pestañas ven el aviso en gris |
| `POST {{baseUrl}}/api/chat/aviso` con `{"texto": ""}` | `400` y nadie recibe nada |

!!! success "Comprobaciones del W2"
    - [ ] Tres pestañas a la vez se ven entre sí, con nombre y hora.
    - [ ] Al entrar y al salir llega un aviso con el número de conectados.
    - [ ] Los mensajes vacíos o demasiado largos no se difunden.
    - [ ] Si recargas una pestaña muchas veces seguidas no aparece ninguna excepción en la consola.
    - [ ] Un aviso enviado por REST llega a todas las pestañas.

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

### Paso 6 · REST: historial y anuncios

`SimpMessagingTemplate` permite enviar a un destino STOMP **desde cualquier clase**, por ejemplo desde un controlador REST:

```java
@RestController
@RequestMapping("/api/salas")
public class SalaRestController {

    private final HistorialService historial;
    private final SimpMessagingTemplate stomp;

    public SalaRestController(HistorialService historial, SimpMessagingTemplate stomp) {
        this.historial = historial;
        this.stomp = stomp;
    }

    @GetMapping("/{sala}/historial")
    public List<Mensaje> historial(@PathVariable String sala) { return historial.ultimos(sala); }

    @PostMapping("/{sala}/anuncio")
    public Mensaje anuncio(@PathVariable String sala, @RequestBody Map<String, String> cuerpo) {
        String texto = cuerpo.get("texto");
        if (texto == null || texto.isBlank())
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "El texto es obligatorio");
        Mensaje m = new Mensaje(sala, "sistema", texto, Instant.now());
        historial.guardar(m);
        stomp.convertAndSend("/topic/sala." + sala, m);
        return m;
    }
}
```

**Pruébalo con Bruno:** con pestañas en `java` y en `spring`, lanza `POST {{baseUrl}}/api/salas/java/anuncio` con `{"texto": "Hoy vemos STOMP"}`: solo lo ven las de `java`. Después, `GET {{baseUrl}}/api/salas/java/historial` devuelve el anuncio junto a los mensajes.

!!! success "Comprobaciones del W3"
    - [ ] Los mensajes de una sala no llegan a otra.
    - [ ] Al entrar en una sala aparecen sus últimos mensajes (como mucho 20).
    - [ ] Un mensaje vacío solo produce un error **en la pestaña que lo envió**.
    - [ ] En **Red → WS → Mensajes** se ven las tramas `CONNECT`, `SUBSCRIBE`, `SEND` y `MESSAGE`.
    - [ ] Un anuncio enviado por REST llega solo a su sala y queda en el historial.

---

## W4 · Avisos en vivo de una API REST

**Objetivo:** una API REST de pedidos donde **cada alta o cambio de estado se avisa al momento** a un panel, **sin que el servicio sepa nada del WebSocket**.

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
public class Pedido {
    @Id @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String cliente;
    private BigDecimal total;
    @Enumerated(EnumType.STRING)
    private Estado estado = Estado.RECIBIDO;

    protected Pedido() {}                                   // lo necesita JPA
    public Pedido(String cliente, BigDecimal total) { this.cliente = cliente; this.total = total; }

    // getters de todos los campos y setEstado(...)
}

public enum Estado { RECIBIDO, PREPARANDO, ENVIADO, ENTREGADO }

public interface PedidoRepository extends JpaRepository<Pedido, Long> {}

public record PedidoRequest(@NotBlank String cliente, @NotNull @Positive BigDecimal total) {}
public record PedidoResponse(Long id, String cliente, BigDecimal total, Estado estado) {
    static PedidoResponse of(Pedido p) { return new PedidoResponse(p.getId(), p.getCliente(), p.getTotal(), p.getEstado()); }
}
```

!!! tip "Getters con el IDE"
    En IntelliJ, *Alt+Insert → Getter* genera los getters de golpe.

### Paso 2 · Las excepciones y el evento

```java
@ResponseStatus(HttpStatus.NOT_FOUND)
public class PedidoNotFoundException extends RuntimeException {
    public PedidoNotFoundException(Long id) { super("No existe el pedido " + id); }
}

@ResponseStatus(HttpStatus.CONFLICT)
public class TransicionInvalidaException extends RuntimeException {
    public TransicionInvalidaException(Estado actual, Estado nuevo) {
        super("Un pedido " + actual + " no puede pasar a " + nuevo);
    }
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
            throw new TransicionInvalidaException(p.getEstado(), nuevo);
        p.setEstado(nuevo);
        eventos.publishEvent(PedidoEvento.cambiado(p));
        return PedidoResponse.of(p);
    }

    @Transactional(readOnly = true)
    public List<PedidoResponse> todos() { return repo.findAll().stream().map(PedidoResponse::of).toList(); }
}
```

!!! note "El servicio no sabe de HTTP"
    Lanza excepciones **suyas**; el código HTTP lo pone la anotación `@ResponseStatus` de cada excepción. Así el mismo servicio sirve para REST, para WebSocket o para cualquier otro cliente.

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

**Comprueba con Bruno:** `POST {{baseUrl}}/api/v1/pedidos` con `{"cliente": "Ana", "total": 25.5}` devuelve `201`, y `GET {{baseUrl}}/api/v1/pedidos` lo lista.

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

**Comprueba:** con el panel abierto, crea un pedido con Bruno: aparece en la tabla sin recargar.

### Paso 7 · Pruébalo con Bruno

Abre el panel en **dos pestañas** y lanza estas peticiones en orden, mirando el panel después de cada una:

| # | Petición | Respuesta | En el panel |
|:-:|---|:-:|---|
| 1 | `POST /api/v1/pedidos` · `{"cliente": "Ana", "total": 25.50}` | `201` | Aparece la fila de Ana |
| 2 | `POST /api/v1/pedidos` · `{"cliente": "Luis", "total": 99.90}` | `201` | Aparece la fila de Luis |
| 3 | `POST /api/v1/pedidos` · `{"cliente": "", "total": 0}` | `400` | **Nada** |
| 4 | `PATCH /api/v1/pedidos/1/estado?valor=PREPARANDO` | `200` | El pedido 1 cambia de estado |
| 5 | `PATCH /api/v1/pedidos/1/estado?valor=ENVIADO` | `200` | Cambia otra vez |
| 6 | `PATCH /api/v1/pedidos/1/estado?valor=RECIBIDO` | `409` | **Nada** |
| 7 | `PATCH /api/v1/pedidos/99/estado?valor=ENVIADO` | `404` | **Nada** |

Las peticiones 3, 6 y 7 fallan **dentro** de la transacción o antes de ella, así que el evento nunca llega a confirmarse y `AFTER_COMMIT` no avisa.

### Paso 8 · El criterio de reutilización

Abre `PedidoService` y revisa sus `import`: solo deben aparecer el repositorio, `ApplicationEventPublisher`, `@Service`, `@Transactional` y tus clases. **Ni** `SimpMessagingTemplate`, **ni** `WebSocket`, **ni** `ResponseEntity`, **ni** `HttpStatus`. Si mañana hay que avisar también por correo, se añade otro `@TransactionalEventListener` y el servicio no cambia.

!!! success "Comprobaciones del W4"
    - [ ] El panel se actualiza solo al crear y al cambiar de estado.
    - [ ] Las dos pestañas del panel se actualizan a la vez.
    - [ ] Una petición que falla (`400`, `404` o `409`) no produce aviso.
    - [ ] El servicio no menciona nada de WebSocket ni de HTTP.

---

## WP1 · Marcador en directo

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el W4. **Artefacto:** `marcador`. **Dependencias:** *Spring Web*, *WebSocket*, *Spring Data JPA*, *H2 Database*, *Validation*.

### El encargo

Un club deportivo tiene una pantalla en la cafetería con los partidos que se están jugando. Un empleado apunta los goles desde una aplicación (que para nosotros es **REST**) y la pantalla tiene que actualizarse **sola**, sin recargar. Además, el club quiere que cualquiera pueda abrir en el móvil la página de **un** partido y seguir solo ese.

El tiempo de los partidos está **simulado**: cada **5 segundos reales** pasa **1 minuto** de partido. Al llegar al **minuto 90**, el partido termina solo.

```mermaid
flowchart LR
    E["Empleado<br/>(Bruno)"] -- "POST /api/v1/partidos/{id}/goles" --> S[PartidoService]
    R["Reloj<br/>@Scheduled cada 5 s"] -- "avanzarMinuto()" --> S
    S -. "PartidoEvento" .-> N["Notificador<br/>AFTER_COMMIT"]
    N -- "/topic/partidos" --> P1["Pantalla de la cafetería"]
    N -- "/topic/partidos.{id}" --> P2["Móvil: un partido"]
```

### El modelo

**`Partido`** (entidad JPA):

| Campo | Tipo | Notas |
|---|---|---|
| `id` | `Long` | Generado |
| `local`, `visitante` | `String` | Obligatorios, no vacíos |
| `golesLocal`, `golesVisitante` | `int` | Empiezan en 0 |
| `minuto` | `int` | Empieza en 0 |
| `estado` | `EstadoPartido` | `EN_JUEGO` al crearlo; `FINALIZADO` al terminar |

Además: `enum Equipo { LOCAL, VISITANTE }`.

### La API REST

| Método y ruta | Cuerpo / parámetros | Respuesta | Errores |
|---|---|---|---|
| `GET /api/v1/partidos` | — | `200` con la lista | — |
| `GET /api/v1/partidos/{id}` | — | `200` con el partido | `404` si no existe |
| `POST /api/v1/partidos` | `{"local": "Real Madrid", "visitante": "Atlético"}` | `201` con el partido | `400` si falta un equipo |
| `POST /api/v1/partidos/{id}/goles?equipo=LOCAL` | `equipo` = `LOCAL` o `VISITANTE` | `200` con el partido | `404`; `409` si está finalizado |
| `POST /api/v1/partidos/{id}/finalizar` | — | `200` con el partido | `404`; `409` si ya estaba finalizado |

Ejemplo de respuesta:

```json
{ "id": 1, "local": "Real Madrid", "visitante": "Atlético",
  "golesLocal": 2, "golesVisitante": 1, "minuto": 37, "estado": "EN_JUEGO" }
```

### Los avisos por STOMP

Endpoint `/ws`; *broker* simple en `/topic`. Cada vez que **algo cambia** en un partido se envía un `PartidoEvento` con el tipo y el partido completo:

```json
{ "tipo": "GOL",
  "partido": { "id": 1, "local": "Real Madrid", "visitante": "Atlético",
               "golesLocal": 2, "golesVisitante": 1, "minuto": 37, "estado": "EN_JUEGO" } }
```

| Tipo | Cuándo |
|---|---|
| `CREADO` | Se crea un partido |
| `GOL` | Se marca un gol |
| `MINUTO` | El reloj avanza un minuto |
| `FINAL` | Se finaliza a mano o al llegar al minuto 90 |

| Destino | Quién se suscribe | Qué recibe |
|---|---|---|
| `/topic/partidos` | La pantalla de la cafetería | Los eventos de **todos** los partidos |
| `/topic/partidos.{id}` | La página de un partido | Solo los eventos de **ese** partido |

### Reglas

1. Los avisos se envían **solo después del *commit***: una petición que falla (`400`, `404`, `409`) no avisa a nadie.
2. El **servicio no conoce el WebSocket**: publica un evento y un notificador aparte lo envía por STOMP.
3. El reloj es un componente con `@Scheduled` que **llama al servicio**; no toca las entidades directamente.
4. Un partido finalizado no admite goles ni avanza de minuto.

### Las páginas

- **`index.html` (pantalla):** carga los partidos con `GET /api/v1/partidos`, se suscribe a `/topic/partidos` y mantiene una tabla con local, resultado, visitante, minuto y estado. Cuando llega un `GOL`, la fila se resalta un par de segundos. Al pulsar en una fila se abre la página del partido.
- **`partido.html?id=1` (móvil):** carga el partido por REST, se suscribe a `/topic/partidos.1` y muestra el resultado en grande, el minuto y una lista con los goles y el final.

### Pruébalo con Bruno

Prepara una colección con estas peticiones y lánzalas con la pantalla abierta en dos navegadores y `partido.html?id=1` en otro:

1. Crear dos partidos.
2. Gol del local y gol del visitante en el partido 1.
3. Consultar el partido 1.
4. Finalizar el partido 1.
5. Gol en el partido 1 → `409`.
6. Consultar el partido 99 → `404`.
7. Crear un partido sin equipos → `400`.

### Criterios de aceptación

- [ ] Dos pantallas abiertas ven el mismo marcador al mismo tiempo.
- [ ] `partido.html?id=1` solo recibe los avisos del partido 1.
- [ ] El minuto avanza solo y el partido termina en el 90.
- [ ] Marcar en un partido finalizado da `409` y no avisa.
- [ ] Las peticiones que fallan no producen avisos.
- [ ] `PartidoService` no importa nada de WebSocket ni de HTTP.

??? tip "Pistas (ábrelas solo si te atascas)"
    - `@EnableScheduling` en la clase de la aplicación y `@Scheduled(fixedRate = 5000)` en el reloj.
    - En el servicio: `repo.findByEstado(EstadoPartido.EN_JUEGO)` y, para cada uno, `avanzarMinuto()`; si llega a 90, `finalizar()`.
    - El notificador es el del W4 con otros destinos: `@TransactionalEventListener(phase = AFTER_COMMIT)` + `SimpMessagingTemplate`.

---

## WP2 · Votación en directo

:material-signal-cellular-3: **Propuesto · sin guía.** Mismo nivel que el W4. **Artefacto:** `votacion`. **Dependencias:** *Spring Web*, *WebSocket*, *Validation*. Los datos se guardan **en memoria** (sin base de datos).

### El encargo

Una profesora quiere hacer preguntas rápidas en clase. Ella crea la pregunta, la **abre**, los alumnos votan desde el móvil y el **proyector** muestra las barras de resultados moviéndose a la vez. Cuando la **cierra**, ya no se puede votar.

```mermaid
sequenceDiagram
    participant Prof as Profesora (Bruno)
    participant S as Servidor
    participant A as Alumno (móvil)
    participant P as Proyector
    Prof->>S: POST /api/v1/votaciones (pregunta y opciones)
    Prof->>S: POST /api/v1/votaciones/1/abrir
    S-->>A: /topic/votaciones.1 (abierta)
    S-->>P: /topic/votaciones.1 (abierta)
    A->>S: SEND /app/votaciones.1.votar {"opcion": "STOMP"}
    S-->>P: /topic/votaciones.1 (recuento nuevo)
    S-->>A: /topic/votaciones.1 (recuento nuevo)
    A->>S: SEND /app/votaciones.1.votar (otra vez)
    S-->>A: /user/queue/errores "Ya has votado"
```

### El modelo

Una **votación** tiene: `id`, `pregunta`, entre **2 y 6 opciones** (textos distintos), si está **abierta** o no (al crearla, **cerrada**) y el número de votos de cada opción.

Lo que se envía a los clientes es un **recuento**:

```json
{
  "id": 1,
  "pregunta": "¿Qué te ha resultado más difícil?",
  "abierta": true,
  "total": 5,
  "opciones": [
    { "opcion": "WebSockets", "votos": 1, "porcentaje": 20.0 },
    { "opcion": "STOMP",      "votos": 3, "porcentaje": 60.0 },
    { "opcion": "Eventos",    "votos": 1, "porcentaje": 20.0 },
    { "opcion": "GraphQL",    "votos": 0, "porcentaje": 0.0 }
  ]
}
```

Los porcentajes llevan **un decimal**; con 0 votos, todos son `0`.

### La API REST (la profesora)

| Método y ruta | Cuerpo | Respuesta | Errores |
|---|---|---|---|
| `POST /api/v1/votaciones` | `{"pregunta": "...", "opciones": ["A", "B", "C"]}` | `201` con el recuento | `400`: sin pregunta, menos de 2 o más de 6 opciones, opciones repetidas |
| `GET /api/v1/votaciones` | — | `200` con todos los recuentos | — |
| `GET /api/v1/votaciones/{id}` | — | `200` con el recuento | `404` |
| `POST /api/v1/votaciones/{id}/abrir` | — | `200` con el recuento | `404` |
| `POST /api/v1/votaciones/{id}/cerrar` | — | `200` con el recuento | `404` |

Abrir y cerrar **también se avisan** por `/topic/votaciones.{id}`, para que las páginas activen o desactiven los botones.

### Los destinos STOMP (los alumnos y el proyector)

Endpoint `/ws`; prefijo de aplicación `/app`; *broker* simple en `/topic` y `/queue`.

| Operación | Destino | Qué pasa |
|---|---|---|
| `SEND` | `/app/votaciones.{id}.votar` con `{"opcion": "STOMP"}` | Registra el voto y envía el recuento a `/topic/votaciones.{id}` |
| `SUBSCRIBE` | `/app/votaciones.{id}` | Devuelve **una vez**, solo a quien se suscribe, el recuento actual |
| `SUBSCRIBE` | `/topic/votaciones.{id}` | Recibe cada recuento nuevo (votos, abrir, cerrar) |
| `SUBSCRIBE` | `/user/queue/errores` | Recibe, solo él, los errores de sus votos |

### Reglas del voto

1. **Un voto por conexión STOMP.** Si la misma sesión vota otra vez, el voto no cuenta y esa sesión recibe `Ya has votado en esta votación`.
2. No se puede votar en una votación **cerrada** ni una opción que **no existe**: error solo para quien votó.
3. Votar en una votación que no existe: error solo para quien votó.
4. Un voto que no cuenta **no** cambia el recuento ni avisa al resto.
5. El recuento debe ser **exacto aunque voten muchos a la vez**: nada de `HashMap` ni `int` compartidos sin proteger.

### Las páginas

- **`alumno.html?id=1`:** muestra la pregunta y un botón por opción. Los botones están desactivados si la votación está cerrada. Al pulsar uno, envía el voto. Los errores se muestran en rojo.
- **`proyector.html?id=1`:** muestra la pregunta, el estado, el total y una barra por opción con votos y porcentaje. Si se abre tarde, aparece el recuento actual.

### Pruébalo

Con Bruno, crea la votación, ábrela, consulta su recuento y ciérrala; prueba también los tres errores de creación y una votación inexistente. Con el navegador: el proyector y **cinco** pestañas de alumno.

### Criterios de aceptación

- [ ] Con cinco pestañas votando, el proyector muestra el total correcto.
- [ ] Votar dos veces desde la misma pestaña solo cuenta una vez, y el error sale solo en esa pestaña.
- [ ] Votar en una votación cerrada da error solo al que vota.
- [ ] Al abrir o cerrar con Bruno, los botones se activan o desactivan sin recargar.
- [ ] Al abrir el proyector tarde, aparece el recuento actual.
- [ ] El controlador REST y el controlador STOMP usan el **mismo** servicio.

??? tip "Pistas (ábrelas solo si te atascas)"
    - El identificador de la sesión STOMP llega en una cabecera: `@Header("simpSessionId") String sesion`.
    - Para saber si una sesión ya votó, un `Set` concurrente (`ConcurrentHashMap.newKeySet()`): `add` devuelve `false` si ya estaba, y lo hace de forma **atómica**.
    - Los votos de cada opción, en `AtomicInteger`.
    - Los errores: una excepción propia, `@MessageExceptionHandler` y `@SendToUser("/queue/errores")`, como en el W3.
