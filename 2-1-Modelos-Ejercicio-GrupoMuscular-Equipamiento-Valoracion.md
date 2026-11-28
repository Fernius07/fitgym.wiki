# 2.1 Modelos: Ejercicio, GrupoMuscular, Equipamiento, Valoracion

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/models.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py)

</details>

## Propósito y alcance

Este documento detalla las definiciones del mapeo objeto-relacional (ORM) para las entidades principales de FitGym implementadas en [`appFitGym/models.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py). Cubre la especificación de campos, reglas de validación integradas, representaciones textuales, métodos de resolución de URL y topologías relacionales (`ForeignKey` y `ManyToManyField`) que conectan `GrupoMuscular`, `Equipamiento`, `Ejercicio` y `Valoracion`.

Fuentes: [appFitGym/models.py:1-60](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L1-L60)

---

## Modelos `GrupoMuscular` y `Equipamiento`

`GrupoMuscular` y `Equipamiento` actúan como entidades categóricas primarias de la aplicación. Ambas comparten un patrón estructural paralelo que contiene un nombre descriptivo y una descripción en texto largo.

### `GrupoMuscular`
* **`nombre`**: campo `models.CharField` limitado a una longitud máxima de `50` caracteres ([appFitGym/models.py:7](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L7)).
* **`descripcion`**: campo `models.TextField` que ofrece una descripción abierta del grupo muscular ([appFitGym/models.py:8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L8)).
* **`__str__`**: devuelve el atributo `nombre` para la representación en texto ([appFitGym/models.py:10-11](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L10-L11)).
* **`get_absolute_url`**: resuelve el nombre de ruta `'grupo'` usando la clave primaria de la instancia (`self.pk`) ([appFitGym/models.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L13-L14)).

### `Equipamiento`
* **`nombre`**: campo `models.CharField` con longitud máxima de `50` caracteres ([appFitGym/models.py:18](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L18)).
* **`descripcion`**: campo `models.TextField` que detalla el material o equipo ([appFitGym/models.py:19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L19)).
* **`__str__`**: devuelve el atributo `nombre` ([appFitGym/models.py:21-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L21-L22)).
* **`get_absolute_url`**: resuelve el nombre de ruta `'equipamiento'` mediante `self.pk` ([appFitGym/models.py:24-25](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L24-L25)).

Fuentes: [appFitGym/models.py:6-26](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L26)

---

## Modelo `Ejercicio`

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

## Modelo `Valoracion`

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

## Relaciones entre entidades del dominio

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

## Mapeo a entidades en código y flujo de datos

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
