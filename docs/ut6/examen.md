# Examen práctico — UT6 (RA7)

!!! danger "Esta página ES el examen"
    **El examen de la UT6 es uno de estos seis enunciados, con otro dominio.** Dos de **WebSockets**, dos de **GraphQL** y dos de **WebFlux**. No sabes cuál de los tres puntos te va a caer, así que hay que **haber hecho los laboratorios de los tres**. La [rúbrica](#rubrica-de-calificacion) del final es la misma con la que se corrige.

!!! success "Así es el examen"
    **Cuatro horas, con el ordenador.** Sin chuleta: se puede consultar la documentación oficial de Spring ([docs.spring.io](https://docs.spring.io)).

    **Se te da** un proyecto con la API REST y la persistencia **ya hechas y funcionando**:

    - si el enunciado es de **WebSockets** o **GraphQL**, un proyecto Spring MVC con JPA y H2;
    - si es de **WebFlux**, un proyecto **reactivo** (WebFlux + R2DBC + H2).

    **Añades tú** lo que pida el enunciado.

| Bloque | | Enunciado | La dificultad |
|---|:-:|---|---|
| **WebSockets** | WS1 | [Panel de cambios en vivo](#ws1-panel-de-cambios-en-vivo) | Eventos, `AFTER_COMMIT`, STOMP |
| | WS2 | [Salas de soporte](#ws2-salas-de-soporte) | Salas, historial, errores a un solo cliente |
| **GraphQL** | GQ1 | [Consultas, mutaciones y relaciones](#gq1-consultas-mutaciones-y-relaciones) | **`@BatchMapping`** y el N+1 |
| | GQ2 | [Filtros y suscripción](#gq2-filtros-y-suscripcion) | `input` de filtro y `Sinks.Many` |
| **WebFlux** | WF1 | [Cambios en *streaming*](#wf1-cambios-en-streaming) | SSE con `Sinks.Many`, rutas funcionales |
| | WF2 | [Integración con un servicio externo](#wf2-integracion-con-un-servicio-externo) | `WebClient`, paralelo, `timeout` y plan B |

!!! danger "Antes de empezar cualquiera de los seis"
    ```bash
    grep -rn "ResponseEntity\|HttpStatus" src/main/java/**/services/
    ```

    Si eso devuelve algo, el servicio está atado a HTTP y no es reutilizable: arréglalo antes de seguir.

!!! success "Reparto del tiempo"
    | | Qué | Tiempo |
    |:-:|---|:-:|
    | 1 | Leer el proyecto que te dan y arrancarlo | 20 min |
    | 2 | El evento o el esquema, y la conexión con el servicio | 40 min |
    | 3 | El transporte: *handler*, controlador STOMP, resolutores o endpoints reactivos | 90 min |
    | 4 | La página de prueba, GraphiQL o los `curl`, y depurar | 30 min |
    | 5 | Configuración por perfiles y orígenes | 20 min |
    | 6 | Dos tests | 30 min |
    | | | **3 h 50** |

---

# Bloque 1 · WebSockets

## WS1 · Panel de cambios en vivo

**Contexto.** La API de productos funciona. Un panel abierto en varios navegadores tiene que enterarse **al instante** de cada producto creado, modificado o borrado.

| # | Qué hay que construir |
|:-:|---|
| 1 | STOMP en **`/ws`**, con el broker en `/topic` |
| 2 | Cada cambio se publica en **`/topic/productos`** y en **`/topic/productos.{categoria}`** |
| 3 | `GET /panel.html`: tabla que se actualiza sola y un selector de categoría |
| 4 | `GET /api/v1/panel/conectados` → `{"conectados": 3}` |

**El mensaje:**

```json
{ "tipo": "CREADO", "producto": { "id": 7, "nombre": "Teclado", "categoria": "perifericos", "precio": 79.90 },
  "fecha": "2026-12-02T10:31:02" }
```

| # | Requisito | Se comprueba |
|:-:|---|---|
| R1 | El servicio **solo** cambia para publicar el evento | `git diff --stat` de los servicios |
| R2 | **`@TransactionalEventListener(AFTER_COMMIT)`**: un POST que da 400 o 409 **no avisa** | Se lanza y no llega nada |
| R3 | Se envía el **DTO**, no la entidad | Lectura del notificador |
| R4 | El contador de conectados es correcto al abrir y cerrar pestañas | `SessionConnectEvent` / `SessionDisconnectEvent` |
| R5 | Orígenes permitidos **por perfiles**, sin comodín en `prod` | Los dos `application-*.properties` |

## WS2 · Salas de soporte

**Contexto.** Un servicio de soporte tiene una sala por **incidencia abierta** en la API REST. Clientes y técnicos chatean en la sala de su incidencia.

| # | Qué hay que construir |
|:-:|---|
| 1 | `SEND /app/incidencias.{id}.mensaje` y difusión en `/topic/incidencias.{id}` |
| 2 | Al suscribirse, el **historial** de los últimos 30 mensajes de esa sala (`@SubscribeMapping`) |
| 3 | Si la incidencia no existe o está **cerrada**, el mensaje no se difunde y **solo quien lo envió** recibe el error en `/user/queue/errores` |
| 4 | Cuando la incidencia se cierra por REST, la sala recibe un mensaje de sistema «Incidencia cerrada» |
| 5 | `GET /soporte.html` con selector de incidencia |

| # | Requisito | Se comprueba |
|:-:|---|---|
| R1 | La comprobación de «existe y está abierta» la hace **el servicio que ya existe** | Lectura: no se duplica la lógica |
| R2 | El historial es **concurrente** y está limitado a 30 | Lectura y prueba con muchos mensajes |
| R3 | El aviso de cierre sale con **`AFTER_COMMIT`** | Un cierre que falla no avisa |
| R4 | Orígenes permitidos por perfiles | `application-*.properties` |

---

# Bloque 2 · GraphQL

## GQ1 · Consultas, mutaciones y relaciones

**Contexto.** La API REST de **cursos y alumnos** (un curso tiene muchos alumnos) funciona con JPA. Hay que ofrecer lo mismo por GraphQL.

| # | Qué hay que construir |
|:-:|---|
| 1 | `schema.graphqls` con `Query { cursos, curso(id) }`, `Mutation { crearCurso, matricular(cursoId, entrada) }` y los tipos `Curso`, `Alumno`, `input` y `enum` necesarios |
| 2 | `Curso.alumnos` y `Alumno.curso` resueltos **con `@BatchMapping`** |
| 3 | El campo calculado `Curso.plazasLibres` (capacidad menos matriculados) |
| 4 | Errores: curso inexistente → `NOT_FOUND`; curso lleno o datos inválidos → `BAD_REQUEST` |

| # | Requisito | Se comprueba |
|:-:|---|---|
| R1 | El controlador GraphQL **llama a los servicios existentes**, sin lógica de negocio propia | Lectura |
| R2 | `{ cursos { nombre alumnos { nombre } } }` hace **como mucho 2 consultas** | `show-sql=true`, se cuentan |
| R3 | `!`, `input` y `enum` bien usados | Lectura del esquema |
| R4 | `graphiql` encendido en `dev` y apagado en `prod` | Perfiles |

## GQ2 · Filtros y suscripción

**Contexto.** La API de **pedidos** funciona. Hay que consultarla por GraphQL con filtros y **escuchar en vivo** los cambios de estado.

| # | Qué hay que construir |
|:-:|---|
| 1 | `Query { pedidos(filtro: FiltroPedidos) }` con filtro opcional por estado, cliente (contiene) e importe mínimo |
| 2 | `Mutation { cambiarEstado(id, estado) }`, que usa el servicio existente |
| 3 | `Subscription { estadoCambiado(estado: EstadoPedido): Pedido }`, filtrando por estado si se indica |
| 4 | Errores con `ErrorType` |

| # | Requisito | Se comprueba |
|:-:|---|---|
| R1 | El servicio **solo** cambia para emitir el cambio (o publicar un evento) | `git diff --stat` |
| R2 | La suscripción se prueba con **dos pestañas** de GraphiQL y una mutación | Prueba en vivo |
| R3 | Un cambio que falla **no** se emite | Prueba en vivo |
| R4 | Test de la suscripción con `StepVerifier` | `./mvnw test` |

---

# Bloque 3 · WebFlux

## WF1 · Cambios en *streaming*

**Contexto.** La API reactiva de **reservas de salas** (WebFlux + R2DBC) funciona. Recepción quiere una pantalla que muestre las reservas **según se hacen**, sin recargar.

| # | Qué hay que construir |
|:-:|---|
| 1 | `GET /api/v1/reservas/stream` (**SSE**): cada reserva creada o cancelada, con `event: creada` o `event: cancelada` |
| 2 | `GET /api/v1/reservas/stream?sala=…`: solo las de esa sala |
| 3 | Los dos endpoints anteriores **en estilo funcional** (`RouterFunction`) |
| 4 | `GET /recepcion.html` con `EventSource` |

| # | Requisito | Se comprueba |
|:-:|---|---|
| R1 | El servicio **solo** cambia para emitir en un `Sinks.Many` (o publicar un evento) | `git diff --stat` |
| R2 | **Ningún `block()`** en todo el proyecto | `grep -rn "block()" src/main` |
| R3 | Al cerrar el cliente, el servidor deja de enviar (se ve en el log con `doOnCancel`) | Prueba en vivo |
| R4 | Una reserva que falla (solape de horario → `409`) **no** se emite | Prueba en vivo |
| R5 | Test del *stream* con `WebTestClient` + `StepVerifier` | `./mvnw test` |

## WF2 · Integración con un servicio externo

**Contexto.** La API reactiva de **pedidos** (WebFlux + R2DBC) funciona. Al consultar un pedido, hay que añadir el **coste de envío** y el **plazo de entrega** que dan dos servicios externos (se entrega un simulador en el puerto 8081).

| # | Qué hay que construir |
|:-:|---|
| 1 | `GET /api/v1/pedidos/{id}/detalle`: el pedido + envío + plazo, llamando a los dos servicios **en paralelo** con `WebClient` |
| 2 | Si un servicio tarda más de **1 s** o falla, se devuelve el pedido igual, con ese dato a `null` y un campo `avisos` que lo indica |
| 3 | `GET /api/v1/pedidos/detalle?ids=1,2,3`: los detalles de varios pedidos **en *streaming*** (NDJSON) |

| # | Requisito | Se comprueba |
|:-:|---|---|
| R1 | Las dos llamadas van **en paralelo**: el detalle tarda lo del servicio más lento, no la suma | Se mide con `curl -w` |
| R2 | `timeout`, reintento con *backoff* para el `503`, y plan B | Lectura y prueba con el simulador |
| R3 | La URL del simulador va en la configuración, **por perfiles** | `application-*.properties` |
| R4 | **Ningún `block()`** | `grep` |
| R5 | Test con `MockWebServer`: un servicio caído y el pedido llega igual | `./mvnw test` |

---

## Rúbrica de calificación

**Una sola rúbrica para los seis enunciados**, con el bloque 2 desglosado según el punto que toque. Sobre 10 puntos.

### Bloque 1 · Reutilización — 2,0 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 1.1 | `git diff --stat` de los servicios → **solo la publicación del evento o la emisión** *(o vacío)* | **1,0** |
| 1.2 | `git diff --stat` de los repositorios → **vacío** | 0,5 |
| 1.3 | `grep -rn "ResponseEntity\|HttpStatus" src/main/java/**/services/` → **vacío** | 0,5 |

!!! danger "Es el 20 % de la nota y se corrige antes de abrir ningún fichero"
    El RA7 dice literalmente *«servicios web **reutilizables**»*. **Este bloque no puede quedar en 0.**

### Bloque 2 · El punto que toque — 5,0 puntos

=== "WebSockets"

    | | Se comprueba con | Puntos |
    |---|---|:-:|
    | 2.1 | Configuración STOMP correcta (endpoint, prefijos, broker) | 0,6 |
    | 2.2 | Destinos bien usados: `/app` para enviar, `/topic` para difundir, `/user/queue` para un solo cliente | 0,8 |
    | 2.3 | **`@TransactionalEventListener(AFTER_COMMIT)`**: un cambio que falla **no avisa** | **1,0** |
    | 2.4 | Se envía el **DTO** | 0,4 |
    | 2.5 | Estructuras **concurrentes** (sesiones, historial, contadores) | 0,6 |
    | 2.6 | Los requisitos propios del enunciado | **1,6** |

=== "GraphQL"

    | | Se comprueba con | Puntos |
    |---|---|:-:|
    | 2.1 | Esquema correcto: `!`, `input` para entradas, `enum` | 0,8 |
    | 2.2 | **`@BatchMapping` medido** con `show-sql`. 2–3 consultas → total; 1+N → **0** *(GQ1)* · **Suscripción** con `Sinks.Many` y filtro *(GQ2)* | **1,4** |
    | 2.3 | Excepciones traducidas a **`ErrorType`** con mensaje útil | 0,6 |
    | 2.4 | Los resolutores **llaman al servicio**, sin lógica propia | 0,6 |
    | 2.5 | Los requisitos propios del enunciado | **1,6** |

=== "WebFlux"

    | | Se comprueba con | Puntos |
    |---|---|:-:|
    | 2.1 | Todo es reactivo de punta a punta; **ningún `block()`** | **1,0** |
    | 2.2 | `map` y `flatMap` bien usados; errores con `switchIfEmpty`/`onErrorResume` | 0,8 |
    | 2.3 | El *streaming* (SSE o NDJSON) con el tipo de contenido correcto *(WF1)* · Llamadas **en paralelo** con `Mono.zip` *(WF2)* | 1,0 |
    | 2.4 | Cancelación *(WF1)* · `timeout`, reintento y plan B *(WF2)* | 0,6 |
    | 2.5 | Los requisitos propios del enunciado | **1,6** |

### Bloque 3 · Pruebas de funcionamiento — 1,0 punto

| | Se comprueba con | Puntos |
|---|---|:-:|
| 3.1 | La página de prueba, GraphiQL o los `curl` funcionan **tal cual** se entregan | 0,6 |
| 3.2 | `README.md` con cómo arrancar y **cómo probar** (URL, consultas o `curl`) | 0,4 |

### Bloque 4 · Configuración — 1,0 punto

| | Se comprueba con | Puntos |
|---|---|:-:|
| 4.1 | Perfiles `dev` y `prod` con lo propio del punto (orígenes, GraphiQL, URL del servicio externo) | 0,6 |
| 4.2 | En `prod`, sin comodines en los orígenes permitidos y sin consolas de desarrollo | 0,4 |

### Bloque 5 · Tests — 1,0 punto

| | Se comprueba con | Puntos |
|---|---|:-:|
| 5.1 | `./mvnw clean test` acaba en **BUILD SUCCESS**. Tests comentados → **0 en el bloque** | 0,2 |
| 5.2 | **Un test del funcionamiento**: llega el aviso *(WS)*, una consulta con `GraphQlTester` *(GQL)* o un `StepVerifier` del flujo *(WF)* | 0,5 |
| 5.3 | **Un test de error**: un fallo no avisa *(WS)*, `NOT_FOUND` *(GQL)*, servicio caído o 404 *(WF)* | 0,3 |

!!! danger "Penalizaciones — se restan del total"
    | | |
    |---|:-:|
    | Reescribir lógica de negocio en una clase del transporte | **−2,0** |
    | Avisar **dentro** de la transacción, sin `AFTER_COMMIT` *(WS)* | **−1,0** |
    | Enviar la **entidad** por WebSocket o GraphQL | **−1,0** |
    | Un `block()` en el código de WebFlux | **−1,0** |
    | Colecciones no concurrentes compartidas entre hilos | **−0,5** |
    | Orígenes con comodín en `prod` | **−0,5** |

!!! success "Nota mínima"
    Se aprueba con **5,0**, y **el bloque 1 no puede quedar en 0**.

!!! info "Orden de corrección"
    1. `./mvnw clean test` → bloque 5.1.
    2. **Los comandos del bloque 1.**
    3. Arrancar con `dev` y probar en vivo:
        - **WebSocket:** dos pestañas, un cambio correcto y uno que falla.
        - **GraphQL:** GraphiQL, una consulta con relación (contar consultas) o una suscripción en dos pestañas.
        - **WebFlux:** `curl -N` del *stream*, o el detalle con el simulador encendido y apagado.
    4. Leer el código del transporte → bloque 2.
    5. Los pasos del `README`, tal cual → bloque 3.
    6. Arrancar con `prod` → bloque 4.

    Se entrega comprimido **sin `target/` ni `datos/`**.
