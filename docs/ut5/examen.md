# Examen práctico — UT5 (RA6)

!!! danger "Esta página ES el examen"
    **El examen de la UT5 es uno de estos dos enunciados, con otro dominio.** Misma estructura, mismo material entregado y misma calificación.

| | Enunciado | Tablas | La relación |
|:-:|---|:-:|---|
| **E1** | [Biblioteca](#e1-biblioteca) | **2** | Una 1:N: una editorial tiene muchos libros |
| **E2** | [Tienda](#e2-tienda) | **3** | Dos 1:N: un producto tiene categoría y proveedor |

---

# Lo que se te da y lo que haces tú

!!! success "Recibes un proyecto que ARRANCA, con media aplicación hecha"
    No empiezas con un folio en blanco. **Se te da un ejemplo funcionando de cada cosa difícil**, y tú lo replicas para el resto.

## Resumen en una tabla

| | | ✅ Te lo dan hecho | ❌ Lo escribes tú |
|---|---|---|---|
| **1** | Configuración | `pom.xml`, los tres perfiles, `compose.yaml` | — |
| **2** | Datos | `data.sql` y `data-postgres.sql` | — |
| **3** | **Entidades** | **La entidad secundaria, entera** *(sirve de modelo)* | **La entidad principal**, con la relación |
| **4** | **DTOs** | — | **Todos**, con sus validaciones |
| **5** | **Mapeadores** | **Todos, completos** | — |
| **6** | **Repositorios** | El secundario entero · del principal, **la firma con `@EntityGraph`** | **Los métodos derivados** que te falten |
| **7** | Excepciones | — | **Tres clases** con `@ResponseStatus` |
| **8** | **Servicio** | **El método `buscar(...)` con la base y UN filtro resuelto** | **El CRUD, las reglas y los filtros que faltan** |
| **9** | **Controlador** | **El `sanear(Pageable)` y el `GET` del listado** | **Los otros cinco endpoints** |
| **10** | **Manejador de errores** | **Completo y funcionando (5 manejadores)** | **Añadir uno más** |
| **11** | **Pruebas** | La colección `examen-ut5.postman_collection.json` con **dos peticiones resueltas** | **Cinco peticiones más** |

!!! warning "El proyecto no compila al abrirlo, y es normal"
    Lo que te dan usa clases que todavía no existen —la entidad principal y los DTOs—, así que verás errores de `cannot find symbol`.

    **Esos errores son tu lista de tareas**, y te dicen exactamente cómo se llama cada clase que falta.

!!! info "Lo que NO entra"
    Ni tests de JUnit, ni `@OneToOne`, ni `@ManyToMany`, ni herencia, ni caché, ni transacciones de varias tablas. **Solo `@ManyToOne`**, que es lo de los proyectos.

**Se entrega** comprimido, sin `target/` ni `datos/`, con la colección de pruebas exportada en **JSON (Postman v2.1)** y un `README.md` de diez líneas.

---

## El manejador de errores · te lo dan COMPLETO

**Funciona tal cual. Solo tienes que añadir un manejador más**, el que diga el punto 7 de tu enunciado.

```java title="common/GlobalExceptionHandler.java · ENTREGADO Y FUNCIONANDO"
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
        return Map.of("status", 400, "error", "Datos de entrada inválidos", "campos", campos);
    }

    /** 400 cuando el JSON no se puede ni leer. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(HttpMessageNotReadableException.class)
    public Map<String, Object> jsonIlegible() {
        return Map.of("status", 400, "error", "El cuerpo no es un JSON válido");
    }

    /** 400 cuando /recurso/abc intenta convertirse en Long. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(MethodArgumentTypeMismatchException.class)
    public Map<String, Object> tipoMalo(MethodArgumentTypeMismatchException ex) {
        return Map.of("status", 400,
                "error", "El parámetro '%s' no tiene el tipo esperado".formatted(ex.getName()));
    }

    /** 400 cuando ?sort= pide un campo que no existe. */
    @ResponseStatus(HttpStatus.BAD_REQUEST)
    @ExceptionHandler(PropertyReferenceException.class)
    public Map<String, Object> ordenacionMala(PropertyReferenceException ex) {
        return Map.of("status", 400,
                "error", "No se puede ordenar por '%s'".formatted(ex.getPropertyName()));
    }

    /** 409 cuando salta una restriccion de la tabla: UNIQUE, CHECK, FK. */
    @ResponseStatus(HttpStatus.CONFLICT)
    @ExceptionHandler(DataIntegrityViolationException.class)
    public Map<String, Object> integridad() {
        return Map.of("status", 409,
                "error", "La operación viola una restricción de la base de datos");
    }

    // ─────────────────────────────────────────────────────────────────
    // AQUI AÑADES TU el manejador que pide el punto 7 de tu enunciado.
    // Copia la forma de los de arriba: tres lineas y el Map de vuelta.
    // ─────────────────────────────────────────────────────────────────
}
```

!!! success "Añadir un manejador son tres líneas"
    ```java
    @ResponseStatus(HttpStatus.XXX)                  // 1 · qué código devuelve
    @ExceptionHandler(LaExcepcion.class)             // 2 · qué excepción recoge
    public Map<String, Object> unNombre() {          // 3 · qué cuerpo devuelve
        return Map.of("status", XXX, "error", "…");
    }
    ```

!!! info "Tus excepciones no van aquí"
    `LibroNotFoundException` y las demás llevan su `@ResponseStatus` en la propia clase: **Spring las traduce solas**.

---

## La paginación · te dan el listado hecho

**Se te da el `GET` del listado y el `sanear(Pageable)` completos**, en el controlador de la entidad principal. Los copias para los demás listados.

```java title="El controlador que recibes · SOLO con el listado"
@RestController
@RequestMapping("${api.path:/api}/${api.version:v1}/libros")
public class LibrosRestController {

    private final LibrosService servicio;

    public LibrosRestController(LibrosService servicio) {
        this.servicio = servicio;
    }

    // ───────── ESTO TE LO DAN HECHO ─────────

    @GetMapping
    public ResponseEntity<Page<LibroResponse>> buscar(
            @RequestParam Optional<String> editorial,
            @RequestParam Optional<String> titulo,
            @RequestParam Optional<BigDecimal> precioMax,
            @PageableDefault(size = 20, sort = "id") Pageable pageable) {

        return ResponseEntity.ok(
                servicio.buscar(editorial, titulo, precioMax, sanear(pageable)));
    }

    /** Lista blanca de campos ordenables y tope de tamaño. */
    private Pageable sanear(Pageable p) {
        var permitidos = Set.of("id", "titulo", "autor", "paginas", "precio", "createdAt");

        var orden = p.getSort().stream()
                .filter(o -> permitidos.contains(o.getProperty()))
                .toList();

        return PageRequest.of(
                p.getPageNumber(),
                Math.min(p.getPageSize(), 100),
                orden.isEmpty() ? Sort.by("id") : Sort.by(orden).and(Sort.by("id")));
    }

    // ───────── Y AQUI ESCRIBES TU ─────────
    //   GET    /{id}
    //   POST
    //   PUT    /{id}
    //   PATCH  /{id}
    //   DELETE /{id}
}
```

!!! success "Qué te están regalando aquí, y qué tienes que entender igualmente"
    | | |
    |---|---|
    | **Dado** | El `@PageableDefault`, el `sanear(...)` y que el listado devuelva `Page` |
    | **Tuyo** | Que **el otro controlador** también pagine: copiar el `sanear` y cambiar la lista de campos permitidos |

    Y en el repositorio, la paginación es **añadir `Pageable` y devolver `Page`**:

    ```java
    Page<Editorial> findAll(Pageable pageable);        // ya viene en JpaRepository
    ```

---

## Los criterios · te dan la base y un filtro resuelto

**Se te da el método `buscar(...)` del servicio empezado**: la condición base y **el primer filtro ya escrito**. Los otros dos son copiar y cambiar la condición.

```java title="El servicio que recibes · con el buscar a medias"
@Override
@Transactional(readOnly = true)
public Page<LibroResponse> buscar(Optional<String> editorial,
                                  Optional<String> titulo,
                                  Optional<BigDecimal> precioMax,
                                  Pageable pageable) {

    // ───────── DADO · la condicion base: los no borrados ─────────
    Specification<Libro> spec = (root, query, cb) -> cb.isFalse(root.get("deleted"));

    // ───────── DADO · el primer filtro, como ejemplo ─────────
    if (editorial.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.equal(cb.upper(root.get("editorial").get("nombre")),
                         editorial.get().toUpperCase()));
    }

    // ───────── TUYO · el filtro por titulo: tiene que CONTENER el texto ─────────
    // TODO 1


    // ───────── TUYO · el filtro por precioMax: precio MENOR O IGUAL ─────────
    // TODO 2


    // ───────── DADO · criterios y paginacion, juntos ─────────
    return repositorio.findAll(spec, pageable).map(mapper::toResponse);
}
```

!!! success "Lo único que cambia de un filtro a otro es la condición"
    El `if` y el `spec.and(...)` son siempre iguales. **Lo que cambia es la línea de dentro:**

    | Lo que pide el enunciado | La condición |
    |---|---|
    | Es igual a | `cb.equal(root.get("campo"), valor)` |
    | **Contiene** el texto, sin mayúsculas | `cb.like(cb.lower(root.get("campo")), "%" + v.toLowerCase() + "%")` |
    | **Menor o igual** que | `cb.lessThanOrEqualTo(root.get("campo"), valor)` |
    | **Mayor o igual** que | `cb.greaterThanOrEqualTo(root.get("campo"), valor)` |
    | Es verdadero / falso | `cb.isTrue(root.get("campo"))` · `cb.isFalse(...)` |
    | **Por un campo de la otra tabla** | `root.get("relacion").get("campo")` *(el `JOIN` lo pone Hibernate)* |

    Y para que ese método exista, el repositorio tiene que extender también:

    ```java
    public interface LibrosRepository
            extends JpaRepository<Libro, Long>, JpaSpecificationExecutor<Libro> { … }
    ```

!!! info "Si no te sale la `Specification`, hay plan B: aprueba igual"
    Los filtros valen **1,5 puntos de 10**. Si te atascas, **haz primero todo lo demás** —entidades, CRUD, paginación y reglas— y vuelve al final.

    Un buscador que solo aplique el filtro dado y no reviente con los otros **puntúa parcialmente**. Uno que no compila, no.

---

## Pruebas · te dan dos peticiones resueltas

Las pruebas van en **un solo fichero JSON**, sin carpetas, con el formato de colección de **Postman v2.1**. Ese fichero se abre igual en **Postman** y en **Bruno**:

| Programa | Abrir la colección | Lanzarla entera | Entregarla |
|---|---|---|---|
| **Postman** | *Import* → el fichero `.json` | *Run collection* | *Export* → *Collection v2.1* |
| **Bruno** | *Import Collection* → *Postman Collection* → el fichero `.json` | *Run* | *Export* → *Postman Collection* |

```
examen-ut5.postman_collection.json     ✅ dado: variables baseUrl y apiPath, y dos peticiones
├── 01 Listar paginado                 ✅ ejemplo resuelto
├── 02 Crear                           ✅ ejemplo resuelto · guarda creadoId
└── …                                  ❌ las cinco que pide tu enunciado, a continuación
```

Cada petición es un objeto de `item`. Las comprobaciones van en su script de `test`:

```json
{
  "name": "01 Listar paginado",
  "request": {
    "method": "GET",
    "url": "{{baseUrl}}{{apiPath}}/libros?page=0&size=3&sort=titulo,asc"
  },
  "event": [{ "listen": "test", "script": { "exec": [
    "pm.test('200', () => pm.response.to.have.status(200));",
    "pm.test('3 como mucho', () => pm.expect(pm.response.json().content.length).to.be.at.most(3));"
  ]}}]
}
```

```json
{
  "name": "02 Crear",
  "request": {
    "method": "POST",
    "header": [{ "key": "Content-Type", "value": "application/json" }],
    "url": "{{baseUrl}}{{apiPath}}/libros",
    "body": { "mode": "raw", "raw": "{ \"isbn\": \"9788437604947\", \"titulo\": \"El Jarama\", \"autor\": \"Sanchez Ferlosio\", \"paginas\": 320, \"precio\": 14.90, \"editorial\": \"CATEDRA\" }" }
  },
  "event": [{ "listen": "test", "script": { "exec": [
    "pm.test('201', () => pm.response.to.have.status(201));",
    "pm.test('Location', () => pm.response.to.have.header('Location'));",
    "pm.collectionVariables.set('creadoId', pm.response.json().id);"
  ]}}]
}
```

| Para escribir las tuyas | |
|---|---|
| Comprobar el estado | `pm.response.to.have.status(409)` |
| Mirar algo del cuerpo | `pm.expect(pm.response.json().campo).to.eql(valor)` |
| Que exista un campo | `pm.expect(pm.response.json().campos.paginas).to.exist` |
| Recorrer un listado | `pm.response.json().content.forEach(x => pm.expect(x.precio).to.be.at.most(20))` |
| Reutilizar un id | `{{creadoId}}` en la URL |

Lo más cómodo es escribir las peticiones en Postman o en Bruno, y al terminar exportar la colección en JSON.

## Condiciones

| | |
|---|---|
| Documentación permitida | **La [chuleta del examen práctico](../pdf/chuleta-practico.pdf) impresa** (común a la UT4 y la UT5). Nada más |
| Defensa oral | **No hay** |
| Nota mínima | **5,0** |

---

# E1 · Biblioteca

Libros de una biblioteca, agrupados por editorial.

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

**No escribes este SQL: lo genera Hibernate desde tus entidades.** Así tienen que quedar:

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
    CONSTRAINT uk_libro_isbn      UNIQUE (isbn),
    CONSTRAINT fk_libro_editorial FOREIGN KEY (editorial_id) REFERENCES editoriales (id)
);
```

## 3 · La entidad que te dan, como modelo

```java title="editoriales/models/Editorial.java · DADA, COMPLETA"
@Entity
@Table(name = "editoriales")
public class Editorial {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 60)
    private String nombre;

    @Column(nullable = false, length = 60)
    private String pais;

    /** JPA lo necesita. */
    protected Editorial() {}

    public Editorial(String nombre, String pais) {
        this.nombre = nombre;
        this.pais = pais;
    }

    public Long getId()       { return id; }
    public String getNombre() { return nombre; }
    public String getPais()   { return pais; }

    public void setNombre(String nombre) { this.nombre = nombre; }
    public void setPais(String pais)     { this.pais = pais; }
}
```

```java title="editoriales/repositories/EditorialesRepository.java · DADO, COMPLETO"
public interface EditorialesRepository extends JpaRepository<Editorial, Long> {

