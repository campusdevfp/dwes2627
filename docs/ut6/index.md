# UT6 — Servicios web: WebSockets, GraphQL y WebFlux

**18 h · 18 sesiones · Trimestre 2.º** · **RA7** · Evaluación: :material-laptop: **examen práctico (100 %)**

> Desarrolla servicios web reutilizables y accesibles mediante protocolos web, verificando su funcionamiento.

---

## Cómo está organizada

La unidad tiene **dos partes**: primero la **teoría práctica** de cada punto, con diagramas y ejemplos cortos, y después los **laboratorios**, paso a paso, del más sencillo al más complicado. Al final de cada bloque hay **dos laboratorios propuestos**, del mismo nivel que los últimos, que haces tú sin guía.

```mermaid
flowchart LR
    T1["Teoría<br/>WebSockets"] --> L1["Laboratorios<br/>WebSockets"]
    T2["Teoría<br/>GraphQL"] --> L2["Laboratorios<br/>GraphQL"]
    T3["Teoría<br/>WebFlux"] --> L3["Laboratorios<br/>WebFlux"]
    L1 --> E["Examen práctico"]
    L2 --> E
    L3 --> E
```

### Teoría práctica

| | Tema | Qué se aprende |
|:-:|---|---|
| **1** | [WebSockets](01-websockets.md) | Polling, SSE y WebSocket · el `101` · WebSocket directo y **STOMP** · avisar con eventos y `AFTER_COMMIT` |
| **2** | [GraphQL](02-graphql.md) | REST frente a GraphQL · el **esquema** · *query*, *mutation* y *subscription* · resolutores · el **N+1** y `@BatchMapping` |
| **3** | [WebFlux](03-webflux.md) | Bloqueante frente a reactivo · **`Mono` y `Flux`** · operadores · **SSE** · **R2DBC** · **`WebClient`** |

### Laboratorios

Cada laboratorio es un **proyecto Spring Boot pequeño y nuevo**: no se arrastra código de uno a otro.

| Bloque | Sencillos (guiados) | Más complicados (guiados) | Propuestos (sin guía) |
|---|---|---|---|
| [**WebSockets**](04-laboratorios-websockets.md) | W1 · Eco · W2 · Chat con difusión | W3 · Chat por salas con STOMP · W4 · Avisos en vivo de una API REST | WP1 · Marcador en directo · WP2 · Votación en directo |
| [**GraphQL**](05-laboratorios-graphql.md) | G1 · Primer esquema y consultas · G2 · Mutaciones y errores | G3 · Relaciones con JPA y el N+1 · G4 · Suscripciones y filtros | GP1 · Películas y reseñas · GP2 · Subasta en vivo |
| [**WebFlux**](06-laboratorios-webflux.md) | F1 · `Mono`, `Flux` y operadores · F2 · *Streaming* con SSE | F3 · CRUD reactivo con R2DBC · F4 · `WebClient` en paralelo | FP1 · Cotizaciones en directo · FP2 · Agregador de viajes |

!!! success "Un servicio, varios transportes"
    ```mermaid
    flowchart LR
        REST["REST<br/>/api/v1/…"] --> S["@Service"]
        WS["WebSocket<br/>/ws/…"] --> S
        GQL["GraphQL<br/>/graphql"] --> S
        SSE["SSE / WebFlux<br/>text/event-stream"] --> S
        S --> R["Repositorio"]
    ```

    Lo que pide el RA7 son servicios web **reutilizables**: el mismo servicio se ofrece por varios transportes **sin cambiar su lógica**. En todos los laboratorios el servicio no sabe por dónde le llaman.

---

## Lo que necesitas

| | Versión | Para qué |
|---|---|---|
| **JDK** | 21 o superior | Lenguaje |
| **Spring Boot** | 3.5.x | Todos los laboratorios ([start.spring.io](https://start.spring.io), Maven, Java 21) |
| **IntelliJ IDEA** o VS Code | La de la UT4 | |
| **Postman** | Actual | Peticiones REST, **WebSocket** y **GraphQL** |
| **Navegador** | Cualquiera moderno | Las páginas de prueba y las herramientas de desarrollo (pestaña **Red → WS**) |
| **`curl`** | El del sistema | Probar SSE con `curl -N` |

---

## Al terminar sabrás hacer

Marca cada casilla cuando puedas hacerlo **sin mirar los apuntes**.

- [ ] Explicar cuándo conviene **polling, SSE o WebSocket**, y qué es el `101`.
- [ ] Montar un WebSocket **directo** y uno con **STOMP**, con varias salas y varios clientes a la vez.
- [ ] Avisar a los clientes conectados cuando una petición REST cambia datos, **sin acoplar el servicio** al transporte.
- [ ] Escribir un **esquema GraphQL** con consultas, mutaciones, `input`, `enum` y suscripciones.
- [ ] Resolver relaciones con `@SchemaMapping`, **detectar el N+1** y arreglarlo con `@BatchMapping`.
- [ ] Explicar la diferencia entre **bloqueante y reactivo**, y entre **`Mono` y `Flux`**.
- [ ] Hacer un endpoint de ***streaming*** con SSE, un **CRUD reactivo** con R2DBC y llamadas en paralelo con **`WebClient`**.
- [ ] **Probar** cada transporte: navegador, Postman, GraphiQL, `curl` y tests.

---

## Cómo se evalúa

:material-laptop: **Examen práctico, 100 % de la nota de la unidad.** Se te da un proyecto con la API REST y la persistencia ya hechas, y añades **uno de los tres puntos** de la unidad: WebSocket, GraphQL o WebFlux, según el enunciado.

| | Bloque | Puntos |
|---|---|:-:|
| 1 | **Reutilización: el servicio no cambia** | **2,0** |
| 2 | **El punto que toque** (WebSocket, GraphQL o WebFlux) | **5,0** |
| 3 | Pruebas de funcionamiento (página, GraphiQL, `curl` o Postman) | 1,0 |
| 4 | Configuración (perfiles, orígenes permitidos) | 1,0 |
| 5 | Tests | 1,0 |

Se aprueba con **5,0**. Los enunciados de ejemplo y la rúbrica completa están en [Examen práctico](examen.md).

---

## Calendario

| Sesión | Contenido |
|:-:|---|
| 1 | Teoría · WebSockets §1.1–1.3 (el `101`, WebSocket directo) |
| 2 | Teoría · WebSockets §1.3–1.7 (STOMP, eventos, cliente) · **W1** |
| 3 | **W2** · **W3** |
| 4 | **W4** |
| 5 | **WP1** o **WP2** |
| 6 | Teoría · GraphQL §2.1–2.4 (esquema, operaciones, resolutores) · **G1** |
| 7 | **G2** · Teoría §2.5–2.6 (N+1, errores) |
| 8 | **G3** |
| 9 | Teoría §2.7 (suscripciones) · **G4** |
| 10 | **GP1** o **GP2** |
| 11 | Teoría · WebFlux §3.1–3.3 (modelo, `Mono`/`Flux`, operadores) · **F1** |
| 12 | Teoría §3.4–3.5 (controladores, SSE) · **F2** |
| 13 | Teoría §3.6 (R2DBC) · **F3** |
| 14 | Teoría §3.7 (`WebClient`) · **F4** |
| 15 | **FP1** o **FP2** |
| 16 | Un enunciado de [examen](examen.md) de práctica |
| 17 | Repaso: los tres transportes y el criterio de reutilización |
| 18 | :material-laptop: **Examen práctico** |
