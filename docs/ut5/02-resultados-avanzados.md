- [2. Negociación de Contenido y Paginación](#2-negociacion-de-contenido-y-paginacion)
  - [2.1. Paginación y ordenación](#21-paginacion-y-ordenacion)
    - [2.1.1. El repositorio: no hay que escribir nada](#211-el-repositorio-no-hay-que-escribir-nada)
    - [2.1.2. El controlador: recibir un `Pageable`](#212-el-controlador-recibir-un-pageable)
    - [2.1.3. El resultado: qué es un `Page`](#213-el-resultado-que-es-un-page)
    - [2.1.4. Devolver DTOs y protegerse de lo que llega](#214-devolver-dtos-y-protegerse-de-lo-que-llega)
  - [2.2. Criterios de búsqueda](#22-criterios-de-busqueda)
    - [2.2.1. El repositorio: una interfaz más](#221-el-repositorio-una-interfaz-mas)
    - [2.2.2. Qué es una `Specification`](#222-que-es-una-specification)
    - [2.2.3. Combinar filtros opcionales](#223-combinar-filtros-opcionales)
    - [2.2.4. Criterios y paginación a la vez](#224-criterios-y-paginacion-a-la-vez)

![](../images/banner10.png)

!!! abstract "Transparencias de este tema"
    Paginación, ordenación y criterios en diapositivas, con ejemplos de `curl` y los errores típicos: **[abrir en PDF](../archivos/ut5-transparencias-temas-1-2.pdf){ target="_blank" }** (diapositivas 25–49) · [todas las transparencias](transparencias.md)

📝 **Nota del Profesor**
> La paginación es esencial para APIs que manejan grandes cantidades de datos. Nunca devuelvas todos los registros sin paginar.

💡 **Tip del Examinador**
> En el examen suelen pedir implementar paginación. Usa Page<> de Spring Data JPA.

---

# 2. Negociación de Contenido y Paginación

**La negociación de contenido** es el mecanismo por el que un cliente dice en qué formato quiere la respuesta. Por defecto nuestras APIs devuelven JSON; si además quieres ofrecer XML, basta con añadir la dependencia:

```xml
<dependency>
  <groupId>com.fasterxml.jackson.dataformat</groupId>
  <artifactId>jackson-dataformat-xml</artifactId>
</dependency>
```

```properties title="application.properties"
spring.mvc.contentnegotiation.favor-parameter=true
spring.mvc.contentnegotiation.parameter-name=format
```

Con eso, el cliente elige de dos formas:

| Cómo | Ejemplo |
|---|---|
| Por parámetro en la URL | `/api/v1/productos?format=xml` |
| Por cabecera | `Accept: application/xml` |

Si no dice nada, se devuelve el formato por defecto, que es **JSON**.

!!! info "En este curso trabajamos solo con JSON"
    La negociación de contenido se explica para que sepas que existe y de qué va cuando la veas. **El resto del tema, la paginación y los criterios, sí se usa en los proyectos y en el examen.**

---

!!! success "Este tema son DOS cosas independientes, y una línea que las junta"
    Léelo con este mapa en la cabeza, porque se entiende mucho mejor:

    | | Qué resuelve | Dónde se escribe |
    |---|---|---|
    | **2.1 · Paginar** | Traer **un trozo** en vez de toda la tabla | Cambiar el tipo de retorno del repositorio y poner `Pageable` en el controlador |
    | **2.2 · Filtrar** | Que el cliente pueda **combinar filtros opcionales** | Acumular condiciones en el servicio con `if` y `.and(...)` |
    | **Juntarlas** | Las dos a la vez | **Una línea**: `repositorio.findAll(spec, pageable)` |

    Primero cada una por su lado, y al final se juntan sin hacer nada especial.

---

## 2.1. Paginación y ordenación

**El problema.** Un `findAll()` sobre una tabla con 50.000 filas las trae todas: a la base de datos, a la memoria del servidor y por la red hasta el cliente. Con paginación se piden **de veinte en veinte**.

```mermaid
graph LR
    Cliente["Cliente<br/>?page=0&size=10&sort=nombre,asc"]
    Controlador["@RestController<br/>@PageableDefault"]
    Servicio["@Service"]
    Repositorio["Repository<br/>findAll(Pageable)"]
    BD["Base de datos<br/>LIMIT y OFFSET"]

    Cliente --> Controlador
    Controlador --> Servicio
    Servicio --> Repositorio
    Repositorio --> BD
    BD -->|"Page de entidades"| Repositorio
    Repositorio --> Servicio
    Servicio --> Controlador
    Controlador -->|"Page de DTOs"| Cliente
```

🧠 **Analogía didáctica**
> Paginar es leer un libro por páginas. No te llevas las 800 a la vez: pides la que estás leyendo.

Son **tres parámetros**, y son estándar de Spring: no hay que inventarse nada.

| Parámetro | Qué es | Ejemplo |
|---|---|---|
| `page` | Qué página, **empezando en 0** | `?page=2` |
| `size` | Cuántos elementos por página | `?size=20` |
| `sort` | `campo,dirección` · **se puede repetir** | `?sort=precio,desc&sort=nombre,asc` |

### 2.1.1. El repositorio: no hay que escribir nada

`JpaRepository` ya trae el método. **Solo cambia el tipo de retorno y el argumento:**

```java title="Antes: todo de golpe"
List<Producto> findAll();
List<Producto> findByCategoriaNombre(String categoria);
```

```java title="Después: paginado"
Page<Producto> findAll(Pageable pageable);                      // ya viene en JpaRepository
Page<Producto> findByCategoriaNombre(String categoria, Pageable pageable);
```

```java title="productos/repositories/ProductosRepository.java"
public interface ProductosRepository extends JpaRepository<Producto, Long> {

    // Una consulta derivada, pero paginada: basta con añadir Pageable
    Page<Producto> findByDeletedFalse(Pageable pageable);
}
```

!!! success "La regla es siempre la misma"
    **Añade `Pageable` como último parámetro y devuelve `Page`.** Funciona con `findAll`, con las consultas derivadas del nombre y con las `@Query`.

### 2.1.2. El controlador: recibir un `Pageable`

Spring construye el `Pageable` a partir de `page`, `size` y `sort` **él solo**. No hay que leer parámetros ni convertirlos.

```java title="❌ Lo que NO hay que hacer"
@GetMapping
public Page<Producto> findAll(
        @RequestParam(defaultValue = "0") int page,
        @RequestParam(defaultValue = "10") int size,
        @RequestParam(defaultValue = "id") String campo,
        @RequestParam(defaultValue = "asc") String direccion) {

    Sort orden = direccion.equalsIgnoreCase("asc")
            ? Sort.by(campo).ascending()
            : Sort.by(campo).descending();

    return repositorio.findAll(PageRequest.of(page, size, orden));
}
```

Funciona, pero son **catorce líneas para algo que Spring ya hace**, y solo admite un campo de ordenación.

```java title="✅ Lo que sí"
@RestController
@RequestMapping("/api/v1/productos")
public class ProductosRestController {

    private final ProductosService servicio;

    public ProductosRestController(ProductosService servicio) {
        this.servicio = servicio;
    }

    @GetMapping
    public ResponseEntity<Page<ProductoResponse>> findAll(
            @PageableDefault(size = 20, sort = "id") Pageable pageable) {

        return ResponseEntity.ok(servicio.findAll(pageable));
    }
}
```

| | Qué hace |
|---|---|
| `Pageable pageable` | Spring lo rellena con `page`, `size` y `sort` de la URL |
| `@PageableDefault(size = 20, sort = "id")` | Qué usar **si el cliente no manda nada** |

```java title="productos/services/ProductosServiceImpl.java"
@Override
@Transactional(readOnly = true)
public Page<ProductoResponse> findAll(Pageable pageable) {
    return repositorio.findByDeletedFalse(pageable)
            .map(mapper::toResponse);          // Page tiene map: sigue siendo un Page
}
```

**Y ya funciona:**

```bash
curl -s "localhost:8080/api/v1/productos?page=0&size=3&sort=precio,desc" | jq
```

### 2.1.3. El resultado: qué es un `Page`

```json
{
  "content": [
    { "id": 3, "nombre": "Monitor", "precio": 229.00 },
    { "id": 1, "nombre": "Teclado", "precio":  79.90 },
    { "id": 2, "nombre": "Ratón",   "precio":  45.50 }
  ],
  "totalElements": 12,
  "totalPages": 4,
  "number": 0,
  "size": 3,
  "first": true,
  "last": false,
  "numberOfElements": 3
}
```

| Campo | Qué significa |
|---|---|
| `content` | **Los elementos de esta página** |
| `totalElements` | Cuántos hay **en total**, no en la página |
| `totalPages` | Cuántas páginas salen con ese `size` |
| `number` | Qué página es esta, **empezando en 0** |
| `size` | El tamaño pedido |
| `first` · `last` | Si es la primera o la última |
| `numberOfElements` | Cuántos trae esta página (la última suele traer menos) |

**Y en Java**, los métodos del `Page` que se usan:

```java
page.getContent()         // List<T> con los elementos
page.getTotalElements()   // long
page.getTotalPages()      // int
page.getNumber()          // la página actual
page.hasNext()            // ¿hay siguiente?
page.map(fn)              // convierte el contenido SIN perder los metadatos
```

!!! danger "Un `Page` cuesta DOS consultas"
    Una para traer los elementos (`LIMIT`/`OFFSET`) y otra para el `SELECT count(*)` del total. Lo verás en el log:

    ```
    Hibernate: select p1_0.id, … from productos p1_0 limit ? offset ?
    Hibernate: select count(p1_0.id) from productos p1_0
    ```

    | Tipo de retorno | Qué trae | Consultas |
    |---|---|:-:|
    | `List<T>` | Solo los elementos, sin paginar | 1 |
    | `Slice<T>` | Los elementos + «¿hay más?» | **1** |
    | **`Page<T>`** | Los elementos + `totalElements` y `totalPages` | **2** |

    **`Page` si la pantalla dice «página 3 de 47». `Slice` si es un botón de «cargar más»**, y te ahorras el `count` en cada petición.

### 2.1.4. Devolver DTOs y protegerse de lo que llega

**Dos cosas que faltan en casi todos los ejemplos de internet**, y las dos se corrigen en el examen.

**1 · Devolver DTOs, no entidades.** El `.map()` del `Page` lo hace sin perder los metadatos:

```java
return repositorio.findByDeletedFalse(pageable).map(mapper::toResponse);
```

**2 · Sanear el `Pageable`.** Lo que manda el cliente no se usa tal cual:

```java title="En el controlador"
/** Lista blanca de campos ordenables y tope de tamaño. */
private Pageable sanear(Pageable p) {
    var permitidos = Set.of("id", "nombre", "precio", "stock", "createdAt");

    var orden = p.getSort().stream()
            .filter(o -> permitidos.contains(o.getProperty()))
            .toList();

    return PageRequest.of(
            p.getPageNumber(),
            Math.min(p.getPageSize(), 100),                       // tope de tamaño
            orden.isEmpty() ? Sort.by("id") : Sort.by(orden).and(Sort.by("id")));  // por defecto, o desempate por id
}
```

```java
@GetMapping
public ResponseEntity<Page<ProductoResponse>> findAll(
        @PageableDefault(size = 20, sort = "id") Pageable pageable) {

    return ResponseEntity.ok(servicio.findAll(sanear(pageable)));
}
```

```properties title="Y el tope, también en la configuración"
spring.data.web.pageable.default-page-size=20
spring.data.web.pageable.max-page-size=100
```

| Lo que pide el cliente | Sin sanear | Saneado |
|---|---|---|
| `?sort=inventado` | `PropertyReferenceException` → **500** | 200, ordena por `id` |
| `?size=1000000` | Trae la tabla entera: **has paginado para nada** | Recorta a 100 |
| `?sort=passwordHash` | Ordena por un campo que no publicas | Lo ignora |
| `?page=500` (fuera de rango) | **200 con `content: []`** | Igual: es correcto, no es un 404 |

!!! success "Resumen de la paginación, en tres líneas"
    ```java
    Page<Producto> findByDeletedFalse(Pageable pageable);                  // 1 · repositorio
    @PageableDefault(size = 20, sort = "id") Pageable pageable             // 2 · controlador
    return repositorio.findByDeletedFalse(pageable).map(mapper::toResponse); // 3 · servicio
    ```

    **Eso es todo.** Lo demás —`?page=`, `?size=`, `?sort=`, el `LIMIT`, el `OFFSET`, el `count`— lo pone Spring.

---

## 2.2. Criterios de búsqueda

**El problema.** Tres filtros **opcionales** —categoría, nombre y «solo con stock»— que pueden venir en cualquier combinación. Eso son **ocho** consultas distintas.

```java title="❌ Lo que NO escala"
List<Producto> findByCategoria(String c);
List<Producto> findByNombreContaining(String n);
List<Producto> findByCategoriaAndNombreContaining(String c, String n);
List<Producto> findByCategoriaAndStockGreaterThan(String c, int s);
// … y con un cuarto filtro, dieciséis
```

Una `Specification` es **un filtro suelto, guardado en una variable**, que se combina con otros usando `and`.

### 2.2.1. El repositorio: una interfaz más

```java title="productos/repositories/ProductosRepository.java"
public interface ProductosRepository
        extends JpaRepository<Producto, Long>,
                JpaSpecificationExecutor<Producto> {      // ← esto es lo único nuevo
}
```

Con `JpaSpecificationExecutor` aparecen estos métodos, sin escribir nada:

```java
List<Producto> findAll(Specification<Producto> spec);
Page<Producto> findAll(Specification<Producto> spec, Pageable pageable);
long           count(Specification<Producto> spec);
```

### 2.2.2. Qué es una `Specification`

**Es un trozo de `WHERE` guardado en una variable.**

```java
// esto vale  WHERE is_deleted = false
Specification<Producto> noBorrados = (root, query, cb) -> cb.isFalse(root.get("deleted"));
```

Y como es un objeto, **se le pueden ir pegando más condiciones**:

```java
spec = spec.and(otraCondicion);      // le añade un AND
```

Ahí está toda la gracia: en vez de escribir la consulta entera de una vez, **la vas montando a trozos** según lo que haya pedido el cliente.

Mirado de cerca, es una función que recibe tres cosas y devuelve **una condición**:

```java
Specification<Producto> porNombre =
        (root, query, criteriaBuilder) -> criteriaBuilder.equal(root.get("nombre"), "Teclado");
//        │     │        │
//        │     │        └── criteriaBuilder: el que construye condiciones (equal, like, …)
//        │     └── query: la consulta entera. Casi nunca se usa
//        └── root: la entidad. root.get("nombre") es el campo
```

Eso equivale a `WHERE nombre = 'Teclado'`. **Y se puede guardar, pasar y combinar como cualquier objeto.**

```java title="Las condiciones que vas a necesitar"
var cb = criteriaBuilder;        // para abreviar

cb.equal(root.get("nombre"), valor)                        // nombre = ?
cb.notEqual(root.get("nombre"), valor)                     // nombre <> ?
cb.like(cb.lower(root.get("nombre")), "%" + v + "%")       // LIKE, sin mayúsculas
cb.greaterThan(root.get("stock"), 0)                       // stock > 0
cb.greaterThanOrEqualTo(root.get("precio"), v)             // precio >= ?
cb.lessThanOrEqualTo(root.get("precio"), v)                // precio <= ?
cb.between(root.get("precio"), min, max)                   // BETWEEN
cb.isTrue(root.get("activo"))  ·  cb.isFalse(...)          // booleanos
cb.isNull(root.get("socio"))   ·  cb.isNotNull(...)        // IS NULL

root.get("categoria").get("nombre")                        // navega la relación: JOIN
```

!!! success "Lo que genera cada trozo"
    | Si el cliente manda | El `WHERE` que sale |
    |---|---|
    | *(nada)* | `is_deleted = false` |
    | `?nombre=tec` | `is_deleted = false AND lower(nombre) LIKE '%tec%'` |
    | `?nombre=tec&conStock=true` | `is_deleted = false AND lower(nombre) LIKE '%tec%' AND stock > 0` |

    **Y añadir un cuarto filtro es añadir un cuarto `if`.** Con métodos derivados del nombre harían falta dieciséis.

!!! warning "Los nombres son los de la ENTIDAD, no los de la tabla"
    `root.get("createdAt")`, no `root.get("created_at")`. Si te equivocas, el error sale al ejecutar la consulta:

    ```
    Unable to locate Attribute with the given name [created_at]
    ```

### 2.2.3. Combinar filtros opcionales

Cada filtro se añade **solo si ha llegado**. Se empieza por una condición que siempre se cumple, y se van encadenando con `.and(...)`:

```java title="productos/services/ProductosServiceImpl.java"
@Override
@Transactional(readOnly = true)
public List<ProductoResponse> buscar(Optional<String> categoria,
                                     Optional<String> nombre,
                                     Optional<Boolean> conStock) {

    // 1 · el filtro base: los no borrados. Este SIEMPRE se aplica
    Specification<Producto> spec = (root, query, cb) -> cb.isFalse(root.get("deleted"));

    // 2 · si ha llegado categoria, se añade con and
    if (categoria.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.equal(cb.upper(root.get("categoria").get("nombre")),
                         categoria.get().toUpperCase()));
    }

    // 3 · si ha llegado nombre, se añade con and
    if (nombre.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.like(cb.lower(root.get("nombre")),
                        "%" + nombre.get().toLowerCase() + "%"));
    }

    // 4 · si ha llegado conStock, se añade con and
    if (conStock.isPresent()) {
        spec = spec.and((root, query, cb) ->
                conStock.get() ? cb.greaterThan(root.get("stock"), 0)
                               : cb.equal(root.get("stock"), 0));
    }

    return mapper.toResponse(repositorio.findAll(spec));
}
```

| Lo que pide el cliente | El `WHERE` que se genera |
|---|---|
| *(nada)* | `WHERE deleted = false` |
| `?nombre=tec` | `WHERE deleted = false AND lower(nombre) LIKE '%tec%'` |
| `?categoria=INFORMATICA&conStock=true` | `WHERE deleted = false AND upper(c.nombre) = 'INFORMATICA' AND stock > 0` |

!!! success "Lo importante de esta forma de escribirlo"
    - **Un `if` por filtro**, y añadir un cuarto filtro es añadir otro `if`: no se duplican métodos.
    - **No se concatena texto SQL en ningún momento**, así que no hay forma de introducir una inyección.
    - La condición base (`deleted = false`) **está una sola vez** y no se puede olvidar.

!!! info "Con uno o dos filtros, no uses `Specification`"
    Dos consultas derivadas del nombre son más cortas y más legibles. `Specification` empieza a compensar **a partir de tres filtros opcionales** que se combinan libremente.

### 2.2.4. Criterios y paginación a la vez

**Aquí no hay truco: no hay que hacer nada especial.**

Al extender `JpaSpecificationExecutor`, el repositorio ya tiene este método:

```java
Page<Producto> findAll(Specification<Producto> spec, Pageable pageable);
```

Así que **le pasas las dos cosas y ya está**: el mismo `spec` que has ido montando, y el `Pageable` que te ha dado el controlador.

```java title="El servicio, ahora paginado"
@Override
@Transactional(readOnly = true)
public Page<ProductoResponse> buscar(Optional<String> categoria,
                                     Optional<String> nombre,
                                     Optional<Boolean> conStock,
                                     Pageable pageable) {

    Specification<Producto> spec = (root, query, cb) -> cb.isFalse(root.get("deleted"));

    if (categoria.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.equal(cb.upper(root.get("categoria").get("nombre")),
                         categoria.get().toUpperCase()));
    }
    if (nombre.isPresent()) {
        spec = spec.and((root, query, cb) ->
                cb.like(cb.lower(root.get("nombre")),
                        "%" + nombre.get().toLowerCase() + "%"));
    }
    if (conStock.isPresent()) {
        spec = spec.and((root, query, cb) ->
                conStock.get() ? cb.greaterThan(root.get("stock"), 0)
                               : cb.equal(root.get("stock"), 0));
    }

    return repositorio.findAll(spec, pageable)        // ← spec + pageable
            .map(mapper::toResponse);
}
```

```java title="Y el controlador junta las dos cosas"
@GetMapping
public ResponseEntity<Page<ProductoResponse>> buscar(
        @RequestParam Optional<String> categoria,
        @RequestParam Optional<String> nombre,
        @RequestParam Optional<Boolean> conStock,
        @PageableDefault(size = 20, sort = "id") Pageable pageable) {

    return ResponseEntity.ok(
            servicio.buscar(categoria, nombre, conStock, sanear(pageable)));
}
```

```bash
curl -s "localhost:8080/api/v1/productos?categoria=informatica&conStock=true&page=0&size=5&sort=precio,desc" | jq
```

!!! danger "El filtro se aplica ANTES de paginar"
    ```json
    { "content": [ … ], "totalElements": 7, "totalPages": 2 }
    ```

    Ese `totalElements: 7` es **el total de lo filtrado**, no el de la tabla. Es lo correcto: el cliente necesita saber cuántas páginas tiene **su** búsqueda.

!!! success "Lo que hay que recordar del tema 2"
    | | |
    |---|---|
    | **Paginar** | `Pageable` como último parámetro, devolver `Page`, y `@PageableDefault` en el controlador |
    | **El resultado** | `content` + `totalElements` + `totalPages` + `number`, y `.map()` para que salgan DTOs |
    | **Protegerse** | Lista blanca de campos de `sort` y tope de `size`: si no, `?sort=inventado` es un **500** |
    | **Filtrar** | `JpaSpecificationExecutor` + un `if` por filtro opcional, encadenando con `.and(...)` |
    | **Juntarlo** | `repositorio.findAll(spec, pageable)` |
