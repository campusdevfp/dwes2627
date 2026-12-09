# 3. Laboratorios de WebSockets

## Cómo se trabajan

Son **seis laboratorios**, cada uno un proyecto Spring Boot **pequeño y nuevo**. Se alternan: uno lo hace el profesor en clase, explicando cada paso, y el siguiente lo haces tú aplicando lo mismo a otro caso.

| Lab | Quién lo hace | Nivel | Qué se practica |
|---|---|:-:|---|
| [W1 · Eco](#w1-eco) | :material-presentation: El profesor, en clase | Sencillo | Un WebSocket directo: conectar, enviar y recibir |
| [W2 · Chat con difusión](#w2-chat-con-difusion) | :material-account: **Tú** | Sencillo | Guardar las sesiones, enviar a todos, mensajes en JSON |
| [W3 · Chat por salas con STOMP](#w3-chat-por-salas-con-stomp) | :material-presentation: El profesor, en clase | Medio | STOMP: destinos, `@MessageMapping`, `@SendTo`, historial |
| [W4 · Avisos en vivo de una API REST](#w4-avisos-en-vivo-de-una-api-rest) | :material-account: **Tú** | Medio | REST + JPA + eventos + `AFTER_COMMIT` · **H2 y PostgreSQL** |
| [W5 · Marcador en directo](#w5-marcador-en-directo) | :material-account: **Tú**, con menos ayuda | Medio | Lo del W4 + una tarea programada (`@Scheduled`) · **H2 y PostgreSQL** |
| [W6 · Votación en directo](#w6-votacion-en-directo) | :material-account: **Tú**, con menos ayuda | Medio | STOMP de ida y vuelta, un voto por conexión, errores solo a quien vota |

!!! abstract "Antes de empezar cada laboratorio"
    1. Crea el proyecto en [start.spring.io](https://start.spring.io): **Maven**, **Java 21**, **Spring Boot 3.5.x**, grupo `es.dwes`, el artefacto y las dependencias que indique el laboratorio.
    2. Ábrelo en IntelliJ y comprueba que arranca **vacío** (`Run` sobre la clase `...Application`).
    3. Sigue los pasos **en orden**. Cada paso termina con un **Comprueba**: no sigas hasta que funcione.

    Repasa antes la [teoría de WebSockets](01-websockets.md): aquí no se repite, se aplica.

!!! info "Cómo se prueban"
    - **El tiempo real**, con las páginas HTML de cada laboratorio, abiertas en **varias pestañas** (cada pestaña es un usuario distinto) y con las herramientas de desarrollo del navegador (**F12 → Red → WS**).
    - **Las peticiones REST** de cada laboratorio, con **Bruno**: así ves cómo una petición HTTP normal acaba llegando a las pestañas conectadas por WebSocket.
    - **Los errores de JavaScript**, en **F12 → Consola**. Si una página «no hace nada», mira ahí primero.

---

## El JavaScript que vas a usar

Las páginas de prueba son **HTML con un poco de JavaScript**, sin *frameworks*. Todo el JavaScript de los laboratorios sale de lo que hay en este apartado: si entiendes estas piezas, entiendes todas las páginas.

### Dónde va la página

Un fichero `src/main/resources/static/index.html` lo sirve Spring Boot solo en `http://localhost:8080/` (y `static/otra.html` en `http://localhost:8080/otra.html`). No hace falta ningún controlador.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>Mi página</title>
</head>
<body>
  <!-- 1. Lo que se ve: elementos con un id para poder encontrarlos desde JavaScript -->
  <input id="texto">
  <button id="enviar">Enviar</button>
  <ul id="mensajes"></ul>

  <!-- 2. El JavaScript, AL FINAL del body: así los elementos de arriba ya existen -->
  <script>
    // aquí va el código
  </script>
</body>
</html>
```

### Manejar la página (el DOM)

| Para… | Se escribe | Ejemplo |
|---|---|---|
| Encontrar un elemento por su `id` | `document.getElementById("id")` | `document.getElementById("texto")` |
| Leer o vaciar una caja de texto | `.value` | `caja.value` · `caja.value = ""` |
| Poner texto en un elemento | `.textContent = "..."` | `p.textContent = "Conectado"` |
| Crear un elemento nuevo | `document.createElement("li")` | crea un `<li>` vacío, todavía fuera de la página |
| Añadirlo dentro de otro | `padre.appendChild(hijo)` | `lista.appendChild(li)` |
| Vaciar un elemento | `.innerHTML = ""` | borra todo lo que tiene dentro |
| Hacer algo al pulsar un botón | `.onclick = function () { ... }` | `boton.onclick = function () { enviar(); }` |
| Desactivar un botón | `.disabled = true` | |

!!! warning "`textContent`, no `innerHTML`, para lo que escriben los usuarios"
    `textContent` pone el texto **tal cual**. `innerHTML` lo interpreta como HTML: si alguien escribe `<img src=x onerror=alert(1)>` en el chat, con `innerHTML` se ejecutaría en el navegador de todos. En los laboratorios `innerHTML` solo se usa con `""`, para vaciar.

Casi todas las páginas usan esta función para añadir una línea a una lista:

```js
function mostrar(texto, clase) {
  const li = document.createElement("li");   // un <li> nuevo
  li.textContent = texto;                     // con este texto
  li.className = clase;                       // y esta clase CSS ("" si ninguna)
  document.getElementById("mensajes").appendChild(li);   // al final de <ul id="mensajes">
}
```

### JSON: de texto a objeto y al revés

Por un WebSocket solo viaja **texto**. Cuando el servidor envía un objeto, lo envía como texto JSON.

```js
const mensaje = JSON.parse('{"autor":"Ana","texto":"hola"}');   // texto JSON → objeto
mensaje.autor;                                                   // "Ana"

const texto = JSON.stringify({ autor: "Ana", texto: "hola" });   // objeto → texto JSON
```

### El WebSocket del navegador (W1 y W2)

El navegador ya trae la clase `WebSocket`: no hace falta ninguna librería.

```js
const socket = new WebSocket("ws://" + location.host + "/ws/eco");   // abre la conexión

socket.onmessage = function (evento) {     // se ejecuta CADA VEZ que llega algo del servidor
  console.log(evento.data);                // evento.data es el texto recibido
};
socket.onclose = function () { ... };      // se ha cerrado la conexión

socket.send("hola");                       // envía un texto al servidor
```

`location.host` es `localhost:8080`, el servidor que ha servido la página. La URL empieza por **`ws://`**, no por `http://`.

### STOMP con la librería `stompjs` (W3 a W6)

Con STOMP los mensajes llevan un **destino**, como si fueran URLs. El navegador no sabe STOMP: se añade la librería **stompjs** en el `<head>`:

```html
<script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
```

```js
// 1. Crear el cliente. Todavía no se conecta.
const cliente = new StompJs.Client({ brokerURL: "ws://" + location.host + "/ws" });

// 2. Qué hacer EN CUANTO se conecte: suscribirse a los destinos que interesan.
cliente.onConnect = function () {
  cliente.subscribe("/topic/pedidos", function (mensaje) {   // cada vez que llegue algo a /topic/pedidos…
    const datos = JSON.parse(mensaje.body);                  // …el contenido está en mensaje.body
  });
};

// 3. Conectar.
cliente.activate();

// 4. Enviar a un destino (cuando ya está conectado).
cliente.publish({ destination: "/app/sala.java", body: JSON.stringify({ autor: "Ana", texto: "hola" }) });
```

| Para… | Se escribe |
|---|---|
| Recibir lo que se envía a un destino | `cliente.subscribe(destino, function (mensaje) { ... })` |
| Dejar de recibirlo | guarda lo que devuelve `subscribe` y llama a `.unsubscribe()` |
| Enviar | `cliente.publish({ destination: ..., body: ... })` |

!!! tip "Las suscripciones van dentro de `onConnect`"
    Si te suscribes o envías **antes** de que el cliente esté conectado, stompjs da un error en la consola. Por eso todo lo que se hace al empezar va dentro de `cliente.onConnect`.

### Pedir datos por REST: `fetch` (W4 a W6)

Las páginas que muestran datos guardados los piden por REST al abrirse y **después** se quedan escuchando por STOMP.

```js
cargarPedidos();                                      // se llama al abrir la página

async function cargarPedidos() {
  const respuesta = await fetch("/api/v1/pedidos");   // GET a la API; await = espera a que llegue
  const pedidos = await respuesta.json();             // el cuerpo, de JSON a objetos
  for (const p of pedidos) {                          // recorre la lista
    pintar(p);
  }
}
```

`async` marca la función que va a esperar; `await` espera a que termine la petición sin congelar la página. `respuesta.ok` es `false` si la API devuelve un error (`404`, `400`…).

### Leer un parámetro de la URL (W5 y W6)

Para que una misma página sirva para varios partidos o votaciones: `partido.html?id=3`.

```js
const id = new URLSearchParams(location.search).get("id") || "1";   // "3"; si no viene, "1"
```

---

## Bases de datos: H2 y PostgreSQL

Los laboratorios con base de datos (**W4** y **W5**) funcionan con las **dos**:

- **H2 en memoria**, por defecto. No hay que instalar nada; los datos se borran al parar la aplicación. Ideal para desarrollar.
- **PostgreSQL**, con un **perfil** de Spring llamado `postgres`. Los datos se guardan de verdad y siguen ahí al reiniciar.

Al crear el proyecto añade las dos dependencias: **H2 Database** y **PostgreSQL Driver**. El código Java es **el mismo** para las dos: solo cambia la configuración.

### La configuración

`application.properties` tiene la configuración por defecto (H2). Un fichero `application-postgres.properties` tiene lo que cambia con el perfil `postgres`; cuando el perfil está activo, Spring **suma** los dos ficheros y, en lo que se repite, gana el del perfil.

```properties
# ------------------------------------------------------------------
# Perfil "postgres": los datos se guardan en PostgreSQL en vez de en H2.
#   1. Arranca PostgreSQL:        docker compose up -d
#   2. Arranca la aplicación:     mvn spring-boot:run -Dspring-boot.run.profiles=postgres
#      (en IntelliJ: Run > Edit Configurations > Active profiles: postgres)
# Este fichero se SUMA a application.properties y gana en lo que repite.
# ------------------------------------------------------------------
spring.datasource.url=${DB_URL:jdbc:postgresql://localhost:5432/pedidos}
spring.datasource.username=${DB_USER:dwes}
spring.datasource.password=${DB_PASSWORD:dwes}

# En H2 (en memoria) Spring crea las tablas solo; en PostgreSQL hay que decirlo.
# update: crea las tablas si no existen y CONSERVA los datos entre arranques
spring.jpa.hibernate.ddl-auto=update

# La consola de H2 no tiene sentido con PostgreSQL
spring.h2.console.enabled=false
```

`${DB_USER:dwes}` significa «la variable de entorno `DB_USER` y, si no existe, `dwes`» (lo viste en la UT4). Así nadie tiene que tocar el fichero para usar otra contraseña.

| Propiedad | Por qué |
|---|---|
| `spring.jpa.hibernate.ddl-auto=update` | Con H2 en memoria Spring crea las tablas solo. Con PostgreSQL hay que pedirlo. `update` crea las que falten y **conserva los datos**; `create` las borra y las crea en cada arranque |
| `spring.sql.init.mode=always` | Solo si el proyecto tiene `data.sql` (en GraphQL): con H2 se ejecuta solo; con PostgreSQL hay que pedirlo |

### Arrancar PostgreSQL con Docker

Cada proyecto con base de datos trae un `compose.yaml` en la raíz:

```yaml
# PostgreSQL para el perfil "postgres".
#   Arrancar:  docker compose up -d
#   Parar:     docker compose down        (añade -v para borrar también los datos)
services:
  postgres:
    image: postgres:17
    environment:
      POSTGRES_DB: pedidos
      POSTGRES_USER: dwes
      POSTGRES_PASSWORD: dwes
    ports:
      - "5432:5432"
    volumes:
      - datos:/var/lib/postgresql/data

volumes:
  datos:
```

```bash
docker compose up -d       # arranca PostgreSQL en segundo plano
docker compose ps          # comprueba que está "running"
docker compose down        # lo para (los datos se quedan en el volumen; con -v se borran)
```

Si no tienes Docker pero sí PostgreSQL instalado, crea a mano la base de datos y el usuario `dwes` / `dwes` (con pgAdmin o con `psql`), o usa los tuyos con las variables `DB_URL`, `DB_USER` y `DB_PASSWORD`.

### Arrancar la aplicación con el perfil

```bash
mvn spring-boot:run -Dspring-boot.run.profiles=postgres
```

En IntelliJ: **Run → Edit Configurations…**, en tu aplicación, campo **Active profiles**: `postgres`. Sin perfil, vuelve a usar H2.

**Comprueba** que se usa PostgreSQL: en el arranque aparece `The following 1 profile is active: "postgres"` y, tras crear datos, puedes verlos con:

```bash
docker compose exec postgres psql -U dwes -d pedidos -c "select * from pedido;"
```

---

## W1 · Eco

:material-presentation: **Lo hace el profesor en clase.** Tú lo sigues y lo copias.

**Objetivo:** el WebSocket más pequeño posible. El navegador envía un texto y el servidor se lo devuelve con `eco: ` delante. Si el texto es `/hora`, responde con la hora.

**Qué vas a aprender:** las tres piezas de **cualquier** WebSocket directo en Spring (el *handler*, la configuración y el cliente) y a ver el `101` en el navegador.

**Proyecto:** artefacto `eco` · dependencias *Spring Web* y *WebSocket*.

```mermaid
sequenceDiagram
    participant N as Navegador (index.html)
    participant H as EcoHandler
    N->>H: abre ws://localhost:8080/ws/eco
    H-->>N: "Conectado. Escribe algo."
    N->>H: "hola"
    H-->>N: "eco: hola"
    N->>H: "/hora"
    H-->>N: "Son las 10:15:02"
```

Al terminar tendrás:

```text
src/main/java/es/dwes/eco/
├── EcoApplication.java       (la crea start.spring.io)
├── EcoHandler.java           Paso 1 · qué hacer al conectar, al recibir y al cerrar
└── WebSocketConfig.java      Paso 2 · en qué URL se atiende
src/main/resources/static/
└── index.html                Paso 3 · la página de prueba
```

### Paso 1 · El *handler*: qué hace el servidor

Un *handler* es la clase que **atiende** el WebSocket. Se hereda de `TextWebSocketHandler` (WebSocket con mensajes de texto) y se sobrescriben los métodos que interesan. **Nunca los llamas tú**: Spring los llama cuando pasa cada cosa.

```java
import org.springframework.stereotype.Component;
import org.springframework.web.socket.CloseStatus;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.handler.TextWebSocketHandler;

import java.time.LocalTime;

/**
 * W1 · El cliente envía un texto y el servidor se lo devuelve.
 * Spring llama a estos métodos solo: nosotros no los llamamos nunca.
 */
@Component
public class EcoHandler extends TextWebSocketHandler {

    /** Un cliente acaba de abrir la conexión. */
    @Override
    public void afterConnectionEstablished(WebSocketSession sesion) throws Exception {
        sesion.sendMessage(new TextMessage("Conectado. Escribe algo."));
    }

    /** El cliente ha enviado un texto. */
    @Override
    protected void handleTextMessage(WebSocketSession sesion, TextMessage mensaje) throws Exception {
        String texto = mensaje.getPayload();          // el texto que ha llegado
        String respuesta;
        if (texto.equals("/hora")) {
            respuesta = "Son las " + LocalTime.now().withNano(0);
        } else {
            respuesta = "eco: " + texto;
        }
        sesion.sendMessage(new TextMessage(respuesta));   // se lo devolvemos SOLO a quien lo envió
    }

    /** El cliente ha cerrado la pestaña (o se ha perdido la conexión). */
    @Override
    public void afterConnectionClosed(WebSocketSession sesion, CloseStatus estado) {
        System.out.println("Se ha cerrado la sesión " + sesion.getId() + " (" + estado.getCode() + ")");
    }
}
```

| Método | Cuándo lo llama Spring | Qué hacemos |
|---|---|---|
| `afterConnectionEstablished` | Un navegador acaba de conectarse | Le damos la bienvenida |
| `handleTextMessage` | Ese navegador ha enviado un texto | Se lo devolvemos (o la hora) |
| `afterConnectionClosed` | Se ha cerrado la pestaña o se ha cortado | Lo apuntamos en la consola |

- **`WebSocketSession`** es **una conexión con un navegador**. Cada pestaña abierta es una sesión distinta, con su propio `getId()`.
- **`sesion.sendMessage(new TextMessage(...))`** envía un texto **a esa sesión**, y solo a ella.
- **`mensaje.getPayload()`** es el texto que ha llegado.
- **`@Component`**: Spring crea un objeto de esta clase para poder inyectarlo en la configuración.

### Paso 2 · La configuración: en qué URL

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.config.annotation.EnableWebSocket;
import org.springframework.web.socket.config.annotation.WebSocketConfigurer;
import org.springframework.web.socket.config.annotation.WebSocketHandlerRegistry;

@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    private final EcoHandler eco;

    public WebSocketConfig(EcoHandler eco) {
        this.eco = eco;
    }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(eco, "/ws/eco").setAllowedOrigins("*");
    }
}
```

- **`@EnableWebSocket`** activa los WebSockets en la aplicación.
- **`addHandler(eco, "/ws/eco")`**: las conexiones a `ws://localhost:8080/ws/eco` las atiende `EcoHandler`.
- **`setAllowedOrigins("*")`**: acepta conexiones desde páginas de cualquier origen. En desarrollo está bien; en producción se pone el dominio de la web.

**Comprueba:** la aplicación arranca sin errores.

### Paso 3 · La página de prueba

`src/main/resources/static/index.html`:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W1 · Eco</title>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
  </style>
</head>
<body>
  <h1>Eco</h1>
  <input id="texto" placeholder="Escribe algo (prueba /hora)">
  <button id="enviar">Enviar</button>
  <ul id="mensajes"></ul>

  <script>
    // 1. Abrir la conexión. location.host es "localhost:8080" (el servidor de esta página).
    const socket = new WebSocket("ws://" + location.host + "/ws/eco");

    // 2. Qué hacer cuando llega un mensaje del servidor: mostrarlo.
    socket.onmessage = function (evento) {
      mostrar("Servidor: " + evento.data, "");
    };

    // 3. Qué hacer si se cierra la conexión (por ejemplo, si paras la aplicación).
    socket.onclose = function () {
      mostrar("Conexión cerrada", "");
    };

    // 4. Al pulsar el botón: enviar lo que hay en la caja y vaciarla.
    document.getElementById("enviar").onclick = function () {
      const caja = document.getElementById("texto");
      socket.send(caja.value);
      mostrar("Yo: " + caja.value, "");
      caja.value = "";
    };

    // Añade una línea a la lista de mensajes. clase: "" (normal) o el nombre de una clase CSS.
    function mostrar(texto, clase) {
      const li = document.createElement("li");    // crea un <li> vacío
      li.textContent = texto;                      // le pone el texto (textContent: nunca interpreta HTML)
      li.className = clase;
      document.getElementById("mensajes").appendChild(li);   // lo añade al final de la lista
    }
  </script>
</body>
</html>
```

Qué hace el JavaScript, por partes:

1. **`new WebSocket(...)`** abre la conexión con el *handler*. Al abrirse, el servidor ejecuta `afterConnectionEstablished` y nos llega el «Conectado».
2. **`socket.onmessage`** es la función que se ejecuta **cada vez** que el servidor envía algo; el texto está en `evento.data`.
3. **`socket.onclose`** se ejecuta si se cierra la conexión (prueba a parar la aplicación).
4. **Al pulsar el botón**, `socket.send(...)` envía lo escrito; en el servidor se ejecuta `handleTextMessage`.
5. **`mostrar(...)`** añade una línea a la lista (está explicada en [El JavaScript que vas a usar](#manejar-la-pagina-el-dom)).

### Paso 4 · Probarlo y verlo por dentro

1. Arranca y abre `http://localhost:8080`. Tiene que aparecer `Servidor: Conectado. Escribe algo.`
2. Envía `hola` y luego `/hora`.
3. Pulsa **F12 → Red**, filtra por **WS** y recarga la página. Pulsa en la petición `eco`:
    - En **Encabezados**, el estado es **`101 Switching Protocols`**: la conexión empezó siendo HTTP y se convirtió en WebSocket.
    - En **Mensajes**, cada trama: en verde las que suben, en blanco las que bajan.
4. Abre una **segunda pestaña** y escribe en ella. Lo que escribes en una **no** aparece en la otra: cada sesión es independiente. Que lo vean todos es justo lo que harás en el W2.
5. Para la aplicación: la página muestra `Conexión cerrada` y en la consola de IntelliJ ves el mensaje de `afterConnectionClosed`.

Este laboratorio no tiene API REST, así que no se usa Bruno.

!!! success "Comprobaciones del W1"
    - [ ] Al abrir la página llega `Conectado. Escribe algo.`
    - [ ] Cada mensaje vuelve con `eco: ` y `/hora` devuelve la hora.
    - [ ] En **Red → WS** se ve el `101 Switching Protocols` y las tramas.
    - [ ] Sabes decir qué método del *handler* se ejecuta en cada momento.

---

## W2 · Chat con difusión

:material-account: **Lo haces tú.** Tienes todo el código, pero **lee la explicación de cada paso antes de copiarlo**: en el W4 tendrás que aplicar lo mismo.

**Objetivo:** un chat. Lo que escribe uno lo reciben **todos** los conectados, con su nombre y la hora. Al entrar y al salir alguien, todos reciben un aviso.

**Qué cambia respecto al W1:**

| W1 · Eco | W2 · Chat |
|---|---|
| Cada mensaje vuelve **solo** a quien lo envió | Cada mensaje va a **todos** |
| El servidor no recuerda a nadie | El servidor **guarda las sesiones** abiertas para poder enviarles |
| Viaja texto suelto | Viaja **JSON**: tipo, autor, texto y hora |
| Sin REST | Un controlador REST que **usa el mismo *handler*** |

**Proyecto:** artefacto `chat` · dependencias *Spring Web* y *WebSocket*.

```mermaid
flowchart LR
    A["Ana<br/>?nombre=Ana"] -- "hola" --> H["ChatHandler<br/>sesiones: Ana, Luis, Eva"]
    H -- "JSON: Ana: hola" --> A
    H -- "JSON: Ana: hola" --> L[Luis]
    H -- "JSON: Ana: hola" --> E[Eva]
    B["Bruno<br/>POST /api/chat/aviso"] --> R[ChatRestController] --> H
```

Al terminar tendrás:

```text
src/main/java/es/dwes/chat/
├── ChatApplication.java
├── MensajeChat.java          Paso 1 · lo que viaja, en JSON
├── ChatHandler.java          Paso 2 · guardar sesiones y difundir
├── WebSocketConfig.java      Paso 3 · /ws/chat
└── ChatRestController.java   Paso 6 · REST sobre el mismo handler
src/main/resources/static/
└── index.html                Paso 4
```

### Paso 1 · El mensaje

Todo lo que el servidor envía es un `MensajeChat`. Es un `record` con dos «fábricas»: una para los mensajes de una persona y otra para los avisos del sistema.

```java
import java.time.LocalTime;

/** Lo que viaja por el WebSocket, en JSON. tipo = MENSAJE o SISTEMA. */
public record MensajeChat(String tipo, String autor, String texto, String hora) {

    public static MensajeChat de(String autor, String texto) {
        return new MensajeChat("MENSAJE", autor, texto, LocalTime.now().withNano(0).toString());
    }

    public static MensajeChat sistema(String texto) {
        return new MensajeChat("SISTEMA", "sistema", texto, LocalTime.now().withNano(0).toString());
    }
}
```

Por el WebSocket viajará así, convertido a JSON por **Jackson** (el conversor que Spring usa también en los controladores REST):

```json
{ "tipo": "MENSAJE", "autor": "Ana", "texto": "hola", "hora": "10:15:02" }
{ "tipo": "SISTEMA", "autor": "sistema", "texto": "Luis ha entrado (2 conectados)", "hora": "10:15:09" }
```

### Paso 2 · El *handler*: guardar las sesiones y difundir

Para enviar a todos, el *handler* tiene que **recordar** quién está conectado: al conectar, guarda la sesión; al cerrar, la quita; y para difundir, recorre todas.

```java
import com.fasterxml.jackson.databind.ObjectMapper;
import org.springframework.stereotype.Component;
import org.springframework.web.socket.CloseStatus;
import org.springframework.web.socket.TextMessage;
import org.springframework.web.socket.WebSocketSession;
import org.springframework.web.socket.handler.ConcurrentWebSocketSessionDecorator;
import org.springframework.web.socket.handler.TextWebSocketHandler;

import java.io.IOException;
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

/** W2 · Lo que escribe uno lo reciben todos, con su nombre. */
@Component
public class ChatHandler extends TextWebSocketHandler {

    private static final int MAXIMO = 200;

    // Cada cliente se atiende en un hilo distinto, y todos usan estos mapas a la vez.
    // ConcurrentHashMap es un HashMap preparado para eso: no se rompe ni pierde datos.
    private final Map<String, WebSocketSession> sesiones = new ConcurrentHashMap<>();   // id de sesión → sesión
    private final Map<String, String> nombres = new ConcurrentHashMap<>();              // id de sesión → nombre

    private final ObjectMapper json;    // el conversor a JSON de Spring (Jackson)

    public ChatHandler(ObjectMapper json) {
        this.json = json;
    }

    @Override
    public void afterConnectionEstablished(WebSocketSession sesion) {
        String nombre = nombreDe(sesion);
        // El "decorador" evita que dos hilos escriban a la vez en la misma sesión (daría un error).
        sesiones.put(sesion.getId(), new ConcurrentWebSocketSessionDecorator(sesion, 5000, 64 * 1024));
        nombres.put(sesion.getId(), nombre);
        difundir(MensajeChat.sistema(nombre + " ha entrado (" + sesiones.size() + " conectados)"));
    }

    @Override
    protected void handleTextMessage(WebSocketSession sesion, TextMessage mensaje) {
        String texto = mensaje.getPayload().strip();
        if (texto.isEmpty() || texto.length() > MAXIMO) {
            // Solo se avisa a quien lo envió; al resto no le llega nada
            enviar(sesiones.get(sesion.getId()),
                    MensajeChat.sistema("Mensaje vacío o de más de " + MAXIMO + " caracteres: no se envía"));
            return;
        }
        difundir(MensajeChat.de(nombres.get(sesion.getId()), texto));
    }

    @Override
    public void afterConnectionClosed(WebSocketSession sesion, CloseStatus estado) {
        sesiones.remove(sesion.getId());
        String nombre = nombres.remove(sesion.getId());
        difundir(MensajeChat.sistema(nombre + " se ha ido (" + sesiones.size() + " conectados)"));
    }

    /** Envía un mensaje a TODOS los conectados. Es público: lo usa también el controlador REST. */
    public void difundir(MensajeChat m) {
        for (WebSocketSession s : sesiones.values()) {
            enviar(s, m);
        }
    }

    /** Los nombres de los conectados, ordenados. */
    public List<String> nombres() {
        return nombres.values().stream().sorted().toList();
    }

    /** Envía un mensaje a UNA sesión, en JSON. Si falla, no para: sigue con las demás. */
    private void enviar(WebSocketSession s, MensajeChat m) {
        try {
            if (s.isOpen()) {
                s.sendMessage(new TextMessage(json.writeValueAsString(m)));
            }
        } catch (IOException e) {
            System.out.println("No se ha podido enviar a la sesión " + s.getId());
        }
    }

    /** La URL es ws://localhost:8080/ws/chat?nombre=Ana: su "consulta" es "nombre=Ana". */
    private String nombreDe(WebSocketSession sesion) {
        String consulta = sesion.getUri().getQuery();
        if (consulta == null || !consulta.startsWith("nombre=") || consulta.length() == "nombre=".length()) {
            return "anónimo";
        }
        return consulta.substring("nombre=".length());
    }
}
```

Lo importante, por partes:

- **Dos mapas** con el id de la sesión como clave: uno para la sesión y otro para el nombre.
- **¿Por qué `ConcurrentHashMap` y no `HashMap`?** Cada navegador se atiende en un **hilo** distinto. Si Ana entra justo cuando Luis envía un mensaje, dos hilos usan el mapa a la vez: con un `HashMap` normal puede saltar una `ConcurrentModificationException` o perderse una sesión. `ConcurrentHashMap` se usa **igual** que un `HashMap` (`put`, `get`, `remove`, `values`), pero está preparado para eso.
- **`ConcurrentWebSocketSessionDecorator`**: si dos mensajes se difunden a la vez, dos hilos intentarían escribir en la misma sesión y daría error. El «decorador» envuelve la sesión y pone los envíos en cola. Se usa en una línea, al guardarla.
- **`nombreDe(...)`**: el navegador se conecta a `ws://localhost:8080/ws/chat?nombre=Ana`; `getUri().getQuery()` devuelve `nombre=Ana` y nos quedamos con lo que va detrás del `=`.
- **`ObjectMapper`** (Jackson) lo inyecta Spring: `json.writeValueAsString(m)` convierte el `record` en el texto JSON.
- **`enviar(...)`** envía a **una** sesión y, si falla (alguien cerró de golpe), sigue con las demás: un cliente roto no puede dejar sin mensaje a los otros.
- **Mensaje vacío o de más de 200 caracteres:** no se difunde; solo quien lo envió recibe un aviso.
- **`difundir`** es `public` porque en el paso 6 la usará también el controlador REST.

### Paso 3 · La configuración

Igual que en el W1, con el *handler* nuevo y la URL `/ws/chat`:

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.web.socket.config.annotation.EnableWebSocket;
import org.springframework.web.socket.config.annotation.WebSocketConfigurer;
import org.springframework.web.socket.config.annotation.WebSocketHandlerRegistry;

@Configuration
@EnableWebSocket
public class WebSocketConfig implements WebSocketConfigurer {

    private final ChatHandler chat;

    public WebSocketConfig(ChatHandler chat) {
        this.chat = chat;
    }

    @Override
    public void registerWebSocketHandlers(WebSocketHandlerRegistry registry) {
        registry.addHandler(chat, "/ws/chat").setAllowedOrigins("*");
    }
}
```

### Paso 4 · La página

`src/main/resources/static/index.html`:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W2 · Chat</title>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
    .sistema { color: gray; font-style: italic; }
  </style>
</head>
<body>
  <h1>Chat</h1>
  <input id="texto" placeholder="Escribe un mensaje" size="40">
  <button id="enviar">Enviar</button>
  <ul id="mensajes"></ul>

  <script>
    // 1. Pedir el nombre y conectarse enviándolo en la URL: ws://localhost:8080/ws/chat?nombre=Ana
    //    encodeURIComponent convierte espacios y tildes en algo válido para una URL.
    const nombre = prompt("¿Cómo te llamas?") || "anónimo";
    const socket = new WebSocket("ws://" + location.host + "/ws/chat?nombre=" + encodeURIComponent(nombre));

    // 2. Cada mensaje del servidor es un texto en JSON, por ejemplo:
    //    {"tipo":"MENSAJE","autor":"Ana","texto":"hola","hora":"10:15:02"}
    //    JSON.parse lo convierte en un objeto de JavaScript.
    socket.onmessage = function (evento) {
      const mensaje = JSON.parse(evento.data);
      if (mensaje.tipo === "SISTEMA") {
        mostrar(mensaje.hora + " · " + mensaje.texto, "sistema");
      } else {
        mostrar(mensaje.hora + " · " + mensaje.autor + ": " + mensaje.texto, "");
      }
    };

    // 3. Enviar lo escrito. Se envía TEXTO normal, no JSON: el servidor ya sabe quién eres.
    document.getElementById("enviar").onclick = function () {
      const caja = document.getElementById("texto");
      socket.send(caja.value);
      caja.value = "";
    };

    // Añade una línea a la lista de mensajes. clase: "" (normal) o el nombre de una clase CSS.
    function mostrar(texto, clase) {
      const li = document.createElement("li");    // crea un <li> vacío
      li.textContent = texto;                      // le pone el texto (textContent: nunca interpreta HTML)
      li.className = clase;
      document.getElementById("mensajes").appendChild(li);   // lo añade al final de la lista
    }
  </script>
</body>
</html>
```

Qué cambia respecto a la página del W1:

1. **`prompt(...)`** pide el nombre al abrir; si se cancela, `"anónimo"`. Se pone en la URL con **`encodeURIComponent`**, que convierte espacios y tildes en algo válido para una URL (`José Luis` → `Jos%C3%A9%20Luis`).
2. **`onmessage`** ya no recibe texto suelto: recibe **JSON**. `JSON.parse` lo convierte en un objeto y se mira su `tipo` para pintarlo normal o en gris (clase CSS `sistema`).
3. **`send`** sigue enviando **texto normal**: el servidor ya sabe quién eres por la sesión.

**Comprueba:** abre **tres pestañas** con nombres distintos. Lo que escribe una llega a las tres; al entrar y al cerrar una, las demás reciben el aviso con el número de conectados. Envía un mensaje vacío: solo lo ves tú, en gris.

### Paso 5 · Recargar sin romper nada

Recarga una pestaña muchas veces seguidas y cierra otra a mitad de un mensaje. En la consola de IntelliJ **no** debe aparecer ninguna excepción: para eso están el `ConcurrentHashMap`, el decorador y el `try`/`catch` de `enviar`.

### Paso 6 · REST sobre el mismo *handler*

Un controlador REST puede usar el *handler* como cualquier otro *bean*: Spring inyecta **el mismo objeto** que atiende el WebSocket, con sus sesiones dentro.

```java
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

import java.util.List;
import java.util.Map;

/** Paso 7 · REST: ver quién está conectado y enviar un aviso a todos desde fuera del chat. */
@RestController
@RequestMapping("/api/chat")
public class ChatRestController {

    private final ChatHandler chat;     // el MISMO objeto que atiende el WebSocket

    public ChatRestController(ChatHandler chat) {
        this.chat = chat;
    }

    @GetMapping("/conectados")
    public Map<String, Object> conectados() {
        List<String> nombres = chat.nombres();
        return Map.of("total", nombres.size(), "nombres", nombres);
    }

    @PostMapping("/aviso")
    public Map<String, Object> aviso(@RequestBody Map<String, String> cuerpo) {
        String texto = cuerpo.get("texto");
        if (texto == null || texto.isBlank()) {
            throw new ResponseStatusException(HttpStatus.BAD_REQUEST, "El texto es obligatorio");
        }
        chat.difundir(MensajeChat.sistema(texto));
        return Map.of("texto", texto, "destinatarios", chat.nombres().size());
    }
}
```

- `GET /api/chat/conectados` devuelve cuántos hay y sus nombres.
- `POST /api/chat/aviso` con `{"texto": "..."}` difunde un aviso del sistema a todas las pestañas. Sin texto, `400`.

### Paso 7 · Pruébalo con Bruno

Con **tres pestañas** de chat abiertas, crea una colección `W2` con estas peticiones:

| # | Petición | Respuesta | En las pestañas |
|:-:|---|:-:|---|
| 1 | `GET {{baseUrl}}/api/chat/conectados` | `200` · `total: 3` y los nombres | — |
| 2 | `POST {{baseUrl}}/api/chat/aviso` · `{"texto": "La clase acaba en 5 minutos"}` | `200` | Las tres ven el aviso en gris |
| 3 | `POST {{baseUrl}}/api/chat/aviso` · `{"texto": ""}` | `400` | Nada |
| 4 | Cierra una pestaña y repite la 1 | `200` · `total: 2` | — |

!!! success "Comprobaciones del W2"
    - [ ] Tres pestañas a la vez se ven entre sí, con nombre y hora.
    - [ ] Al entrar y al salir llega un aviso con el número de conectados.
    - [ ] Los mensajes vacíos o demasiado largos no se difunden y solo avisan a quien los envió.
    - [ ] Recargar y cerrar pestañas no produce excepciones.
    - [ ] El aviso enviado por REST llega a todas las pestañas.
    - [ ] Sabes explicar por qué se usa `ConcurrentHashMap`.

---

## W3 · Chat por salas con STOMP

:material-presentation: **Lo hace el profesor en clase.**

**Objetivo:** un chat con **varias salas**. Cada mensaje llega solo a los de su sala, y al entrar en una sala ves sus **últimos 20 mensajes**.

**Por qué STOMP.** En el W2 lo hicimos todo a mano: guardar sesiones, recorrerlas, convertir a JSON. Con salas tendríamos que guardar, además, quién está en cada sala. **STOMP** es un pequeño protocolo que va **por encima** del WebSocket y añade **destinos** (como URLs) y **suscripciones**. Spring trae un ***broker*** (un repartidor) que lleva la cuenta de quién está suscrito a qué y reparte los mensajes. Nosotros solo escribimos **qué pasa con cada mensaje**.

| W2 · WebSocket directo | W3 · STOMP |
|---|---|
| Guardamos las sesiones en un mapa | El *broker* sabe quién está suscrito a cada destino |
| Recorremos las sesiones para difundir | `@SendTo("/topic/...")` y el *broker* reparte |
| Convertimos a JSON con `ObjectMapper` | Spring convierte el `record` solo |
| Un único canal | Un destino por sala: `/topic/sala.java`, `/topic/sala.spring`… |

**Los destinos de este laboratorio:**

| Destino | Quién lo usa | Para qué |
|---|---|---|
| `/app/sala.{sala}` | El navegador **envía** aquí | Lo recibe un método `@MessageMapping` del servidor |
| `/topic/sala.{sala}` | El navegador **se suscribe** | Recibe los mensajes de esa sala |
| `/app/sala.{sala}.historial` | El navegador **se suscribe** | Recibe **una vez** el historial |
| `/user/queue/errores` | El navegador **se suscribe** | Recibe **solo él** sus errores |

Regla para no liarse: **se envía a `/app`**, **se escucha en `/topic`** (todos) o en **`/user/queue`** (solo yo).

**Proyecto:** artefacto `salas` · dependencias *Spring Web* y *WebSocket*.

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
import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

/** STOMP sobre WebSocket: el cliente se conecta a /ws, envía a /app/... y se suscribe a /topic, /queue. */
@Configuration
@EnableWebSocketMessageBroker
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOriginPatterns("*");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");   // SEND del cliente → @MessageMapping
        registry.enableSimpleBroker("/topic", "/queue");       // broker en memoria
    }
}
```

- **`@EnableWebSocketMessageBroker`**: WebSocket **con STOMP** y *broker*. (En el W1 y el W2 era `@EnableWebSocket`, sin STOMP.)
- **`addEndpoint("/ws")`**: la URL a la que se conecta el navegador. Una sola para todo: lo que distingue los mensajes es el destino.
- **`setApplicationDestinationPrefixes("/app")`**: lo que el navegador envía a `/app/...` va a nuestros métodos `@MessageMapping`.
- **`enableSimpleBroker("/topic", "/queue")`**: el *broker* en memoria reparte lo que se envía a `/topic/...` y `/queue/...` entre los suscritos.

### Paso 2 · Lo que entra y lo que sale

```java
public record Entrada(String autor, String texto) {
}
```

```java
import java.time.Instant;

public record Mensaje(String sala, String autor, String texto, Instant hora) {
}
```

`Entrada` es lo que envía el navegador (`{"autor":"Ana","texto":"hola"}`); `Mensaje` es lo que se reparte, con la sala y la hora añadidas por el servidor.

### Paso 3 · El historial

```java
import org.springframework.stereotype.Service;

import java.util.ArrayList;
import java.util.HashMap;
import java.util.List;
import java.util.Map;

/** Los últimos 20 mensajes de cada sala, en memoria. */
@Service
public class HistorialService {

    private static final int MAXIMO = 20;
    private final Map<String, List<Mensaje>> porSala = new HashMap<>();   // sala → sus mensajes

    // synchronized: si dos clientes escriben a la vez, el segundo espera a que termine el primero.
    // Así el HashMap y las listas nunca los tocan dos hilos al mismo tiempo.
    public synchronized void guardar(Mensaje m) {
        List<Mensaje> lista = porSala.get(m.sala());
        if (lista == null) {
            lista = new ArrayList<>();
            porSala.put(m.sala(), lista);
        }
        lista.add(m);
        if (lista.size() > MAXIMO) {
            lista.remove(0);                  // se va el más antiguo
        }
    }

    public synchronized List<Mensaje> ultimos(String sala) {
        return List.copyOf(porSala.getOrDefault(sala, List.of()));   // una copia: nadie toca la original
    }
}
```

- Un `HashMap` de sala → lista de mensajes. Al pasar de 20, se quita el más antiguo.
- **`synchronized`**: varios clientes pueden escribir a la vez (cada uno en su hilo). Un método `synchronized` solo deja entrar a **un hilo cada vez**; los demás esperan su turno. Así el mapa y las listas nunca los tocan dos hilos a la vez. Es la forma más sencilla de proteger datos compartidos.
- `ultimos` devuelve una **copia** (`List.copyOf`): quien la reciba no puede tocar la lista de verdad.

### Paso 4 · El controlador STOMP

```java
import org.springframework.messaging.handler.annotation.DestinationVariable;
import org.springframework.messaging.handler.annotation.MessageExceptionHandler;
import org.springframework.messaging.handler.annotation.MessageMapping;
import org.springframework.messaging.handler.annotation.SendTo;
import org.springframework.messaging.simp.annotation.SendToUser;
import org.springframework.messaging.simp.annotation.SubscribeMapping;
import org.springframework.stereotype.Controller;

import java.time.Instant;
import java.util.List;

@Controller
public class SalaController {

    private final HistorialService historial;

    public SalaController(HistorialService historial) {
        this.historial = historial;
    }

    /** El cliente envía a /app/sala.{sala} y se difunde a /topic/sala.{sala}. */
    @MessageMapping("/sala.{sala}")
    @SendTo("/topic/sala.{sala}")
    public Mensaje enviar(@DestinationVariable String sala, Entrada entrada) {
        if (entrada.texto() == null || entrada.texto().isBlank())
            throw new IllegalArgumentException("Mensaje vacío: no se envía");
        Mensaje m = new Mensaje(sala, entrada.autor(), entrada.texto().strip(), Instant.now());
        historial.guardar(m);
        return m;
    }

    /** Respuesta directa SOLO a quien se suscribe a /app/sala.{sala}.historial */
    @SubscribeMapping("/sala.{sala}.historial")
    public List<Mensaje> historial(@DestinationVariable String sala) {
        return historial.ultimos(sala);
    }

    /** El error solo le llega a quien envió (sin usuario autenticado, va a su sesión). */
    @MessageExceptionHandler
    @SendToUser("/queue/errores")
    public String error(IllegalArgumentException e) {
        return e.getMessage();
    }
}
```

Es un `@Controller` (no `@RestController`) y no tiene rutas HTTP: tiene **destinos**.

| Anotación | Qué hace aquí |
|---|---|
| `@MessageMapping("/sala.{sala}")` | Atiende lo que se envía a `/app/sala.java`, `/app/sala.spring`… `{sala}` es una variable, como en `@GetMapping("/{id}")` |
| `@DestinationVariable String sala` | El valor de `{sala}` (como `@PathVariable`) |
| `Entrada entrada` | El cuerpo del mensaje, convertido de JSON (como `@RequestBody`, sin anotación) |
| `@SendTo("/topic/sala.{sala}")` | Lo que **devuelve** el método se envía a ese destino: lo reciben **todos** los suscritos a la sala |
| `@SubscribeMapping("/sala.{sala}.historial")` | Se ejecuta cuando alguien **se suscribe** a `/app/sala.java.historial`; lo que devuelve le llega **solo a él**, una vez |
| `@MessageExceptionHandler` + `@SendToUser("/queue/errores")` | Si un método lanza `IllegalArgumentException`, el mensaje de error va **solo a quien lo envió** |

### Paso 5 · La página

`src/main/resources/static/index.html`:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W3 · Salas</title>
  <!-- La librería stompjs (cliente STOMP para el navegador), desde internet -->
  <script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
    .historial { color: gray; }
    .error { color: red; }
  </style>
</head>
<body>
  <h1>Salas</h1>
  <p id="estado">Conectando…</p>
  <p>
    Sala:
    <select id="sala">
      <option>java</option>
      <option>spring</option>
      <option>general</option>
    </select>
    <button id="entrar">Entrar</button>
  </p>
  <p>
    <input id="texto" placeholder="Escribe un mensaje" size="40">
    <button id="enviar">Enviar</button>
  </p>
  <ul id="mensajes"></ul>

  <script>
    const autor = prompt("¿Cómo te llamas?") || "anónimo";
    let sala = null;          // la sala en la que estoy (al principio, ninguna)
    let suscripcion = null;   // mi suscripción a esa sala, para poder salir al cambiar de sala

    // 1. Crear el cliente STOMP (todavía no se conecta).
    const cliente = new StompJs.Client({ brokerURL: "ws://" + location.host + "/ws" });

    // 2. Lo que se hace en cuanto se conecta: escuchar los errores que el servidor me envía SOLO a mí.
    cliente.onConnect = function () {
      document.getElementById("estado").textContent = "Conectado como " + autor;
      cliente.subscribe("/user/queue/errores", function (mensaje) {
        mostrar("Error: " + mensaje.body, "error");
      });
    };

    // 3. Conectar.
    cliente.activate();

    // 4. Entrar en una sala.
    document.getElementById("entrar").onclick = function () {
      if (suscripcion !== null) {
        suscripcion.unsubscribe();                         // salgo de la sala anterior
      }
      sala = document.getElementById("sala").value;
      document.getElementById("mensajes").innerHTML = "";  // vacío la lista

      // 4a. El historial: el servidor lo envía UNA vez y solo a mí (@SubscribeMapping).
      //     Llega una lista en JSON: [{"sala":"java","autor":"Ana","texto":"hola",...}, ...]
      cliente.subscribe("/app/sala." + sala + ".historial", function (mensaje) {
        const lista = JSON.parse(mensaje.body);
        for (const m of lista) {
          mostrar("(antes) " + m.autor + ": " + m.texto, "historial");
        }
      });

      // 4b. Los mensajes nuevos de la sala: le llegan a todos los que están en ella.
      suscripcion = cliente.subscribe("/topic/sala." + sala, function (mensaje) {
        const m = JSON.parse(mensaje.body);
        mostrar(m.autor + ": " + m.texto, "");
      });
    };

    // 5. Enviar un mensaje a /app/sala.java con un JSON {"autor": "...", "texto": "..."}.
    //    JSON.stringify convierte el objeto de JavaScript en texto JSON.
    document.getElementById("enviar").onclick = function () {
      if (sala === null) {
        alert("Primero entra en una sala");
        return;
      }
      const caja = document.getElementById("texto");
      cliente.publish({
        destination: "/app/sala." + sala,
        body: JSON.stringify({ autor: autor, texto: caja.value })
      });
      caja.value = "";
    };

    // Añade una línea a la lista de mensajes. clase: "" (normal) o el nombre de una clase CSS.
    function mostrar(texto, clase) {
      const li = document.createElement("li");    // crea un <li> vacío
      li.textContent = texto;                      // le pone el texto (textContent: nunca interpreta HTML)
      li.className = clase;
      document.getElementById("mensajes").appendChild(li);   // lo añade al final de la lista
    }
  </script>
</body>
</html>
```

Qué hace el JavaScript:

1. **Crea el cliente** STOMP con la URL `/ws` del paso 1 y lo **activa**.
2. **Al conectar**, se suscribe a `/user/queue/errores`: ahí le llegarán **sus** errores.
3. **Al pulsar «Entrar»**: si ya estaba en una sala, sale (`unsubscribe`); vacía la lista; se suscribe al **historial** (llega una lista, se recorre con `for ... of`) y a los **mensajes nuevos** de la sala. Guarda la suscripción en `suscripcion` para poder salir después.
4. **Al pulsar «Enviar»**: `publish` a `/app/sala.<sala>` con el JSON `{autor, texto}`, que en el servidor es la `Entrada`.

**Comprueba:** dos pestañas en `java` y una en `spring`. Los mensajes solo llegan a su sala. Cierra una pestaña de `java`, ábrela otra vez y entra en `java`: aparece el historial. Envía un mensaje vacío: el error sale **solo** en tu pestaña. En **F12 → Red → WS → Mensajes** verás las tramas STOMP: `CONNECT`, `SUBSCRIBE`, `SEND` y `MESSAGE`.

### Paso 6 · Enviar a una sala desde REST

Para enviar a un destino STOMP **desde cualquier clase** (no solo desde un `@MessageMapping`) está **`SimpMessagingTemplate`**: `convertAndSend(destino, objeto)`.

```java
import org.springframework.http.HttpStatus;
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RestController;
import org.springframework.web.server.ResponseStatusException;

import java.time.Instant;
import java.util.List;
import java.util.Map;

/** Paso 6 · ver el historial y publicar un anuncio en una sala desde REST. */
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
    public List<Mensaje> historial(@PathVariable String sala) {
        return historial.ultimos(sala);
    }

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

### Paso 7 · Pruébalo con Bruno

Con pestañas en `java` y en `spring`:

| # | Petición | En las pestañas |
|:-:|---|---|
| 1 | `POST {{baseUrl}}/api/salas/java/anuncio` · `{"texto": "Hoy vemos STOMP"}` | Solo lo ven las de `java` |
| 2 | `GET {{baseUrl}}/api/salas/java/historial` | — (devuelve los mensajes, con el anuncio) |
| 3 | `POST {{baseUrl}}/api/salas/java/anuncio` · `{"texto": ""}` | `400` y nada |
| 4 | `GET {{baseUrl}}/api/salas/cocina/historial` | `[]`: sala sin mensajes |

!!! success "Comprobaciones del W3"
    - [ ] Los mensajes de una sala no llegan a otra.
    - [ ] Al entrar en una sala aparecen sus últimos mensajes (como mucho 20).
    - [ ] Un mensaje vacío solo produce un error en la pestaña que lo envió.
    - [ ] Un anuncio enviado por REST llega solo a su sala y queda en el historial.
    - [ ] Sabes explicar la diferencia entre `/app`, `/topic` y `/user/queue`.

---

## W4 · Avisos en vivo de una API REST

:material-account: **Lo haces tú.** Juntas lo de la UT4 y la UT5 (una API REST con JPA) con lo del W3 (STOMP).

**Objetivo:** una API REST de pedidos donde **cada alta o cambio de estado se avisa al momento** a un panel abierto en el navegador. Con una condición: el **servicio no sabe nada del WebSocket**.

**Cómo se consigue:** el servicio, al guardar, **publica un evento** de Spring («se ha creado un pedido»). Otra clase, el **notificador**, escucha ese evento y lo envía por STOMP, pero **solo cuando la transacción se ha confirmado** (`AFTER_COMMIT`). Si la operación falla, no se avisa a nadie.

**Proyecto:** artefacto `pedidos` · dependencias *Spring Web*, *WebSocket*, *Spring Data JPA*, *Validation*, *H2 Database* y *PostgreSQL Driver*.

```mermaid
flowchart LR
    B["Bruno<br/>POST · PATCH"] --> C[PedidoController]
    C --> S["PedidoService<br/>@Transactional"]
    S --> R[("H2 o PostgreSQL")]
    S -. "publishEvent(PedidoEvento)" .-> N["NotificadorPedidos<br/>AFTER_COMMIT"]
    N -- "/topic/pedidos" --> P["Panel<br/>index.html"]
```

Al terminar tendrás:

```text
compose.yaml                          Paso 10 · PostgreSQL con Docker
src/main/java/es/dwes/pedidos/
├── PedidosApplication.java
├── Estado.java · Pedido.java · PedidoRepository.java       Paso 1
├── PedidoRequest.java · PedidoResponse.java                 Paso 2
├── PedidoNotFoundException.java · TransicionInvalidaException.java   Paso 3
├── PedidoEvento.java                                        Paso 4
├── PedidoService.java                                       Paso 5
├── PedidoController.java                                    Paso 6
├── StompConfig.java · NotificadorPedidos.java               Paso 7
src/main/resources/
├── application.properties            (H2)
├── application-postgres.properties   (PostgreSQL)  Paso 10
└── static/index.html                 Paso 8
```

### Paso 1 · La entidad y el repositorio

Un pedido tiene cliente, total y un **estado** que solo puede **avanzar**: `RECIBIDO → PREPARANDO → ENVIADO → ENTREGADO`.

```java
public enum Estado {
    RECIBIDO, PREPARANDO, ENVIADO, ENTREGADO
}
```

```java
import jakarta.persistence.Entity;
import jakarta.persistence.EnumType;
import jakarta.persistence.Enumerated;
import jakarta.persistence.GeneratedValue;
import jakarta.persistence.GenerationType;
import jakarta.persistence.Id;

import java.math.BigDecimal;

@Entity
public class Pedido {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;
    private String cliente;
    private BigDecimal total;
    @Enumerated(EnumType.STRING)
    private Estado estado = Estado.RECIBIDO;

    protected Pedido() {
    }

    public Pedido(String cliente, BigDecimal total) {
        this.cliente = cliente;
        this.total = total;
    }

    public Long getId() { return id; }
    public String getCliente() { return cliente; }
    public BigDecimal getTotal() { return total; }
    public Estado getEstado() { return estado; }
    public void setEstado(Estado estado) { this.estado = estado; }
}
```

```java
import org.springframework.data.jpa.repository.JpaRepository;

public interface PedidoRepository extends JpaRepository<Pedido, Long> {
}
```

Nada nuevo respecto a la UT5: `@Enumerated(EnumType.STRING)` guarda el nombre del estado (`"ENVIADO"`), no su número; el constructor vacío `protected` es para JPA.

`application.properties` (H2 por defecto):

```properties
spring.application.name=pedidos
server.port=8080

# ---- Base de datos por defecto: H2 en memoria (se borra al parar la aplicación) ----
spring.datasource.url=jdbc:h2:mem:pedidos
# Consola web de H2: http://localhost:8080/h2-console  (JDBC URL: jdbc:h2:mem:pedidos, usuario sa, sin contraseña)
spring.h2.console.enabled=true
spring.jpa.open-in-view=false
spring.jpa.show-sql=true

# Que los errores (404, 409...) traigan el mensaje de la excepción
server.error.include-message=always
```

### Paso 2 · Los DTO

```java
import jakarta.validation.constraints.NotBlank;
import jakarta.validation.constraints.NotNull;
import jakarta.validation.constraints.Positive;

import java.math.BigDecimal;

public record PedidoRequest(@NotBlank String cliente, @NotNull @Positive BigDecimal total) {
}
```

```java
import java.math.BigDecimal;

public record PedidoResponse(Long id, String cliente, BigDecimal total, Estado estado) {

    static PedidoResponse of(Pedido p) {
        return new PedidoResponse(p.getId(), p.getCliente(), p.getTotal(), p.getEstado());
    }
}
```

### Paso 3 · Las excepciones

El servicio no devuelve códigos HTTP: lanza excepciones **suyas**. El código HTTP lo pone la anotación `@ResponseStatus` de cada una.

```java
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.NOT_FOUND)
public class PedidoNotFoundException extends RuntimeException {

    public PedidoNotFoundException(Long id) {
        super("No existe el pedido " + id);
    }
}
```

```java
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.ResponseStatus;

@ResponseStatus(HttpStatus.CONFLICT)
public class TransicionInvalidaException extends RuntimeException {

    public TransicionInvalidaException(Estado actual, Estado nuevo) {
        super("Un pedido " + actual + " no puede pasar a " + nuevo);
    }
}
```

### Paso 4 · El evento

Un **evento** es un objeto que describe algo que **ha pasado**. Este se enviará tal cual al panel, en JSON.

```java
import java.math.BigDecimal;

/** El evento que publica el servicio. tipo = CREADO o ESTADO. */
public record PedidoEvento(String tipo, Long id, String cliente, BigDecimal total, Estado estado) {

    static PedidoEvento creado(Pedido p) {
        return new PedidoEvento("CREADO", p.getId(), p.getCliente(), p.getTotal(), p.getEstado());
    }

    static PedidoEvento cambiado(Pedido p) {
        return new PedidoEvento("ESTADO", p.getId(), p.getCliente(), p.getTotal(), p.getEstado());
    }
}
```

### Paso 5 · El servicio publica, no notifica

```java
import org.springframework.context.ApplicationEventPublisher;
import org.springframework.stereotype.Service;
import org.springframework.transaction.annotation.Transactional;

import java.util.List;

/** Guarda y PUBLICA eventos. No sabe nada del WebSocket ni de HTTP. */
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
        Pedido p = repo.findById(id).orElseThrow(() -> new PedidoNotFoundException(id));
        if (nuevo.ordinal() <= p.getEstado().ordinal())
            throw new TransicionInvalidaException(p.getEstado(), nuevo);
        p.setEstado(nuevo);
        eventos.publishEvent(PedidoEvento.cambiado(p));
        return PedidoResponse.of(p);
    }

    @Transactional(readOnly = true)
    public List<PedidoResponse> todos() {
        return repo.findAll().stream().map(PedidoResponse::of).toList();
    }
}
```

- **`ApplicationEventPublisher`** lo inyecta Spring. `eventos.publishEvent(objeto)` anuncia «ha pasado esto» a quien esté escuchando. El servicio **no sabe quién escucha**: puede ser el notificador STOMP, un envío de correo o nadie.
- En `cambiarEstado`, si el estado nuevo no va **después** del actual (`ordinal()` es la posición en el `enum`), se lanza `TransicionInvalidaException` → `409`.
- Fíjate en los `import`: ni `WebSocket`, ni `Simp...`, ni `HttpStatus`, ni `ResponseEntity`. Ese es el criterio «**reutilizable**» del RA7.

### Paso 6 · El controlador REST

```java
import jakarta.validation.Valid;
import org.springframework.http.HttpStatus;
import org.springframework.web.bind.annotation.GetMapping;
import org.springframework.web.bind.annotation.PatchMapping;
import org.springframework.web.bind.annotation.PathVariable;
import org.springframework.web.bind.annotation.PostMapping;
import org.springframework.web.bind.annotation.RequestBody;
import org.springframework.web.bind.annotation.RequestMapping;
import org.springframework.web.bind.annotation.RequestParam;
import org.springframework.web.bind.annotation.ResponseStatus;
import org.springframework.web.bind.annotation.RestController;

