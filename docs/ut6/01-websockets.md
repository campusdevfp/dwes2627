# 1. WebSockets con Spring Boot

!!! abstract "En esta página"
    Qué problema resuelve un WebSocket, cómo se abre la conexión, las dos formas de usarlo en Spring Boot (**WebSocket directo** y **STOMP**) y cómo se avisa a los clientes cuando algo cambia en el servidor. Los [laboratorios](03-laboratorios-websockets.md) lo llevan a código paso a paso.

---

## 1.1 El problema: HTTP solo habla cuando le preguntan

En HTTP **el cliente pregunta y el servidor responde**. El servidor nunca puede empezar una conversación. Eso sirve para casi todo, pero no para lo que pasa *en tiempo real*: un chat, un marcador deportivo, el aviso de «tu pedido ha salido».

Antes de los WebSockets se resolvía con trucos:

```mermaid
sequenceDiagram
    autonumber
    participant C as Cliente
    participant S as Servidor
    Note over C,S: Polling: preguntar cada pocos segundos
    C->>S: GET /mensajes
    S-->>C: 200 [] (nada nuevo)
    C->>S: GET /mensajes
    S-->>C: 200 [] (nada nuevo)
    C->>S: GET /mensajes
    S-->>C: 200 [mensaje]
    Note over C,S: WebSocket: una conexión abierta, habla quien quiera
    C->>S: GET /ws (Upgrade: websocket)
    S-->>C: 101 Switching Protocols
    S-)C: mensaje
    C-)S: mensaje
    S-)C: mensaje
```

| Técnica | Cómo funciona | Quién puede hablar | Coste | Cuándo usarla |
|---|---|---|---|---|
| **Polling** | El cliente repite la petición cada *N* segundos | Solo el cliente | Muchas peticiones vacías | Datos que cambian poco |
| **Long polling** | El servidor retiene la respuesta hasta que hay algo | Solo el cliente | Una petición abierta por cliente | Compatibilidad con sistemas antiguos |
| **SSE** (*Server-Sent Events*) | Una respuesta HTTP que no se cierra y va enviando eventos | **Solo el servidor** | Bajo | Notificaciones, *feeds*, progreso |
| **WebSocket** | Una conexión TCP abierta en **los dos sentidos** | **Los dos** | Bajo | Chat, juegos, colaboración, paneles en vivo |

!!! tip "La regla para elegir"
    Si **solo el servidor** necesita enviar, basta con **SSE**. Si **los dos** envían en cualquier momento, **WebSocket**.

---

## 1.2 Cómo se abre la conexión: el `101`

Un WebSocket **empieza siendo una petición HTTP normal** que pide cambiar de protocolo. Si el servidor acepta, responde **`101 Switching Protocols`** y, a partir de ahí, por esa misma conexión TCP ya no viaja HTTP: viajan **tramas** (*frames*) WebSocket.

```mermaid
sequenceDiagram
    participant C as Navegador
    participant S as Spring Boot
    C->>S: GET /ws/chat HTTP/1.1<br/>Upgrade: websocket<br/>Connection: Upgrade<br/>Sec-WebSocket-Key: dGhl...
    S-->>C: HTTP/1.1 101 Switching Protocols<br/>Upgrade: websocket<br/>Sec-WebSocket-Accept: s3pP...
    Note over C,S: La conexión sigue abierta. Ya no es HTTP.
    C-)S: trama de texto: "hola"
    S-)C: trama de texto: "hola a todos"
    C-)S: trama de cierre
```

| Cabecera | Quién la envía | Para qué |
|---|---|---|
| `Upgrade: websocket` | Cliente y servidor | Pide (y confirma) el cambio de protocolo |
| `Connection: Upgrade` | Cliente y servidor | Indica que la conexión se va a reutilizar para otro protocolo |
| `Sec-WebSocket-Key` | Cliente | Un valor aleatorio |
| `Sec-WebSocket-Accept` | Servidor | La clave transformada: demuestra que el servidor entiende WebSocket |
| `Sec-WebSocket-Protocol` | Opcional | Subprotocolo acordado, por ejemplo `v12.stomp` |

