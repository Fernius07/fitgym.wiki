# Visión general

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md)
- [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)
- [repositorio.txt](https://github.com/Fernius07/fitgym/blob/main/repositorio.txt)

</details>

## Propósito y alcance

FitGym & Workout es una aplicación web basada en Django desarrollada para la asignatura de Ingeniería Web (grupo IW-BI-09) ([README.md:1-3](https://github.com/Fernius07/fitgym/blob/main/README.md#L1-L3)). La plataforma ofrece un catálogo de ejercicios de fuerza y acondicionamiento, estructurados según los grupos musculares que trabajan y el equipamiento necesario ([README.md:1-3](https://github.com/Fernius07/fitgym/blob/main/README.md#L1-L3)). Esta página de la wiki sirve como punto de entrada de alto nivel para la arquitectura del código de FitGym, resumiendo sus funcionalidades de dominio y su diseño Modelo-Vista-Plantilla (MVT), y enlazando con las páginas hijas de puesta en marcha ([Primeros pasos](1-1-Primeros-pasos)) y configuración ([Configuración del proyecto](1-2-Configuracion-del-proyecto)).

Fuentes: [README.md:1-3](https://github.com/Fernius07/fitgym/blob/main/README.md#L1-L3)

---

## Arquitectura MVT de Django

La aplicación sigue el patrón arquitectónico estándar de Django Modelo-Vista-Plantilla (MVT) ([README.md:20-21](https://github.com/Fernius07/fitgym/blob/main/README.md#L20-L21)). El enrutamiento de peticiones se gestiona de forma centralizada en [`fitgym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py) y se delega a [`appFitGym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py) mediante patrones de internacionalización (`i18n_patterns`) ([README.md:23](https://github.com/Fernius07/fitgym/blob/main/README.md#L23)). Las vistas basadas en clases (CBV) ubicadas en [`appFitGym/views.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py) gestionan la lógica de negocio e interactúan con los modelos de persistencia definidos en [`appFitGym/models.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py) ([README.md:20-22](https://github.com/Fernius07/fitgym/blob/main/README.md#L20-L22)). La salida renderizada se apoya en las plantillas alojadas en [`appFitGym/templates/`](https://github.com/Fernius07/fitgym/tree/main/appFitGym/templates) combinadas con los estilos de [`appFitGym/static/css/estilos.css`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css) ([README.md:40-45](https://github.com/Fernius07/fitgym/blob/main/README.md#L40-L45)).

```mermaid
graph TD
    Client["Navegador del cliente"] -->|"Petición HTTP /es/"| URL["fitgym/urls.py y appFitGym/urls.py"]
    URL -->|"Coincidencia de ruta"| View["appFitGym/views.py (CBV)"]
    View -->|"Consulta / Guardado"| Model["appFitGym/models.py"]
    Model -->|"ORM / SQLite"| DB[("db.sqlite3")]
    View -->|"Datos de contexto"| Template["appFitGym/templates/"]
    Template -->|"Respuesta HTML"| Client
```

*Fuentes: [README.md:20-23](https://github.com/Fernius07/fitgym/blob/main/README.md#L20-L23), [README.md:35-46](https://github.com/Fernius07/fitgym/blob/main/README.md#L35-L46)*

---

## Resumen de funcionalidades

La plataforma FitGym integra varios módulos principales y capacidades orientadas al usuario, respaldados por fixtures de datos iniciales y un panel de administración ([README.md:5-13](https://github.com/Fernius07/fitgym/blob/main/README.md#L5-L13)).

```mermaid
graph LR
    User["Usuario / Administrador"] --> Portada["TemplateView: index.html"]
    User --> Ejercicios["ListView: lista_ejercicios.html"]
    User --> Detalle["DetailView: detalle_ejercicio.html"]
    User --> Grupos["ListView: lista_grupos.html"]
    User --> Equipamiento["ListView: lista_equipamientos.html"]
    User --> Admin["Panel de administración Django /admin"]

    Portada -->|"Consulta optimizada"| DB[("appFitGym/fixtures/datos.json")]
    Ejercicios -->|"Filtro en vivo JS"| JS["appFitGym/static/js/fitgym.js"]
    Detalle -->|"POST AJAX / FormMixin"| Valoracion["appFitGym/forms.py (ValoracionForm)"]
```

*Fuentes: [README.md:5-24](https://github.com/Fernius07/fitgym/blob/main/README.md#L5-L24), [README.md:40-45](https://github.com/Fernius07/fitgym/blob/main/README.md#L40-L45)*

Los bloques funcionales clave incluyen:
- **Portada (`index.html`):** muestra un ejercicio destacado por cada grupo muscular mediante consultas optimizadas ([README.md:7, 24](https://github.com/Fernius07/fitgym/blob/main/README.md#L7)).
- **Navegación e i18n:** cabecera global que permite cambiar el idioma entre español e inglés mediante `LocaleMiddleware` ([README.md:8, 23](https://github.com/Fernius07/fitgym/blob/main/README.md#L8)).
- **Ejercicios y filtrado:** catálogo completo con filtrado en vivo en el cliente por nombre y grupo muscular a través de [`appFitGym/static/js/fitgym.js`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js) ([README.md:9, 19](https://github.com/Fernius07/fitgym/blob/main/README.md#L9)).
- **Detalle de ejercicios y valoraciones:** combina `DetailView` y `FormMixin` para mostrar las especificaciones de cada ejercicio junto con las valoraciones enviadas mediante `ValoracionForm` ([README.md:10, 19-21](https://github.com/Fernius07/fitgym/blob/main/README.md#L10)).
- **Grupos musculares y equipamiento:** vistas jerárquicas que listan ejercicios filtrados por categoría anatómica o por el material necesario ([README.md:11-12](https://github.com/Fernius07/fitgym/blob/main/README.md#L11-L12)).
- **Panel de administración:** interfaz de administración integrada de Django para gestionar ejercicios, grupos musculares, equipamiento y valoraciones ([README.md:13](https://github.com/Fernius07/fitgym/blob/main/README.md#L13)).

Fuentes: [README.md:5-24](https://github.com/Fernius07/fitgym/blob/main/README.md#L5-L24)

---

## Páginas hijas

Para una documentación técnica más detallada, consulta las siguientes páginas hijas:
- [Primeros pasos](1-1-Primeros-pasos) — Configuración del entorno, uso de `manage.py`, migraciones de base de datos, carga de fixtures (`datos.json`) y ejecución del servidor de desarrollo.
- [Configuración del proyecto](1-2-Configuracion-del-proyecto) — Desglose detallado de [`fitgym/settings.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py) (aplicaciones instaladas, middleware, configuración de base de datos, endurecimiento de seguridad), junto con los puntos de entrada `wsgi.py` y `asgi.py`.

Fuentes: [README.md:35-68](https://github.com/Fernius07/fitgym/blob/main/README.md#L35-L68)
