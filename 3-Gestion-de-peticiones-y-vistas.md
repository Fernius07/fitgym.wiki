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
- [Enrutamiento URL e i18n_patterns](3-1-Enrutamiento-URL-e-i18n-patterns)
- [Vistas de lista y detalle](3-2-Vistas-de-lista-y-detalle)
- [Envío de valoraciones y flujo AJAX](3-3-Envio-de-valoraciones-y-flujo-AJAX)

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

Para detalles completos sobre prefijos de idioma, rutas de traducción y nombres de URL, consulta [Enrutamiento URL e i18n_patterns](3-1-Enrutamiento-URL-e-i18n-patterns).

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

Para profundizar en el algoritmo de agrupación de `IndexView`, la optimización de querysets y las vistas de lista y detalle, consulta [Vistas de lista y detalle](3-2-Vistas-de-lista-y-detalle).

---

## Envío de valoraciones y flujos asíncronos

Las vistas de detalle como `EjercicioDetailView` combinan `FormMixin` con `DetailView` para procesar las valoraciones enviadas por los usuarios (`ValoracionForm`) ([appFitGym/views.py:49-53](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L53)).

La aplicación detecta peticiones asíncronas mediante la función auxiliar `es_ajax(request)` ([appFitGym/views.py:13-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L14)), que inspecciona la cabecera HTTP `x-requested-with`. Según si la petición procede de un `fetch` de JavaScript o de un envío clásico, `EjercicioDetailView` devuelve un `JsonResponse` con el fragmento HTML renderizado ([appFitGym/views.py:75-83](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L75-L83)) o realiza una redirección HTTP estándar ([appFitGym/views.py:84-85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L84-L85)).

Fuentes: [appFitGym/views.py:1-91](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L1-L91)

Para ver la implementación completa de `es_ajax`, la integración de `ValoracionForm` y el renderizado del fragmento parcial, consulta [Envío de valoraciones y flujo AJAX](3-3-Envio-de-valoraciones-y-flujo-AJAX).
