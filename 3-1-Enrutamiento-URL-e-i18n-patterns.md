# 3.1 Enrutamiento URL e `i18n_patterns`

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/urls.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py)
- [fitgym/urls.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py)

</details>

Esta página documenta la arquitectura de enrutamiento de URLs de la aplicación FitGym, detallando cómo se analizan las peticiones HTTP entrantes, cómo se añade el prefijo de internacionalización (i18n) y cómo se despachan a las vistas basadas en clases dentro de [`fitgym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py) y [`appFitGym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py).

---

## 1. Configuración global de URLs (`fitgym/urls.py`)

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

## 2. Configuración de URLs de la aplicación (`appFitGym/urls.py`)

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

## 3. Flujo de enrutamiento de peticiones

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

## 4. Resolución de URLs y mapeo inverso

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
