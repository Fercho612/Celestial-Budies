# Base de Datos de Cuerpos Celestes

Base de datos PostgreSQL que modela un universo: galaxias, estrellas, planetas, lunas y cometas, relacionados entre sí con claves foráneas.

Proyecto de la certificación **Relational Database** de [freeCodeCamp](https://www.freecodecamp.org/).

## Modelo de datos

```
galaxy ──< star ──< planet ──< moon
   │
   └────< comet
```

| Tabla | Relación |
| --- | --- |
| `galaxy` | Tabla principal (nombre, descripción, tamaño, edad, si tiene agujeros negros) |
| `star` | Pertenece a una galaxia (`galaxy_id`) |
| `planet` | Orbita una estrella (`star_id`) |
| `moon` | Orbita un planeta (`planet_id`) |
| `comet` | Pertenece a una galaxia (`galaxy_id`) |

## Tecnologías

PostgreSQL · SQL

## Cómo usarlo

Requisito: PostgreSQL.

```bash
psql -U postgres < universe.sql
psql -U postgres -d universe
```

Consulta de ejemplo, los planetas con su estrella:

```sql
SELECT planet.name AS planeta, star.name AS estrella
FROM planet
JOIN star ON planet.star_id = star.star_id;
```

## Lo que aprendí

- Diseñar un modelo relacional jerárquico de 5 tablas.
- Usar claves primarias, foráneas y restricciones `NOT NULL` y `UNIQUE`.
- Elegir tipos de datos (`INT`, `NUMERIC`, `TEXT`, `BOOLEAN`, `VARCHAR`).
