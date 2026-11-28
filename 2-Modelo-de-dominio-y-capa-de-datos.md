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
- [Modelos: Ejercicio, GrupoMuscular, Equipamiento, Valoracion](#21-modelos-ejercicio-grupomuscular-equipamiento-valoracion)
- [Migraciones y esquema SQLite](#22-migraciones-y-esquema-sqlite)
- [Datos iniciales y panel de administración](#23-datos-iniciales-y-panel-de-administración)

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

## Subapartados en esta página

- **[Modelos: Ejercicio, GrupoMuscular, Equipamiento, Valoracion](#21-modelos-ejercicio-grupomuscular-equipamiento-valoracion)**: especificaciones detalladas de campos, métodos de modelo (`__str__`, `get_absolute_url`), lógica de validación (`MinValueValidator`, `MaxValueValidator`) y mapeos relacionales.
- **[Migraciones y esquema SQLite](#22-migraciones-y-esquema-sqlite)**: revisión de los pasos de migración de Django (incluyendo `0001_initial` y `0002_valoracion`) y las estructuras resultantes de las tablas en SQLite.
- **[Datos iniciales y panel de administración](#23-datos-iniciales-y-panel-de-administración)**: estructura del fixture inicial `datos.json` (con 6 grupos musculares, 6 tipos de equipamiento, 15 ejercicios y 6 valoraciones) junto con el registro en el panel de administración de Django.

Fuentes: [README.md:15-24](https://github.com/Fernius07/fitgym/blob/main/README.md#L15-L24), [appFitGym/models.py:1-59](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L1-L59)

---

## 2.1 Modelos: Ejercicio, GrupoMuscular, Equipamiento, Valoracion

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/models.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py)

</details>

### Propósito y alcance

Este documento detalla las definiciones del mapeo objeto-relacional (ORM) para las entidades principales de FitGym implementadas en [`appFitGym/models.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py). Cubre la especificación de campos, reglas de validación integradas, representaciones textuales, métodos de resolución de URL y topologías relacionales (`ForeignKey` y `ManyToManyField`) que conectan `GrupoMuscular`, `Equipamiento`, `Ejercicio` y `Valoracion`.

Fuentes: [appFitGym/models.py:1-60](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L1-L60)

---

### Modelos `GrupoMuscular` y `Equipamiento`

`GrupoMuscular` y `Equipamiento` actúan como entidades categóricas primarias de la aplicación. Ambas comparten un patrón estructural paralelo que contiene un nombre descriptivo y una descripción en texto largo.

#### `GrupoMuscular`
* **`nombre`**: campo `models.CharField` limitado a una longitud máxima de `50` caracteres ([appFitGym/models.py:7](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L7)).
* **`descripcion`**: campo `models.TextField` que ofrece una descripción abierta del grupo muscular ([appFitGym/models.py:8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L8)).
* **`__str__`**: devuelve el atributo `nombre` para la representación en texto ([appFitGym/models.py:10-11](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L10-L11)).
* **`get_absolute_url`**: resuelve el nombre de ruta `'grupo'` usando la clave primaria de la instancia (`self.pk`) ([appFitGym/models.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L13-L14)).

#### `Equipamiento`
* **`nombre`**: campo `models.CharField` con longitud máxima de `50` caracteres ([appFitGym/models.py:18](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L18)).
* **`descripcion`**: campo `models.TextField` que detalla el material o equipo ([appFitGym/models.py:19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L19)).
* **`__str__`**: devuelve el atributo `nombre` ([appFitGym/models.py:21-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L21-L22)).
* **`get_absolute_url`**: resuelve el nombre de ruta `'equipamiento'` mediante `self.pk` ([appFitGym/models.py:24-25](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L24-L25)).

Fuentes: [appFitGym/models.py:6-26](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L26)

---

### Modelo `Ejercicio`

El modelo `Ejercicio` representa un ejercicio físico concreto y actúa como eje relacional central entre grupos musculares y equipamiento necesario.

* **`grupo`**: `models.ForeignKey` que apunta a `GrupoMuscular` con política de borrado `on_delete=models.CASCADE` ([appFitGym/models.py:28-30](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L28-L30)). Borrar un grupo muscular elimina en cascada todos sus ejercicios asociados.
* **`equipamiento`**: `models.ManyToManyField` que enlaza `Ejercicio` con múltiples instancias de `Equipamiento` ([appFitGym/models.py:31-32](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L31-L32)). Un ejercicio puede requerir uno o varios elementos de equipamiento.
* **`nombre`**: `models.CharField` limitado a `50` caracteres ([appFitGym/models.py:33](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L33)).
* **`descripcion`**: `models.TextField` con las instrucciones de ejecución ([appFitGym/models.py:34](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L34)).
* **`popularidad`**: `models.IntegerField` inicializado por defecto a `0` ([appFitGym/models.py:35](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L35)).
* **`__str__`**: devuelve el `nombre` del ejercicio ([appFitGym/models.py:37-38](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L37-L38)).
* **`get_absolute_url`**: genera la URL canónica resolviendo la ruta `'ejercicio'` con `self.pk` ([appFitGym/models.py:40-41](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L40-L41)).

Fuentes: [appFitGym/models.py:28-42](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L28-L42)

---

### Modelo `Valoracion`

El modelo `Valoracion` recoge las opiniones y puntuaciones públicas enviadas por los visitantes sobre ejercicios concretos.

* **`ejercicio`**: `models.ForeignKey` que establece la relación con `Ejercicio` usando `on_delete=models.CASCADE` y expone el acceso inverso mediante `related_name='valoraciones'` ([appFitGym/models.py:44-47](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L44-L47)).
* **`autor`**: `models.CharField` que guarda el nombre del autor de la valoración, limitado a `50` caracteres ([appFitGym/models.py:48](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L48)).
* **`puntuacion`**: `models.PositiveSmallIntegerField` restringido entre `1` y `5` mediante `MinValueValidator(1)` y `MaxValueValidator(5)` ([appFitGym/models.py:49-50](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L49-L50)).
* **`comentario`**: `models.TextField` acotado a un máximo de `500` caracteres ([appFitGym/models.py:51](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L51)).
* **`fecha`**: `models.DateTimeField` asignado automáticamente al crear el registro con `auto_now_add=True` ([appFitGym/models.py:52](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L52)).
* **`Meta`**: define los nombres legibles en español `verbose_name = 'valoración'` y `verbose_name_plural = 'valoraciones'` ([appFitGym/models.py:54-56](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L54-L56)).
* **`__str__`**: devuelve una cadena compuesta con el autor, el nombre del ejercicio y la puntuación ([appFitGym/models.py:58-59](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L58-L59)).

Fuentes: [appFitGym/models.py:44-60](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L44-L60)

---

### Relaciones entre entidades del dominio

```mermaid
erDiagram
    GrupoMuscular {
        int id PK
        string nombre
        text descripcion
    }
    Equipamiento {
        int id PK
        string nombre
        text descripcion
    }
    Ejercicio {
        int id PK
        int grupo_id FK
        string nombre
        text descripcion
        int popularidad
    }
    Valoracion {
        int id PK
        int ejercicio_id FK
        string autor
        int puntuacion
        text comentario
        datetime fecha
    }
    GrupoMuscular ||--o{ Ejercicio : "grupo"
    Equipamiento }|--|{ Ejercicio : "equipamiento"
    Ejercicio ||--o{ Valoracion : "valoraciones"
```

Fuentes: [appFitGym/models.py:6-60](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L60)

---

### Mapeo a entidades en código y flujo de datos

```mermaid
graph TD
    subgraph "Dominio en lenguaje natural"
        A["Grupo muscular"]
        B["Equipamiento / material"]
        C["Ejercicio físico"]
        D["Valoración de usuario"]
    end

    subgraph "Entidades en código"
        GM["GrupoMuscular (appFitGym/models.py:6)"]
        EQ["Equipamiento (appFitGym/models.py:17)"]
        EJ["Ejercicio (appFitGym/models.py:28)"]
        VAL["Valoracion (appFitGym/models.py:44)"]
    end

    A --> GM
    B --> EQ
    C --> EJ
    D --> VAL

    GM -->|"ForeignKey"| EJ
    EQ -->|"ManyToManyField"| EJ
    EJ -->|"ForeignKey, related_name='valoraciones'"| VAL
```

Fuentes: [appFitGym/models.py:6-60](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L60)

---

## 2.2 Migraciones y esquema SQLite

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md)
- [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py)
- [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)
- [appFitGym/migrations/__init__.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/__init__.py)
- [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)

</details>

### Propósito y alcance

Este documento detalla el historial de migraciones de base de datos y el esquema SQLite resultante para la aplicación FitGym. Describe cómo se traducen los modelos del ORM de Django en tablas persistentes dentro de `db.sqlite3`, cubriendo tipos de campos, restricciones, reglas de validación y enlaces relacionales (claves ajenas y tabla intermedia muchos a muchos).

Fuentes: [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md), [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)

---

### Historial de migraciones

El esquema de la base de datos evoluciona mediante una secuencia ordenada de ficheros de migración en `appFitGym/migrations/`. Estas migraciones definen los cambios incrementales aplicados a la base de datos SQLite.

#### Migración inicial (`0001_initial.py`)
La migración inicial establece las entidades fundamentales del dominio: `Equipamiento`, `GrupoMuscular` y `Ejercicio`.
* `Equipamiento` crea la tabla para el material de gimnasio con campos de nombre y descripción ([appFitGym/migrations/0001_initial.py:15-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L15-L22)).
* `GrupoMuscular` configura la clasificación por grupos musculares ([appFitGym/migrations/0001_initial.py:23-30](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L23-L30)).
* `Ejercicio` define los ejercicios, estableciendo una relación `ForeignKey` hacia `GrupoMuscular` con `on_delete=models.CASCADE` y una relación `ManyToManyField` con `Equipamiento` ([appFitGym/migrations/0001_initial.py:31-41](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L31-L41)).

#### Migración de valoraciones (`0002_valoracion.py`)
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

### Esquema SQLite resultante y tablas

Cuando se ejecutan las migraciones mediante `py manage.py migrate`, Django traduce las definiciones de modelos a tablas estándar de SQLite ([README.md:63](https://github.com/Fernius07/fitgym/blob/main/README.md#L63)).

#### Resumen de estructura de tablas

| Nombre de tabla | Clave primaria | Columnas principales y tipos | Restricciones y claves ajenas |
| :--- | :--- | :--- | :--- |
| `appFitGym_grupomuscular` | `id` (INTEGER) | `nombre` (VARCHAR(50)), `descripcion` (TEXT) | Ninguna |
| `appFitGym_equipamiento` | `id` (INTEGER) | `nombre` (VARCHAR(50)), `descripcion` (TEXT) | Ninguna |
| `appFitGym_ejercicio` | `id` (INTEGER) | `nombre` (VARCHAR(50)), `descripcion` (TEXT), `popularidad` (INTEGER), `grupo_id` (INTEGER) | `FOREIGN KEY (grupo_id) REFERENCES appFitGym_grupomuscular(id)` |
| `appFitGym_ejercicio_equipamiento` | `id` (INTEGER) | `ejercicio_id` (INTEGER), `equipamiento_id` (INTEGER) | `FOREIGN KEY (ejercicio_id)`, `FOREIGN KEY (equipamiento_id)` |
| `appFitGym_valoracion` | `id` (INTEGER) | `autor` (VARCHAR(50)), `puntuacion` (SMALLINT), `comentario` (TEXT), `fecha` (DATETIME), `ejercicio_id` (INTEGER) | `FOREIGN KEY (ejercicio_id) REFERENCES appFitGym_ejercicio(id)`, validación de rango en `puntuacion` (1–5) |

Fuentes: [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py), [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)

---

### Relación entre entidades y mapeo de código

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

### Restricciones y reglas de validación

1. **Restricciones de longitud de campo**: los campos `CharField` imponen una longitud máxima de 50 caracteres para nombres (`nombre`) y autores de valoraciones (`autor`) ([appFitGym/migrations/0001_initial.py:19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L19), [appFitGym/migrations/0002_valoracion.py:19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L19)). Los comentarios (`comentario`) están limitados a 500 caracteres ([appFitGym/migrations/0002_valoracion.py:21](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L21)).
2. **Validación numérica**: la puntuación (`puntuacion`) usa los validadores estándar de Django `MinValueValidator(1)` y `MaxValueValidator(5)` sobre un `PositiveSmallIntegerField` ([appFitGym/migrations/0002_valoracion.py:20](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L20)).
3. **Borrados en cascada**: eliminar un `GrupoMuscular` borra en cascada todos los registros de `Ejercicio` asociados. Del mismo modo, eliminar un `Ejercicio` borra en cascada todas sus `Valoracion` hijas mediante `on_delete=models.CASCADE` ([appFitGym/migrations/0001_initial.py:39](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py#L39), [appFitGym/migrations/0002_valoracion.py:23](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py#L23)).

Fuentes: [appFitGym/migrations/0001_initial.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0001_initial.py), [appFitGym/migrations/0002_valoracion.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/migrations/0002_valoracion.py)

---

## 2.3 Datos iniciales y panel de administración

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/__init__.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/__init__.py)
- [appFitGym/admin.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py)
- [appFitGym/apps.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/apps.py)
- [appFitGym/fixtures/datos.json](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json)

</details>

Esta sección detalla los datos de inicialización proporcionados mediante fixtures JSON de Django (`datos.json`) y la configuración de la interfaz de administración de Django ([`appFitGym/admin.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py)) para gestionar los modelos del dominio (`GrupoMuscular`, `Equipamiento`, `Ejercicio` y `Valoracion`).

---

### 1. Fixture de datos iniciales (`datos.json`)

La aplicación incluye un conjunto de datos predefinido en [`appFitGym/fixtures/datos.json`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json). Este fichero utiliza el formato estándar de serialización de Django para poblar la base de datos SQLite al ejecutar comandos como `python manage.py loaddata datos`.

El fixture define registros para las entidades del dominio:
1. **`appFitGym.grupomuscular`**: grupos musculares (*Pecho*, *Espalda*, *Pierna*, *Hombro*, *Brazo*, *Core*) ([appFitGym/fixtures/datos.json:2-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L2-L49)).
2. **`appFitGym.equipamiento`**: tipos de material (*Mancuernas*, *Barra olímpica*, *Poleas*, *Peso corporal*, etc.) ([appFitGym/fixtures/datos.json:50-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L50-L97)).
3. **`appFitGym.ejercicio`**: ejercicios vinculados a grupos musculares mediante clave ajena (`grupo`) y a equipamiento mediante relación muchos a muchos (`equipamiento`) ([appFitGym/fixtures/datos.json:98-278](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L98-L278)).

#### Arquitectura de entidades del fixture

El siguiente diagrama mapea los conceptos de dominio de los datos iniciales a sus definiciones JSON de modelo y campos en `datos.json`.

```mermaid
graph TD
    subgraph "Dominio en lenguaje natural"
        A["Grupos musculares"]
        B["Equipamiento"]
        C["Ejercicios"]
    end

    subgraph "Entidades en código: appFitGym/fixtures/datos.json"
        D["appFitGym.grupomuscular - PK 1-6 - Campos: nombre, descripcion"]
        E["appFitGym.equipamiento - PK 1-6 - Campos: nombre, descripcion"]
        F["appFitGym.ejercicio - PK 1-15 - Campos: grupo, nombre, descripcion, popularidad, equipamiento"]
    end

    A --> D
    B --> E
    C --> F
    F -.->|"ForeignKey"| D
    F -.->|"ManyToMany"| E
```

Fuentes: [appFitGym/fixtures/datos.json:1-278](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L1-L278)

---

### 2. Panel de administración de Django (`admin.py`)

El sitio de administración de Django se configura en [`appFitGym/admin.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py). Registra los modelos principales para ofrecer operaciones CRUD sobre la base de datos y aplica columnas y filtros personalizados para las valoraciones (`Valoracion`).

#### Registro de modelos

Los modelos básicos se registran directamente usando el método estándar `admin.site.register()` ([appFitGym/admin.py:4-6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L4-L6)):
* `GrupoMuscular` ([appFitGym/admin.py:4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L4))
* `Equipamiento` ([appFitGym/admin.py:5](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L5))
* `Ejercicio` ([appFitGym/admin.py:6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L6))

#### Personalización de `ValoracionAdmin`

Para las valoraciones (`Valoracion`), se define una subclase personalizada de `admin.ModelAdmin` para mejorar la vista de listado en el panel de administración ([appFitGym/admin.py:9-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L9-L14)):

```python
class ValoracionAdmin(admin.ModelAdmin):
    list_display = ('ejercicio', 'autor', 'puntuacion', 'fecha')
    list_filter = ('puntuacion', 'ejercicio__grupo')
```

* `list_display`: controla las columnas mostradas en el listado de cambios: ejercicio relacionado (`ejercicio`), autor (`autor`), puntuación numérica (`puntuacion`) y fecha (`fecha`) ([appFitGym/admin.py:10](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L10)).
* `list_filter`: habilita el filtrado lateral por puntuación (`puntuacion`) y el filtrado relacional por el grupo muscular del ejercicio (`ejercicio__grupo`) ([appFitGym/admin.py:11](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L11)).

La clase personalizada se registra junto con el modelo ([appFitGym/admin.py:14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L14)):
```python
admin.site.register(Valoracion, ValoracionAdmin)
```

#### Arquitectura del panel de administración

El siguiente diagrama relaciona los componentes de la interfaz administrativa con las clases y llamadas en [`appFitGym/admin.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py).

```mermaid
graph TD
    subgraph "Espacio de interfaz de administración"
        A["Registro por defecto de modelos"]
        B["Gestión personalizada de valoraciones"]
    end

    subgraph "Entidades en código: appFitGym/admin.py"
        C["admin.site.register: GrupoMuscular, Equipamiento, Ejercicio"]
        D["ValoracionAdmin (ModelAdmin)"]
        E["list_display: ejercicio, autor, puntuacion, fecha"]
        F["list_filter: puntuacion, ejercicio__grupo"]
    end

    A --> C
    B --> D
    D --> E
    D --> F
```

Fuentes: [appFitGym/admin.py:1-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L1-L14)
