# 4. Frontend y plantillas

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/templates/base.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html)

</details>

La arquitectura frontend de FitGym sigue el patrón MVT (Modelo-Vista-Plantilla) de Django, utilizando el motor de plantillas integrado, etiquetas de internacionalización, archivos estáticos localizados y mejora progresiva mediante JavaScript en el cliente. El sistema de plantillas se organiza alrededor de una plantilla base común que define la navegación global, el selector de idioma y la carga de recursos estáticos ([appFitGym/templates/base.html:1-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L49)).

Para los detalles de cada apartado, consulta sus páginas hijas:
- [Plantilla base y portada](#41-plantilla-base-y-portada) — bloques de `base.html`, navegación, selector de idioma y portada `index.html`.
- [Plantillas de ejercicios](#42-plantillas-de-ejercicios) — interfaz de filtrado de `lista_ejercicios.html`, `detalle_ejercicio.html` y `fragmento_valoracion.html`.
- [Plantillas de grupos y equipamiento](#43-plantillas-de-grupos-y-equipamiento) — `lista_grupos.html`, `detalle_grupo.html`, `lista_equipamientos.html` y `detalle_equipamiento.html`.
- [Hoja de estilos y JavaScript en cliente](#44-hoja-de-estilos-y-javascript-en-cliente) — sistema visual de `estilos.css` (tarjetas, etiquetas, filtros) y comportamientos de `fitgym.js`.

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

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/templates/base.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html)
- [appFitGym/templates/index.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html)

</details>

Esta página documenta la arquitectura base del frontend de la aplicación `fitgym`, centrándose en la plantilla maestra ([`base.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html)) y en la portada ([`index.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html)). Detalla los patrones de herencia de plantillas, bloques HTML estructurales, elementos de navegación, el formulario de cambio de idioma y la presentación de los ejercicios destacados (`destacados`).

---

### Arquitectura de la plantilla base (`base.html`)

La plantilla maestra [`appFitGym/templates/base.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html) define el esqueleto del DOM, importa las hojas de estilo globales y scripts de cliente, configura títulos dinámicos, muestra notificaciones de mensajes y provee la navegación y controles de idioma.

#### Estructura del documento y bloques

La plantilla comienza cargando las utilidades de estáticos e internacionalización y obteniendo el código del idioma activo mediante `{% get_current_language as LANGUAGE_CODE %}` ([appFitGym/templates/base.html:1-2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L1-L2)). La etiqueta `<html>` refleja dinámicamente dicho idioma ([appFitGym/templates/base.html:2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L2)).

Los bloques disponibles para las plantillas hijas son:
- `{% block titulo %}`: renderiza el contenido de `<title>` dentro de `<head>` ([appFitGym/templates/base.html:6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L6)).
- `{% block contenido %}`: se inyecta dentro del elemento principal `<main>` para mostrar el contenido de cada página ([appFitGym/templates/base.html:42](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L42)).

#### Navegación y formulario de internacionalización

El elemento `<header>` aloja la navegación principal del sitio y el formulario selector de idioma ([appFitGym/templates/base.html:10-33](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L10-L33)). Los enlaces apuntan a las vistas principales: `index`, `ejercicios`, `grupos` y `equipamientos` mediante `{% url %}` ([appFitGym/templates/base.html:14-17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L14-L17)).

El selector de idioma utiliza la vista integrada de Django `set_language` (`{% url 'set_language' %}`) mediante un formulario `POST` ([appFitGym/templates/base.html:20](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L20)) con un campo oculto `next` apuntando a `{{ request.get_full_path }}` ([appFitGym/templates/base.html:22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L22)). Los idiomas disponibles se consultan con `{% get_available_languages %}` y `{% get_language_info_list %}` para construir las etiquetas `<option>` ([appFitGym/templates/base.html:25-29](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L25-L29)). Un botón de envío marcado con la clase `js-oculto` permite degradación elegante si JavaScript está desactivado, ocultándose cuando JS está activo ([appFitGym/templates/base.html:31](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L31)).

#### Mensajes y scripts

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

### Presentación de portada y ejercicios destacados (`index.html`)

La plantilla de portada [`appFitGym/templates/index.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html) extiende `base.html` para renderizar la página de inicio ([appFitGym/templates/index.html:1-2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L1-L2)).

#### Sección principal de presentación

La plantilla define el bloque `titulo` con un texto traducido seguido del nombre del sitio ([appFitGym/templates/index.html:4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L4)). Dentro del bloque `contenido`, una sección `<section class="presentacion">` muestra un bloque destacado con descripción y botones hacia `ejercicios` y `grupos` ([appFitGym/templates/base.html:4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/base.html#L4), [appFitGym/templates/index.html:6-12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/index.html#L6-L12)).

#### Rejilla de ejercicios destacados (`destacados`)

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

---

## 4.2 Plantillas de ejercicios

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/templates/detalle_ejercicio.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html)
- [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)
- [appFitGym/templates/lista_ejercicios.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html)

</details>

### Visión general y alcance

Esta sección cubre las plantillas HTML encargadas de renderizar las vistas relacionadas con ejercicios en la aplicación FitGym. Implementan la capa de presentación para explorar el catálogo de ejercicios, consultar metadatos detallados (grupo muscular y equipamiento) e interactuar con las valoraciones mediante envío dinámico de formularios.

Las plantillas analizadas son:
- [`appFitGym/templates/lista_ejercicios.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html) — renderiza el catálogo de ejercicios con filtrado en cliente.
- [`appFitGym/templates/detalle_ejercicio.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html) — muestra los atributos del ejercicio, equipamiento necesario, grupo muscular y el formulario de valoraciones.
- [`appFitGym/templates/fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html) — plantilla parcial reutilizable para renderizar una valoración individual.

---

### Plantilla de lista de ejercicios (`lista_ejercicios.html`)

La plantilla de lista de ejercicios hereda del diseño base ([appFitGym/templates/lista_ejercicios.html:1](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L1)) y ofrece una interfaz interactiva pensada para el filtrado en el cliente con JavaScript.

#### Estructura de la plantilla e interfaz de filtrado

La plantilla comprueba si existen elementos en `lista_ejercicios` ([appFitGym/templates/lista_ejercicios.html:8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L8)). Cuando hay registros, renderiza un campo de búsqueda y una serie de botones de filtro por grupo muscular ([appFitGym/templates/lista_ejercicios.html:10-20](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L10-L20)).

Cada elemento (`<li>`) dentro de la lista `#lista-ejercicios` incluye atributos `data-*` para que los manejadores de eventos en JavaScript puedan filtrar y contar elementos sin peticiones al servidor ([appFitGym/templates/lista_ejercicios.html:21-29](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L21-L29)):
- `data-grupo`: almacena el ID de clave ajena del `GrupoMuscular` asociado ([appFitGym/templates/lista_ejercicios.html:23](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L23)).
- `data-nombre`: almacena el nombre en minúsculas del ejercicio para coincidencias de texto ([appFitGym/templates/lista_ejercicios.html:23](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L23)).

```mermaid
graph TD
    A["lista_ejercicios.html"] --> B["filtros (div)"]
    B --> C["buscador (input type=search)"]
    B --> D["filtro-grupos (div)"]
    D --> E["button.filtro (data-grupo)"]
    A --> F["lista-ejercicios (ul)"]
    F --> G["li (data-grupo, data-nombre)"]
    G --> H["etiqueta (a href=grupo)"]
    G --> I["h3 (nombre)"]
    G --> J["boton (a href=ejercicio)"]
```

*Fuentes: [appFitGym/templates/lista_ejercicios.html:1-34](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L1-L34)*

#### Internacionalización

Todas las cadenas visibles al usuario en `lista_ejercicios.html` están envueltas con la etiqueta `{% translate %}` de Django, tanto en etiquetas estáticas como en textos de marcador (`placeholder`) ([appFitGym/templates/lista_ejercicios.html:4-19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L4-L19)).

Fuentes: [appFitGym/templates/lista_ejercicios.html:1-34](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L1-L34)

---

### Plantilla de detalle de ejercicio (`detalle_ejercicio.html`)

La plantilla [`detalle_ejercicio.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html) renderiza la vista completa de un ejercicio individual, mostrando datos relacionales e integrando un formulario reactivo de valoraciones.

#### Contenido y relaciones

La plantilla muestra el nombre y descripción del ejercicio ([appFitGym/templates/detalle_ejercicio.html:7-8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L7-L8)), seguidos por el enlace a su grupo muscular ([appFitGym/templates/detalle_ejercicio.html:10-13](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L10-L13)) y la lista de equipamiento necesario ([appFitGym/templates/detalle_ejercicio.html:15-24](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L15-L24)). Si no hay equipamiento enlazado, muestra un mensaje alternativo ([appFitGym/templates/detalle_ejercicio.html:22-24](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L22-L24)).

#### Sección de valoraciones e integración del formulario

La sección de valoraciones recorre la lista `valoraciones` ([appFitGym/templates/detalle_ejercicio.html:28-32](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L28-L32)), incrustando `fragmento_valoracion.html` para cada elemento ([appFitGym/templates/detalle_ejercicio.html:30](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L30)).

El formulario de valoración (`#form-valoracion`) está configurado para enviar peticiones `POST` a la URL del ejercicio ([appFitGym/templates/detalle_ejercicio.html:36](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L36)):
- Incluye un token CSRF (`{% csrf_token %}`) ([appFitGym/templates/detalle_ejercicio.html:38](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L38)).
- Renderiza dinámicamente los campos del formulario con contenedores de error (`ul.errores`) ([appFitGym/templates/detalle_ejercicio.html:39-44](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L39-L44)).
- Incluye una región de estado (`#aviso-valoracion`) con `role="status"` para mostrar avisos tras el envío asíncrono (AJAX) ([appFitGym/templates/detalle_ejercicio.html:47](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L47)).

```mermaid
graph TD
    A["detalle_ejercicio.html"] --> B["ejercicio (contexto)"]
    A --> C["equipamientos (queryset)"]
    A --> D["valoraciones (lista)"]
    A --> E["form (ValoracionForm)"]
    D --> F["fragmento_valoracion.html"]
    E --> G["form-valoracion (form POST)"]
    G --> H["csrf_token"]
    G --> I["campo.errors"]
```

*Fuentes: [appFitGym/templates/detalle_ejercicio.html:1-52](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L1-L52)*

---

### Plantilla parcial de valoración (`fragmento_valoracion.html`)

[`fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html) es una plantilla parcial reutilizable diseñada para generar un único elemento de lista de valoración (`<li class="valoracion">`) ([appFitGym/templates/fragmento_valoracion.html:1](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L1)).

#### Detalles de implementación

1. **Renderizado de estrellas**: evalúa la puntuación entera `v.puntuacion` recorriendo la cadena `"12345"`, mostrando una estrella rellena (`★`) si el contador del bucle es menor o igual que la puntuación y una estrella vacía (`☆`) en caso contrario, con `role="img"` y `aria-label` accesibles ([appFitGym/templates/fragmento_valoracion.html:2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L2)).
2. **Metadatos**: muestra el autor (`v.autor`) y formatea la fecha de la valoración con el filtro corto de fecha de Django (`v.fecha|date:"SHORT_DATE_FORMAT"`) ([appFitGym/templates/fragmento_valoracion.html:3-4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L3-L4)).
3. **Cuerpo del comentario**: renderiza el texto del comentario dentro de un párrafo `<p>` ([appFitGym/templates/fragmento_valoracion.html:5](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L5)).

Fuentes: [appFitGym/templates/fragmento_valoracion.html:1-6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L1-L6)

---

## 4.3 Plantillas de grupos y equipamiento

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/templates/detalle_equipamiento.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_equipamiento.html)
- [appFitGym/templates/detalle_grupo.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_grupo.html)
- [appFitGym/templates/lista_equipamientos.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_equipamientos.html)
- [appFitGym/templates/lista_grupos.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_grupos.html)

</details>

El propósito y alcance de esta página es detallar la implementación de las plantillas HTML y componentes de diseño encargados de renderizar las vistas de grupos musculares (`GrupoMuscular`) y equipamiento (`Equipamiento`) en la aplicación FitGym. Incluye tanto las vistas de lista ([`lista_grupos.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_grupos.html), [`lista_equipamientos.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_equipamientos.html)) como las de detalle ([`detalle_grupo.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_grupo.html), [`detalle_equipamiento.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_equipamiento.html)), explicando su interacción con el lenguaje de plantillas de Django, las etiquetas i18n y el enrutamiento.

---

### 1. Visión general de vistas y plantillas de grupos y equipamiento

Las plantillas de grupos y equipamiento heredan del diseño principal (`base.html`) y emplean de forma extensiva la librería de etiquetas de internacionalización (`i18n`) para soportar la interfaz multilingüe. Reutilizan clases CSS compartidas (`.tarjetas`, `.boton`, `.etiqueta`) definidas en el sistema de estilos para mantener consistencia visual entre todas las pantallas de listado y detalle.

```mermaid
graph TD
    Base["base.html"] --> ListaGrupos["lista_grupos.html"]
    Base --> DetalleGrupo["detalle_grupo.html"]
    Base --> ListaEquip["lista_equipamientos.html"]
    Base --> DetalleEquip["detalle_equipamiento.html"]
```

Fuentes:
- [appFitGym/templates/lista_grupos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_grupos.html#L1-L22)
- [appFitGym/templates/detalle_grupo.html:1-26](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_grupo.html#L1-L26)
- [appFitGym/templates/lista_equipamientos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_equipamientos.html#L1-L22)
- [appFitGym/templates/detalle_equipamiento.html:1-27](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_equipamiento.html#L1-L27)

---

### 2. Plantillas de grupos musculares

#### Vista de lista: `lista_grupos.html`
La plantilla de lista de grupos musculares recorre la variable de contexto `lista_grupos`. Para cada registro muestra una tarjeta con el nombre del grupo, una descripción truncada (`truncatewords:12`) y un botón que enlaza a su ruta de detalle mediante `{% url 'grupo' g.id %}`.

```html
<!-- Resumen estructural de lista_grupos.html -->
{% for g in lista_grupos %}
    <h3>{{ g.nombre }}</h3>
    <p>{{ g.descripcion|truncatewords:12 }}</p>
    <a class="boton" href="{% url 'grupo' g.id %}">{% translate "Ver ejercicios" %}</a>
{% endfor %}
```

#### Vista de detalle: `detalle_grupo.html`
La plantilla de detalle para un grupo muscular renderiza `grupo.nombre` y `grupo.descripcion` completos, seguidos por una subsección que lista todos los ejercicios asociados (`ejercicios`) con encabezados `<h4>` dentro de las tarjetas. Cada tarjeta incluye un enlace al detalle del ejercicio (`{% url 'ejercicio' e.id %}`) y, al pie, un enlace de vuelta a la lista de grupos (`{% url 'grupos' %}`).

Fuentes:
- [appFitGym/templates/lista_grupos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_grupos.html#L1-L22)
- [appFitGym/templates/detalle_grupo.html:1-26](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_grupo.html#L1-L26)

---

### 3. Plantillas de equipamiento

#### Vista de lista: `lista_equipamientos.html`
La plantilla de listado de equipamiento recorre `lista_equipamientos`, mostrando el título de cada elemento, un resumen corto de su descripción usando el filtro `truncatewords:12` y un botón que apunta al nombre de ruta de detalle `equipamiento`.

#### Vista de detalle: `detalle_equipamiento.html`
La plantilla de detalle de equipamiento renderiza `equipamiento.nombre` y `equipamiento.descripcion`. Muestra los ejercicios asociados (`ejercicios`) dentro de un contenedor `.tarjetas`. Cada tarjeta incluye una etiqueta enlazada a su grupo muscular (`{% url 'grupo' e.grupo.id %}`), el título del ejercicio en `<h4>` y un enlace al detalle (`{% url 'ejercicio' e.id %}`). Al final ofrece un enlace de regreso al catálogo de equipamiento (`{% url 'equipamientos' %}`).

Fuentes:
- [appFitGym/templates/lista_equipamientos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_equipamientos.html#L1-L22)
- [appFitGym/templates/detalle_equipamiento.html:1-27](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_equipamiento.html#L1-L27)

---

### 4. Flujo de datos y arquitectura de rutas URL

El siguiente diagrama conecta los conceptos de navegación del usuario con los nombres de ruta URL en Django, vistas y archivos de plantilla implicados en las páginas de grupos y equipamiento.

```mermaid
graph TD
    UserReq["Petición HTTP del usuario"] --> URLRouter["fitgym/urls.py / appFitGym/urls.py"]
    URLRouter -->|"name='grupos'"| LGView["GrupoListView"]
    URLRouter -->|"name='grupo'"| DGView["GrupoDetailView"]
    URLRouter -->|"name='equipamientos'"| LEView["EquipamientoListView"]
    URLRouter -->|"name='equipamiento'"| DEView["EquipamientoDetailView"]

    LGView --> TplLG["lista_grupos.html"]
    DGView --> TplDG["detalle_grupo.html"]
    LEView --> TplLE["lista_equipamientos.html"]
    DEView --> TplDE["detalle_equipamiento.html"]
```

Fuentes:
- [appFitGym/templates/lista_grupos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_grupos.html#L1-L22)
- [appFitGym/templates/detalle_grupo.html:1-26](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_grupo.html#L1-L26)
- [appFitGym/templates/lista_equipamientos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_equipamientos.html#L1-L22)
- [appFitGym/templates/detalle_equipamiento.html:1-27](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_equipamiento.html#L1-L27)

---

## 4.4 Hoja de estilos y JavaScript en cliente

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/static/css/estilos.css](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css)
- [appFitGym/static/js/fitgym.js](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js)

</details>

Esta página detalla la implementación del sistema visual de FitGym ([`estilos.css`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css)) y los comportamientos en el cliente ([`fitgym.js`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js)). Cubre los principios de maquetación CSS, tarjetas adaptables, componentes de etiquetado, estilos de formularios, características de accesibilidad, ganchos de mejora progresiva y el código JavaScript que da soporte al filtrado en tiempo real y al envío de valoraciones por AJAX.

---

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

---

### 1. Sistema de diseño CSS y arquitectura de maquetación

El aspecto visual y el sistema de diseño de FitGym se definen en [`appFitGym/static/css/estilos.css`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css). La hoja implementa una interfaz limpia y accesible usando una paleta de azul marino oscuro (`#1b2a41`) y rojo accesible (`#c81e2b`), contenedores flexibles y clases modulares reutilizables.

#### Diseño global y tipografía
El cuerpo del documento emplea un fondo gris claro (`#eceff3`) con texto oscuro de alto contraste (`#222222`) sobre tipografía sans-serif estándar ([appFitGym/static/css/estilos.css:1-8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L1-L8)). El contenedor principal `main` está centrado con un ancho máximo de `900px`, esquinas redondeadas y una sombra sutil ([appFitGym/static/css/estilos.css:67-75](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L67-L75)).

La cabecera usa un fondo azul marino (`#1b2a41`) con elementos de navegación en forma de píldora que cambian de color al pasar el ratón ([appFitGym/static/css/estilos.css:11-47](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L11-L47)).

#### Tarjetas (`.tarjetas`)
Los ejercicios, grupos y equipamientos se presentan mediante el patrón de contenedor `.tarjetas` y `.tarjetas li` ([appFitGym/static/css/estilos.css:134-152](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L134-L152)). Las tarjetas utilizan flexbox con ajuste automático de línea (`flex: 1 1 220px`) y un borde superior rojo destacado (`#c81e2b`) ([appFitGym/static/css/estilos.css:138-151](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L138-L151)).

#### Etiquetas (`.etiqueta` y `.etiquetas`)
Los metadatos de clasificación como el grupo muscular y el equipamiento se renderizan mediante `.etiqueta` y `.etiquetas` ([appFitGym/static/css/estilos.css:160-198](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L160-L198)). Se muestran como elementos en línea con forma de píldora sobre fondo oscuro que cambian al rojo de acento en `:hover` ([appFitGym/static/css/estilos.css:161-197](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L161-L197)).

#### Accesibilidad y mejora progresiva
La navegación con teclado está soportada mediante contornos `:focus-visible` explícitos en todos los elementos interactivos ([appFitGym/static/css/estilos.css:50-64](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L50-L64)). La mejora progresiva se apoya en las clases `.js-visible` y `.js-oculto`, que alternan su visibilidad según si JavaScript se ha inicializado añadiendo la clase `.js` al elemento raíz `<html>` ([appFitGym/static/css/estilos.css:218-233](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L218-L233)).

Fuentes: [appFitGym/static/css/estilos.css:1-346](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L1-L346)

---

### 2. Arquitectura de scripts en cliente (`fitgym.js`)

El comportamiento en el navegador se gestiona desde [`appFitGym/static/js/fitgym.js`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js). Al cargarse, el script añade inmediatamente la clase `js` al elemento raíz (`document.documentElement.classList.add('js')`) y registra las rutinas de inicialización al dispararse `DOMContentLoaded` ([appFitGym/static/js/fitgym.js:1-9](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L1-L9)).

```mermaid
graph TD
    A["DOMContentLoaded"] --> B["fitgym.js: document.addEventListener"]
    B --> C["iniciarSelectorIdioma()"]
    B --> D["iniciarFiltroEjercicios()"]
    B --> E["iniciarValoracionesAjax()"]
    B --> F["ocultarMensajes()"]
```

*Figura 1: Flujo de inicialización en cliente conectando el evento `DOMContentLoaded` con las funciones de arranque.*

Fuentes: [appFitGym/static/js/fitgym.js:1-9](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L1-L9)

---

### 3. Selector de idioma y desvanecimiento de mensajes

#### Selector de idioma (`iniciarSelectorIdioma`)
La función `iniciarSelectorIdioma()` enlaza un listener al evento `change` sobre el desplegable `#selector-idioma` ([appFitGym/static/js/fitgym.js:11-17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L11-L17)). Cuando el usuario cambia la selección, se envía automáticamente el formulario padre, activando el cambio de prefijo de idioma en Django ([appFitGym/static/js/fitgym.js:14-16](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L14-L16)).

#### Desvanecimiento de mensajes (`ocultarMensajes`)
La función `ocultarMensajes()` localiza la lista `.mensajes`, aplica la clase `.desvanecer` con transición CSS tras 4 segundos de espera y elimina el nodo del DOM pasados 600 milisegundos ([appFitGym/static/js/fitgym.js:138-145](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L138-L145)).

Fuentes: [appFitGym/static/js/fitgym.js:11-17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L11-L17), [appFitGym/static/js/fitgym.js:138-145](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L138-L145)

---

### 4. Filtrado de ejercicios en tiempo real (`iniciarFiltroEjercicios`)

La función `iniciarFiltroEjercicios()` permite filtrar en vivo las tarjetas de ejercicios combinando búsqueda por texto y botones de grupo muscular ([appFitGym/static/js/fitgym.js:19-64](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L19-L64)).

#### Normalización de tildes y algoritmo de coincidencia
La función interna `quitarTildes(texto)` normaliza cadenas con Unicode Normalization Form D (`NFD`), elimina los signos diacríticos mediante expresión regular (`/[\u0300-\u036f]/g`) y convierte el texto a minúsculas ([appFitGym/static/js/fitgym.js:30-32](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L30-L32)).

El cierre `filtrar()` evalúa cada tarjeta (`tarjeta`) frente al texto normalizado y al grupo activo (`grupoActivo`), actualizando la propiedad `hidden` y el contador de resultados dinámicamente ([appFitGym/static/js/fitgym.js:34-48](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L34-L48)).

```mermaid
graph TD
    A["buscador.value (input)"] --> B["quitarTildes()"]
    C["botones (click)"] --> D["Actualiza grupoActivo y aria-pressed"]
    B --> E["filtrar()"]
    D --> E
    E --> F{"¿coincideTexto && coincideGrupo?"}
    F -->|"Sí"| G["tarjeta.hidden = false (visible)"]
    F -->|"No"| H["tarjeta.hidden = true (oculta)"]
    G --> I["Actualiza contador.textContent"]
    H --> I
    I --> J["sinResultados.hidden = visibles > 0"]
```

*Figura 2: Flujo de datos y pasos de evaluación dentro de `iniciarFiltroEjercicios()` al escribir o pulsar un filtro.*

Fuentes: [appFitGym/static/js/fitgym.js:19-64](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L19-L64)

---

### 5. Envío asíncrono de valoraciones (`iniciarValoracionesAjax`)

La función `iniciarValoracionesAjax()` gestiona el envío asíncrono de valoraciones en las páginas de detalle de ejercicio sin recargar la página ([appFitGym/static/js/fitgym.js:66-136](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L66-L136)).

#### Flujo AJAX
1. **Interceptación del evento**: captura el evento `submit` en `#form-valoracion` y cancela el envío tradicional (`evento.preventDefault()`) ([appFitGym/static/js/fitgym.js:95-96](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L95-L96)).
2. **Envío de datos**: manda los datos mediante la API Fetch (`fetch(form.action, ...)`), adjuntando `FormData(form)` y la cabecera `X-Requested-With: XMLHttpRequest` para indicar a Django que es una petición AJAX ([appFitGym/static/js/fitgym.js:102-107](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L102-L107)).
3. **Gestión de la respuesta**:
   - **Comprobación HTTP**: verifica `!respuesta.ok && respuesta.status !== 400` antes de analizar el JSON para capturar errores inesperados del servidor.
   - **Éxito (`datos.ok == true`)**: inserta el fragmento HTML (`datos.html`) al principio de `#lista-valoraciones` con `insertAdjacentHTML('afterbegin')`, añade la clase de animación `.nueva`, actualiza el contador total y reinicia el formulario ([appFitGym/static/js/fitgym.js:114-123](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L114-L123)).
   - **Error de validación (`datos.ok == false` o estado `400`)**: pinta los errores devueltos por el servidor (`datos.errores`) bajo cada campo en las listas `.errores` ([appFitGym/static/js/fitgym.js:83-93, 124-127](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L83-L93)).

Fuentes: [appFitGym/static/js/fitgym.js:66-136](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L66-L136)