Las URL usan **`ws://`** (sin cifrar) o **`wss://`** (con TLS, el equivalente a `https://`).

!!! note "Míralo en el navegador"
    Herramientas de desarrollo → **Red** → filtro **WS**. Verás la petición con su `101` y, en la pestaña **Mensajes**, cada trama que entra y sale.

---

## 1.3 Dos formas de usar WebSockets en Spring Boot

Spring ofrece dos niveles. Los dos usan la dependencia **`spring-boot-starter-websocket`**.

```mermaid
flowchart TB
    subgraph A["Nivel 1 · WebSocket directo"]
        direction LR
        C1[Cliente] -- texto libre --> H[WebSocketHandler<br/>tu clase]
        H -- texto libre --> C1
    end
    subgraph B["Nivel 2 · STOMP sobre WebSocket"]
        direction LR
        C2[Cliente STOMP] -- "SEND /app/chat" --> M["@MessageMapping<br/>tu controlador"]
        M --> BR[(Broker<br/>/topic, /queue)]
        BR -- "MESSAGE /topic/sala" --> C2
    end
```

| | **WebSocket directo** | **STOMP sobre WebSocket** |
|---|---|---|
| Qué escribes | Una clase que extiende `TextWebSocketHandler` | Un `@Controller` con `@MessageMapping` |
| Formato del mensaje | El que tú decidas (texto, JSON…) | Tramas STOMP: comando, cabeceras y cuerpo |
| Destinos y salas | Los gestionas tú, a mano | El *broker* los gestiona: `/topic/...`, `/queue/...` |
| Enviar desde cualquier clase | Guardas las sesiones y recorres la lista | `SimpMessagingTemplate.convertAndSend(destino, objeto)` |
| Conversión JSON | Manual (`ObjectMapper`) | Automática |
| Cuándo | Algo sencillo: eco, avisos, un solo canal | Varias salas, suscripciones, mensajes a un usuario |

### Nivel 1 · WebSocket directo

Tres piezas: el **handler**, que recibe los eventos de la conexión; el **registro de sesiones**, y la **configuración**, que lo publica en una URL.

```java
@Component
public class ChatHandler extends TextWebSocketHandler {

    private final Set<WebSocketSession> sesiones = ConcurrentHashMap.newKeySet();

    @Override
    public void afterConnectionEstablished(WebSocketSession session) {
        sesiones.add(session);
    }

    @Override
    protected void handleTextMessage(WebSocketSession session, TextMessage message) throws IOException {
        for (WebSocketSession s : sesiones) {
            if (s.isOpen()) s.sendMessage(message);          // reenvía a todos
        }
    }

    @Override
    public void afterConnectionClosed(WebSocketSession session, CloseStatus status) {
        sesiones.remove(session);
    }
}
```

```java
@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    private final ChatHandler chatHandler;

    public WebSocketConfig(ChatHandler chatHandler) { this.chatHandler = chatHandler; }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(chatHandler, "/ws/chat").setAllowedOrigins("*");
    }
}
```

El ciclo de vida de una sesión:

```mermaid
stateDiagram-v2
    [*] --> Abierta: afterConnectionEstablished
    Abierta --> Abierta: handleTextMessage
    Abierta --> Error: handleTransportError
    Error --> Cerrada
    Abierta --> Cerrada: afterConnectionClosed
    Cerrada --> [*]
```

!!! danger "Varias conexiones a la vez: concurrencia"
    Cada cliente conectado es un hilo distinto entrando en el **mismo** `handler`. Dos consecuencias:

    1. **La colección de sesiones tiene que ser concurrente**: `ConcurrentHashMap.newKeySet()` o `CopyOnWriteArraySet`. Con un `HashSet` normal, tarde o temprano salta `ConcurrentModificationException`.
    2. **`session.sendMessage()` no admite dos envíos a la vez sobre la misma sesión.** Si varios hilos pueden escribir en la misma sesión, envuélvela: `new ConcurrentWebSocketSessionDecorator(session, 5000, 64 * 1024)`.

