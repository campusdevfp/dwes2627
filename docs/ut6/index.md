# UT6 — Servicios web: WebSockets y GraphQL

**18 h · 18 sesiones · Trimestre 2.º** · **RA7**

> Desarrolla servicios web reutilizables y accesibles mediante protocolos web, verificando su funcionamiento.

---

## Cómo está organizada

La unidad tiene **dos partes** para cada tema: primero la **teoría**, con los conceptos, diagramas y ejemplos cortos, y después **seis laboratorios**, cada uno un proyecto Spring Boot pequeño. Se alternan: uno lo hace el **profesor en clase** y el siguiente lo haces **tú**, aplicando lo mismo a otro caso. El último de cada bloque es **opcional**.

```mermaid
flowchart LR
    T1["Teoría<br/>WebSockets"] --> L1["Laboratorios<br/>WebSockets"]
    L1 --> T2["Teoría<br/>GraphQL"]
    T2 --> L2["Laboratorios<br/>GraphQL"]
```

### Teoría

| | Tema | Qué se aprende |
|:-:|---|---|
| **1** | [WebSockets](01-websockets.md) | Polling, SSE y WebSocket · el `101` · WebSocket directo y **STOMP** · avisar con eventos y `AFTER_COMMIT` |
| **2** | [GraphQL](02-graphql.md) | REST frente a GraphQL · el **esquema** · *query*, *mutation* y *subscription* · resolutores · el **N+1** y `@BatchMapping` · errores con tipo |

### Laboratorios

Cada laboratorio es un **proyecto Spring Boot pequeño y nuevo**: no se arrastra código de uno a otro.

| Bloque | Lo hace el profesor | Lo haces tú | Lo haces tú, con proyecto base | Opcional |
|---|---|---|---|---|
| [**WebSockets**](03-laboratorios-websockets.md) | W1 · Eco · W3 · Chat por salas con STOMP | W2 · Chat con difusión | W4 · Avisos en vivo de una API REST · W5 · Marcador en directo | W6 · Votación en directo |
| [**GraphQL**](04-laboratorios-graphql.md) | G1 · Primer esquema y consultas · G3 · Relaciones con JPA y el N+1 | G2 · Mutaciones y errores · G4 · Suscripciones y filtros | G5 · Películas y reseñas | G6 · Subasta en vivo |

Cada laboratorio que haces tú añade **una o dos ideas nuevas**: lo imprescindible está marcado y el resto son ampliaciones. En W4, W5 y G5 partes de un **proyecto base** con la API REST y JPA ya hechas. Los laboratorios con base de datos funcionan con **H2** y, como ampliación, con **PostgreSQL**. El JavaScript de las páginas de prueba está explicado al principio de los [laboratorios de WebSockets](03-laboratorios-websockets.md#el-javascript-que-vas-a-usar).

!!! success "Un servicio, varios transportes"
    ```mermaid
    flowchart LR
        REST["REST<br/>/api/v1/…"] --> S["@Service"]
        WS["WebSocket / STOMP<br/>/ws"] --> S
        GQL["GraphQL<br/>/graphql"] --> S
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
| **Bruno** | Actual | Peticiones **REST** y **GraphQL**, guardadas en colecciones |
| **Docker** (o PostgreSQL instalado) | Actual | PostgreSQL para los laboratorios con base de datos |
| **Navegador** | Cualquiera moderno | Las páginas de prueba, **GraphiQL** y las herramientas de desarrollo (pestaña **Red → WS**) |

---

## Al terminar sabrás hacer

Marca cada casilla cuando puedas hacerlo **sin mirar los apuntes**.

- [ ] Explicar cuándo conviene **polling, SSE o WebSocket**, y qué es el `101`.
- [ ] Montar un WebSocket **directo** y uno con **STOMP**, con varias salas y varios clientes a la vez.
- [ ] Avisar a los clientes conectados cuando una petición REST cambia datos, **sin acoplar el servicio** al transporte.
- [ ] Escribir un **esquema GraphQL** con consultas, mutaciones, `input`, `enum` y suscripciones.
- [ ] Resolver relaciones con `@SchemaMapping`, **detectar el N+1** y arreglarlo con `@BatchMapping`.
- [ ] Devolver errores GraphQL **con tipo** (`NOT_FOUND`, `BAD_REQUEST`).
- [ ] **Probar** cada transporte: páginas en varias pestañas, GraphiQL y colecciones de Bruno.

---

## Calendario

| Sesión | Contenido |
|:-:|---|
| 1 | Teoría · WebSockets §1.1–1.3 (polling, SSE, WebSocket, el `101`, WebSocket directo) · El JavaScript de los laboratorios |
| 2 | **W1** (el profesor) · **W2** (tú) |
| 3 | **W2** (final y ampliaciones) |
| 4 | Teoría · WebSockets §1.4–1.7 (STOMP, eventos, cliente en el navegador) · **W3** (el profesor) |
| 5 | **W4** (tú) · H2 y PostgreSQL |
| 6 | **W4** (final) |
| 7 | **W5** (tú) |
| 8 | **W5** (final y ampliaciones) · **W6** (opcional) |
| 9 | Teoría · GraphQL §2.1–2.4 (el problema, el esquema, las operaciones, Spring for GraphQL) · **G1** (el profesor) |
| 10 | **G2** (tú) · Teoría §2.6 (errores con significado) |
| 11 | Teoría · GraphQL §2.5 (el N+1) · **G3** (el profesor) |
| 12 | **G3** con PostgreSQL · Teoría §2.7 (suscripciones) |
| 13 | **G4** (tú) |
| 14 | **G4** (final) |
| 15 | **G5** (tú) |
| 16 | **G5** (final) |
| 17 | **G5** (ampliaciones) · **G6** (opcional) |
| 18 | Repaso: WebSockets y GraphQL sobre el mismo servicio |