import java.util.List;

@RestController
@RequestMapping("/api/v1/pedidos")
public class PedidoController {

    private final PedidoService service;

    public PedidoController(PedidoService service) {
        this.service = service;
    }

    @GetMapping
    public List<PedidoResponse> todos() {
        return service.todos();
    }

    @PostMapping
    @ResponseStatus(HttpStatus.CREATED)
    public PedidoResponse crear(@Valid @RequestBody PedidoRequest req) {
        return service.crear(req);
    }

    @PatchMapping("/{id}/estado")
    public PedidoResponse estado(@PathVariable Long id, @RequestParam Estado valor) {
        return service.cambiarEstado(id, valor);
    }
}
```

**Comprueba con Bruno:** `POST {{baseUrl}}/api/v1/pedidos` con `{"cliente": "Ana", "total": 25.5}` devuelve `201`, y `GET {{baseUrl}}/api/v1/pedidos` lo lista. Todavía no avisa a nadie.

### Paso 7 · STOMP y el notificador

`StompConfig` como en el W3, pero con el *broker* solo en `/topic` (aquí nadie recibe errores privados):

```java
import org.springframework.context.annotation.Configuration;
import org.springframework.messaging.simp.config.MessageBrokerRegistry;
import org.springframework.web.socket.config.annotation.EnableWebSocketMessageBroker;
import org.springframework.web.socket.config.annotation.StompEndpointRegistry;
import org.springframework.web.socket.config.annotation.WebSocketMessageBrokerConfigurer;

