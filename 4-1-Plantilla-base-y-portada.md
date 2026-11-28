# 4.1 Plantilla base y portada

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/templates/base.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html)
- [appFitGym/templates/index.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html)

</details>

Esta página documenta la arquitectura base del frontend de la aplicación `fitgym`, centrándose en la plantilla maestra ([`base.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html)) y en la portada ([`index.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html)). Detalla los patrones de herencia de plantillas, bloques HTML estructurales, elementos de navegación, el formulario de cambio de idioma y la presentación de los ejercicios destacados (`destacados`).

---

## Arquitectura de la plantilla base (`base.html`)

La plantilla maestra [`appFitGym/templates/base.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html) define el esqueleto del DOM, importa las hojas de estilo globales y scripts de cliente, configura títulos dinámicos, muestra notificaciones de mensajes y provee la navegación y controles de idioma.

### Estructura del documento y bloques

La plantilla comienza cargando las utilidades de estáticos e internacionalización y obteniendo el código del idioma activo mediante `{% get_current_language as LANGUAGE_CODE %}` ([appFitGym/templates/base.html:1-2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L2)). La etiqueta `<html>` refleja dinámicamente dicho idioma ([appFitGym/templates/base.html:2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L2)).

Los bloques disponibles para las plantillas hijas son:
- `{% block titulo %}`: renderiza el contenido de `<title>` dentro de `<head>` ([appFitGym/templates/base.html:6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L6)).
- `{% block contenido %}`: se inyecta dentro del elemento principal `<main>` para mostrar el contenido de cada página ([appFitGym/templates/base.html:42](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L42)).

### Navegación y formulario de internacionalización

El elemento `<header>` aloja la navegación principal del sitio y el formulario selector de idioma ([appFitGym/templates/base.html:10-33](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L10-L33)). Los enlaces apuntan a las vistas principales: `index`, `ejercicios`, `grupos` y `equipamientos` mediante `{% url %}` ([appFitGym/templates/base.html:14-17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L14-L17)).

El selector de idioma utiliza la vista integrada de Django `set_language` (`{% url 'set_language' %}`) mediante un formulario `POST` ([appFitGym/templates/base.html:20](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L20)) con un campo oculto `next` apuntando a `{{ request.get_full_path }}` ([appFitGym/templates/base.html:22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L22)). Los idiomas disponibles se consultan con `{% get_available_languages %}` y `{% get_language_info_list %}` para construir las etiquetas `<option>` ([appFitGym/templates/base.html:25-29](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L25-L29)). Un botón de envío marcado con la clase `js-oculto` permite degradación elegante si JavaScript está desactivado, ocultándose cuando JS está activo ([appFitGym/templates/base.html:31](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L31)).

### Mensajes y scripts

Debajo de la cabecera, `<main>` comprueba el contexto de mensajes de Django (`{% if messages %}`) y renderiza las notificaciones en una lista `<ul class="mensajes">` ([appFitGym/templates/base.html:35-41](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L35-L41)). El script global `fitgym.js` se carga al final del elemento `<body>` ([appFitGym/templates/base.html:47](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L47)).

```mermaid
graph TD
    subgraph "Estructura de código: base.html y enrutamiento"
        BaseHTML["appFitGym/templates/base.html"] --> Head["head y estilos.css"]
        BaseHTML --> Header["elemento header"]
        Header --> Nav["nav ul li a: index, ejercicios, grupos, equipamientos"]
        Header --> LangForm["form action set_language"]
        LangForm --> HiddenNext["input name=next value=request.get_full_path"]
        LangForm --> SelectLang["select name=language"]
        BaseHTML --> Main["elemento main"]
        Main --> Messages["bucle messages"]
        Main --> ContentBlock["block contenido"]
        BaseHTML --> Footer["elemento footer"]
        BaseHTML --> Script["script src=fitgym.js"]
    end
```

Fuentes: [appFitGym/templates/base.html:1-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L49)

---

## Presentación de portada y ejercicios destacados (`index.html`)

La plantilla de portada [`appFitGym/templates/index.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html) extiende `base.html` para renderizar la página de inicio ([appFitGym/templates/index.html:1-2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L1-L2)).

### Sección principal de presentación

La plantilla define el bloque `titulo` con un texto traducido seguido del nombre del sitio ([appFitGym/templates/index.html:4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L4)). Dentro del bloque `contenido`, una sección `<section class="presentacion">` muestra un bloque destacado con descripción y botones hacia `ejercicios` y `grupos` ([appFitGym/templates/base.html:4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L4), [appFitGym/templates/index.html:6-12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L6-L12)).

### Rejilla de ejercicios destacados (`destacados`)

La portada incluye un encabezado secundario para ejercicios destacados (`{% translate "Ejercicios destacados" %}`) ([appFitGym/templates/index.html:14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L14)). Comprueba la presencia de la variable de contexto `destacados` ([appFitGym/templates/index.html:15](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L15)):
- Si existe, recorre cada ejercicio `e` en `destacados` usando un contenedor de tarjetas (`<ul class="tarjetas">`) ([appFitGym/templates/index.html:16-17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L16-L17)).
- Cada tarjeta muestra una etiqueta con enlace a su grupo muscular (`{% url 'grupo' e.grupo.id %}`) ([appFitGym/templates/index.html:19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L19)), el nombre del ejercicio (`{{ e.nombre }}`) ([appFitGym/templates/index.html:20](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L20)), un resumen de la descripción (`{{ e.descripcion|truncatewords:12 }}`) ([appFitGym/templates/index.html:21](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L21)) y un botón de enlace al detalle del ejercicio (`{% url 'ejercicio' e.id %}`) ([appFitGym/templates/index.html:22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L22)).
- Si la colección `destacados` está vacía, se muestra el mensaje alternativo (`{% translate "No hay ejercicios creados." %}`) ([appFitGym/templates/index.html:26-28](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L26-L28)).

```mermaid
graph TD
    subgraph "Flujo de datos y mapeo a entidades de código"
        IndexView["IndexView (Contexto: destacados)"] -->|"Pasa queryset"| IndexHTML["appFitGym/templates/index.html"]
        IndexHTML --> CheckDestacados{{"¿if destacados?"}}
        CheckDestacados -->|"True"| Loop["for e in destacados"]
        Loop --> Badge["a.etiqueta href grupo.id"]
        Loop --> Title["h3 nombre"]
        Loop --> Desc["p descripcion|truncatewords:12"]
        Loop --> DetailBtn["a.boton href ejercicio.id"]
        CheckDestacados -->|"False"| Fallback["p No hay ejercicios creados"]
    end
```

Fuentes: [appFitGym/templates/index.html:1-29](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L1-L29)
