# 2.2 Migraciones y esquema SQLite

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md)
- [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py)
- [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)
- [appFitGym/migrations/__init__.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/__init__.py)
- [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)

</details>

## Propósito y alcance

Este documento detalla el historial de migraciones de base de datos y el esquema SQLite resultante para la aplicación FitGym. Describe cómo se traducen los modelos del ORM de Django en tablas persistentes dentro de `db.sqlite3`, cubriendo tipos de campos, restricciones, reglas de validación y enlaces relacionales (claves ajenas y tabla intermedia muchos a muchos).

Fuentes: [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md), [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)

---

## Historial de migraciones

El esquema de la base de datos evoluciona mediante una secuencia ordenada de ficheros de migración en `appFitGym/migrations/`. Estas migraciones definen los cambios incrementales aplicados a la base de datos SQLite.

### Migración inicial (`0001_initial.py`)
La migración inicial establece las entidades fundamentales del dominio: `Equipamiento`, `GrupoMuscular` y `Ejercicio`.
* `Equipamiento` crea la tabla para el material de gimnasio con campos de nombre y descripción ([appFitGym/migrations/0001_initial.py:15-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L15-L22)).
* `GrupoMuscular` configura la clasificación por grupos musculares ([appFitGym/migrations/0001_initial.py:23-30](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L23-L30)).
* `Ejercicio` define los ejercicios, estableciendo una relación `ForeignKey` hacia `GrupoMuscular` con `on_delete=models.CASCADE` y una relación `ManyToManyField` con `Equipamiento` ([appFitGym/migrations/0001_initial.py:31-41](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L31-L41)).

### Migración de valoraciones (`0002_valoracion.py`)
La segunda migración introduce las opiniones de usuarios (`Valoracion`) para permitir la interacción sobre los ejercicios.
* Añade el modelo `Valoracion` con los campos `autor`, `puntuacion` (restringido entre 1 y 5), `comentario`, `fecha` (asignada automáticamente) y una `ForeignKey` hacia `Ejercicio` con `related_name='valoraciones'` ([appFitGym/migrations/0002_valoracion.py:15-24](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L15-L24)).
* Configura las opciones `Meta` para los nombres descriptivos en español (`valoración` y `valoraciones`) ([appFitGym/migrations/0002_valoracion.py:25-29](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L25-L29)).

**Grafo de dependencias de migraciones:**

```mermaid
graph TD
    M1["appFitGym.0001_initial"] --> M2["appFitGym.0002_valoracion"]

    subgraph "Ficheros de migración"
        M1
        M2
    end
```

Fuentes: [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)

---

## Esquema SQLite resultante y tablas

Cuando se ejecutan las migraciones mediante `py manage.py migrate`, Django traduce las definiciones de modelos a tablas estándar de SQLite ([README.md:63](https://github.com/Fernius07/fitgym/blob/main/README.md#L63)).

### Resumen de estructura de tablas

| Nombre de tabla | Clave primaria | Columnas principales y tipos | Restricciones y claves ajenas |
| :--- | :--- | :--- | :--- |
| `appFitGym_grupomuscular` | `id` (INTEGER) | `nombre` (VARCHAR(50)), `descripcion` (TEXT) | Ninguna |
| `appFitGym_equipamiento` | `id` (INTEGER) | `nombre` (VARCHAR(50)), `descripcion` (TEXT) | Ninguna |
| `appFitGym_ejercicio` | `id` (INTEGER) | `nombre` (VARCHAR(50)), `descripcion` (TEXT), `popularidad` (INTEGER), `grupo_id` (INTEGER) | `FOREIGN KEY (grupo_id) REFERENCES appFitGym_grupomuscular(id)` |
| `appFitGym_ejercicio_equipamiento` | `id` (INTEGER) | `ejercicio_id` (INTEGER), `equipamiento_id` (INTEGER) | `FOREIGN KEY (ejercicio_id)`, `FOREIGN KEY (equipamiento_id)` |
| `appFitGym_valoracion` | `id` (INTEGER) | `autor` (VARCHAR(50)), `puntuacion` (SMALLINT), `comentario` (TEXT), `fecha` (DATETIME), `ejercicio_id` (INTEGER) | `FOREIGN KEY (ejercicio_id) REFERENCES appFitGym_ejercicio(id)`, validación de rango en `puntuacion` (1–5) |

Fuentes: [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py), [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)

---

## Relación entre entidades y mapeo de código

El siguiente diagrama conecta la estructura lógica de la base de datos con las entidades en código (modelos y campos) dentro de SQLite.

```mermaid
erDiagram
    GrupoMuscular {
        bigint id PK
        varchar nombre
        text descripcion
    }
    Equipamiento {
        bigint id PK
        varchar nombre
        text descripcion
    }
    Ejercicio {
        bigint id PK
        varchar nombre
        text descripcion
        integer popularidad
        bigint grupo_id FK
    }
    Ejercicio_Equipamiento {
        bigint id PK
        bigint ejercicio_id FK
        bigint equipamiento_id FK
    }
    Valoracion {
        bigint id PK
        varchar autor
        smallint puntuacion
        text comentario
        datetime fecha
        bigint ejercicio_id FK
    }

    GrupoMuscular ||--o{ Ejercicio : "grupo"
    Ejercicio ||--o{ Ejercicio_Equipamiento : "ejercicio"
    Equipamiento ||--o{ Ejercicio_Equipamiento : "equipamiento"
    Ejercicio ||--o{ Valoracion : "valoraciones"
```

Fuentes: [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)

---

## Restricciones y reglas de validación

1. **Restricciones de longitud de campo**: los campos `CharField` imponen una longitud máxima de 50 caracteres para nombres (`nombre`) y autores de valoraciones (`autor`) ([appFitGym/migrations/0001_initial.py:19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L19), [appFitGym/migrations/0002_valoracion.py:19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L19)). Los comentarios (`comentario`) están limitados a 500 caracteres ([appFitGym/migrations/0002_valoracion.py:21](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L21)).
2. **Validación numérica**: la puntuación (`puntuacion`) usa los validadores estándar de Django `MinValueValidator(1)` y `MaxValueValidator(5)` sobre un `PositiveSmallIntegerField` ([appFitGym/migrations/0002_valoracion.py:20](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L20)).
3. **Borrados en cascada**: eliminar un `GrupoMuscular` borra en cascada todos los registros de `Ejercicio` asociados. Del mismo modo, eliminar un `Ejercicio` borra en cascada todas sus `Valoracion` hijas mediante `on_delete=models.CASCADE` ([appFitGym/migrations/0001_initial.py:39](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L39), [appFitGym/migrations/0002_valoracion.py:23](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L23)).

Fuentes: [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)
