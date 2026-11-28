# 2. Modelo de dominio y capa de datos

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md)
- [appFitGym/models.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py)
- [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)

</details>

## Propósito y alcance

Esta página ofrece una visión arquitectónica de alto nivel de las entidades del dominio y de la capa de persistencia de la aplicación **FitGym & Workout**. La capa de datos se implementa usando el Mapeador Objeto-Relacional (ORM) de Django sobre una base de datos SQLite (`db.sqlite3`).

Para definiciones detalladas de campos, restricciones de base de datos, historial de migraciones y fixtures administrativos, consulta las páginas hijas:
- [Modelos: Ejercicio, GrupoMuscular, Equipamiento, Valoracion](2-1-Modelos-Ejercicio-GrupoMuscular-Equipamiento-Valoracion)
- [Migraciones y esquema SQLite](2-2-Migraciones-y-esquema-SQLite)
- [Datos iniciales y panel de administración](2-3-Datos-iniciales-y-panel-de-administracion)

Fuentes: [README.md:3-4](https://github.com/Fernius07/fitgym/blob/main/README.md#L3-L4), [appFitGym/models.py:1-59](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L1-L59)

---

## Arquitectura del dominio de alto nivel

El modelo de dominio de FitGym gira en torno a los entrenamientos de fuerza y acondicionamiento, clasificando los ejercicios según el grupo muscular que trabajan y el material necesario. Los usuarios también pueden enviar valoraciones (`Valoracion`) sobre cualquier ejercicio.

### Entidades principales del dominio

1. **`GrupoMuscular`**: representa un grupo muscular principal (por ejemplo, pecho, espalda, pierna). Cada grupo muscular puede contener múltiples ejercicios.
2. **`Equipamiento`**: representa el equipamiento o material de gimnasio (por ejemplo, mancuernas, barra olímpica, poleas). Los ejercicios se enlazan con el equipamiento mediante una relación muchos a muchos.
3. **`Ejercicio`**: la entidad central, que representa un movimiento concreto de fuerza o acondicionamiento. Mantiene una clave ajena hacia `GrupoMuscular`, un enlace muchos a muchos con `Equipamiento` y un contador de popularidad usado para los destacados de la portada.
4. **`Valoracion`**: representa opiniones enviadas por los usuarios, con puntuación (del 1 al 5) y comentario asociados a un `Ejercicio` concreto.

```mermaid
erDiagram
    GrupoMuscular ||--o{ Ejercicio : "contiene"
    Equipamiento }|--|{ Ejercicio : "requiere"
    Ejercicio ||--o{ Valoracion : "tiene"

    GrupoMuscular {
        int id PK
        string nombre
        string descripcion
    }

    Equipamiento {
        int id PK
        string nombre
        string descripcion
    }

    Ejercicio {
        int id PK
        int grupo_id FK
        string nombre
        string descripcion
        int popularidad
    }

    Valoracion {
        int id PK
        int ejercicio_id FK
        string autor
        int puntuacion
        string comentario
        datetime fecha
    }
```

Fuentes: [appFitGym/models.py:6-59](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L59), [README.md:9-12](https://github.com/Fernius07/fitgym/blob/main/README.md#L9-L12)

---

## Mapeo del dominio natural al espacio de entidades en código

El siguiente diagrama relaciona los conceptos de dominio en lenguaje natural con sus clases, métodos y campos de Python correspondientes en el código fuente.

```mermaid
classDiagram
    class GrupoMuscular {
        +CharField nombre
        +TextField descripcion
        +__str__()
        +get_absolute_url()
    }

    class Equipamiento {
        +CharField nombre
        +TextField descripcion
        +__str__()
        +get_absolute_url()
    }

    class Ejercicio {
        +ForeignKey grupo
        +ManyToManyField equipamiento
        +CharField nombre
        +TextField descripcion
        +IntegerField popularidad
        +__str__()
        +get_absolute_url()
    }

    class Valoracion {
        +ForeignKey ejercicio
        +CharField autor
        +PositiveSmallIntegerField puntuacion
        +TextField comentario
        +DateTimeField fecha
        +__str__()
    }

    GrupoMuscular "1" --> "*" Ejercicio : "grupo"
    Equipamiento "*" --> "*" Ejercicio : "equipamiento"
    Ejercicio "1" --> "*" Valoracion : "valoraciones"
```

Fuentes: [appFitGym/models.py:6-59](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L59)

---

## Resumen de páginas hijas

- **[Modelos: Ejercicio, GrupoMuscular, Equipamiento, Valoracion](2-1-Modelos-Ejercicio-GrupoMuscular-Equipamiento-Valoracion)**: especificaciones detalladas de campos, métodos de modelo (`__str__`, `get_absolute_url`), lógica de validación (`MinValueValidator`, `MaxValueValidator`) y mapeos relacionales.
- **[Migraciones y esquema SQLite](2-2-Migraciones-y-esquema-SQLite)**: revisión de los pasos de migración de Django (incluyendo `0001_initial` y `0002_valoracion`) y las estructuras resultantes de las tablas en SQLite.
- **[Datos iniciales y panel de administración](2-3-Datos-iniciales-y-panel-de-administracion)**: estructura del fixture inicial `datos.json` (con 6 grupos musculares, 6 tipos de equipamiento, 15 ejercicios y 6 valoraciones) junto con el registro en el panel de administración de Django.

Fuentes: [README.md:15-24](https://github.com/Fernius07/fitgym/blob/main/README.md#L15-L24), [appFitGym/models.py:1-59](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L1-L59)
