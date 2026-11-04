# Examen práctico — UT5 (RA6)

!!! danger "Esta página ES el examen"
    **El examen de la UT5 es uno de estos dos enunciados, con otro dominio.** Misma estructura, mismo material entregado y misma calificación.

    Es **el examen de la UT4 más Spring Data JPA**: las mismas capas y los mismos códigos de estado, pero con entidades, repositorios generados por Spring Data y **paginación, ordenación y criterios** en el listado.

| | Enunciado | Tablas | La relación |
|:-:|---|:-:|---|
| **E1** | [Biblioteca](#e1-biblioteca) | **2** | Una 1:N: una editorial tiene muchos libros |
| **E2** | [Tienda](#e2-tienda) | **3** | Dos 1:N sobre la misma tabla: categoría y proveedor |

---

## El punto de partida: qué recibes y qué escribes

**Recibes un proyecto que arranca y se conecta a la base de datos.** Esto es exactamente lo que hay dentro, fichero a fichero:

| | Fichero | Estado | Qué tienes que hacer con él |
|:-:|---|:-:|---|
| 1 | `pom.xml` · `data-jpa`, `validation`, H2 y PostgreSQL | ✅ **Hecho** | Nada |
| 2 | `application.properties` y los perfiles `dev` / `postgres` / `prod` | ✅ **Hecho** | Nada |
| 3 | `compose.yaml` para PostgreSQL | ✅ **Hecho** | Nada |
| 4 | `data.sql` y `data-postgres.sql` con datos de prueba | ✅ **Hecho** | Nada |
| 5 | `…ApiApplication.java` | ✅ **Hecho** | Nada |
| 6 | **Los mapeadores** de las tres clases | ✅ **Hecho** | **Leerlos: son la especificación de tus entidades.** No se tocan |
| 7 | `common/GlobalExceptionHandler.java` | ⚠️ **A medias** | Escribir los **4 mensajes** y **añadir un manejador** |
| 8 | `bruno/bruno.json` y `bruno/environments/local.bru` | ✅ **Hecho** | Nada |
| 9 | `bruno/01-listar.bru` y `bruno/02-crear.bru` | ✅ **Hechos, como ejemplo** | Copiar su forma para los tuyos |
| 10 | **Las entidades** | ❌ **Vacío** | **Escribirlas** |
| 11 | **Los DTOs** | ❌ **Vacío** | **Escribirlos**, con sus validaciones |
| 12 | **Los repositorios** | ❌ **Vacío** | **Escribirlos**: derivadas, `@EntityGraph` y `JpaSpecificationExecutor` |
| 13 | **Las excepciones** | ❌ **Vacío** | **Escribirlas**, con `@ResponseStatus` |
| 14 | **Los servicios** | ❌ **Vacío** | **Escribirlos**: CRUD, reglas y **los filtros** |
| 15 | **Los controladores** | ❌ **Vacío** | **Escribirlos**, con **paginación saneada** |
| 16 | **El resto de la colección de Bruno** | ❌ **Vacío** | **Escribirla**: las peticiones del punto 9 de tu enunciado |

!!! danger "El proyecto NO compila al abrirlo, y es a propósito"
    Los mapeadores usan clases que todavía no existen. **Ese es tu punto de partida:**

    ```
    cannot find symbol: class Libro
    cannot find symbol: class LibroResponse
    ```

    De esos errores sale **el nombre de cada clase que tienes que crear**, qué constructores necesita, qué `getters` y `setters`, y **qué relaciones hay y en qué dirección**.

    **Quince minutos leyendo los mapeadores al principio ahorran una hora de peleas con el compilador.**

!!! warning "No hay `schema.sql`"
    El esquema lo genera Hibernate **desde tus entidades**. El punto 2 de cada enunciado dice cómo tienen que quedar las tablas: **eso es lo que se compara**.

!!! info "Lo que NO se pide"
    Ni tests de JUnit, ni `@OneToOne`, ni `@ManyToMany`, ni herencia de entidades, ni caché, ni transacciones de varias tablas. **Solo `@ManyToOne`**, que es lo trabajado en los proyectos.

**Se entrega** comprimido, sin `target/` ni `datos/`, con la carpeta `bruno/` dentro y un `README.md` de diez líneas que diga cómo arrancar con cada motor.

## Condiciones

| | |
|---|---|
| Documentación permitida | **La chuleta de la unidad impresa**. Nada más |
| Defensa oral | **No hay**: se corrige el código, la salida de las peticiones y la colección de Bruno |
| Nota mínima | **5,0**, y el bloque de paginación no puede quedar en 0 |

---

## El `GlobalExceptionHandler` entregado

**Está a medias a propósito.** Compila y funciona, pero los mensajes están sin escribir y **falta un manejador entero**, distinto en cada enunciado.

```java title="common/GlobalExceptionHandler.java · ENTREGADO INCOMPLETO"
@RestControllerAdvice
public class GlobalExceptionHandler {

    /** 400 con los errores campo a campo. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentNotValidException.class)
    public Map<String, Object> validacion(MethodArgumentNotValidException ex) {
        Map<String, String> campos = new LinkedHashMap<>();
        for (var error : ex.getBindingResult().getFieldErrors()) {
            campos.put(error.getField(), error.getDefaultMessage());
        }
        return Map.of("status", 400,
                "error", "",                        // TODO 1 · escribe el mensaje
                "campos", campos);
    }

    /** 400 cuando el JSON no se puede ni leer. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public Map<String, Object> jsonIlegible() {
        return Map.of("status", 400,
                "error", "");                       // TODO 2 · escribe el mensaje
    }

    /** 400 cuando /recurso/abc intenta convertirse en un Long. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public Map<String, Object> tipoMalo(MethodArgumentTypeMismatchException ex) {
        return Map.of("status", 400,
                "error", "");                       // TODO 3 · usa ex.getName()
    }

    /** 409 cuando salta una restriccion de la tabla: UNIQUE, CHECK, FK. */
    @ResponseStatus(HttpStatus.CONFLICT)
    @ExceptionHandler(DataIntegrityViolationException.class)
    public Map<String, Object> integridad() {
        return Map.of("status", 409,
                "error", "");                       // TODO 4 · escribe el mensaje
    }

    // TODO 5 · FALTA UN MANEJADOR ENTERO.
    //          Cual es, lo dice el punto 7 de tu enunciado.
}
```

## La colección de Bruno entregada

[Bruno](https://www.usebruno.com/) es un cliente de API de código abierto: las peticiones son **ficheros de texto `.bru`** que viajan con el proyecto y se versionan en Git.

```
bruno/
├── bruno.json
├── environments/local.bru
├── 01-listar.bru
└── 02-crear.bru
```

```json title="bruno/bruno.json · entregado"
{
  "version": "1",
  "name": "examen-ut5",
  "type": "collection"
}
```

```
# bruno/environments/local.bru · entregado
vars {
  baseUrl: http://localhost:8080
  apiPath: /api/v1
}
```

```
# bruno/01-listar.bru · ENTREGADO como ejemplo resuelto
meta {
  name: Listar paginado
  type: http
  seq: 1
}

get {
  url: {{baseUrl}}{{apiPath}}/libros?page=0&size=3&sort=titulo,asc
  body: none
  auth: none
}

assert {
  res.status: eq 200
  res.body.totalElements: gte 1
}

tests {
  test("devuelve como mucho 3 elementos", function() {
    expect(res.getStatus()).to.equal(200);
    expect(res.getBody().content.length).to.be.at.most(3);
  });

  test("trae los metadatos de paginacion", function() {
    const b = res.getBody();
    expect(b).to.have.property("totalElements");
    expect(b).to.have.property("totalPages");
    expect(b.number).to.equal(0);
  });
}
```

```
# bruno/02-crear.bru · ENTREGADO como ejemplo resuelto
meta {
  name: Crear
  type: http
  seq: 2
}

post {
  url: {{baseUrl}}{{apiPath}}/libros
  body: json
  auth: none
}

body:json {
  {
    "isbn": "9788437604947",
    "titulo": "El Jarama",
    "autor": "Sanchez Ferlosio",
    "paginas": 320,
    "editorial": "CATEDRA"
  }
}

script:post-response {
  bru.setVar("creadoId", res.getBody().id);
}

assert {
  res.status: eq 201
}

tests {
  test("devuelve 201 y la cabecera Location", function() {
    expect(res.getStatus()).to.equal(201);
    expect(res.getHeader("location")).to.be.a("string");
  });
}
```

| Bloque | Para qué |
|---|---|
| `meta` | Nombre y **orden** (`seq`) dentro de la colección |
| `get` / `post` / `patch` / `delete` | El verbo y la URL, con las variables del entorno |
| `body:json` | El cuerpo de la petición |
| `assert` | Comprobaciones de una línea: `eq`, `neq`, `gt`, `gte` |
| `tests` | Comprobaciones con código: `res.getStatus()`, `res.getBody()`, `res.getHeader(...)` |
| `script:post-response` | Guardar datos para la siguiente: `bru.setVar("creadoId", …)` |

```bash
npm install -g @usebruno/cli
cd bruno && bru run --env local        # con la API levantada
```

---

# E1 · Biblioteca

Una API REST para los libros de una biblioteca, agrupados por editorial.

## 1 · Diagrama relacional

```mermaid
erDiagram
    EDITORIALES ||--o{ LIBROS : "publica"

    EDITORIALES {
        bigint id PK "IDENTITY"
        varchar_60 nombre "NOT NULL, UNIQUE"
        varchar_60 pais "NOT NULL"
    }

    LIBROS {
        bigint id PK "IDENTITY"
        varchar_13 isbn "NOT NULL, UNIQUE"
        varchar_200 titulo "NOT NULL"
        varchar_150 autor "NOT NULL"
        int paginas "NOT NULL, mayor que 0"
        decimal precio "NOT NULL, 2 decimales"
        bigint editorial_id FK "NOT NULL"
        boolean is_deleted "NOT NULL, por defecto false"
        timestamp created_at "NOT NULL"
        timestamp updated_at "NOT NULL"
    }
```

## 2 · Definición de las tablas

**No escribes este SQL: lo tiene que generar Hibernate desde tus entidades.**

```sql
CREATE TABLE editoriales (
    id      BIGINT      NOT NULL AUTO_INCREMENT,
    nombre  VARCHAR(60) NOT NULL,
    pais    VARCHAR(60) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_editorial_nombre UNIQUE (nombre)
);

CREATE TABLE libros (
    id            BIGINT        NOT NULL AUTO_INCREMENT,
    isbn          VARCHAR(13)   NOT NULL,
    titulo        VARCHAR(200)  NOT NULL,
    autor         VARCHAR(150)  NOT NULL,
    paginas       INT           NOT NULL,
    precio        DECIMAL(10,2) NOT NULL,
    editorial_id  BIGINT        NOT NULL,
    is_deleted    BOOLEAN       NOT NULL,
    created_at    TIMESTAMP,
    updated_at    TIMESTAMP,
    PRIMARY KEY (id),
    CONSTRAINT uk_libro_isbn   UNIQUE (isbn),
    CONSTRAINT fk_libro_editorial FOREIGN KEY (editorial_id) REFERENCES editoriales (id)
);

CREATE INDEX idx_libro_titulo  ON libros (titulo);
CREATE INDEX idx_libro_deleted ON libros (is_deleted);
```

## 3 · Los mapeadores entregados

```java title="libros/mappers/LibroMapper.java · COMPLETO"
@Component
public class LibroMapper {

    /** Se lee getEditorial() DENTRO de la transaccion: la relacion es LAZY. */
    public LibroResponse toResponse(Libro l) {
        return new LibroResponse(
                l.getId(), l.getIsbn(), l.getTitulo(), l.getAutor(),
                l.getPaginas(), l.getPrecio(),
                l.getEditorial().getNombre(),
                l.getCreatedAt(), l.getUpdatedAt());
    }

    public List<LibroResponse> toResponse(List<Libro> libros) {
        return libros.stream().map(this::toResponse).toList();
    }

    /** POST: la editorial la resuelve el servicio por su NOMBRE. */
    public Libro toModel(LibroCreateRequest r, Editorial editorial) {
        return new Libro(r.isbn().trim(), r.titulo().trim(), r.autor().trim(),
                         r.paginas(), r.precio(), editorial);
    }

    /** PATCH: solo lo que llega distinto de null. El ISBN no se cambia. */
    public void parchear(Libro libro, LibroUpdateRequest r, Editorial editorial) {
        if (r.titulo()  != null) libro.setTitulo(r.titulo().trim());
        if (r.autor()   != null) libro.setAutor(r.autor().trim());
        if (r.paginas() != null) libro.setPaginas(r.paginas());
        if (r.precio()  != null) libro.setPrecio(r.precio());
        if (editorial   != null) libro.setEditorial(editorial);
    }
}
```

```java title="editoriales/mappers/EditorialMapper.java · COMPLETO"
@Component
public class EditorialMapper {

    public EditorialResponse toResponse(Editorial e, long numeroDeLibros) {
        return new EditorialResponse(e.getId(), e.getNombre(), e.getPais(), numeroDeLibros);
    }

    public Editorial toModel(EditorialCreateRequest r) {
        return new Editorial(r.nombre().trim().toUpperCase(), r.pais().trim());
    }
}
```

| Lo que ves en el mapeador | Lo que tienes que escribir |
|---|---|
| `new Libro(isbn, titulo, autor, paginas, precio, editorial)` | Constructor con **esos seis**, más el `protected` sin argumentos |
| `l.getEditorial().getNombre()` | `@ManyToOne(fetch = LAZY, optional = false)` hacia `Editorial` |
| `setTitulo`, `setAutor`, `setPaginas`, `setPrecio`, `setEditorial` | Esos cinco `setters`, y ninguno más |
| **No hay `setIsbn` ni `setId`** | El ISBN no se cambia después de crear |
| `LibroResponse(…, editorialNombre, …)` | **Nueve componentes**, y el de la editorial es **el nombre** |
| `toResponse(Editorial e, long numeroDeLibros)` | El servicio cuenta los libros **con una consulta**, no en Java |

## 4 · Las clases que tienes que escribir

| Paquete | Clase | Qué lleva |
|---|---|---|
| `editoriales/models` | **`Editorial`** | `@Entity`, `id`, `nombre` (único), `pais` · constructor `(nombre, pais)` |
| `libros/models` | **`Libro`** | `@Entity` con **`@ManyToOne` LAZY** hacia `Editorial` · constructor `(isbn, titulo, autor, paginas, precio, editorial)` |
| `libros/dto` | `LibroResponse` · `LibroCreateRequest` · `LibroUpdateRequest` | **9 / 6 / 5** componentes, con validaciones en los dos de entrada |
| `editoriales/dto` | `EditorialResponse` · `EditorialCreateRequest` | `EditorialResponse` lleva el **número de libros** |
| `libros/repositories` | **`LibrosRepository`** | `JpaRepository` + **`JpaSpecificationExecutor`** · derivadas con `AndDeletedFalse` · **`@EntityGraph`** · `@Modifying` del borrado lógico |
| `editoriales/repositories` | `EditorialesRepository` | `findByNombreIgnoreCase`, `existsByNombreIgnoreCase` |
| `libros/exceptions` | `LibroNotFoundException` · `LibroConflictException` · `LibroBadRequestException` | **404 · 409 · 400** con `@ResponseStatus` |
| `editoriales/exceptions` | `EditorialNotFoundException` · `EditorialConflictException` | 404 · 409 |
| `libros/services` | **`LibrosService` + `LibrosServiceImpl`** | CRUD, las reglas R1–R6 y **el buscador con los tres filtros** |
| `editoriales/services` | `EditorialesService` + `Impl` | CRUD y la R4 |
| `libros/controllers` | **`LibrosRestController`** | Los endpoints del punto 5 y el **`sanear(Pageable)`** |
| `editoriales/controllers` | `EditorialesRestController` | Idem |

**Son 16 ficheros.** Ninguno tiene más de 80 líneas, y los repositorios **no tienen cuerpo**.

## 5 · La API

| Método | Ruta | Devuelve |
|---|---|---|
| `GET` | `/api/v1/libros` · `?page=` `&size=` `&sort=` `&editorial=` `&titulo=` `&precioMax=` | **200** con una **página** |
| `GET` | `/api/v1/libros/{id}` | **200** con el libro |
| `POST` | `/api/v1/libros` | **201** + cabecera `Location` |
| `PATCH` | `/api/v1/libros/{id}` | **200** con el libro actualizado |
| `DELETE` | `/api/v1/libros/{id}` | **204** · borrado **lógico** |
| `GET` | `/api/v1/editoriales` · `?page=` `&size=` `&sort=` | **200** con una página |
| `GET` | `/api/v1/editoriales/{id}` | **200** con la editorial y su número de libros |
| `POST` | `/api/v1/editoriales` | **201** + `Location` |
| `DELETE` | `/api/v1/editoriales/{id}` | **204**, o **409** si tiene libros |

**Paginación obligatoria en los dos listados**, con `page`, `size` y `sort`, tope de 100 y lista blanca de campos ordenables.

**Los tres filtros de `/libros` son opcionales y se combinan**, así que van con `Specification`:

| Filtro | Qué hace |
|---|---|
| `?editorial=catedra` | Los de esa editorial, **sin distinguir mayúsculas** |
| `?titulo=jarama` | Los que **contienen** ese texto en el título, sin distinguir mayúsculas |
| `?precioMax=20` | Los de precio **menor o igual** |

## 6 · Reglas

| | Regla | Código |
|:-:|---|:-:|
| **R1** | `isbn` de 13 caracteres · `titulo` y `autor` no vacíos · `paginas` > 0 · `precio` > 0 | **400** |
| **R2** | El `isbn` y el `nombre` de la editorial no se repiten | **409** |
| **R3** | La editorial que manda el cliente tiene que existir | **400** |
| **R4** | Una editorial con libros **no se puede borrar** | **409** |
| **R5** | El borrado de libros es **lógico**, y los borrados **no aparecen en ningún listado** | — |
| **R6** | Un `id` que no existe, en cualquier endpoint | **404** |

## 7 · Lo que hay que completar del `GlobalExceptionHandler`

| | |
|---|---|
| **TODO 1 a 4** | Los cuatro mensajes, útiles y en castellano |
| **TODO 5** | **Un manejador de `PropertyReferenceException`** que devuelva **400** diciendo que ese campo de ordenación no existe, en vez del **500** que sale por defecto con `?sort=inventado` |

```java title="La firma, para no perder tiempo buscándola"
// org.springframework.data.mapping.PropertyReferenceException
// ex.getPropertyName() devuelve el campo que ha pedido el cliente
```

## 8 · Calificación posible

!!! info "Esta calificación es orientativa, no definitiva"
    Sirve para saber **dónde está el peso** mientras resuelves. La nota sale de la [rúbrica común](#rubrica-comun), que es la misma para los dos enunciados y desglosa cada ítem.

    **Si vas justo de tiempo, el orden de lo que se abandona** es: la colección de Bruno, el manejador nuevo y el tercer filtro. **Nunca** las entidades ni la paginación: ahí están 4 de los 10 puntos.

| | Qué se valora | Puntos |
|:-:|---|:-:|
| 1 | **Las entidades**: anotaciones, `@ManyToOne` `LAZY` y los constructores del mapeador | **2,0** |
| 2 | **Paginación y ordenación** en los dos listados, saneadas | **2,0** |
| 3 | **Los tres filtros con `Specification`**, combinables entre sí y con la paginación | **2,0** |
| 4 | **Repositorios JPA** sin implementación: derivadas, `@EntityGraph` y la `@Query` del recuento | **1,0** |
| 5 | Capas, DTOs y validación | **1,0** |
| 6 | Las reglas R1 a R6 y las excepciones propias | **1,0** |
| 7 | El `GlobalExceptionHandler` completado, con el manejador nuevo | **0,5** |
| 8 | La colección de **Bruno** del punto 9 | **0,5** |
| | | **10,0** |

## 9 · Pruebas con Bruno que hay que entregar

| | Fichero | Qué tiene que comprobar |
|:-:|---|---|
| 1 | `03-ordenar.bru` | **200** con `?sort=precio,desc`, y el primer elemento es el más caro |
| 2 | `04-sort-inventado.bru` | **400** con `?sort=noexiste` *(el TODO 5)*, **no 500** |
| 3 | `05-filtrar.bru` | **200** con `?editorial=catedra&precioMax=20`, y todos cumplen las dos cosas |
| 4 | `06-isbn-repetido.bru` | **409** al crear el mismo ISBN otra vez |
| 5 | `07-validacion.bru` | **400** con `paginas: 0`, y `campos.paginas` existe en la respuesta |
| 6 | `08-borrado-logico.bru` | **204** al borrar, y después el libro **no aparece** en el listado |
| 7 | `09-editorial-con-libros.bru` | **409** al borrar una editorial que tiene libros |

---

## Notas del E1

!!! danger "Los dos sitios donde se gana o se pierde este enunciado"
    **1 · El `@EntityGraph` del listado.** El mapeador lee `getEditorial()`, así que listar 20 libros sin él son **21 consultas**. Se cuenta con `show-sql=true`.

    ```java
    @EntityGraph(attributePaths = {"editorial"})
    Page<Libro> findByDeletedFalse(Pageable pageable);
    ```

    **2 · El recuento de libros por editorial.** Lo hace la base de datos, no un `stream`:

    ```java
    long countByEditorialIdAndDeletedFalse(Long editorialId);   // ✅ derivada del nombre
    ```

!!! warning "El `deleted = false` va en la `Specification` base"
    Si lo pones solo en algunos filtros, los libros borrados reaparecen en cuanto el cliente combina parámetros. La condición base se escribe **una vez**, antes de los `if`:

    ```java
    Specification<Libro> spec = (root, query, cb) -> cb.isFalse(root.get("deleted"));
    ```

---

# E2 · Tienda

Una API REST de productos, que pertenecen a **una categoría** y los sirve **un proveedor**.

## 1 · Diagrama relacional

```mermaid
erDiagram
    CATEGORIAS  ||--o{ PRODUCTOS : "agrupa"
    PROVEEDORES ||--o{ PRODUCTOS : "suministra"

    CATEGORIAS {
        bigint id PK "IDENTITY"
        varchar_40 nombre "NOT NULL, UNIQUE"
    }

    PROVEEDORES {
        bigint id PK "IDENTITY"
        varchar_80 nombre "NOT NULL, UNIQUE"
        varchar_9 cif "NOT NULL, UNIQUE"
        boolean activo "NOT NULL, por defecto true"
    }

    PRODUCTOS {
        bigint id PK "IDENTITY"
        varchar_20 sku "NOT NULL, UNIQUE"
        varchar_150 nombre "NOT NULL"
        decimal precio "NOT NULL, 2 decimales"
        int stock "NOT NULL, nunca negativo"
        bigint categoria_id FK "NOT NULL"
        bigint proveedor_id FK "NOT NULL"
        boolean is_deleted "NOT NULL, por defecto false"
        timestamp created_at "NOT NULL"
        timestamp updated_at "NOT NULL"
    }
```

!!! success "Son dos relaciones 1:N, no una N:M"
    `productos` tiene **dos claves ajenas**, una a cada tabla. En las entidades eso son **dos `@ManyToOne`**, y nada más:

    ```java
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "categoria_id", nullable = false)
    private Categoria categoria;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "proveedor_id", nullable = false)
    private Proveedor proveedor;
    ```

## 2 · Definición de las tablas

**No escribes este SQL: lo tiene que generar Hibernate desde tus entidades.**

```sql
CREATE TABLE categorias (
    id     BIGINT      NOT NULL AUTO_INCREMENT,
    nombre VARCHAR(40) NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_categoria_nombre UNIQUE (nombre)
);

CREATE TABLE proveedores (
    id     BIGINT      NOT NULL AUTO_INCREMENT,
    nombre VARCHAR(80) NOT NULL,
    cif    VARCHAR(9)  NOT NULL,
    activo BOOLEAN     NOT NULL,
    PRIMARY KEY (id),
    CONSTRAINT uk_proveedor_nombre UNIQUE (nombre),
    CONSTRAINT uk_proveedor_cif    UNIQUE (cif)
);

CREATE TABLE productos (
    id            BIGINT        NOT NULL AUTO_INCREMENT,
    sku           VARCHAR(20)   NOT NULL,
    nombre        VARCHAR(150)  NOT NULL,
    precio        DECIMAL(10,2) NOT NULL,
    stock         INT           NOT NULL,
    categoria_id  BIGINT        NOT NULL,
    proveedor_id  BIGINT        NOT NULL,
    is_deleted    BOOLEAN       NOT NULL,
    created_at    TIMESTAMP,
    updated_at    TIMESTAMP,
    PRIMARY KEY (id),
    CONSTRAINT uk_producto_sku UNIQUE (sku),
    CONSTRAINT fk_producto_categoria FOREIGN KEY (categoria_id) REFERENCES categorias (id),
    CONSTRAINT fk_producto_proveedor FOREIGN KEY (proveedor_id) REFERENCES proveedores (id)
);

CREATE INDEX idx_producto_nombre  ON productos (nombre);
CREATE INDEX idx_producto_deleted ON productos (is_deleted);
```

## 3 · Los mapeadores entregados

```java title="productos/mappers/ProductoMapper.java · COMPLETO"
@Component
public class ProductoMapper {

    /** Toca LAS DOS relaciones: el listado necesita traerlas en la misma consulta. */
    public ProductoResponse toResponse(Producto p) {
        return new ProductoResponse(
                p.getId(), p.getSku(), p.getNombre(), p.getPrecio(), p.getStock(),
                p.getCategoria().getNombre(),
                p.getProveedor().getNombre(),
                p.getCreatedAt(), p.getUpdatedAt());
    }

    public List<ProductoResponse> toResponse(List<Producto> productos) {
        return productos.stream().map(this::toResponse).toList();
    }

    /** POST: el servicio resuelve la categoria por NOMBRE y el proveedor por CIF. */
    public Producto toModel(ProductoCreateRequest r, Categoria categoria, Proveedor proveedor) {
        return new Producto(r.sku().trim().toUpperCase(), r.nombre().trim(),
                            r.precio(), r.stock(), categoria, proveedor);
    }

    /** PATCH: solo lo que llega distinto de null. El SKU no se cambia. */
    public void parchear(Producto p, ProductoUpdateRequest r,
                         Categoria categoria, Proveedor proveedor) {
        if (r.nombre() != null) p.setNombre(r.nombre().trim());
        if (r.precio() != null) p.setPrecio(r.precio());
        if (r.stock()  != null) p.setStock(r.stock());
        if (categoria  != null) p.setCategoria(categoria);
        if (proveedor  != null) p.setProveedor(proveedor);
    }
}
```

```java title="categorias/mappers/CategoriaMapper.java y proveedores/mappers/ProveedorMapper.java"
@Component
public class CategoriaMapper {

    public CategoriaResponse toResponse(Categoria c, long numeroDeProductos) {
        return new CategoriaResponse(c.getId(), c.getNombre(), numeroDeProductos);
    }

    public Categoria toModel(CategoriaCreateRequest r) {
        return new Categoria(r.nombre().trim().toUpperCase());
    }
}

@Component
public class ProveedorMapper {

    public ProveedorResponse toResponse(Proveedor p) {
        return new ProveedorResponse(p.getId(), p.getNombre(), p.getCif(), p.isActivo());
    }

    public Proveedor toModel(ProveedorCreateRequest r) {
        return new Proveedor(r.nombre().trim(), r.cif().trim().toUpperCase());
    }
}
```

| Lo que ves en el mapeador | Lo que tienes que escribir |
|---|---|
| `new Producto(sku, nombre, precio, stock, categoria, proveedor)` | Constructor con **esos seis**, más el `protected` sin argumentos |
| `p.getCategoria().getNombre()` y `p.getProveedor().getNombre()` | **Dos `@ManyToOne` `LAZY`**, los dos `optional = false` |
| `setNombre`, `setPrecio`, `setStock`, `setCategoria`, `setProveedor` | Esos cinco `setters` |
| **No hay `setSku`** | El SKU es inmutable |
| `ProductoResponse(…, categoriaNombre, proveedorNombre, …)` | **Nueve componentes** |
| `new Proveedor(nombre, cif)` | `activo` arranca en `true`, no entra en el constructor |

## 4 · Las clases que tienes que escribir

| Paquete | Clase | Qué lleva |
|---|---|---|
| `categorias/models` | **`Categoria`** | `@Entity`, `id`, `nombre` (único) · constructor `(nombre)` |
| `proveedores/models` | **`Proveedor`** | `@Entity`, `id`, `nombre`, `cif` (los dos únicos), `activo` · constructor `(nombre, cif)` |
| `productos/models` | **`Producto`** | `@Entity` con **DOS `@ManyToOne` LAZY**: `Categoria` y `Proveedor` · constructor `(sku, nombre, precio, stock, categoria, proveedor)` |
| `productos/dto` | `ProductoResponse` · `ProductoCreateRequest` · `ProductoUpdateRequest` | **9 / 6 / 5** componentes, con validaciones |
| `categorias/dto` y `proveedores/dto` | Sus `Response` y `CreateRequest` | `CategoriaResponse` lleva el **número de productos** |
| `productos/repositories` | **`ProductosRepository`** | `JpaRepository` + **`JpaSpecificationExecutor`** · **`@EntityGraph` con las DOS relaciones** · `@Modifying` del borrado lógico |
| `categorias/repositories` y `proveedores/repositories` | Sus repositorios | `findByNombreIgnoreCase`, `findByCifIgnoreCase`, `existsBy…` |
| `productos/exceptions` | `ProductoNotFoundException` · `ProductoConflictException` · `ProductoBadRequestException` | **404 · 409 · 400** |
| `categorias/exceptions` y `proveedores/exceptions` | Sus `NotFound` y `Conflict` | 404 · 409 |
| `productos/services` | **`ProductosService` + `ProductosServiceImpl`** | CRUD, las reglas R1–R6 y **el buscador con los cuatro filtros** |
| `categorias/services` y `proveedores/services` | Sus servicios | CRUD y la R5 |
| `productos/controllers` | **`ProductosRestController`** | Los endpoints del punto 5 y el **`sanear(Pageable)`** |
| `categorias/controllers` y `proveedores/controllers` | Sus controladores | Idem |

**Son 22 ficheros**, pero la mitad son `record` de cinco líneas. Los repositorios **no tienen cuerpo**.

## 5 · La API

| Método | Ruta | Devuelve |
|---|---|---|
| `GET` | `/api/v1/productos` · `?page=` `&size=` `&sort=` `&categoria=` `&proveedor=` `&nombre=` `&conStock=` | **200** con una **página** |
| `GET` | `/api/v1/productos/{id}` | **200** con el producto |
| `POST` | `/api/v1/productos` | **201** + cabecera `Location` |
| `PATCH` | `/api/v1/productos/{id}` | **200** con el producto actualizado |
| `DELETE` | `/api/v1/productos/{id}` | **204** · borrado **lógico** |
| `GET` | `/api/v1/categorias` · `?page=` `&size=` `&sort=` | **200** con una página |
| `GET` | `/api/v1/categorias/{id}` | **200** con la categoría y su número de productos |
| `POST` | `/api/v1/categorias` · `DELETE /{id}` | **201** · **204** o **409** si tiene productos |
| `GET` | `/api/v1/proveedores` · `?page=` `&size=` `&sort=` `&activo=` | **200** con una página |
| `POST` | `/api/v1/proveedores` · `DELETE /{id}` | **201** · **204** o **409** si tiene productos |

**Paginación obligatoria en los tres listados.**

**Los cuatro filtros de `/productos` son opcionales y se combinan:**

| Filtro | Qué hace |
|---|---|
| `?categoria=informatica` | De esa categoría, sin distinguir mayúsculas |
| `?proveedor=B12345678` | De ese proveedor, **buscado por su CIF** |
| `?nombre=tec` | Los que **contienen** ese texto |
| `?conStock=true` | Solo los que tienen `stock > 0` |

## 6 · Reglas

| | Regla | Código |
|:-:|---|:-:|
| **R1** | `sku` de 4 a 20 caracteres · `nombre` no vacío · `precio` > 0 · `stock` ≥ 0 · `cif` de 9 caracteres | **400** |
| **R2** | El `sku`, el `nombre` de la categoría y el `nombre` y `cif` del proveedor no se repiten | **409** |
| **R3** | La categoría y el proveedor que manda el cliente tienen que existir | **400** |
| **R4** | **No se puede dar de alta un producto de un proveedor inactivo** | **409** |
| **R5** | Una categoría o un proveedor con productos **no se pueden borrar** | **409** |
| **R6** | Un `id` que no existe, en cualquier endpoint | **404** |

## 7 · Lo que hay que completar del `GlobalExceptionHandler`

| | |
|---|---|
| **TODO 1 a 4** | Los cuatro mensajes, útiles y en castellano |
| **TODO 5** | **Un manejador de `NoHandlerFoundException`** que devuelva **404** con un mensaje que diga que esa ruta no existe |

```properties title="Y para que esa excepción llegue a tu manejador, hace falta esto"
spring.mvc.throw-exception-if-no-handler-found=true
spring.web.resources.add-mappings=false
```

## 8 · Calificación posible

!!! info "Esta calificación es orientativa, no definitiva"
    Sirve para saber **dónde está el peso** mientras resuelves. La nota sale de la [rúbrica común](#rubrica-comun), que es la misma para los dos enunciados y desglosa cada ítem.

    **Si vas justo de tiempo, el orden de lo que se abandona** es: la colección de Bruno, el manejador nuevo y el tercer filtro. **Nunca** las entidades ni la paginación: ahí están 4 de los 10 puntos.

| | Qué se valora | Puntos |
|:-:|---|:-:|
| 1 | **Las entidades**: **las dos relaciones `@ManyToOne` `LAZY`** y los constructores del mapeador | **2,0** |
| 2 | **Paginación y ordenación** en los tres listados, saneadas | **1,5** |
| 3 | **Los cuatro filtros con `Specification`**, combinables entre sí y con la paginación | **2,0** |
| 4 | **Repositorios JPA** sin implementación, con el `@EntityGraph` de **las dos** relaciones | **1,5** |
| 5 | Capas, DTOs y validación | **1,0** |
| 6 | Las reglas R1 a R6 y las excepciones propias | **1,0** |
| 7 | El `GlobalExceptionHandler` completado, con el manejador nuevo | **0,5** |
| 8 | La colección de **Bruno** del punto 9 | **0,5** |
| | | **10,0** |

## 9 · Pruebas con Bruno que hay que entregar

| | Fichero | Qué tiene que comprobar |
|:-:|---|---|
| 1 | `03-ordenar.bru` | **200** con `?sort=precio,desc`, y el primero es el más caro |
| 2 | `04-filtrar-doble.bru` | **200** con `?categoria=informatica&conStock=true`, y ninguno tiene `stock` 0 |
| 3 | `05-filtrar-proveedor.bru` | **200** con `?proveedor=B12345678`, y todos traen ese proveedor |
| 4 | `06-sku-repetido.bru` | **409** |
| 5 | `07-validacion.bru` | **400** con `precio: -1`, y `campos.precio` existe |
| 6 | `08-proveedor-inactivo.bru` | **409** al dar de alta un producto de un proveedor inactivo |
| 7 | `09-ruta-inexistente.bru` | **404** al pedir `/api/v1/noexiste` *(el TODO 5)* |

---

## Notas del E2

!!! danger "El `@EntityGraph` tiene que traer LAS DOS relaciones"
    El mapeador toca `getCategoria()` **y** `getProveedor()`. Con 20 productos y sin esto son **41 consultas**:

    ```java
    @EntityGraph(attributePaths = {"categoria", "proveedor"})
    Page<Producto> findByDeletedFalse(Pageable pageable);
    ```

    Se comprueba contando las líneas `Hibernate:` del log con `?size=20`: tienen que ser **dos**.

!!! success "Los filtros navegan por las dos relaciones"
    ```java
    // por el NOMBRE de la categoria
    cb.equal(cb.upper(root.get("categoria").get("nombre")), valor.toUpperCase())

    // por el CIF del proveedor
    cb.equal(root.get("proveedor").get("cif"), valor.toUpperCase())
    ```

    `root.get("categoria").get("nombre")` genera el `JOIN` solo. No hay que escribirlo.

!!! warning "La R4 se comprueba en el servicio, no con una anotación"
    Que el proveedor esté activo es **una regla de negocio**: se mira después de buscarlo y antes de guardar.

    ```java
    var proveedor = buscarProveedorPorCif(request.proveedor());
    if (!proveedor.isActivo()) {
        throw new ProductoConflictException(
                "El proveedor " + proveedor.getNombre() + " no está activo");
    }
    ```

---

# Rúbrica común

**Igual para los dos enunciados y para el examen.** Sobre 10 puntos.

## Bloque 1 · Las entidades y el mapeo — 2,0 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 1.1 | Las entidades **compilan con los mapeadores entregados sin tocarlos** | **0,7** |
| 1.2 | Las tablas generadas coinciden con el punto 2: tipos, `UNIQUE`, `NOT NULL` y las claves ajenas | 0,5 |
| 1.3 | El constructor `protected` sin argumentos y uno con los campos del cliente. **Ningún builder** | 0,4 |
| 1.4 | `@ManyToOne(fetch = LAZY)` + `@JoinColumn`, y `BigDecimal` con `precision`/`scale` para el dinero | 0,4 |

## Bloque 2 · Paginación y ordenación — 1,75 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 2.1 | **Todos los listados** devuelven `Page` y aceptan `page`, `size` y `sort` | **0,7** |
| 2.2 | `Pageable` **saneado**: lista blanca de campos y tope de tamaño. `?size=99999` se recorta | 0,5 |
| 2.3 | `?sort=inventado` **no da 500** | 0,3 |
| 2.4 | Una página fuera de rango devuelve **200 con lista vacía**, no 404 | 0,25 |

## Bloque 3 · Criterios de búsqueda — 2,0 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 3.1 | `JpaSpecificationExecutor` y **un filtro por `if`**, no un método derivado por combinación | **0,7** |
| 3.2 | **Los filtros se combinan entre sí** y dan el resultado correcto en las combinaciones probadas | **0,7** |
| 3.3 | Los filtros **se combinan con la paginación**: `findAll(spec, pageable)` | 0,4 |
| 3.4 | `totalElements` es el total **de lo filtrado**, no el de la tabla | 0,2 |

## Bloque 4 · Repositorios y rendimiento — 1,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 4.1 | Los repositorios son **interfaces sin implementación** | 0,3 |
| 4.2 | Listar 20 elementos son **2 consultas**, no 21 ni 41. Se cuentan las líneas `Hibernate:` | **0,7** |
| 4.3 | `grep -rn "FetchType.EAGER" src/main/java/` → **vacío** | 0,3 |
| 4.4 | El recuento se hace con una **consulta derivada o `@Query`**, no con un `stream` | 0,2 |

## Bloque 5 · Capas, DTOs y validación — 1,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 5.1 | `grep -rn "ResponseEntity\|HttpStatus" src/main/java/**/services/` → **vacío** | 0,5 |
| 5.2 | Ningún controlador devuelve ni recibe una **entidad**: solo DTOs, y son `record` | 0,5 |
| 5.3 | Todos los `@RequestBody` llevan **`@Valid`**, y un POST inválido da **400** con los campos | 0,5 |

## Bloque 6 · Reglas de negocio — 1,25 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 6.1 | **Las reglas R1 a R6** devuelven el código indicado. *0,15 por regla* | **0,9** |
| 6.2 | Excepciones propias con `@ResponseStatus`. `grep -rn "ResponseStatusException"` → **vacío** | 0,35 |

## Bloque 7 · El `GlobalExceptionHandler` — 0,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 7.1 | Los **cuatro mensajes** escritos y útiles | 0,2 |
| 7.2 | **El manejador que pide el enunciado**, con su código de estado y su mensaje | **0,3** |

## Bloque 8 · Pruebas con Bruno — 0,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 8.1 | `bru run --env local` se ejecuta sin errores de sintaxis, con la API levantada | 0,15 |
| 8.2 | **Las siete peticiones** del punto 9 existen, con su `seq` | 0,2 |
| 8.3 | Cada una comprueba **el estado y algo del cuerpo**, no solo el 200 | 0,15 |

## Penalizaciones

| | |
|---|:-:|
| Haber modificado los mapeadores entregados para que encajen con tus entidades | **−1,5** |
| Un `FetchType.EAGER` en cualquier relación | **−1,0** |
| Serializar entidades en lugar de DTOs | **−1,0** |
| Filtrar, contar o paginar **en Java** en vez de en la consulta | **−1,0** |
| Un listado del enunciado **sin paginar** | **−0,5** |
| `equals`/`hashCode` generados por el IDE en una entidad | **−0,25** |
| `System.out.println` en lugar de un `Logger` | **−0,25** |

## Pesos y mínimos

| Bloque | Peso |
|---|:-:|
| 1 · Entidades y mapeo | 20 % |
| 2 · Paginación y ordenación | 17,5 % |
| 3 · Criterios | 20 % |
| 4 · Repositorios y rendimiento | 15 % |
| 5 · Capas, DTOs y validación | 15 % |
| 6 · Reglas de negocio | 12,5 % |
| 7 · Manejador de errores | 5 % |
| 8 · Bruno | 5 % |

Se aprueba con **5,0**, y **el bloque 2 no puede quedar en 0**: un listado sin paginar no demuestra el RA6.

## Orden de corrección

1. `git diff` de los mapeadores → bloque 1.1 y la penalización mayor.
2. `./mvnw clean package` y arrancar.
3. **Los dos `grep`** (`EAGER` y `ResponseEntity` en servicios).
4. `show-sql=true`, listar 20 elementos y **contar las líneas `Hibernate:`** → bloque 4.2.
5. `cd bruno && bru run --env local` → bloque 8, y de paso la mitad de los bloques 2, 3 y 6.
6. Probar las combinaciones de filtros a mano → bloque 3.2.
7. `?sort=inventado`, `?size=99999` y `?page=500` → bloque 2.
8. Comparar las tablas generadas con el punto 2 del enunciado → bloque 1.2.
