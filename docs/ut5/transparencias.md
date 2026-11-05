# Transparencias · temas 1 y 2

**49 diapositivas** para explicar en clase el [tema 1](01-spring-data-jpa-sql.md) y el [tema 2](02-resultados-avanzados.md). Formato 16:9, y todas las diapositivas de contenido llevan **notas del ponente**.

[:material-file-pdf-box: Abrir en PDF](../archivos/ut5-transparencias-temas-1-2.pdf){ .md-button .md-button--primary target="_blank" }
[:material-download: Descargar el .pptx (con notas)](../archivos/ut5-transparencias-temas-1-2.pptx){ .md-button }

!!! info "No sustituyen a los temas"
    Las transparencias son **el guion de la explicación**: una idea por diapositiva y el código justo para verla. El detalle, los casos especiales y la referencia completa están en los temas, y lo que se escribe de verdad, en los [proyectos paso a paso](04-proyectos.md).

## Qué hay dentro

| | Bloque | Diapositivas | Lo que se cuenta |
|:-:|---|:-:|---|
| | **Presentación** | 1–2 | Qué se va a saber hacer al terminar |
| **1** | **El ORM** | 3–10 | Qué es un ORM, JPA / Hibernate / Spring Data, la configuración, `ddl-auto`, la entidad y por qué no es un `record`, `IDENTITY` frente a UUID |
| | **Relaciones** | 11–17 | `@ManyToOne` y dónde vive la clave ajena, las tres decisiones de una relación, el N+1, `LazyInitializationException`, borrado lógico y el bucle al serializar |
| | **Repositorios** | 18–24 | Lo que trae `JpaRepository`, cómo se lee una consulta derivada, `@Query` con `:nombre`, `@Modifying` y `@Transactional` |
| **2** | **Paginación** | 25–34 | El mapa del tema, `page` / `size` / `sort`, cómo se convierte en `LIMIT` / `OFFSET`, recorrer las páginas, `Pageable` en el repositorio y el controlador, qué es un `Page`, `Page` frente a `Slice` |
| | **Ordenación** | 35–40 | `?sort=campo,dirección` y varios criterios, ordenar por un campo de la otra tabla, por qué hay que desempatar por `id`, `PageRequest` y `Sort` a mano, ordenar sin paginar y el top N |
| | **En la práctica** | 41–43 | Sanear lo que llega, probarlo todo con `curl` y los errores típicos |
| | **Criterios** | 44–48 | El problema de los filtros opcionales, qué es una `Specification`, un `if` por filtro, las condiciones y cómo se junta todo con `findAll(spec, pageable)` |
| | **Cierre** | 49 | Las cinco cosas que hay que llevarse |

## Cómo repartirlas

| Sesión | Diapositivas | Termina en |
|---|:-:|---|
| **Primera** | 1–24 | `@Transactional`: lo que rompe sin él y el import correcto |
| **Segunda** | 25–43 | Paginación y ordenación, con las pruebas `curl` en directo |
| **Tercera** | 44–49 | Criterios con `Specification` y el resumen |

!!! tip "Tres momentos para hacer en directo, no en la diapositiva"
    **La 14, el N+1.** Con `show-sql=true`, quitar el `@EntityGraph` del repositorio, pedir `?size=20` y contar en voz alta las líneas `Hibernate:` del log. Luego ponerlo y volver a contar.

    **La 38, el orden inestable.** Poner tres funkos al mismo precio, pedir `?sort=precio&size=2` y pasar de página: alguno se repite. Añadir el desempate por `id` y repetir.

    **La 46, un `if` por filtro.** Lanzar en la terminal las tres URL de la tabla —sin filtros, con uno y con dos— y enseñar el `WHERE` que sale en el log en cada caso.
