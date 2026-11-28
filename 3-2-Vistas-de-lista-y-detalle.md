# 3.2 Vistas de lista y detalle

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)

</details>

## Propósito y alcance

Esta página documenta la capa de gestión de peticiones y vistas implementada en [`appFitGym/views.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py). Detalla las vistas basadas en clases (CBV) usadas para renderizar los destacados de la portada, las páginas de listado y las páginas de detalle de ejercicios, grupos musculares y equipamiento. Además, describe las optimizaciones de consultas a base de datos (como `select_related`), la inyección de contexto y los patrones que conectan vistas y plantillas.

---

## 1. Lógica de destacados en portada (`IndexView`)

La portada actúa como punto de entrada principal mostrando el ejercicio más popular de cada grupo muscular. Esto se gestiona en `IndexView`, que hereda de `TemplateView` ([appFitGym/views.py:18-19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L18-L19)).

Dentro de `IndexView.get_context_data`, la aplicación consulta todos los ejercicios ordenados por el nombre de su grupo muscular, popularidad descendente y alfabéticamente por nombre de ejercicio ([appFitGym/views.py:25-27](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L25-L27)). Después recorre el queryset manteniendo un conjunto en Python (`grupos_vistos`) para garantizar que solo el primer ejercicio (el más popular) de cada grupo se añada a la lista `destacados` ([appFitGym/views.py:28-32](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L28-L32)).

```mermaid
graph TD
    subgraph "Dominio en lenguaje natural"
        A["Petición de portada"] --> B["Calcular ejercicio más popular por grupo muscular"]
    end
    subgraph "Entidades en código"
        C["IndexView.get_context_data"] --> D["Ejercicio.objects.select_related('grupo')"]
        D --> E["Recorrido del queryset de Ejercicio"]
        E --> F["Comprobación en conjunto grupos_vistos"]
        F --> G["Construcción de context['destacados']"]
    end
    A --> C
    B --> D
```

*Fuentes: [appFitGym/views.py:18-33](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L18-L33)*

---

## 2. Implementación de vistas de lista

FitGym implementa las vistas de listado estándar mediante la clase genérica `ListView` de Django para cada modelo principal: `Ejercicio`, `GrupoMuscular` y `Equipamiento`.

- **`EjercicioListView`**: renderiza `lista_ejercicios.html` con un queryset optimizado mediante `select_related('grupo')` y ordenado por `nombre` ([appFitGym/views.py:36-39](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L36-L39)). Inyecta todos los objetos `GrupoMuscular` en el contexto para construir los botones de filtro en cliente ([appFitGym/views.py:41-45](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L41-L45)).
- **`GrupoListView`**: renderiza `lista_grupos.html` listando todas las instancias de `GrupoMuscular` ordenadas alfabéticamente por `nombre` ([appFitGym/views.py:93-96](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L93-L96)).
- **`EquipamientoListView`**: renderiza `lista_equipamientos.html` listando todas las instancias de `Equipamiento` ordenadas alfabéticamente por `nombre` ([appFitGym/views.py:110-113](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L110-L113)).

```mermaid
graph TD
    subgraph "Arquitectura de clases"
        LV["ListView"] --> ELV["EjercicioListView"]
        LV --> GLV["GrupoListView"]
        LV --> EQLV["EquipamientoListView"]
    end
    subgraph "Consultas y contexto"
        ELV -->|"select_related('grupo') + queryset grupos"| T1["lista_ejercicios.html"]
        GLV -->|"GrupoMuscular.objects.order_by('nombre')"| T2["lista_grupos.html"]
        EQLV -->|"Equipamiento.objects.order_by('nombre')"| T3["lista_equipamientos.html"]
    end
```

*Fuentes: [appFitGym/views.py:36-46](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L36-L46), [appFitGym/views.py:93-96](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L93-L96), [appFitGym/views.py:110-113](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L110-L113)*

---

## 3. Vistas de detalle y optimización de consultas

Las vistas de detalle presentan registros individuales y sus dependencias relacionadas. Para evitar consultas N+1, se aplican estrategias explícitas de optimización en estas vistas.

- **`EjercicioDetailView`**: hereda de `FormMixin` y `DetailView` ([appFitGym/views.py:49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49)). Optimiza la consulta base mediante `select_related('grupo')` ([appFitGym/views.py:55-56](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L55-L56)). En `get_context_data`, adjunta las relaciones ordenadas: `equipamientos` (`self.object.equipamiento.order_by('nombre')`) y `valoraciones` (`self.object.valoraciones.order_by('-fecha')`) ([appFitGym/views.py:58-62](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L58-L62)).
- **`GrupoDetailView`**: hereda de `DetailView` ([appFitGym/views.py:99](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L99)). Inyecta en el contexto los ejercicios asociados (`self.object.ejercicio_set.order_by('nombre')`) ([appFitGym/views.py:104-107](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L104-L107)).
- **`EquipamientoDetailView`**: hereda de `DetailView` ([appFitGym/views.py:116](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L116)). Inyecta en el contexto los ejercicios asociados con su grupo muscular precargado (`self.object.ejercicio_set.select_related('grupo').order_by('nombre')`) ([appFitGym/views.py:121-124](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L121-L124)).

```mermaid
graph TD
    subgraph "Clases de vista de detalle"
        EDV["EjercicioDetailView"] -->|"select_related('grupo')"| O1["Objeto Ejercicio"]
        GDV["GrupoDetailView"] -->|"ejercicio_set"| O2["Objeto GrupoMuscular"]
        EQDV["EquipamientoDetailView"] -->|"ejercicio_set.select_related('grupo')"| O3["Objeto Equipamiento"]
    end
    subgraph "Enriquecimiento de contexto"
        EDV --> C1["equipamientos y valoraciones"]
        GDV --> C2["ejercicios"]
        EQDV --> C3["ejercicios con grupo precargado"]
    end
```

*Fuentes: [appFitGym/views.py:49-62](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L62), [appFitGym/views.py:99-107](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L99-L107), [appFitGym/views.py:116-125](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L116-L125)*

---

## 4. Procesamiento de formularios y flujo AJAX en `EjercicioDetailView`

`EjercicioDetailView` gestiona tanto peticiones GET estándar como envíos POST de valoraciones (`ValoracionForm`) ([appFitGym/views.py:49-91](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L91)).

La función auxiliar `es_ajax(request)` comprueba la cabecera HTTP `x-requested-with` para identificar peticiones `XMLHttpRequest` asíncronas ([appFitGym/views.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L14)).

Cuando se recibe una petición POST ([appFitGym/views.py:64-69](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L64-L69)):
1. `form_valid(form)` guarda la valoración asociada a `self.object` ([appFitGym/views.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L74)). Si llega por AJAX, renderiza el fragmento de valoración (`fragmento_valoracion.html`) y devuelve un `JsonResponse` con el estado de éxito, el HTML renderizado, el total actualizado de valoraciones y un mensaje traducido ([appFitGym/views.py:75-83](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L75-L83)). En caso contrario, añade un mensaje de éxito de Django y redirige al detalle del ejercicio ([appFitGym/views.py:84-85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L84-L85)).
2. `form_invalid(form)` devuelve un `JsonResponse` con los errores de validación y código de estado `400` para peticiones AJAX, o vuelve a renderizar la plantilla con los errores en envíos estándar ([appFitGym/views.py:87-90](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L87-L90)).

*Fuentes: [appFitGym/views.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L14), [appFitGym/views.py:49-91](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L91)*
