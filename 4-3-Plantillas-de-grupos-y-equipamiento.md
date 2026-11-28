# 4.3 Plantillas de grupos y equipamiento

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

## 1. Visión general de vistas y plantillas de grupos y equipamiento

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

## 2. Plantillas de grupos musculares

### Vista de lista: `lista_grupos.html`
La plantilla de lista de grupos musculares recorre la variable de contexto `lista_grupos`. Para cada registro muestra una tarjeta con el nombre del grupo, una descripción truncada (`truncatewords:12`) y un botón que enlaza a su ruta de detalle mediante `{% url 'grupo' g.id %}`.

```html
<!-- Resumen estructural de lista_grupos.html -->
{% for g in lista_grupos %}
    <h3>{{ g.nombre }}</h3>
    <p>{{ g.descripcion|truncatewords:12 }}</p>
    <a class="boton" href="{% url 'grupo' g.id %}">{% translate "Ver ejercicios" %}</a>
{% endfor %}
```

### Vista de detalle: `detalle_grupo.html`
La plantilla de detalle para un grupo muscular renderiza `grupo.nombre` y `grupo.descripcion` completos, seguidos por una subsección que lista todos los ejercicios asociados (`ejercicios`) con encabezados `<h4>` dentro de las tarjetas. Cada tarjeta incluye un enlace al detalle del ejercicio (`{% url 'ejercicio' e.id %}`) y, al pie, un enlace de vuelta a la lista de grupos (`{% url 'grupos' %}`).

Fuentes:
- [appFitGym/templates/lista_grupos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_grupos.html#L1-L22)
- [appFitGym/templates/detalle_grupo.html:1-26](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_grupo.html#L1-L26)

---

## 3. Plantillas de equipamiento

### Vista de lista: `lista_equipamientos.html`
La plantilla de listado de equipamiento recorre `lista_equipamientos`, mostrando el título de cada elemento, un resumen corto de su descripción usando el filtro `truncatewords:12` y un botón que apunta al nombre de ruta de detalle `equipamiento`.

### Vista de detalle: `detalle_equipamiento.html`
La plantilla de detalle de equipamiento renderiza `equipamiento.nombre` y `equipamiento.descripcion`. Muestra los ejercicios asociados (`ejercicios`) dentro de un contenedor `.tarjetas`. Cada tarjeta incluye una etiqueta enlazada a su grupo muscular (`{% url 'grupo' e.grupo.id %}`), el título del ejercicio en `<h4>` y un enlace al detalle (`{% url 'ejercicio' e.id %}`). Al final ofrece un enlace de regreso al catálogo de equipamiento (`{% url 'equipamientos' %}`).

Fuentes:
- [appFitGym/templates/lista_equipamientos.html:1-22](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/lista_equipamientos.html#L1-L22)
- [appFitGym/templates/detalle_equipamiento.html:1-27](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/detalle_equipamiento.html#L1-L27)

---

## 4. Flujo de datos y arquitectura de rutas URL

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