/** STOMP sobre WebSocket: el cliente se conecta a /ws, envía a /app/... y se suscribe a /topic. */
@Configuration
@EnableWebSocketMessageBroker
public class StompConfig implements WebSocketMessageBrokerConfigurer {

    @Override
    public void registerStompEndpoints(StompEndpointRegistry registry) {
        registry.addEndpoint("/ws").setAllowedOriginPatterns("*");
    }

    @Override
    public void configureMessageBroker(MessageBrokerRegistry registry) {
        registry.setApplicationDestinationPrefixes("/app");   // SEND del cliente → @MessageMapping
        registry.enableSimpleBroker("/topic");                 // broker en memoria
    }
}
```

```java
import org.springframework.messaging.simp.SimpMessagingTemplate;
import org.springframework.stereotype.Component;
import org.springframework.transaction.event.TransactionPhase;
import org.springframework.transaction.event.TransactionalEventListener;

/** Avisa por STOMP solo cuando el cambio ya está guardado. */
@Component
public class NotificadorPedidos {

    private final SimpMessagingTemplate stomp;

    public NotificadorPedidos(SimpMessagingTemplate stomp) {
        this.stomp = stomp;
    }

    @TransactionalEventListener(phase = TransactionPhase.AFTER_COMMIT)
    public void avisar(PedidoEvento e) {
        stomp.convertAndSend("/topic/pedidos", e);
        stomp.convertAndSend("/topic/pedidos." + e.id(), e);      // canal de un pedido concreto
    }
}
```

- **`@TransactionalEventListener`** escucha los `PedidoEvento` que publica el servicio.
- **`phase = AFTER_COMMIT`**: el método se ejecuta **solo si la transacción se confirma**. Si el servicio lanza una excepción después de publicar, hay *rollback* y el aviso **no sale**. Con un `@EventListener` normal saldría en el momento de publicar y el panel mostraría un cambio que no se ha guardado.
- **`SimpMessagingTemplate.convertAndSend`** envía el evento, en JSON, a `/topic/pedidos` (todos los pedidos) y a `/topic/pedidos.{id}` (un pedido concreto, por si alguien quiere seguir solo uno).

### Paso 8 · El panel

`src/main/resources/static/index.html`:

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W4 · Panel de pedidos</title>
  <!-- La librería stompjs (cliente STOMP para el navegador), desde internet -->
  <script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
    td, th { border: 1px solid #ccc; padding: 4px 12px; }
  </style>
</head>
<body>
  <h1>Pedidos en vivo</h1>
  <table>
    <thead><tr><th>Id</th><th>Cliente</th><th>Total</th><th>Estado</th></tr></thead>
    <tbody id="filas"></tbody>
  </table>
  <p id="ultimo"></p>

  <script>
    // 1. Al abrir la página, pedir por REST los pedidos que ya existen.
    cargarPedidos();

    async function cargarPedidos() {
      const respuesta = await fetch("/api/v1/pedidos");   // GET /api/v1/pedidos
      const pedidos = await respuesta.json();              // el cuerpo, convertido de JSON a objetos
      for (const p of pedidos) {
        pintar(p);
      }
    }

    // 2. Después, quedarse escuchando los avisos por STOMP.
    //    Cada aviso es: {"tipo":"CREADO","id":1,"cliente":"Ana","total":25.5,"estado":"RECIBIDO"}
    const cliente = new StompJs.Client({ brokerURL: "ws://" + location.host + "/ws" });
    cliente.onConnect = function () {
      cliente.subscribe("/topic/pedidos", function (mensaje) {
        const aviso = JSON.parse(mensaje.body);
        pintar(aviso);
        document.getElementById("ultimo").textContent = "Último aviso: " + aviso.tipo + " del pedido " + aviso.id;
      });
    };
    cliente.activate();

    // Pinta una fila de la tabla. Si ya existe una fila con id="pedido-1", la reescribe; si no, la crea.
    function pintar(p) {
      let fila = document.getElementById("pedido-" + p.id);
      if (fila === null) {
        fila = document.createElement("tr");
        fila.id = "pedido-" + p.id;
        document.getElementById("filas").appendChild(fila);
      }
      fila.innerHTML = "";                                   // vacía la fila
      for (const valor of [p.id, p.cliente, p.total, p.estado]) {
        const celda = document.createElement("td");
        celda.textContent = valor;
        fila.appendChild(celda);
      }
    }
  </script>
</body>
</html>
```

