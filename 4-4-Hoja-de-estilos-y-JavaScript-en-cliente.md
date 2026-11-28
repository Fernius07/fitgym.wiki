# 4.4 Hoja de estilos y JavaScript en cliente

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/static/css/estilos.css](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css)
- [appFitGym/static/js/fitgym.js](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js)

</details>

Esta página detalla la implementación del sistema visual de FitGym ([`estilos.css`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css)) y los comportamientos en el cliente ([`fitgym.js`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js)). Cubre los principios de maquetación CSS, tarjetas adaptables, componentes de etiquetado, estilos de formularios, características de accesibilidad, ganchos de mejora progresiva y el código JavaScript que da soporte al filtrado en tiempo real y al envío de valoraciones por AJAX.

---

## 1. Sistema de diseño CSS y arquitectura de maquetación

El aspecto visual y el sistema de diseño de FitGym se definen en [`appFitGym/static/css/estilos.css`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css). La hoja implementa una interfaz limpia y accesible usando una paleta de azul marino oscuro (`#1b2a41`) y rojo accesible (`#c81e2b`), contenedores flexibles y clases modulares reutilizables.

### Diseño global y tipografía
El cuerpo del documento emplea un fondo gris claro (`#eceff3`) con texto oscuro de alto contraste (`#222222`) sobre tipografía sans-serif estándar ([appFitGym/static/css/estilos.css:1-8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L1-L8)). El contenedor principal `main` está centrado con un ancho máximo de `900px`, esquinas redondeadas y una sombra sutil ([appFitGym/static/css/estilos.css:67-75](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L67-L75)).

La cabecera usa un fondo azul marino (`#1b2a41`) con elementos de navegación en forma de píldora que cambian de color al pasar el ratón ([appFitGym/static/css/estilos.css:11-47](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L11-L47)).

### Tarjetas (`.tarjetas`)
Los ejercicios, grupos y equipamientos se presentan mediante el patrón de contenedor `.tarjetas` y `.tarjetas li` ([appFitGym/static/css/estilos.css:134-152](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L134-L152)). Las tarjetas utilizan flexbox con ajuste automático de línea (`flex: 1 1 220px`) y un borde superior rojo destacado (`#c81e2b`) ([appFitGym/static/css/estilos.css:138-151](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L138-L151)).

### Etiquetas (`.etiqueta` y `.etiquetas`)
Los metadatos de clasificación como el grupo muscular y el equipamiento se renderizan mediante `.etiqueta` y `.etiquetas` ([appFitGym/static/css/estilos.css:160-198](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L160-L198)). Se muestran como elementos en línea con forma de píldora sobre fondo oscuro que cambian al rojo de acento en `:hover` ([appFitGym/static/css/estilos.css:161-197](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L161-L197)).

### Accesibilidad y mejora progresiva
La navegación con teclado está soportada mediante contornos `:focus-visible` explícitos en todos los elementos interactivos ([appFitGym/static/css/estilos.css:50-64](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L50-L64)). La mejora progresiva se apoya en las clases `.js-visible` y `.js-oculto`, que alternan su visibilidad según si JavaScript se ha inicializado añadiendo la clase `.js` al elemento raíz `<html>` ([appFitGym/static/css/estilos.css:218-233](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L218-L233)).

Fuentes: [appFitGym/static/css/estilos.css:1-346](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L1-L346)

---

## 2. Arquitectura de scripts en cliente (`fitgym.js`)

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

## 3. Selector de idioma y desvanecimiento de mensajes

### Selector de idioma (`iniciarSelectorIdioma`)
La función `iniciarSelectorIdioma()` enlaza un listener al evento `change` sobre el desplegable `#selector-idioma` ([appFitGym/static/js/fitgym.js:11-17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L11-L17)). Cuando el usuario cambia la selección, se envía automáticamente el formulario padre, activando el cambio de prefijo de idioma en Django ([appFitGym/static/js/fitgym.js:14-16](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L14-L16)).

### Desvanecimiento de mensajes (`ocultarMensajes`)
La función `ocultarMensajes()` localiza la lista `.mensajes`, aplica la clase `.desvanecer` con transición CSS tras 4 segundos de espera y elimina el nodo del DOM pasados 600 milisegundos ([appFitGym/static/js/fitgym.js:138-145](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L138-L145)).

Fuentes: [appFitGym/static/js/fitgym.js:11-17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L11-L17), [appFitGym/static/js/fitgym.js:138-145](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L138-L145)

---

## 4. Filtrado de ejercicios en tiempo real (`iniciarFiltroEjercicios`)

La función `iniciarFiltroEjercicios()` permite filtrar en vivo las tarjetas de ejercicios combinando búsqueda por texto y botones de grupo muscular ([appFitGym/static/js/fitgym.js:19-64](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L19-L64)).

### Normalización de tildes y algoritmo de coincidencia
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

## 5. Envío asíncrono de valoraciones (`iniciarValoracionesAjax`)

La función `iniciarValoracionesAjax()` gestiona el envío asíncrono de valoraciones en las páginas de detalle de ejercicio sin recargar la página ([appFitGym/static/js/fitgym.js:66-136](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L66-L136)).

### Flujo AJAX
1. **Interceptación del evento**: captura el evento `submit` en `#form-valoracion` y cancela el envío tradicional (`evento.preventDefault()`) ([appFitGym/static/js/fitgym.js:95-96](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L95-L96)).
2. **Envío de datos**: manda los datos mediante la API Fetch (`fetch(form.action, ...)`), adjuntando `FormData(form)` y la cabecera `X-Requested-With: XMLHttpRequest` para indicar a Django que es una petición AJAX ([appFitGym/static/js/fitgym.js:102-107](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L102-L107)).
3. **Gestión de la respuesta**:
   - **Comprobación HTTP**: verifica `!respuesta.ok && respuesta.status !== 400` antes de analizar el JSON para capturar errores inesperados del servidor.
   - **Éxito (`datos.ok == true`)**: inserta el fragmento HTML (`datos.html`) al principio de `#lista-valoraciones` con `insertAdjacentHTML('afterbegin')`, añade la clase de animación `.nueva`, actualiza el contador total y reinicia el formulario ([appFitGym/static/js/fitgym.js:114-123](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L114-L123)).
   - **Error de validación (`datos.ok == false` o estado `400`)**: pinta los errores devueltos por el servidor (`datos.errores`) bajo cada campo en las listas `.errores` ([appFitGym/static/js/fitgym.js:83-93, 124-127](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L83-L93)).

Fuentes: [appFitGym/static/js/fitgym.js:66-136](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/js/fitgym.js#L66-L136)