### Nivel 2 · STOMP

**STOMP** (*Simple Text Oriented Messaging Protocol*) es un protocolo de mensajería muy simple que viaja **dentro** del WebSocket. Añade lo que el WebSocket directo no tiene: **destinos**, **suscripciones** y un **broker** que reparte los mensajes.

```mermaid
sequenceDiagram
    participant A as Cliente A
    participant S as Spring (broker simple)
    participant B as Cliente B
    A->>S: CONNECT
    B->>S: CONNECT
    B->>S: SUBSCRIBE /topic/sala.1
    A->>S: SEND /app/sala.1 {"texto":"hola"}
    Note over S: @MessageMapping("/sala.{id}")<br/>@SendTo("/topic/sala.{id}")
    S-->>B: MESSAGE /topic/sala.1 {"autor":"A","texto":"hola"}
```

| Prefijo | Quién lo usa | Significado |
|---|---|---|
| `/app/...` | El cliente al **enviar** | Va a un método `@MessageMapping` de tu controlador |
| `/topic/...` | El cliente al **suscribirse** | Difusión: le llega a **todos** los suscritos |
| `/queue/...` | El cliente al **suscribirse** | Mensajes punto a punto (por convenio) |
| `/user/...` | El servidor al enviar a **un usuario** | `convertAndSendToUser(usuario, "/queue/avisos", …)` |

```java
@Configuration
@EnableWebSocketMessageBroker
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOriginPatterns("*");   // donde se conecta el cliente
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");            // SEND del cliente
        registry.enableSimpleBroker("/topic", "/queue");               // broker en memoria
    }
}
```

```java
@Controller
public class SalaController {

    @MessageMapping("/sala.{id}")          // el cliente envía a /app/sala.{id}
    @SendTo("/topic/sala.{id}")            // la respuesta va a los suscritos
    public Mensaje enviar(@DestinationVariable String id, Mensaje entrada) {
        return new Mensaje(entrada.autor(), entrada.texto(), Instant.now());
    }
}
```

`Mensaje` es un `record`: Spring lo convierte a JSON y desde JSON solo.

---

## 1.4 Avisar a los clientes cuando algo cambia en el servidor

El caso más útil en una API: **una petición REST cambia un dato y todos los clientes conectados se enteran al momento**. Hay una trampa de diseño: si el servicio llama directamente al WebSocket, el servicio queda **atado a un transporte**. La solución es publicar un **evento**.

```mermaid
flowchart LR
    REST["POST /api/v1/pedidos"] --> SVC["PedidoService<br/>save() + publishEvent()"]
    SVC --> DB[(Base de datos)]
    SVC -. "PedidoCreado (evento)" .-> L["Notificador<br/>@TransactionalEventListener<br/>AFTER_COMMIT"]
    L --> T["SimpMessagingTemplate"]
    T --> C1[Cliente 1]
    T --> C2[Cliente 2]
```

```java
@Service
public class PedidoService {
    private final PedidoRepository repo;
    private final ApplicationEventPublisher eventos;
    // constructor...

    @Transactional
    public PedidoResponse crear(PedidoRequest req) {
        Pedido p = repo.save(new Pedido(req.cliente(), req.total()));
        eventos.publishEvent(new PedidoCreado(p.getId(), p.getCliente(), p.getTotal()));
        return PedidoResponse.of(p);
    }
}
```

```java
@Component
public class NotificadorPedidos {
    private final SimpMessagingTemplate stomp;
    // constructor...

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void alCrear(PedidoCreado e) {
        stomp.convertAndSend("/topic/pedidos", e);
    }
}
```

!!! tip "¿Por qué `AFTER_COMMIT`?"
    Si se avisara **antes** de confirmar la transacción y luego fallara, los clientes recibirían un pedido **que no existe**. Con `AFTER_COMMIT`, el aviso solo sale si el dato ya está guardado.

!!! success "El criterio de reutilización (RA7)"
    El servicio **no sabe** que existe un WebSocket: solo publica un evento. Mañana puedes cambiar WebSocket por SSE o por una suscripción GraphQL **sin tocar el servicio**. Eso es un servicio web reutilizable.