Qué hace el JavaScript:

1. **Al abrirse, pide los pedidos por REST** (`fetch`) y pinta una fila por pedido. Sin esto, un panel abierto tarde estaría vacío hasta el siguiente cambio.
2. **Después se suscribe a `/topic/pedidos`**. Cada aviso trae el pedido entero, así que se pinta igual que los de REST.
3. **`pintar(p)`** busca la fila con `id="pedido-1"`: si existe la **reescribe** (cambio de estado); si no, la **crea** (pedido nuevo). Cada celda se rellena con `textContent`.

**Comprueba:** con el panel abierto, crea un pedido con Bruno: aparece en la tabla sin recargar.

### Paso 9 · Pruébalo con Bruno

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

Las peticiones 3, 6 y 7 fallan antes de publicar o dentro de la transacción: nunca hay *commit* y `AFTER_COMMIT` no avisa.

### Paso 10 · Con PostgreSQL

Añade `application-postgres.properties` y `compose.yaml` como en [Bases de datos: H2 y PostgreSQL](#bases-de-datos-h2-y-postgresql), con la base de datos `pedidos`. Arranca PostgreSQL y la aplicación con el perfil `postgres`, y repite las peticiones 1, 2 y 4.

**Comprueba:** para la aplicación y vuelve a arrancarla con el perfil `postgres`: los pedidos **siguen ahí** (con H2 se habrían borrado). El panel los muestra al abrirse, gracias al `fetch` del paso 8.

!!! success "Comprobaciones del W4"
    - [ ] Las dos pestañas del panel se actualizan a la vez.
    - [ ] Una petición que falla (`400`, `404` o `409`) no produce aviso.
    - [ ] El servicio no importa nada de WebSocket ni de HTTP.
    - [ ] Funciona igual con H2 y con PostgreSQL, sin tocar el código Java.
    - [ ] Con PostgreSQL, los pedidos sobreviven a un reinicio.

---

## W5 · Marcador en directo

:material-account: **Lo haces tú, con menos ayuda.** Es el W4 aplicado a otro caso, más una tarea que se ejecuta sola cada pocos segundos. Aquí tienes el enunciado, los pasos y las piezas nuevas; el resto lo escribes tú siguiendo el W4.

**Proyecto:** artefacto `marcador` · dependencias *Spring Web*, *WebSocket*, *Spring Data JPA*, *Validation*, *H2 Database* y *PostgreSQL Driver*.

### El encargo

Un club deportivo tiene una pantalla en la cafetería con los partidos que se están jugando. Un empleado apunta los goles (para nosotros, con **Bruno**) y la pantalla se actualiza **sola**. Además, cualquiera puede abrir en el móvil la página de **un** partido y seguir solo ese.

El tiempo está **simulado**: cada **5 segundos reales** pasa **1 minuto** de partido. Al llegar al **minuto 90**, el partido termina solo.

```mermaid
flowchart LR
    E["Bruno"] -- "POST /api/v1/partidos/{id}/goles" --> S[PartidoService]
    R["Reloj<br/>@Scheduled cada 5 s"] -- "avanzarMinuto()" --> S
    S -. "PartidoEvento" .-> N["NotificadorPartidos<br/>AFTER_COMMIT"]
    N -- "/topic/partidos" --> P1["Pantalla<br/>index.html"]
    N -- "/topic/partidos.{id}" --> P2["Un partido<br/>partido.html?id=1"]
```

### El modelo

**`Partido`** (entidad JPA):

| Campo | Tipo | Notas |
|---|---|---|
| `id` | `Long` | Generado |
| `local`, `visitante` | `String` | Obligatorios. `local` es palabra reservada en algunas bases de datos: ponle `@Column(name = "equipo_local")` |
| `golesLocal`, `golesVisitante` | `int` | Empiezan en 0 |
| `minuto` | `int` | Empieza en 0 |
| `estado` | `EstadoPartido` | `EN_JUEGO` al crearlo; `FINALIZADO` al terminar |

Además, `enum Equipo { LOCAL, VISITANTE }` y `enum EstadoPartido { EN_JUEGO, FINALIZADO }`.

### La API REST

| Método y ruta | Cuerpo / parámetros | Respuesta | Errores |
|---|---|---|---|
| `GET /api/v1/partidos` | — | `200` con la lista | — |
| `GET /api/v1/partidos/{id}` | — | `200` con el partido | `404` |
| `POST /api/v1/partidos` | `{"local": "Real Madrid", "visitante": "Atlético"}` | `201` | `400` si falta un equipo |
| `POST /api/v1/partidos/{id}/goles?equipo=LOCAL` | `equipo`: `LOCAL` o `VISITANTE` | `200` | `404`; `409` si está finalizado |
| `POST /api/v1/partidos/{id}/finalizar` | — | `200` | `404`; `409` si ya estaba finalizado |

Ejemplo de partido en JSON:

```json
{ "id": 1, "local": "Real Madrid", "visitante": "Atlético",
  "golesLocal": 2, "golesVisitante": 1, "minuto": 37, "estado": "EN_JUEGO" }
```

### Los avisos

Endpoint `/ws`, *broker* en `/topic`. Cada vez que algo cambia se envía un `PartidoEvento` con el tipo y el partido **completo**:

```json
{ "tipo": "GOL", "partido": { "id": 1, "local": "Real Madrid", "golesLocal": 2, "...": "..." } }
```

| Tipo | Cuándo | Destinos |
|---|---|---|
| `CREADO` | Se crea un partido | `/topic/partidos` y `/topic/partidos.{id}` |
| `GOL` | Se marca un gol | los dos |
| `MINUTO` | El reloj avanza un minuto | los dos |
| `FINAL` | Se finaliza a mano o al llegar al 90 | los dos |

### Los pasos

1. **Modelo y repositorio.** Los dos `enum`, la entidad `Partido` con métodos `marcar(Equipo)`, `avanzarMinuto()`, `finalizar()` y `finalizado()`, y `PartidoRepository` con `List<Partido> findByEstado(EstadoPartido estado)`.
2. **DTO, evento y excepciones.** `PartidoRequest` (con `@NotBlank`), `PartidoResponse` (con un `of(Partido)` como en el W4), `record PartidoEvento(String tipo, PartidoResponse partido)`, y `PartidoNotFoundException` (`404`) y `PartidoFinalizadoException` (`409`).
3. **El servicio.** Como el del W4: `@Transactional`, lanza sus excepciones y publica un `PartidoEvento` en cada cambio. Métodos `crear`, `todos`, `porId`, `gol`, `finalizar` y `avanzarMinuto`. Este último recorre los partidos en juego:

    ```java
    @Transactional
    public void avanzarMinuto() {
        for (Partido p : repo.findByEstado(EstadoPartido.EN_JUEGO)) {
            p.avanzarMinuto();
            if (p.getMinuto() >= 90) {
                p.finalizar();
                eventos.publishEvent(new PartidoEvento("FINAL", PartidoResponse.of(p)));
            } else {
                eventos.publishEvent(new PartidoEvento("MINUTO", PartidoResponse.of(p)));
            }
        }
    }
    ```

4. **El reloj (lo nuevo).** Una clase que **llama al servicio** cada 5 segundos. `@Scheduled(fixedRate = 5000)` hace que Spring ejecute el método cada 5000 ms, **sin que nadie lo llame**. Para que funcione, añade **`@EnableScheduling`** a la clase `MarcadorApplication`.

    ```java
    import org.springframework.scheduling.annotation.Scheduled;
    import org.springframework.stereotype.Component;

    /** Cada 5 segundos pasa un minuto de partido. Llama al servicio: no toca las entidades. */
    @Component
    public class Reloj {

        private final PartidoService service;

        public Reloj(PartidoService service) {
            this.service = service;
        }

        @Scheduled(fixedRate = 5000)      // cada 5000 ms; hace falta @EnableScheduling en la aplicación
        public void tic() {
            service.avanzarMinuto();
        }
    }
    ```

5. **El controlador REST**, con las rutas de la tabla.
6. **STOMP y el notificador**, como en el W4, enviando a `/topic/partidos` y a `/topic/partidos.` + id.
7. **Las dos páginas** (abajo, completas).
8. **PostgreSQL**: `application-postgres.properties` (base de datos `marcador`, `ddl-auto=update`) y `compose.yaml`.

### Las páginas

**`static/index.html`: la pantalla de la cafetería.** Igual que el panel del W4: carga los partidos por REST, se suscribe a `/topic/partidos` y pinta una fila por partido. Lo nuevo: cuando llega un `GOL`, la fila se pone verde dos segundos (`setTimeout` ejecuta una función pasado un tiempo).

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W5 · Pantalla de partidos</title>
  <!-- La librería stompjs (cliente STOMP para el navegador), desde internet -->
  <script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
    td, th { border: 1px solid #ccc; padding: 6px 12px; text-align: center; }
    .gol { background: lightgreen; }
  </style>
</head>
<body>
  <h1>Partidos en directo</h1>
  <table>
    <thead><tr><th>Id</th><th>Local</th><th>Resultado</th><th>Visitante</th><th>Minuto</th><th>Estado</th></tr></thead>
    <tbody id="filas"></tbody>
  </table>
  <p>Para seguir un solo partido: <code>partido.html?id=1</code></p>

  <script>
    // 1. Al abrir la página: los partidos que ya existen, por REST.
    cargarPartidos();

    async function cargarPartidos() {
      const respuesta = await fetch("/api/v1/partidos");
      const partidos = await respuesta.json();
      for (const p of partidos) {
        pintar(p);
      }
    }

    // 2. Los avisos por STOMP. Cada aviso es {"tipo":"GOL","partido":{...el partido completo...}}
    const cliente = new StompJs.Client({ brokerURL: "ws://" + location.host + "/ws" });
    cliente.onConnect = function () {
      cliente.subscribe("/topic/partidos", function (mensaje) {
        const aviso = JSON.parse(mensaje.body);
        const fila = pintar(aviso.partido);
        if (aviso.tipo === "GOL") {
          fila.className = "gol";                                         // se ilumina…
          setTimeout(function () { fila.className = ""; }, 2000);       // …y a los 2 segundos se apaga
        }
      });
    };
    cliente.activate();

    // Pinta (o repinta) la fila de un partido y la devuelve.
    function pintar(p) {
      let fila = document.getElementById("partido-" + p.id);
      if (fila === null) {
        fila = document.createElement("tr");
        fila.id = "partido-" + p.id;
        document.getElementById("filas").appendChild(fila);
      }
      fila.innerHTML = "";
      const valores = [p.id, p.local, p.golesLocal + " - " + p.golesVisitante, p.visitante, p.minuto + "'", p.estado];
      for (const valor of valores) {
        const celda = document.createElement("td");
        celda.textContent = valor;
        fila.appendChild(celda);
      }
      return fila;
    }
  </script>
</body>
</html>
```

**`static/partido.html?id=1`: un solo partido.** Lee el `id` de la URL, carga ese partido por REST (si no existe, `respuesta.ok` es `false`) y se suscribe **solo** a `/topic/partidos.1`. Muestra el resultado en grande y una lista con los goles y el final.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W5 · Un partido</title>
  <!-- La librería stompjs (cliente STOMP para el navegador), desde internet -->
  <script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
    #resultado { font-size: 4em; font-weight: bold; text-align: center; }
  </style>
</head>
<body>
  <h1 id="titulo">Partido</h1>
  <div id="resultado">0 - 0</div>
  <p id="minuto"></p>
  <ul id="mensajes"></ul>
  <p><a href="index.html">Volver a la pantalla</a></p>

  <script>
    // 0. El id del partido va en la URL: partido.html?id=1
    const id = new URLSearchParams(location.search).get("id") || "1";

    // 1. El estado actual, por REST.
    cargarPartido();

    async function cargarPartido() {
      const respuesta = await fetch("/api/v1/partidos/" + id);
      if (!respuesta.ok) {                                  // 404: no existe
        document.getElementById("titulo").textContent = "No existe el partido " + id;
        return;
      }
      pintar(await respuesta.json());
    }

    // 2. Los avisos de ESTE partido solo: /topic/partidos.1
    const cliente = new StompJs.Client({ brokerURL: "ws://" + location.host + "/ws" });
    cliente.onConnect = function () {
      cliente.subscribe("/topic/partidos." + id, function (mensaje) {
        const aviso = JSON.parse(mensaje.body);
        pintar(aviso.partido);
        if (aviso.tipo === "GOL" || aviso.tipo === "FINAL") {
          const p = aviso.partido;
          mostrar(p.minuto + "' · " + aviso.tipo + " · " + p.golesLocal + " - " + p.golesVisitante, "");
        }
      });
    };
    cliente.activate();

    function pintar(p) {
      document.getElementById("titulo").textContent = p.local + " - " + p.visitante;
      document.getElementById("resultado").textContent = p.golesLocal + " - " + p.golesVisitante;
      if (p.estado === "FINALIZADO") {
        document.getElementById("minuto").textContent = "Final";
      } else {
        document.getElementById("minuto").textContent = "Minuto " + p.minuto;
      }
    }

    // Añade una línea a la lista de mensajes. clase: "" (normal) o el nombre de una clase CSS.
    function mostrar(texto, clase) {
      const li = document.createElement("li");    // crea un <li> vacío
      li.textContent = texto;                      // le pone el texto (textContent: nunca interpreta HTML)
      li.className = clase;
      document.getElementById("mensajes").appendChild(li);   // lo añade al final de la lista
    }
  </script>
</body>
</html>
```

### Pruébalo con Bruno

Con la pantalla abierta en dos pestañas y `partido.html?id=1` en otra: crea dos partidos; gol del local y del visitante en el 1; consulta el 1; finaliza el 1; gol en el 1 (`409`); consulta el 99 (`404`); crea un partido sin equipos (`400`). Deja otro partido en juego y mira cómo avanza el minuto.

### Criterios de aceptación

- [ ] Dos pantallas abiertas ven el mismo marcador al mismo tiempo.
- [ ] `partido.html?id=1` solo recibe los avisos del partido 1.
- [ ] El minuto avanza solo y el partido termina en el 90.
- [ ] Marcar en un partido finalizado da `409` y no avisa.
- [ ] `PartidoService` no importa nada de WebSocket ni de HTTP.
- [ ] Funciona con H2 y con PostgreSQL; con PostgreSQL, los partidos siguen ahí al reiniciar.

---

## W6 · Votación en directo

:material-account: **Lo haces tú, con menos ayuda.** Juntas lo del W3 (STOMP en los dos sentidos, errores solo a quien envía) con lo del W4 (REST que avisa por STOMP). Sin base de datos: en memoria.

**Proyecto:** artefacto `votacion` · dependencias *Spring Web*, *WebSocket* y *Validation*.

### El encargo

Una profesora quiere hacer preguntas rápidas en clase. Ella crea la pregunta con sus opciones y la **abre** (con **Bruno**); los alumnos votan desde el móvil y el **proyector** muestra las barras de resultados moviéndose a la vez. Cuando la **cierra**, ya no se puede votar.

```mermaid
sequenceDiagram
    participant Prof as Profesora (Bruno)
    participant S as Servidor
    participant A as Alumno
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

### Lo que se envía: el recuento

Cada vez que algo cambia, todos reciben el **recuento** completo:

```json
{
  "id": 1, "pregunta": "¿Qué te ha resultado más difícil?", "abierta": true, "total": 5,
  "opciones": [
    { "opcion": "WebSockets", "votos": 1, "porcentaje": 20.0 },
    { "opcion": "STOMP",      "votos": 3, "porcentaje": 60.0 },
    { "opcion": "Eventos",    "votos": 1, "porcentaje": 20.0 }
  ]
}
```

Son tres `record`: `Recuento(Long id, String pregunta, boolean abierta, int total, List<OpcionRecuento> opciones)`, `OpcionRecuento(String opcion, int votos, double porcentaje)` y `Voto(String opcion)`, que es lo que envía el alumno.

### La API REST (la profesora)

| Método y ruta | Cuerpo | Respuesta | Errores |
|---|---|---|---|
| `POST /api/v1/votaciones` | `{"pregunta": "...", "opciones": ["A", "B", "C"]}` | `201` con el recuento (cerrada) | `400`: sin pregunta, menos de 2 o más de 6 opciones, opciones repetidas |
| `GET /api/v1/votaciones` | — | `200` con todos los recuentos | — |
| `GET /api/v1/votaciones/{id}` | — | `200` | `404` |
| `POST /api/v1/votaciones/{id}/abrir` | — | `200` y **aviso** a `/topic/votaciones.{id}` | `404` |
| `POST /api/v1/votaciones/{id}/cerrar` | — | `200` y **aviso** | `404` |

### Los destinos STOMP (alumnos y proyector)

Endpoint `/ws`, prefijo `/app`, *broker* en `/topic` y `/queue`.

| Operación | Destino | Qué pasa |
|---|---|---|
| `SEND` | `/app/votaciones.{id}.votar` con `{"opcion": "STOMP"}` | Se registra el voto y el recuento va a `/topic/votaciones.{id}` |
| `SUBSCRIBE` | `/app/votaciones.{id}` | Devuelve **una vez**, solo a quien se suscribe, el recuento actual |
| `SUBSCRIBE` | `/topic/votaciones.{id}` | Cada recuento nuevo (votos, abrir, cerrar) |
| `SUBSCRIBE` | `/user/queue/errores` | Los errores de **mis** votos |

### Reglas del voto

1. **Un voto por conexión STOMP** (una pestaña = una conexión). Si vota otra vez: `Ya has votado en esta votación`, solo a él.
2. No se puede votar en una votación **cerrada**, ni una opción que **no existe**, ni en una votación que no existe: error solo a quien votó.
3. Un voto rechazado **no** cambia el recuento ni avisa al resto.
4. El recuento es **exacto aunque voten muchos a la vez**.

### Los pasos

1. **Los `record`** del recuento y el voto, y `VotacionRequest(@NotBlank String pregunta, @NotNull @Size(min = 2, max = 6) List<@NotBlank String> opciones)`.
2. **Las excepciones:** `VotacionNotFoundException` (`404`) y `VotacionInvalidaException` (`400`) con `@ResponseStatus`, y `VotoInvalidoException` **sin** `@ResponseStatus`: esa no va a HTTP, va por STOMP.
3. **El servicio, en memoria.** Todos sus métodos públicos son **`synchronized`** (como el historial del W3): si votan 30 alumnos a la vez, los votos se cuentan uno detrás de otro y no se pierde ninguno. Dentro, cada votación guarda su pregunta, si está abierta, un `LinkedHashMap<String, Integer>` opción → votos y un `Set<String>` con las sesiones que ya han votado. El método clave:

    ```java
    public synchronized Recuento votar(Long id, String sesion, String opcion) {
        Votacion v = buscar(id);                       // VotacionNotFoundException si no existe
        if (!v.abierta) throw new VotoInvalidoException("La votación " + id + " está cerrada");
        if (!v.votos.containsKey(opcion)) throw new VotoInvalidoException("La opción «" + opcion + "» no existe");
        if (v.sesionesQueHanVotado.contains(sesion)) throw new VotoInvalidoException("Ya has votado en esta votación");
        v.sesionesQueHanVotado.add(sesion);
        v.votos.put(opcion, v.votos.get(opcion) + 1);
        return recuento(v);
    }
    ```

    El porcentaje con un decimal: `Math.round(votos * 1000.0 / total) / 10.0` (y `0` si `total` es 0).

4. **El controlador STOMP.** Lo nuevo es **saber quién vota**: cada conexión STOMP tiene un identificador que llega en la cabecera `simpSessionId`, y se recoge con `@Header`:

    ```java
    @MessageMapping("/votaciones.{id}.votar")
    public void votar(@DestinationVariable Long id, Voto voto, @Header("simpSessionId") String sesion) {
        Recuento r = service.votar(id, sesion, voto.opcion());
        stomp.convertAndSend("/topic/votaciones." + id, r);
    }
    ```

    Añade un `@SubscribeMapping("/votaciones.{id}")` que devuelva el recuento actual, y un `@MessageExceptionHandler` + `@SendToUser("/queue/errores")` para `VotoInvalidoException` y `VotacionNotFoundException`, como en el W3.

5. **El controlador REST** de la profesora, con el **mismo** servicio. Abrir y cerrar envían el recuento a `/topic/votaciones.{id}` con `SimpMessagingTemplate`, para que las páginas activen o desactiven los botones.
6. **Las páginas** (abajo, completas).

### Las páginas

**`static/alumno.html?id=1`.** Al conectar se suscribe a sus errores, al recuento inicial y a los cambios. `pintar` crea **un botón por opción** (desactivado si la votación está cerrada); cada botón llama a `votar(opcion)`, que hace `publish`.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W6 · Votar</title>
  <!-- La librería stompjs (cliente STOMP para el navegador), desde internet -->
  <script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
    button { display: block; width: 100%; margin: 8px 0; padding: 12px; font-size: 1.2em; }
    .error { color: red; }
  </style>
</head>
<body>
  <h1 id="pregunta">Cargando…</h1>
  <p id="estado"></p>
  <div id="opciones"></div>
  <p id="aviso"></p>

  <script>
    // 0. El id de la votación va en la URL: alumno.html?id=1
    const id = new URLSearchParams(location.search).get("id") || "1";

    const cliente = new StompJs.Client({ brokerURL: "ws://" + location.host + "/ws" });
    cliente.onConnect = function () {
      // 1. Mis errores (ya has votado, votación cerrada…): solo me llegan a mí.
      cliente.subscribe("/user/queue/errores", function (mensaje) {
        avisar(mensaje.body, "error");
      });
      // 2. El recuento actual: llega UNA vez, al suscribirme (@SubscribeMapping).
      cliente.subscribe("/app/votaciones." + id, function (mensaje) {
        pintar(JSON.parse(mensaje.body));
      });
      // 3. Cada cambio (un voto, abrir, cerrar): le llega a todos.
      cliente.subscribe("/topic/votaciones." + id, function (mensaje) {
        pintar(JSON.parse(mensaje.body));
      });
    };
    cliente.activate();

    // Dibuja la pregunta y un botón por opción. Los botones se desactivan si está cerrada.
    // r es el recuento: {"id":1,"pregunta":"...","abierta":true,"total":3,"opciones":[{"opcion":"STOMP","votos":2,...}]}
    function pintar(r) {
      document.getElementById("pregunta").textContent = r.pregunta;
      document.getElementById("estado").textContent = r.abierta ? "Votación abierta" : "Votación cerrada";
      const div = document.getElementById("opciones");
      div.innerHTML = "";
      for (const o of r.opciones) {
        const boton = document.createElement("button");
        boton.textContent = o.opcion;
        boton.disabled = !r.abierta;
        boton.onclick = function () {
          votar(o.opcion);
        };
        div.appendChild(boton);
      }
    }

    // Envía el voto: SEND /app/votaciones.1.votar con {"opcion": "STOMP"}
    function votar(opcion) {
      cliente.publish({
        destination: "/app/votaciones." + id + ".votar",
        body: JSON.stringify({ opcion: opcion })
      });
      avisar("Voto enviado: " + opcion, "");
    }

    function avisar(texto, clase) {
      const p = document.getElementById("aviso");
      p.textContent = texto;
      p.className = clase;
    }
  </script>
</body>
</html>
```

**`static/proyector.html?id=1`.** Solo escucha. Por cada opción pinta una barra con la etiqueta HTML **`<progress max="100" value="60">`**, que dibuja la barra sin necesidad de CSS.

```html
<!doctype html>
<html lang="es">
<head>
  <meta charset="utf-8">
  <title>W6 · Proyector</title>
  <!-- La librería stompjs (cliente STOMP para el navegador), desde internet -->
  <script src="https://cdn.jsdelivr.net/npm/@stomp/stompjs@7/bundles/stomp.umd.min.js"></script>
  <style>
    body { font-family: sans-serif; max-width: 700px; margin: 30px auto; }
    progress { width: 60%; height: 28px; }
    p { font-size: 1.3em; }
  </style>
</head>
<body>
  <h1 id="pregunta">Cargando…</h1>
  <p id="estado"></p>
  <div id="barras"></div>

  <script>
    const id = new URLSearchParams(location.search).get("id") || "1";

    // El proyector solo escucha: el recuento inicial y cada cambio.
    const cliente = new StompJs.Client({ brokerURL: "ws://" + location.host + "/ws" });
    cliente.onConnect = function () {
      cliente.subscribe("/app/votaciones." + id, function (mensaje) {
        pintar(JSON.parse(mensaje.body));
      });
      cliente.subscribe("/topic/votaciones." + id, function (mensaje) {
        pintar(JSON.parse(mensaje.body));
      });
    };
    cliente.activate();

    // Una línea por opción con una barra <progress> (va de 0 a 100) y el texto "2 votos · 66.7 %".
    function pintar(r) {
      document.getElementById("pregunta").textContent = r.pregunta;
      document.getElementById("estado").textContent = (r.abierta ? "Abierta" : "Cerrada") + " · " + r.total + " votos";
      const div = document.getElementById("barras");
      div.innerHTML = "";
      for (const o of r.opciones) {
        const linea = document.createElement("p");
        const barra = document.createElement("progress");
        barra.max = 100;
        barra.value = o.porcentaje;
        linea.textContent = o.opcion + " ";
        linea.appendChild(barra);
        linea.appendChild(document.createTextNode(" " + o.votos + " votos · " + o.porcentaje + " %"));
        div.appendChild(linea);
      }
    }
  </script>
</body>
</html>
```

### Pruébalo

Con Bruno: crea la votación, ábrela, consulta su recuento y ciérrala; prueba los errores de creación (opciones repetidas, una sola opción) y una votación inexistente. Con el navegador: el proyector y **cinco** pestañas de alumno votando; vota dos veces desde la misma pestaña; abre el proyector tarde.

### Criterios de aceptación

- [ ] Con cinco pestañas votando, el proyector muestra el total correcto.
- [ ] Votar dos veces desde la misma pestaña solo cuenta una vez, y el error sale solo en esa pestaña.
- [ ] Votar en una votación cerrada da error solo al que vota.
- [ ] Al abrir o cerrar con Bruno, los botones se activan o desactivan sin recargar.
- [ ] Al abrir el proyector tarde, aparece el recuento actual.
- [ ] El controlador REST y el controlador STOMP usan el **mismo** servicio.
