# 4. Frontend y plantillas

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/templates/base.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html)

</details>

La arquitectura frontend de FitGym sigue el patrón MVT (Modelo-Vista-Plantilla) de Django, utilizando el motor de plantillas integrado, etiquetas de internacionalización, archivos estáticos localizados y mejora progresiva mediante JavaScript en el cliente. El sistema de plantillas se organiza alrededor de una plantilla base común que define la navegación global, el selector de idioma y la carga de recursos estáticos ([appFitGym/templates/base.html:1-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L49)).

Para los detalles de cada apartado, consulta sus páginas hijas:
- [Plantilla base y portada](4-1-Plantilla-base-y-portada) — bloques de `base.html`, navegación, selector de idioma y portada `index.html`.
- [Plantillas de ejercicios](4-2-Plantillas-de-ejercicios) — interfaz de filtrado de `lista_ejercicios.html`, `detalle_ejercicio.html` y `fragmento_valoracion.html`.
- [Plantillas de grupos y equipamiento](4-3-Plantillas-de-grupos-y-equipamiento) — `lista_grupos.html`, `detalle_grupo.html`, `lista_equipamientos.html` y `detalle_equipamiento.html`.
- [Hoja de estilos y JavaScript en cliente](4-4-Hoja-de-estilos-y-JavaScript-en-cliente) — sistema visual de `estilos.css` (tarjetas, etiquetas, filtros) y comportamientos de `fitgym.js`.

```mermaid
graph TD
    A["Petición del usuario"] --> B["Vista Django"]
    B --> C["base.html"]
    C --> D["index.html"]
    C --> E["lista_ejercicios.html"]
    C --> F["detalle_ejercicio.html"]
```

*Figura 4.1: Arquitectura de herencia de plantillas conectando la lógica de vistas con las plantillas HTML concretas.*

Fuentes: [appFitGym/templates/base.html:1-50](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L50)

---

## 4.1 Plantilla base y portada

La jerarquía de plantillas parte de [`base.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html), que define el esqueleto HTML global, la cabecera del documento, el menú de navegación, el área para mensajes flash y el pie de página ([appFitGym/templates/base.html:1-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L49)). Carga las etiquetas de estáticos e internacionalización (`{% load static i18n %}`) para renderizar recursos e idiomas ([appFitGym/templates/base.html:1](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1)). La barra de navegación enlaza con la portada, ejercicios, grupos musculares y equipamiento ([appFitGym/templates/base.html:12-19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L12-L19)). Además, un formulario en línea envía peticiones a `set_language` para cambiar el idioma activo ([appFitGym/templates/base.html:20-32](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L20-L32)).

La portada ([`index.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html)) hereda esta plantilla para presentar los ejercicios destacados y la introducción de la web. Para más detalles sobre bloques, resolución de enlaces y marcado de la portada, consulta [Plantilla base y portada](4-1-Plantilla-base-y-portada).

Fuentes: [appFitGym/templates/base.html:1-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L49)

---

## 4.2 Plantillas de ejercicios

Las vistas relacionadas con ejercicios utilizan plantillas específicas que permiten filtrado en el cliente, desglose de atributos y envío asíncrono de opiniones. La plantilla de listado ([`lista_ejercicios.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html)) ofrece controles de búsqueda por nombre y filtrado por grupo muscular. La plantilla de detalle ([`detalle_ejercicio.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html)) presenta la información completa junto con las valoraciones, integrando [`fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html) para renderizar cada valoración individual.

Para un análisis completo de los filtros, variables de contexto e integración del fragmento de valoraciones, consulta [Plantillas de ejercicios](4-2-Plantillas-de-ejercicios).

Fuentes: [appFitGym/templates/base.html:1-50](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L50)

---

## 4.3 Plantillas de grupos y equipamiento

Los grupos musculares y el equipamiento cuentan con sus propias vistas de lista y detalle para explorar ejercicios por categoría anatómica o por material necesario. Las plantillas `lista_grupos.html`, `detalle_grupo.html`, `lista_equipamientos.html` y `detalle_equipamiento.html` estructuran estas colecciones en rejillas flexibles de tarjetas y páginas de detalle.

Para la estructura y etiquetas de plantilla de grupos y equipamiento, consulta [Plantillas de grupos y equipamiento](4-3-Plantillas-de-grupos-y-equipamiento).

Fuentes: [appFitGym/templates/base.html:1-50](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L50)

---

## 4.4 Hoja de estilos y JavaScript en cliente

El diseño visual y el comportamiento en el cliente están encapsulados en recursos estáticos cargados desde `base.html`: la hoja de estilos [`estilos.css`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css) y el script [`fitgym.js`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js) ([appFitGym/templates/base.html:7, 47](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L7)). La hoja de estilos define la jerarquía visual de tarjetas, etiquetas, botones y filtros. La capa JavaScript gestiona mejoras progresivas como el envío automático del selector de idioma y el envío por AJAX de las valoraciones.

```mermaid
graph TD
    subgraph "Scripts en cliente"
        J["fitgym.js"]
    end
    subgraph "Hojas de estilos"
        S["estilos.css"]
    end
    subgraph "Integración en plantillas"
        B["base.html"] --> S
        B --> J
    end
    subgraph "Acciones"
        J --> L["selector-idioma onChange / submit"]
        L --> W["Vista set_language"]
    end
```

*Figura 4.2: Interacción de recursos en cliente conectando `fitgym.js` y `estilos.css` con `base.html`.*

Para definiciones detalladas de clases CSS, tokens de diseño y manejadores de eventos en `fitgym.js`, consulta [Hoja de estilos y JavaScript en cliente](4-4-Hoja-de-estilos-y-JavaScript-en-cliente).

Fuentes: [appFitGym/templates/base.html:1-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L49)
