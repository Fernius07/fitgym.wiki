# 4.2 Plantillas de ejercicios

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/templates/detalle_ejercicio.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html)
- [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)
- [appFitGym/templates/lista_ejercicios.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html)

</details>

## Visión general y alcance

Esta sección cubre las plantillas HTML encargadas de renderizar las vistas relacionadas con ejercicios en la aplicación FitGym. Implementan la capa de presentación para explorar el catálogo de ejercicios, consultar metadatos detallados (grupo muscular y equipamiento) e interactuar con las valoraciones mediante envío dinámico de formularios.

Las plantillas analizadas son:
- [`appFitGym/templates/lista_ejercicios.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html) — renderiza el catálogo de ejercicios con filtrado en cliente.
- [`appFitGym/templates/detalle_ejercicio.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html) — muestra los atributos del ejercicio, equipamiento necesario, grupo muscular y el formulario de valoraciones.
- [`appFitGym/templates/fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html) — plantilla parcial reutilizable para renderizar una valoración individual.

---

## Plantilla de lista de ejercicios (`lista_ejercicios.html`)

La plantilla de lista de ejercicios hereda del diseño base ([appFitGym/templates/lista_ejercicios.html:1](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L1)) y ofrece una interfaz interactiva pensada para el filtrado en el cliente con JavaScript.

### Estructura de la plantilla e interfaz de filtrado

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

### Internacionalización

Todas las cadenas visibles al usuario en `lista_ejercicios.html` están envueltas con la etiqueta `{% translate %}` de Django, tanto en etiquetas estáticas como en textos de marcador (`placeholder`) ([appFitGym/templates/lista_ejercicios.html:4-19](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L4-L19)).

Fuentes: [appFitGym/templates/lista_ejercicios.html:1-34](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_ejercicios.html#L1-L34)

---

## Plantilla de detalle de ejercicio (`detalle_ejercicio.html`)

La plantilla [`detalle_ejercicio.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html) renderiza la vista completa de un ejercicio individual, mostrando datos relacionales e integrando un formulario reactivo de valoraciones.

### Contenido y relaciones

La plantilla muestra el nombre y descripción del ejercicio ([appFitGym/templates/detalle_ejercicio.html:7-8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L7-L8)), seguidos por el enlace a su grupo muscular ([appFitGym/templates/detalle_ejercicio.html:10-13](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L10-L13)) y la lista de equipamiento necesario ([appFitGym/templates/detalle_ejercicio.html:15-24](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L15-L24)). Si no hay equipamiento enlazado, muestra un mensaje alternativo ([appFitGym/templates/detalle_ejercicio.html:22-24](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_ejercicio.html#L22-L24)).

### Sección de valoraciones e integración del formulario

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

## Plantilla parcial de valoración (`fragmento_valoracion.html`)

[`fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html) es una plantilla parcial reutilizable diseñada para generar un único elemento de lista de valoración (`<li class="valoracion">`) ([appFitGym/templates/fragmento_valoracion.html:1](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L1)).

### Detalles de implementación

1. **Renderizado de estrellas**: evalúa la puntuación entera `v.puntuacion` recorriendo la cadena `"12345"`, mostrando una estrella rellena (`★`) si el contador del bucle es menor o igual que la puntuación y una estrella vacía (`☆`) en caso contrario, con `role="img"` y `aria-label` accesibles ([appFitGym/templates/fragmento_valoracion.html:2](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L2)).
2. **Metadatos**: muestra el autor (`v.autor`) y formatea la fecha de la valoración con el filtro corto de fecha de Django (`v.fecha|date:"SHORT_DATE_FORMAT"`) ([appFitGym/templates/fragmento_valoracion.html:3-4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L3-L4)).
3. **Cuerpo del comentario**: renderiza el texto del comentario dentro de un párrafo `<p>` ([appFitGym/templates/fragmento_valoracion.html:5](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L5)).

Fuentes: [appFitGym/templates/fragmento_valoracion.html:1-6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html#L1-L6)
