# 3. Gestión de peticiones y vistas

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/urls.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py)
- [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)

</details>

## Propósito y alcance

Esta página ofrece una visión general de cómo se enrutan y gestionan las peticiones HTTP entrantes en la aplicación FitGym. FitGym se apoya en el ciclo petición-respuesta de Django, combinando enrutamiento internacionalizado (`i18n_patterns`) y vistas basadas en clases (CBV) definidas en [`appFitGym/views.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py) ([appFitGym/views.py:1-126](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L1-L126)) y [`appFitGym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py) ([appFitGym/urls.py:1-13](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L1-L13)).

Como página padre, este documento resume los patrones de enrutamiento, la jerarquía de herencia de las vistas, las estrategias de optimización de consultas y el manejo de envíos POST por AJAX. Para el detalle técnico completo, consulta sus páginas hijas:
- [Enrutamiento URL e i18n_patterns](#31-enrutamiento-url-e-i18n_patterns)
- [Vistas de lista y detalle](#32-vistas-de-lista-y-detalle)
- [Envío de valoraciones y flujo AJAX](#33-envío-de-valoraciones-y-flujo-ajax)

---

## Arquitectura: enrutamiento URL y despacho

Las peticiones entrantes son interceptadas inicialmente por la configuración raíz de URLs y despachadas mediante patrones con prefijo de idioma antes de llegar a las rutas de la aplicación en [`appFitGym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py) ([appFitGym/urls.py:4-12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L4-L12)).

**Diagrama: Arquitectura de enrutamiento URL hasta el despacho a CBV:**

```mermaid
graph TD
    Client["Navegador del cliente"] -->|"Petición"| RootUrls["fitgym/urls.py: i18n_patterns"]
    RootUrls -->|"Despacho por prefijo"| AppUrls["appFitGym/urls.py: urlpatterns"]
    AppUrls -->|"Ruta ''"| Index["appFitGym/views.py: IndexView"]
    AppUrls -->|"Ruta 'ejercicios/'"| EjercicioList["appFitGym/views.py: EjercicioListView"]
    AppUrls -->|"Ruta 'ejercicios/<int:pk>/'"| EjercicioDetail["appFitGym/views.py: EjercicioDetailView"]
    AppUrls -->|"Ruta 'grupos/'"| GrupoList["appFitGym/views.py: GrupoListView"]
    AppUrls -->|"Ruta 'grupos/<int:pk>/'"| GrupoDetail["appFitGym/views.py: GrupoDetailView"]
    AppUrls -->|"Ruta 'equipamientos/'"| EquipList["appFitGym/views.py: EquipamientoListView"]
    AppUrls -->|"Ruta 'equipamientos/<int:pk>/'"| EquipDetail["appFitGym/views.py: EquipamientoDetailView"]
```

Fuentes: [appFitGym/urls.py:1-12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L1-L12), [appFitGym/views.py:1-125](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L1-L125)

Para detalles completos sobre prefijos de idioma, rutas de traducción y nombres de URL, consulta [Enrutamiento URL e i18n_patterns](#31-enrutamiento-url-e-i18n_patterns).

---

## Vistas basadas en clases y optimización de consultas

FitGym implementa vistas genéricas basadas en clases de Django (`TemplateView`, `ListView` y `DetailView`) para gestionar la presentación de listados y detalles. Para evitar problemas de rendimiento N+1, las vistas utilizan activamente `select_related` y consultas agrupadas.

La portada está gestionada por `IndexView` ([appFitGym/views.py:18-33](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L18-L33)), que extrae el ejercicio más popular de cada grupo muscular recorriendo un único queryset ordenado ([appFitGym/views.py:25-31](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L25-L31)). Las vistas de lista y detalle de ejercicios, grupos musculares (`GrupoMuscular`) y equipamiento (`Equipamiento`) estructuran sus querysets para traer las claves ajenas necesarias en una sola consulta.

**Diagrama: Flujo POST y manejo AJAX en `EjercicioDetailView`:**

```mermaid
graph TD
    PostReq["Petición POST del cliente a EjercicioDetailView"] --> CheckAjax["appFitGym/views.py: es_ajax(request)"]
    CheckAjax -->|"AJAX True (válido)"| JsonFlow["Formulario válido -> JsonResponse con fragmento_valoracion.html"]
    CheckAjax -->|"AJAX False (válido)"| SyncFlow["Formulario válido -> Redirección al detalle de Ejercicio"]
    CheckAjax -->|"Formulario inválido (AJAX)"| JsonErr["Devuelve JsonResponse 400 con form.errors"]
    CheckAjax -->|"Formulario inválido (normal)"| SyncErr["Renderiza el formulario con errores"]
```

Fuentes: [appFitGym/views.py:13-91](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L91)

Para profundizar en el algoritmo de agrupación de `IndexView`, la optimización de querysets y las vistas de lista y detalle, consulta [Vistas de lista y detalle](#32-vistas-de-lista-y-detalle).

---

## Envío de valoraciones y flujos asíncronos

Las vistas de detalle como `EjercicioDetailView` combinan `FormMixin` con `DetailView` para procesar las valoraciones enviadas por los usuarios (`ValoracionForm`) ([appFitGym/views.py:49-53](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L53)).

La aplicación detecta peticiones asíncronas mediante la función auxiliar `es_ajax(request)` ([appFitGym/views.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L14)), que inspecciona la cabecera HTTP `x-requested-with`. Según si la petición procede de un `fetch` de JavaScript o de un envío clásico, `EjercicioDetailView` devuelve un `JsonResponse` con el fragmento HTML renderizado ([appFitGym/views.py:75-83](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L75-L83)) o realiza una redirección HTTP estándar ([appFitGym/views.py:84-85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L84-L85)).

Fuentes: [appFitGym/views.py:1-91](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L1-L91)

Para ver la implementación completa de `es_ajax`, la integración de `ValoracionForm` y el renderizado del fragmento parcial, consulta [Envío de valoraciones y flujo AJAX](#33-envío-de-valoraciones-y-flujo-ajax).

---

## 3.1 Enrutamiento URL e `i18n_patterns`

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/urls.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py)
- [fitgym/urls.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py)

</details>

Esta página documenta la arquitectura de enrutamiento de URLs de la aplicación FitGym, detallando cómo se analizan las peticiones HTTP entrantes, cómo se añade el prefijo de internacionalización (i18n) y cómo se despachan a las vistas basadas en clases dentro de [`fitgym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py) y [`appFitGym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py).

---

### 1. Configuración global de URLs (`fitgym/urls.py`)

El enrutador raíz gestiona las rutas de nivel superior, la interfaz de administración, el endpoint de cambio de idioma y los prefijos de URL internacionalizados.

El archivo importa `i18n_patterns` de `django.conf.urls.i18n` para anteponer automáticamente el código de idioma activo (`/es/` o `/en/`) a las URLs públicas ([fitgym/urls.py:1-3](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py#L1-L3)).

```python
from django.conf.urls.i18n import i18n_patterns
from django.contrib import admin
from django.urls import include, path

urlpatterns = [
    path('i18n/', include('django.conf.urls.i18n')),
]

urlpatterns += i18n_patterns(
    path('', include('appFitGym.urls')),
    path('admin/', admin.site.urls),
)
```

- **Endpoint del selector de idioma**: la ruta sin prefijo de idioma `path('i18n/', include('django.conf.urls.i18n'))` registra la vista integrada de Django para guardar el idioma elegido mediante peticiones POST ([fitgym/urls.py:5-8](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py#L5-L8)).
- **Patrones internacionalizados**: todas las rutas principales de la aplicación y el sitio de administración de Django quedan envueltos en `i18n_patterns(...)`, garantizando el prefijo de idioma ([fitgym/urls.py:10-14](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py#L10-L14)).

Fuentes: [fitgym/urls.py:1-14](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py#L1-L14)

---

### 2. Configuración de URLs de la aplicación (`appFitGym/urls.py`)

El módulo de enrutamiento de la aplicación asocia rutas concretas con las vistas basadas en clases de `appFitGym.views`. Todas las rutas definidas aquí heredan el prefijo de idioma establecido por `fitgym/urls.py`.

```python
from django.urls import path
from . import views

urlpatterns = [
    path('', views.IndexView.as_view(), name='index'),
    path('ejercicios/', views.EjercicioListView.as_view(), name='ejercicios'),
    path('ejercicios/<int:pk>/', views.EjercicioDetailView.as_view(), name='ejercicio'),
    path('grupos/', views.GrupoListView.as_view(), name='grupos'),
    path('grupos/<int:pk>/', views.GrupoDetailView.as_view(), name='grupo'),
    path('equipamientos/', views.EquipamientoListView.as_view(), name='equipamientos'),
    path('equipamientos/<int:pk>/', views.EquipamientoDetailView.as_view(), name='equipamiento'),
]
```

La siguiente tabla resume las asociaciones de rutas, parámetros y vistas destino:

| Patrón de ruta | Vista basada en clases | Nombre (`name=`) | Descripción |
| :--- | :--- | :--- | :--- |
| `''` | `views.IndexView.as_view()` | `'index'` | Portada con los ejercicios destacados ([appFitGym/urls.py:5](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L5)) |
| `'ejercicios/'` | `views.EjercicioListView.as_view()` | `'ejercicios'` | Lista filtrable de todos los ejercicios ([appFitGym/urls.py:6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L6)) |
| `'ejercicios/<int:pk>/'` | `views.EjercicioDetailView.as_view()` | `'ejercicio'` | Detalle de un ejercicio y envío de valoraciones ([appFitGym/urls.py:7](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L7)) |
| `'grupos/'` | `views.GrupoListView.as_view()` | `'grupos'` | Lista de grupos musculares ([appFitGym/urls.py:8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L8)) |
| `'grupos/<int:pk>/'` | `views.GrupoDetailView.as_view()` | `'grupo'` | Detalle de un grupo muscular y sus ejercicios ([appFitGym/urls.py:9](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L9)) |
| `'equipamientos/'` | `views.EquipamientoListView.as_view()` | `'equipamientos'` | Lista de equipamiento ([appFitGym/urls.py:10](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L10)) |
| `'equipamientos/<int:pk>/'` | `views.EquipamientoDetailView.as_view()` | `'equipamiento'` | Detalle de equipamiento y ejercicios asociados ([appFitGym/urls.py:11](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L11)) |

Fuentes: [appFitGym/urls.py:1-12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L1-L12)

---

### 3. Flujo de enrutamiento de peticiones

El siguiente diagrama conecta la intención de enrutamiento con las entidades de código, mostrando cómo una petición atraviesa los patrones globales, el prefijo de idioma y las rutas de la app hasta resolver en una vista concreta.

```mermaid
graph TD
    IncomingRequest["Petición HTTP entrante"] --> GlobalRouter["fitgym/urls.py: urlpatterns"]

    GlobalRouter -->|"/i18n/"| LangView["django.conf.urls.i18n"]
    GlobalRouter -->|"/es/ o /en/"| I18nPatterns["fitgym/urls.py: i18n_patterns"]

    I18nPatterns -->|"/admin/"| AdminSite["admin.site.urls"]
    I18nPatterns -->|"Rutas de la app"| AppRouter["appFitGym/urls.py: urlpatterns"]

    AppRouter -->|"''"| IndexRoute["views.IndexView.as_view()"]
    AppRouter -->|"'ejercicios/'"| EjercicioListRoute["views.EjercicioListView.as_view()"]
    AppRouter -->|"'ejercicios/&lt;int:pk&gt;/'"| EjercicioDetailRoute["views.EjercicioDetailView.as_view()"]
    AppRouter -->|"'grupos/'"| GrupoListRoute["views.GrupoListView.as_view()"]
    AppRouter -->|"'grupos/&lt;int:pk&gt;/'"| GrupoDetailRoute["views.GrupoDetailView.as_view()"]
    AppRouter -->|"'equipamientos/'"| EquipamientoListRoute["views.EquipamientoListView.as_view()"]
    AppRouter -->|"'equipamientos/&lt;int:pk&gt;/'"| EquipamientoDetailRoute["views.EquipamientoDetailView.as_view()"]
```

Fuentes: [fitgym/urls.py:1-14](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py#L1-L14), [appFitGym/urls.py:1-12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L1-L12)

---

### 4. Resolución de URLs y mapeo inverso

Las plantillas y vistas de Django referencian rutas usando nombres simbólicos. El envoltorio `i18n_patterns` antepone automáticamente el prefijo del idioma activo cuando se usa la etiqueta `{% url %}` o la función `reverse()`.

```mermaid
graph LR
    TemplateTag["Etiqueta de plantilla {% url 'ejercicio' pk=1 %}"] --> ReverseEngine["Resolvedor de URLs de Django"]
    CodeRedirect["Python redirect('ejercicios')"] --> ReverseEngine

    ReverseEngine --> AppPatterns["appFitGym/urls.py: name='ejercicio'"]
    AppPatterns --> GlobalPatterns["fitgym/urls.py: i18n_patterns"]
    GlobalPatterns --> FinalURL["URL generada: /es/ejercicios/1/"]
```

Fuentes: [fitgym/urls.py:10-14](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py#L10-L14), [appFitGym/urls.py:4-12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py#L4-L12)

---

## 3.2 Vistas de lista y detalle

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)

</details>

### Propósito y alcance

Esta página documenta la capa de gestión de peticiones y vistas implementada en [`appFitGym/views.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py). Detalla las vistas basadas en clases (CBV) usadas para renderizar los destacados de la portada, las páginas de listado y las páginas de detalle de ejercicios, grupos musculares y equipamiento. Además, describe las optimizaciones de consultas a base de datos (como `select_related`), la inyección de contexto y los patrones que conectan vistas y plantillas.

---

### 1. Lógica de destacados en portada (`IndexView`)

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

### 2. Implementación de vistas de lista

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

### 3. Vistas de detalle y optimización de consultas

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

### 4. Procesamiento de formularios y flujo AJAX en `EjercicioDetailView`

`EjercicioDetailView` gestiona tanto peticiones GET estándar como envíos POST de valoraciones (`ValoracionForm`) ([appFitGym/views.py:49-91](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L91)).

La función auxiliar `es_ajax(request)` comprueba la cabecera HTTP `x-requested-with` para identificar peticiones `XMLHttpRequest` asíncronas ([appFitGym/views.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L14)).

Cuando se recibe una petición POST ([appFitGym/views.py:64-69](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L64-L69)):
1. `form_valid(form)` guarda la valoración asociada a `self.object` ([appFitGym/views.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L74)). Si llega por AJAX, renderiza el fragmento de valoración (`fragmento_valoracion.html`) y devuelve un `JsonResponse` con el estado de éxito, el HTML renderizado, el total actualizado de valoraciones y un mensaje traducido ([appFitGym/views.py:75-83](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L75-L83)). En caso contrario, añade un mensaje de éxito de Django y redirige al detalle del ejercicio ([appFitGym/views.py:84-85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L84-L85)).
2. `form_invalid(form)` devuelve un `JsonResponse` con los errores de validación y código de estado `400` para peticiones AJAX, o vuelve a renderizar la plantilla con los errores en envíos estándar ([appFitGym/views.py:87-90](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L87-L90)).

*Fuentes: [appFitGym/views.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L14), [appFitGym/views.py:49-91](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L91)*

---

## 3.3 Envío de valoraciones y flujo AJAX

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py)
- [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)
- [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)
- [fitgym/settings.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py)

</details>

### Propósito y alcance

Esta página explica la implementación técnica del envío de valoraciones dentro de la aplicación FitGym. Detalla el formulario basado en modelo `ValoracionForm`, el doble comportamiento de `EjercicioDetailView` ante peticiones (soportando redirecciones HTTP tradicionales y peticiones asíncronas `XMLHttpRequest`), la función auxiliar `es_ajax` y el renderizado dinámico de fragmentos de valoración mediante `JsonResponse` y [`fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html).

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py), [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)

---

### Definición y validación del formulario (`ValoracionForm`)

La capa de formulario para las valoraciones de usuarios se implementa en [`appFitGym/forms.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py) mediante `ValoracionForm`, que hereda de `forms.ModelForm` y se enlaza al modelo `Valoracion`.

```python
class ValoracionForm(forms.ModelForm):
    class Meta:
        model = Valoracion
        fields = ['autor', 'puntuacion', 'comentario']
```

([appFitGym/forms.py:7-10](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L7-L10))

#### Configuración de campos y widgets

| Campo | Tipo de campo | Tipo de widget | Atributos personalizados / Opciones |
| :--- | :--- | :--- | :--- |
| `autor` | `CharField` | `TextInput` (por defecto) | Etiqueta: `_('Tu nombre')` ([appFitGym/forms.py:12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L12)) |
| `puntuacion` | `ChoiceField` | `forms.Select` | Opciones: `[(i, '★' * i) for i in range(5, 0, -1)]` (de 5 a 1 estrellas) ([appFitGym/forms.py:17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L17)) |
| `comentario` | `CharField` | `forms.Textarea` | Atributos: `{'rows': 3}`, Etiqueta: `_('Comentario')` ([appFitGym/forms.py:14-18](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L14-L18)) |

Fuentes: [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py)

---

### Enrutamiento y lógica de la vista (`EjercicioDetailView`)

`EjercicioDetailView` hereda de `FormMixin` y `DetailView` para mostrar el detalle de un ejercicio junto con el formulario `ValoracionForm` vacío o ligado a datos enviados ([appFitGym/views.py:49-53](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L53)).

#### Gestión de peticiones HTTP POST

Cuando un usuario envía una valoración, el método `post` intercepta la petición:

```python
    def post(self, request, *args, **kwargs):
        self.object = self.get_object()
        form = self.get_form()
        if form.is_valid():
            return self.form_valid(form)
        return self.form_invalid(form)
```

([appFitGym/views.py:64-69](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L64-L69))

1. **`get_object()`**: recupera la instancia `Ejercicio` correspondiente, optimizada con `.select_related('grupo')` ([appFitGym/views.py:55-56](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L55-L56)).
2. **`get_form()`**: instancia `ValoracionForm` con los datos de `request.POST`.
3. **Validación**: delega en `form_valid(form)` o `form_invalid(form)` según la validez del formulario.

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)

---

### Detección AJAX y renderizado del fragmento

Para soportar envíos fluidos desde el cliente sin recargar la página, la aplicación detecta las peticiones asíncronas usando la función `es_ajax` ([appFitGym/views.py:13-15](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L15)).

#### Función auxiliar AJAX

```python
def es_ajax(request):
    return request.headers.get('x-requested-with') == 'XMLHttpRequest'
```

([appFitGym/views.py:13-15](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L15))

#### Flujo de envío válido (`form_valid`)

Si el formulario es válido, `form_valid` comprueba si la petición es una llamada AJAX:
* **Si es AJAX (`es_ajax == True`)**:
  1. Crea la valoración asociada a `self.object` con `commit=False` y la persiste en base de datos ([appFitGym/views.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L74)).
  2. Renderiza la nueva valoración en una cadena HTML usando `render_to_string` con [`appFitGym/templates/fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html) ([appFitGym/views.py:76-77](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L76-L77)).
  3. Devuelve un `JsonResponse` con el estado (`ok: True`), el fragmento HTML renderizado, el recuento total actualizado y un mensaje de confirmación traducido ([appFitGym/views.py:78-83](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L78-L83)).
* **Si es tradicional (`es_ajax == False`)**:
  1. Guarda la valoración ([appFitGym/views.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L74)).
  2. Añade un mensaje flash con `messages.success` ([appFitGym/views.py:84](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L84)).
  3. Redirige a la página de detalle del ejercicio con `redirect(self.object)` ([appFitGym/views.py:85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L85)).

```python
    def form_valid(self, form):
        valoracion = form.save(commit=False)
        valoracion.ejercicio = self.object
        valoracion.save()
        if es_ajax(self.request):
            html = render_to_string('fragmento_valoracion.html',
                                    {'v': valoracion}, request=self.request)
            return JsonResponse({
                'ok': True,
                'html': html,
                'total': self.object.valoraciones.count(),
                'mensaje': _('¡Gracias por tu valoración!'),
            })
        messages.success(self.request, _('¡Gracias por tu valoración!'))
        return redirect(self.object)
```

([appFitGym/views.py:71-85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L85))

#### Flujo de envío inválido (`form_invalid`)

Si la validación falla:
* **Si es AJAX (`es_ajax == True`)**: devuelve un `JsonResponse` con `ok: False`, el diccionario de errores del formulario y código HTTP `400` ([appFitGym/views.py:87-89](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L87-L89)).
* **Si es tradicional**: vuelve a renderizar la plantilla de detalle con los errores ligados al formulario ([appFitGym/views.py:90](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L90)).

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)

---

### Diagramas arquitectónicos

#### Diagrama 1: Flujo de control del envío de valoraciones (de negocio a código)

```mermaid
graph TD
    Client["Navegador del cliente"] -->|"HTTP POST"| URLRouter["appFitGym/urls.py"]
    URLRouter -->|"Despacha"| View["EjercicioDetailView.post()"]

    View -->|"get_form()"| Form["ValoracionForm"]
    Form -->|"Valida"| ValidCheck{{"¿form.is_valid()?"}}

    ValidCheck -->|"Válido"| Save["valoracion.save()"]
    Save --> AjaxCheck{{"¿es_ajax(request)?"}}

    AjaxCheck -->|"True (XMLHttpRequest)"| Render["render_to_string('fragmento_valoracion.html')"]
    Render --> JsonResp["JsonResponse({ok: True, html, total, mensaje})"]
    JsonResp --> Client

    AjaxCheck -->|"False (Tradicional)"| Redirect["redirect(self.object)"]
    Redirect --> Client

    ValidCheck -->|"Inválido"| InvalidAjax{{"¿es_ajax(request)?"}}
    InvalidAjax -->|"True"| JsonErr["JsonResponse({ok: False, errores}, status=400)"]
    InvalidAjax -->|"False"| ReRender["render_to_response(context)"]
```

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py), [appFitGym/urls.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py)

#### Diagrama 2: Mapa de relaciones entre componentes

```mermaid
graph LR
    subgraph subcode["Entidades en código"]
        EDV["EjercicioDetailView"]
        VF["ValoracionForm"]
        ValModel["Valoracion (Modelo)"]
        AjaxHelper["es_ajax()"]
        FragTemplate["fragmento_valoracion.html"]
    end

    EDV -->|"usa"| VF
    VF -->|"enlaza con"| ValModel
    EDV -->|"invoca"| AjaxHelper
    EDV -->|"renderiza"| FragTemplate
```

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py), [appFitGym/models.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py), [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)
