# UT5 — Spring Data con JPA y SQL

**28 h · 28 sesiones · Trimestre 1.º** · **RA6** · Evaluación: :material-laptop: **examen práctico (100 %)**

> Desarrolla aplicaciones web de acceso a almacenes de datos, aplicando medidas para mantener la seguridad y la integridad de la información.

---

## Temas

| | | Qué se aprende |
|:-:|---|---|
| **1** | [Spring Data y Spring Data JPA](01-spring-data-jpa-sql.md) | Conexión, entidades, identificadores, relaciones, `LAZY`, repositorios y JPQL |
| **2** | [Negociación de contenido y paginación](02-resultados-avanzados.md) | `Page`, `Pageable`, `Sort` y criterios combinables con `Specification` |
| **3** | [Referencia de Spring Data JPA](03-referencias.md) | **Para consultar**: JPA, Spring Data, Bean Validation y `@Transactional`, anotación a anotación |
| **4** | [Tres proyectos paso a paso](04-proyectos.md) | **A**: una 1:N · **B**: dos 1:N · **C**: tres tablas en cadena. CRUD completo, paginación y criterios, con H2 o PostgreSQL |
| **5** | [Ampliación · MongoDB](05-mongodb.md) | :material-star-outline: **No entra en el examen.** El mismo Spring Data, sobre una base de datos de documentos |

| | |
|---|---|
| [**Examen práctico**](examen.md) | **Dos enunciados** del formato del examen: uno de 2 tablas y otro de 3, con la rúbrica |
| [**Chuleta**](chuleta.md) | La de Spring Boot, **común a la UT4 y la UT5**, con colecciones y streams · **[PDF para el examen](../pdf/chuleta-spring.pdf)** |
| [**Transparencias**](transparencias.md) | Los temas 1 y 2 en 49 diapositivas, con paginación y ordenación al detalle · **[PDF](../archivos/ut5-transparencias-temas-1-2.pdf){ target="_blank" }** · `.pptx` |

!!! info "Cómo se usa cada tema"
    | | |
    |---|---|
    | **Temas 1 y 2** | La teoría, con los ejemplos del material de referencia del curso |
    | **Tema 3** | El diccionario de anotaciones, **para tenerlo abierto mientras programas** |
    | **Tema 4** | Donde se escribe de verdad: los tres proyectos, paso a paso. **A y B obligatorios**; C para quien quiera más |
    | **Tema 5** | **Ampliación**: se lee si te interesa. Ni entra en el examen ni tiene ejercicios |

!!! success "Lo que cambia respecto a la UT4"
    El repositorio deja de escribirse a mano: pasa a ser **una interfaz sin cuerpo**.

    | | Líneas del repositorio |
    |---|:-:|
    | UT3 · JDBC a mano | ~120 |
    | UT4 · `JdbcClient` + `RowMapper` | ~95 |
    | **UT5 · Spring Data JPA** | **0** |

    Las demás capas —controlador, servicio, DTOs, excepciones— **se escriben igual que en la UT4**.

---

## Cómo se evalúa

:material-laptop: **Examen práctico, 100 % de la nota de la unidad.** Cuatro horas, con el ordenador y **la [chuleta del examen práctico](../pdf/chuleta-practico.pdf) impresa** como única documentación.

**No empiezas con un folio en blanco.** Se te entrega **media aplicación funcionando**, con un ejemplo de cada cosa difícil, y tú replicas el patrón para el resto:

| ✅ Te lo dan hecho | ❌ Lo escribes tú |
|---|---|
| Configuración, datos y **los mapeadores** | **La entidad principal**, con su relación |
| **Una entidad entera**, como modelo | **Los DTOs** con sus validaciones |
| Del repositorio, **el `@EntityGraph` y el borrado lógico** | Los **métodos derivados** que faltan |
| **El `GET` del listado y el `sanear(Pageable)`** | **Los otros cinco endpoints** y el CRUD del servicio |
| **El buscador con la base y UN filtro resuelto** | **Los filtros que faltan** y las reglas |
| **El manejador de errores, completo** | **Añadir un manejador** |
| **Dos peticiones de Bruno resueltas** | Cinco peticiones más |

!!! warning "No hay `schema.sql`"
    El esquema lo genera Hibernate **desde tus entidades**, así que el modelo de datos es lo primero que se corrige.

### La rúbrica

| | Bloque | Puntos |
|---|---|:-:|
| 1 | **La entidad principal** y su relación | **2,0** |
| 2 | DTOs y validación | 1,0 |
| 3 | Repositorio | 1,0 |
| 4 | **El CRUD completo** | **2,0** |
| 5 | Reglas de negocio | 1,5 |
| 6 | **Criterios de búsqueda** | 1,5 |
| 7 | Paginación de los demás listados | 1,0 |
| 8 | El manejador de errores | 0,5 |
| 9 | Pruebas con Bruno | 0,5 |

Se aprueba con **5,0**, y **no hay bloques eliminatorios**: con la entidad, el CRUD y las reglas bien hechos ya se aprueba, aunque los filtros queden a medias. La rúbrica completa está en [Examen práctico](examen.md).

!!! info "Las pruebas se entregan con Bruno"
    No se piden tests de JUnit: se entrega una **colección de [Bruno](https://www.usebruno.com/)** —ficheros `.bru` que viajan con el proyecto— con las peticiones y comprobaciones que diga el enunciado. Se corrige ejecutando `bru run --env local` con tu API levantada.

!!! danger "Dos ítems que no se corrigen leyendo el código"
    **El N+1** se corrige con `show-sql=true`, pidiendo un listado paginado y **contando las líneas `Hibernate:`**: tienen que ser **dos**. El `@EntityGraph` viene dado, así que lo que se mira es que no lo hayas roto.

    **La paginación de los demás listados (1,0 pt)** se corrige lanzando `?sort=inventado`, `?size=99999` y `?page=500` **contra todos los listados**, no solo contra el que viene hecho.

!!! success "Cuatro horas, y lo que da tiempo"
    | | Qué | Tiempo |
    |:-:|---|:-:|
    | 1 | Leer los mapeadores y escribir **la entidad y los DTOs** | 50 min |
    | 2 | Completar el repositorio y las excepciones | 25 min |
    | 3 | **El servicio: CRUD y reglas** | 70 min |
    | 4 | **El controlador: los cinco endpoints** | 40 min |
    | 5 | Los filtros que faltan y paginar el segundo listado | 35 min |
    | 6 | El manejador y las cinco peticiones de Bruno | 20 min |
    | | | **4 h** |

---

## Antes de empezar

- [ ] Uno de los [proyectos de la UT4](../ut4/05-proyectos.md) funcionando: es el punto de partida literal.
- [ ] Repasa el [tema 4 de la UT4](../ut4/04-configuracion.md): los perfiles se dan por sabidos.
- [ ] Repasa [`Optional`](../ut2/05-excepciones-y-optional.md): `findById` devuelve uno.
- [ ] **Docker funcionando**, para la parte de PostgreSQL: `docker compose version`.
- [ ] **Bruno instalado**, y la línea de comandos: `npm install -g @usebruno/cli` y `bru --version`.