---

## 1.5 El cliente

### WebSocket directo, en JavaScript del navegador

```html
<script>
  const ws = new WebSocket("ws://localhost:8080/ws/chat");
  ws.onopen    = () => console.log("conectado");
  ws.onmessage = (e) => console.log("llega:", e.data);
  ws.onclose   = () => console.log("cerrado");
  function enviar(texto) { ws.send(texto); }
</script>
```

### STOMP, con la librería `@stomp/stompjs`

```html
<script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
<script>
  const cliente = new StompJs.Client({ brokerURL: "ws://localhost:8080/ws" });
  cliente.onConnect = () => {
    cliente.subscribe("/topic/sala.1", m => console.log(JSON.parse(m.body)));
    cliente.publish({ destination: "/app/sala.1", body: JSON.stringify({ autor: "Ana", texto: "hola" }) });
  };
  cliente.activate();
</script>
```

Una página HTML en `src/main/resources/static/` se sirve sola en `http://localhost:8080/`.

---

## 1.6 Cómo se prueba

| Herramienta | Para qué |
|---|---|
| **Navegador** (página en `static/`) | Ver los mensajes llegar; abrir dos pestañas para simular dos usuarios |
| **Postman** → *New* → *WebSocket* | Conectar a `ws://localhost:8080/ws/chat` y enviar texto a mano |
| **`websocat`** (consola) | `websocat ws://localhost:8080/ws/chat` |
| **Bruno** | Lanzar las peticiones **REST** que provocan avisos y ver cómo llegan a las páginas abiertas |
| **Herramientas de desarrollo** → *Red* → *WS* | Ver el `101` y cada trama que entra y sale |

---

## 1.7 Errores frecuentes

| Síntoma | Causa | Solución |
|---|---|---|
| `404` al conectar | La URL del cliente no coincide con la registrada | Comprueba `addHandler(..., "/ws/chat")` o `addEndpoint("/ws")` |
| `403` al conectar desde otra página | Origen no permitido | `setAllowedOrigins(...)` o `setAllowedOriginPatterns("*")` en desarrollo |
| `ConcurrentModificationException` | Colección de sesiones no concurrente | `ConcurrentHashMap.newKeySet()` |
| `IllegalStateException: TEXT_PARTIAL_WRITING` | Dos hilos escriben en la misma sesión | `ConcurrentWebSocketSessionDecorator` |
| Llegan mensajes de pedidos que no existen | Se avisa antes del *commit* | `@TransactionalEventListener(phase = AFTER_COMMIT)` |
| STOMP no entrega nada | El cliente envía a `/topic` en vez de a `/app`, o se suscribe a otro destino | `SEND /app/...` → `@MessageMapping`; suscribirse a `/topic/...` |

---

## Comprueba que lo has entendido

1. ¿Qué código de estado devuelve el servidor al aceptar un WebSocket y qué viaja después por esa conexión?
2. Un panel solo necesita recibir la temperatura cada segundo. ¿WebSocket o SSE? ¿Por qué?
3. ¿Qué diferencia hay entre enviar a `/app/sala.1` y suscribirse a `/topic/sala.1`?
4. ¿Por qué el servicio publica un evento en vez de llamar a `SimpMessagingTemplate`?
5. ¿Qué pasaría si el notificador escuchara con `@EventListener` normal y la transacción fallara después?

??? success "Respuestas"
    1. `101 Switching Protocols`. Después viajan tramas WebSocket, no HTTP.
    2. SSE: solo envía el servidor. WebSocket sería válido, pero innecesario.
    3. `/app/...` es el destino al que **envía** el cliente y lo atiende un `@MessageMapping`; `/topic/...` es donde se **suscribe** para recibir lo que reparte el broker.
    4. Para que el servicio no dependa del transporte: es reutilizable desde REST, WebSocket, GraphQL o cualquier otro cliente.
    5. Los clientes recibirían el aviso de un cambio que se ha deshecho (*rollback*).