    Optional<Editorial> findByNombreIgnoreCase(String nombre);

    boolean existsByNombreIgnoreCase(String nombre);
}
```

!!! success "Tu entidad `Libro` es como esta, más la relación"
    ```java
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "editorial_id", nullable = false)
    private Editorial editorial;
    ```

    Y el resto —`@Entity`, `@Table`, `@Id`, `@GeneratedValue`, `@Column`, los dos constructores— **igual que en el ejemplo de arriba**.

## 4 · Los mapeadores que te dan

```java title="libros/mappers/LibroMapper.java · DADO, COMPLETO"
@Component
public class LibroMapper {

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

    /** POST y PUT: la editorial la resuelve el servicio por su NOMBRE. */
    public Libro toModel(LibroCreateRequest r, Editorial editorial) {
        return new Libro(r.isbn().trim(), r.titulo().trim(), r.autor().trim(),
                         r.paginas(), r.precio(), editorial);
    }

    public void reemplazar(Libro libro, LibroCreateRequest r, Editorial editorial) {
        libro.setTitulo(r.titulo().trim());
        libro.setAutor(r.autor().trim());
        libro.setPaginas(r.paginas());
        libro.setPrecio(r.precio());
        libro.setEditorial(editorial);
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

```java title="editoriales/mappers/EditorialMapper.java · DADO, COMPLETO"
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

!!! danger "El mapeador te dice exactamente qué escribir"
    | Lo que lees en el mapeador | Lo que tienes que crear |
    |---|---|
    | `new Libro(isbn, titulo, autor, paginas, precio, editorial)` | Constructor con **esos seis**, en ese orden |
    | `l.getEditorial().getNombre()` | El `@ManyToOne` hacia `Editorial` |
    | `setTitulo`, `setAutor`, `setPaginas`, `setPrecio`, `setEditorial` | **Esos cinco `setters`**, y ninguno más |
    | No hay `setIsbn` ni `setId` | El ISBN no se cambia |
    | `new LibroResponse(…)` con 9 argumentos | `record LibroResponse` de **9 componentes** |
    | `r.isbn()`, `r.titulo()`, `r.autor()`, `r.paginas()`, `r.precio()`, `r.editorial()` | `record LibroCreateRequest` de **6** |
    | `r.titulo()`, `r.autor()`, `r.paginas()`, `r.precio()` *(y la editorial aparte)* | `record LibroUpdateRequest` de **5** |

## 5 · El repositorio: lo que te dan y lo que añades

```java title="libros/repositories/LibrosRepository.java · A MEDIAS"
public interface LibrosRepository
        extends JpaRepository<Libro, Long>,
                JpaSpecificationExecutor<Libro> {          // ✅ dado

    /** ✅ DADO · listado paginado trayendo la editorial (evita el N+1). */
    @EntityGraph(attributePaths = {"editorial"})
    Page<Libro> findByDeletedFalse(Pageable pageable);

    /** ✅ DADO · el buscador, redeclarado SOLO para ponerle el @EntityGraph. */
    @Override
    @EntityGraph(attributePaths = {"editorial"})
    Page<Libro> findAll(Specification<Libro> spec, Pageable pageable);

    /** ✅ DADO · el borrado logico. */
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
           UPDATE Libro l
              SET l.deleted = true, l.updatedAt = CURRENT_TIMESTAMP
            WHERE l.id = :id AND l.deleted = false
           """)
    int borradoLogico(@Param("id") Long id);

    // ❌ TUYO · tres metodos derivados del nombre, SIN cuerpo:
    //    1 · buscar uno por id que no este borrado  -> Optional<Libro>
    //    2 · saber si ya existe un ISBN sin borrar  -> boolean
    //    3 · contar los libros de una editorial     -> long
}
```

!!! success "Los tres que faltan son una línea cada uno"
    Se escriben **leyendo el nombre**: `findBy…`, `existsBy…`, `countBy…`, y los campos unidos con `And`. Los tienes en la chuleta.

## 6 · La API

| Método | Ruta | Devuelve | |
|---|---|---|:-:|
| `GET` | `/api/v1/libros` · admite `page`, `size`, `sort`, `editorial`, `titulo` y `precioMax` | **200** con una página | ✅ dado |
| `GET` | `/api/v1/libros/{id}` | **200** | ❌ |
| `POST` | `/api/v1/libros` | **201** + `Location` | ❌ |
| `PUT` | `/api/v1/libros/{id}` | **200** | ❌ |
| `PATCH` | `/api/v1/libros/{id}` | **200** | ❌ |
| `DELETE` | `/api/v1/libros/{id}` | **204** · borrado lógico | ❌ |
| `GET` | `/api/v1/editoriales` · admite `page`, `size` y `sort` | **200** con una página | ❌ |
| `GET` | `/api/v1/editoriales/{id}` | **200**, con su número de libros | ❌ |
| `POST` | `/api/v1/editoriales` | **201** + `Location` | ❌ |
| `DELETE` | `/api/v1/editoriales/{id}` | **204**, o **409** si tiene libros | ❌ |

**Los tres filtros del listado** *(el primero viene resuelto)*:

| Filtro | Qué hace | |
|---|---|:-:|
| `?editorial=catedra` | De esa editorial, sin distinguir mayúsculas | ✅ dado |
| `?titulo=jarama` | El título **contiene** ese texto | ❌ TODO 1 |
| `?precioMax=20` | Precio **menor o igual** | ❌ TODO 2 |

## 7 · Reglas

| | Regla | Código |
|:-:|---|:-:|
| **R1** | `isbn` de 13 caracteres · `titulo` y `autor` no vacíos · `paginas` > 0 · `precio` > 0 | **400** |
| **R2** | El `isbn` no se repite | **409** |
| **R3** | La editorial que manda el cliente tiene que existir | **400** |
| **R4** | Una editorial con libros **no se puede borrar** | **409** |
| **R5** | El borrado de libros es **lógico**: no aparecen en ningún listado | — |
| **R6** | Un `id` que no existe | **404** |

**Y en el manejador de errores, añade** un `@ExceptionHandler` de `NoHandlerFoundException` que devuelva **404** diciendo que esa ruta no existe:

```properties title="para que esa excepción llegue a tu manejador, esto ya está en el properties"
spring.mvc.throw-exception-if-no-handler-found=true
spring.web.resources.add-mappings=false
```

## 8 · Calificación posible

!!! info "Orientativa, no definitiva"
    La nota sale de la [rúbrica común](#rubrica-comun). Esto es para que sepas **dónde está el peso** mientras resuelves.

| | Qué se valora | Puntos |
|:-:|---|:-:|
| 1 | **La entidad `Libro`** con su `@ManyToOne` `LAZY`, y que compile con el mapeador | **2,0** |
| 2 | **Los DTOs** con sus validaciones | **1,0** |
| 3 | **Los tres métodos** que faltan en el repositorio | **1,0** |
| 4 | **El CRUD completo** en servicio y controlador: los cinco endpoints que faltan | **2,0** |
| 5 | **Las reglas R1 a R6** y las excepciones propias | **1,5** |
| 6 | **Los dos filtros** que faltan, y que se combinen con la paginación | **1,5** |
| 7 | **Paginar el segundo listado** (editoriales), con su `sanear` | **0,5** |
| 8 | El manejador nuevo en el `GlobalExceptionHandler` | **0,5** |
| | | **10,0** |

!!! success "Si vas justo de tiempo, este es el orden"
    1. La entidad y los DTOs *(sin esto no compila nada)*
    2. El repositorio y el CRUD
    3. Las reglas
    4. Los filtros y la paginación del segundo listado
    5. El manejador y las pruebas

## 9 · Las cinco peticiones de la colección

| | Nombre de la petición | Qué comprueba |
|:-:|---|---|
| 1 | `03 Obtener por id` | **200**, usando `{{creadoId}}` de la petición 02 |
| 2 | `04 ISBN repetido` | **409** al crear el mismo ISBN otra vez |
| 3 | `05 Validación` | **400** con `paginas: 0`, y `campos.paginas` existe |
| 4 | `06 Filtrar` | **200** con `?titulo=…&precioMax=…`, y todos cumplen las dos cosas |
| 5 | `07 Borrado lógico` | **204** al borrar, y después **no aparece** en el listado |

---

## Notas del E1

!!! danger "Lo que más se corrige"
    **1 · Que la entidad compile con el mapeador sin tocarlo.** Se comprueba sustituyendo tu `Libro` y tus DTOs en el proyecto original y compilando.

    **2 · Que el listado sean 2 consultas, no 21.** Se cuenta con `show-sql=true` y `?size=20`. El `@EntityGraph` ya viene dado: lo que se mira es que **no lo hayas roto**.

    **3 · Que la paginación llegue al segundo listado.** El de libros viene hecho; el de editoriales es tuyo.

!!! warning "El error más repetido: el PUT que se da 409 a sí mismo"
    Al editar un libro **sin cambiarle el ISBN**, comprobar `existsByIsbn…` a secas devuelve `true` —porque es el suyo— y responde 409.

    ```java
    if (!libro.getIsbn().equalsIgnoreCase(request.isbn()) && repositorio.existsBy…)
    ```

---

# E2 · Tienda

Productos que pertenecen a **una categoría** y los sirve **un proveedor**.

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
    `productos` tiene **dos claves ajenas**, una a cada tabla. En la entidad eso son **dos `@ManyToOne`**, uno debajo del otro. Nada más.

## 2 · Definición de las tablas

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
```

## 3 · Las entidades que te dan, como modelo

**Las dos secundarias vienen hechas.** La tuya es `Producto`, con los dos `@ManyToOne`.

```java title="categorias/models/Categoria.java · DADA, COMPLETA"
@Entity
@Table(name = "categorias")
public class Categoria {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 40)
    private String nombre;

    protected Categoria() {}

    public Categoria(String nombre) { this.nombre = nombre; }

    public Long getId()       { return id; }
    public String getNombre() { return nombre; }

    public void setNombre(String nombre) { this.nombre = nombre; }
}
```

```java title="proveedores/models/Proveedor.java · DADA, COMPLETA"
@Entity
@Table(name = "proveedores")
public class Proveedor {

    @Id
    @GeneratedValue(strategy = GenerationType.IDENTITY)
    private Long id;

    @Column(nullable = false, unique = true, length = 80)
    private String nombre;

    @Column(nullable = false, unique = true, length = 9)
    private String cif;

    @Column(nullable = false)
    private boolean activo = true;

    protected Proveedor() {}

    public Proveedor(String nombre, String cif) {
        this.nombre = nombre;
        this.cif = cif;
    }

    public Long getId()       { return id; }
    public String getNombre() { return nombre; }
    public String getCif()    { return cif; }
    public boolean isActivo() { return activo; }

    public void setNombre(String nombre)  { this.nombre = nombre; }
    public void setActivo(boolean activo) { this.activo = activo; }
}
```

```java title="Los dos repositorios secundarios · DADOS, COMPLETOS"
public interface CategoriasRepository extends JpaRepository<Categoria, Long> {
    Optional<Categoria> findByNombreIgnoreCase(String nombre);
    boolean existsByNombreIgnoreCase(String nombre);
}

public interface ProveedoresRepository extends JpaRepository<Proveedor, Long> {
    Optional<Proveedor> findByCifIgnoreCase(String cif);
    boolean existsByCifIgnoreCase(String cif);
    boolean existsByNombreIgnoreCase(String nombre);
}
```

!!! success "Tu entidad `Producto` lleva las dos relaciones"
    ```java
    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "categoria_id", nullable = false)
    private Categoria categoria;

    @ManyToOne(fetch = FetchType.LAZY, optional = false)
    @JoinColumn(name = "proveedor_id", nullable = false)
    private Proveedor proveedor;
    ```

    **Es el mismo bloque dos veces**, cambiando el tipo y el nombre de la columna.

## 4 · Los mapeadores que te dan

```java title="productos/mappers/ProductoMapper.java · DADO, COMPLETO"
@Component
public class ProductoMapper {

    /** Toca LAS DOS relaciones. */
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

    /** El servicio resuelve la categoria por NOMBRE y el proveedor por CIF. */
    public Producto toModel(ProductoCreateRequest r, Categoria categoria, Proveedor proveedor) {
        return new Producto(r.sku().trim().toUpperCase(), r.nombre().trim(),
                            r.precio(), r.stock(), categoria, proveedor);
    }

    public void reemplazar(Producto p, ProductoCreateRequest r,
                           Categoria categoria, Proveedor proveedor) {
        p.setNombre(r.nombre().trim());
        p.setPrecio(r.precio());
        p.setStock(r.stock());
        p.setCategoria(categoria);
        p.setProveedor(proveedor);
    }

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

```java title="Los mapeadores secundarios · DADOS, COMPLETOS"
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

!!! danger "Lo que el mapeador te está diciendo"
    | Lo que lees | Lo que creas |
    |---|---|
    | `new Producto(sku, nombre, precio, stock, categoria, proveedor)` | Constructor con **esos seis** |
    | `getCategoria().getNombre()` y `getProveedor().getNombre()` | **Dos `@ManyToOne`** |
    | `setNombre`, `setPrecio`, `setStock`, `setCategoria`, `setProveedor` | Esos cinco `setters` |
    | **No hay `setSku`** | El SKU es inmutable |
    | `new ProductoResponse(…)` con 9 argumentos | `record` de **9 componentes** |

## 5 · El repositorio: lo que te dan y lo que añades

```java title="productos/repositories/ProductosRepository.java · A MEDIAS"
public interface ProductosRepository
        extends JpaRepository<Producto, Long>,
                JpaSpecificationExecutor<Producto> {       // ✅ dado

    /** ✅ DADO · listado paginado trayendo LAS DOS relaciones. */
    @EntityGraph(attributePaths = {"categoria", "proveedor"})
    Page<Producto> findByDeletedFalse(Pageable pageable);

    /** ✅ DADO · el buscador, redeclarado SOLO para ponerle el @EntityGraph. */
    @Override
    @EntityGraph(attributePaths = {"categoria", "proveedor"})
    Page<Producto> findAll(Specification<Producto> spec, Pageable pageable);

    /** ✅ DADO · el borrado logico. */
    @Modifying(clearAutomatically = true, flushAutomatically = true)
    @Query("""
           UPDATE Producto p
              SET p.deleted = true, p.updatedAt = CURRENT_TIMESTAMP
            WHERE p.id = :id AND p.deleted = false
           """)
    int borradoLogico(@Param("id") Long id);

    // ❌ TUYO · cuatro metodos derivados del nombre, SIN cuerpo:
    //    1 · buscar uno por id que no este borrado      -> Optional<Producto>
    //    2 · saber si ya existe un SKU sin borrar       -> boolean
    //    3 · contar los productos de una categoria      -> long
    //    4 · contar los productos de un proveedor       -> long
}
```

## 6 · La API

| Método | Ruta | Devuelve | |
|---|---|---|:-:|
| `GET` | `/api/v1/productos` · admite `page`, `size`, `sort`, `categoria`, `proveedor`, `nombre` y `conStock` | **200** con una página | ✅ dado |
| `GET` | `/api/v1/productos/{id}` · `POST` · `PUT` · `PATCH` · `DELETE` | 200 · 201 · 200 · 200 · 204 | ❌ |
| `GET` | `/api/v1/categorias` · admite `page`, `size` y `sort` | **200** con una página | ❌ |
| `GET` | `/api/v1/categorias/{id}` · `POST` · `DELETE` | 200 · 201 · 204 o **409** si tiene productos | ❌ |
| `GET` | `/api/v1/proveedores` · admite `page`, `size` y `sort` | **200** con una página | ❌ |
| `GET` | `/api/v1/proveedores/{id}` · `POST` · `DELETE` | 200 · 201 · 204 o **409** si tiene productos | ❌ |

**Los cuatro filtros del listado** *(el primero viene resuelto)*:

| Filtro | Qué hace | |
|---|---|:-:|
| `?categoria=informatica` | De esa categoría, sin distinguir mayúsculas | ✅ dado |
| `?proveedor=B12345678` | De ese proveedor, **buscado por su CIF** | ❌ TODO 1 |
| `?nombre=tec` | El nombre **contiene** ese texto | ❌ TODO 2 |
| `?conStock=true` | Solo los que tienen `stock > 0` | ❌ TODO 3 |

## 7 · Reglas

| | Regla | Código |
|:-:|---|:-:|
| **R1** | `sku` de 4 a 20 caracteres · `nombre` no vacío · `precio` > 0 · `stock` ≥ 0 · `cif` de 9 caracteres | **400** |
| **R2** | El `sku` no se repite | **409** |
| **R3** | La categoría y el proveedor tienen que existir | **400** |
| **R4** | **No se da de alta un producto de un proveedor inactivo** | **409** |
| **R5** | Una categoría o un proveedor **con productos** no se pueden borrar | **409** |
| **R6** | Un `id` que no existe | **404** |

**Y en el manejador de errores, añade** un `@ExceptionHandler` de `NoHandlerFoundException` que devuelva **404** diciendo que esa ruta no existe.

## 8 · Calificación posible

!!! info "Orientativa, no definitiva"
    La nota sale de la [rúbrica común](#rubrica-comun).

| | Qué se valora | Puntos |
|:-:|---|:-:|
| 1 | **La entidad `Producto`** con **sus dos `@ManyToOne` `LAZY`**, y que compile con el mapeador | **2,0** |
| 2 | **Los DTOs** con sus validaciones | **1,0** |
| 3 | **Los cuatro métodos** que faltan en el repositorio | **1,0** |
| 4 | **El CRUD completo** en servicio y controlador | **1,5** |
| 5 | **Las reglas R1 a R6**, con la R4 y la R5 | **1,5** |
| 6 | **Los tres filtros** que faltan, combinados con la paginación | **1,5** |
| 7 | **Paginar los otros dos listados**, con su `sanear` | **1,0** |
| 8 | El manejador nuevo en el `GlobalExceptionHandler` | **0,5** |
| | | **10,0** |

## 9 · Las cinco peticiones de la colección

| | Nombre de la petición | Qué comprueba |
|:-:|---|---|
| 1 | `03 Obtener por id` | **200**, usando `{{creadoId}}` |
| 2 | `04 SKU repetido` | **409** |
| 3 | `05 Validación` | **400** con `precio: -1`, y `campos.precio` existe |
| 4 | `06 Filtrar doble` | **200** con `?categoria=…&conStock=true`, y ninguno tiene stock 0 |
| 5 | `07 Proveedor inactivo` | **409** al dar de alta con un proveedor inactivo |

---

## Notas del E2

!!! success "Es el E1 con una relación más"
    Todo lo que hagas para la categoría, lo repites para el proveedor: buscarlo, comprobar que existe, pasárselo al mapeador y filtrar por él.

    **Lo único de verdad distinto** es que el `@EntityGraph` trae las dos, y eso ya viene dado.

!!! warning "La R4 se comprueba en el servicio"
    Que el proveedor esté activo **no es una validación del DTO**: hay que ir a buscarlo primero.

    ```java
    var proveedor = buscarProveedorPorCif(request.proveedor());
    if (!proveedor.isActivo()) {
        throw new ProductoConflictException(
                "El proveedor " + proveedor.getNombre() + " no está activo");
    }
    ```

---

# Rúbrica común

**Igual para los dos enunciados.** Sobre 10 puntos, y cada ítem se comprueba con una acción concreta.

## Bloque 1 · La entidad principal — 2,0 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 1.1 | **Compila con el mapeador entregado sin tocarlo**: constructor, `getters` y `setters` exactos | **0,8** |
| 1.2 | `@ManyToOne(fetch = LAZY)` + `@JoinColumn` en **todas** las relaciones del enunciado | **0,6** |
| 1.3 | `@Entity`, `@Table`, `@Id` con `IDENTITY` y `@Column` con `nullable`, `unique` y `length` | 0,4 |
| 1.4 | El constructor `protected` sin argumentos y uno con los campos del cliente. **Ningún builder** | 0,2 |

## Bloque 2 · DTOs y validación — 1,0 punto

| | Se comprueba con | Puntos |
|---|---|:-:|
| 2.1 | **Tres DTOs**, `record`, con los componentes que exige el mapeador | 0,4 |
| 2.2 | Las reglas de formato (R1) **en el DTO**, y un POST inválido da **400 con los campos** | 0,4 |
| 2.3 | El de creación **sin `id` ni fechas**, y todos los `@RequestBody` con `@Valid` | 0,2 |

## Bloque 3 · Repositorio — 1,0 punto

| | Se comprueba con | Puntos |
|---|---|:-:|
| 3.1 | **Los métodos derivados que faltaban**, bien escritos y sin cuerpo | **0,7** |
| 3.2 | El `@EntityGraph` dado **sigue intacto**, y listar 20 son 2 consultas | 0,3 |

## Bloque 4 · CRUD — 2,0 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 4.1 | Los **cinco endpoints** que faltaban, con su código de estado | **0,8** |
| 4.2 | `POST` → **201** con `Location` · `DELETE` → **204** | 0,4 |
| 4.3 | El **PUT reemplaza** y el **PATCH conserva** lo que no se envía | **0,5** |
| 4.4 | `grep -rn "ResponseEntity\|HttpStatus" src/main/java/**/services/` → **vacío** | 0,3 |

## Bloque 5 · Reglas de negocio — 1,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 5.1 | **Las reglas R2 a R6** devuelven el código indicado. *0,25 por regla* | **1,25** |
| 5.2 | Excepciones propias con `@ResponseStatus`. `grep -rn "ResponseStatusException"` → **vacío** | 0,25 |

## Bloque 6 · Criterios de búsqueda — 1,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 6.1 | **Los filtros que faltaban**, escritos con el mismo patrón que el dado | **0,8** |
| 6.2 | **Se combinan entre sí** y dan el resultado correcto | 0,4 |
| 6.3 | `totalElements` es el total **de lo filtrado**, no el de la tabla | 0,3 |

## Bloque 7 · Paginación de los demás listados — 1,0 punto

| | Se comprueba con | Puntos |
|---|---|:-:|
| 7.1 | **Todos** los listados devuelven `Page` y aceptan `page`, `size` y `sort` | **0,5** |
| 7.2 | Con su `sanear`: `?size=99999` se recorta y `?sort=inventado` **no da 500** | 0,3 |
| 7.3 | Una página fuera de rango devuelve **200 con lista vacía**, no 404 | 0,2 |

## Bloque 8 · Manejador de errores — 0,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 8.1 | **El manejador nuevo**, con su código de estado y un mensaje útil | **0,35** |
| 8.2 | Los cinco que venían dados **siguen funcionando** | 0,15 |

## Bloque 9 · Pruebas — 0,5 puntos

| | Se comprueba con | Puntos |
|---|---|:-:|
| 9.1 | El JSON entregado se importa sin errores en Postman o en Bruno | 0,15 |
| 9.2 | **Las cinco peticiones** existen, con su nombre y en su orden | 0,2 |
| 9.3 | Cada una comprueba **el estado y algo del cuerpo** | 0,15 |

## Penalizaciones

| | |
|---|:-:|
| Haber modificado los mapeadores o las entidades entregadas | **−1,5** |
| Un `FetchType.EAGER` en cualquier relación | **−0,75** |
| Serializar entidades en lugar de DTOs | **−0,75** |
| Filtrar, contar o paginar **en Java** en vez de en la consulta | **−0,75** |
| Haber roto el `@EntityGraph` o el `sanear` que venían dados | **−0,5** |
| `System.out.println` en lugar de un `Logger` | **−0,25** |

## Pesos

| Bloque | Peso |
|---|:-:|
| 1 · La entidad principal | 20 % |
| 2 · DTOs y validación | 10 % |
| 3 · Repositorio | 10 % |
| 4 · CRUD | 20 % |
| 5 · Reglas de negocio | 15 % |
| 6 · Criterios | 15 % |
| 7 · Paginación | 10 % |
| 8 · Manejador | 5 % |
| 9 · Pruebas | 5 % |

Se aprueba con **5,0**. **No hay bloques eliminatorios**: con la entidad, el CRUD y las reglas bien hechos ya se aprueba, aunque los filtros queden a medias.

## Orden de corrección

1. `git diff` de lo entregado → bloque 1.1 y la penalización mayor.
2. `./mvnw clean package` y arrancar.
3. `grep` de `EAGER` y de `ResponseEntity` en servicios.
4. `show-sql=true` y `?size=20` → contar líneas `Hibernate:`.
5. Importar su colección JSON y lanzarla entera (*Run*) → bloque 9, y de paso parte del 4 y del 5.
6. Las peticiones del CRUD a mano → bloque 4.
7. Los filtros, sueltos y combinados → bloque 6.
8. `?sort=inventado`, `?size=99999`, `?page=500` en **todos** los listados → bloque 7.
