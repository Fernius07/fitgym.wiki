# 6. Glosario

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md)
- [appFitGym/models.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py)
- [appFitGym/static/css/estilos.css](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css)
- [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)

</details>

Esta página establece el diccionario de referencia del código de FitGym, conectando los términos del dominio en español, las clases de interfaz frontend y los conceptos básicos de la arquitectura Django con sus entidades exactas y ubicación en los ficheros.

---

## 6.1 Términos del dominio en español y entidades del modelo de datos

La aplicación FitGym modela los conceptos de entrenamiento de fuerza usando terminología en español acorde con el enunciado académico y los requisitos del dominio.

- **`GrupoMuscular`**: representa una categoría de grupo muscular (pecho, espalda, pierna, hombro, brazo, core). Definida como modelo con nombre y descripción ([appFitGym/models.py:6-15](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L15)).
- **`Equipamiento`**: representa material o equipo de gimnasio necesario para hacer ejercicios (mancuernas, barra olímpica, máquinas, etc.). Definido como modelo con campos `nombre` y `descripcion` ([appFitGym/models.py:17-26](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L17-L26)).
- **`Ejercicio`**: representa un ejercicio concreto de fuerza o acondicionamiento. Mantiene una clave ajena hacia `GrupoMuscular`, una relación muchos a muchos con `Equipamiento`, texto descriptivo y un campo entero `popularidad` utilizado para los destacados de la portada ([appFitGym/models.py:28-42](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L28-L42)).
- **`Valoracion`**: representa una valoración y reseña enviada por un usuario sobre un ejercicio. Se enlaza mediante clave ajena a `Ejercicio` (con `related_name='valoraciones'`), almacenando nombre del autor, puntuación validada entre 1 y 5, comentario de texto y fecha ([appFitGym/models.py:44-59](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L44-L59)).

### Mapeo de términos de dominio a entidades en código

```mermaid
graph TD
    subgraph "Espacio en lenguaje natural"
        NL_Muscle["Grupo muscular"]
        NL_Equip["Equipamiento / Material"]
        NL_Ex["Ejercicio físico"]
        NL_Review["Valoración y puntuación"]
    end

    subgraph "Espacio de entidades en código"
        CE_Grupo["GrupoMuscular (appFitGym/models.py:6-15)"]
        CE_Equip["Equipamiento (appFitGym/models.py:17-26)"]
        CE_Ej["Ejercicio (appFitGym/models.py:28-42)"]
        CE_Val["Valoracion (appFitGym/models.py:44-60)"]
    end

    NL_Muscle --> CE_Grupo
    NL_Equip --> CE_Equip
    NL_Ex --> CE_Ej
    NL_Review --> CE_Val
```

Fuentes: [appFitGym/models.py:6-60](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L60), [README.md:3-21](https://github.com/Fernius07/fitgym/blob/main/README.md#L3-L21)

---

## 6.2 Clases de interfaz y sistema de estilos

La interfaz de usuario emplea un sistema de diseño CSS propio en [`estilos.css`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css), estructurando los componentes en clases modulares de maquetación y estados interactivos.

- **`.boton`**: estilo principal de botón con relleno interno, fondo `#c81e2b`, texto blanco y esquinas redondeadas ([appFitGym/static/css/estilos.css:92-101](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L92-L101)). Incluye la variante `.boton-claro` ([appFitGym/static/css/estilos.css:108-111](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L108-L111)).
- **`.tarjetas`**: contenedor flexbox y elementos de lista (`.tarjetas li`) empleados para mostrar tarjetas en portada y listas ([appFitGym/static/css/estilos.css:134-151](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L134-L151)).
- **`.etiqueta` / `.etiquetas`**: insignias en línea para destacar grupos musculares y equipamiento con transición de color al pasar el ratón ([appFitGym/static/css/estilos.css:161-197](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L161-L197)).
- **`.filtros`**: contenedor y estilos de entrada que dan soporte al filtrado en vivo de la lista de ejercicios ([appFitGym/static/css/estilos.css:236-249](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L236-L249)).
- **`.valoracion`**: bloque individual de valoración con borde izquierdo destacado y animación de entrada (`@keyframes aparecer`) para envíos AJAX ([appFitGym/static/css/estilos.css:282-309](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L282-L309)).

### Mapeo de componentes UI a la hoja de estilos

```mermaid
graph TD
    subgraph "Espacio de componentes UI"
        UI_Btn["Botón principal"]
        UI_Card["Tarjeta de rejilla"]
        UI_Badge["Etiqueta / insignia"]
        UI_Filter["Buscador y filtros"]
        UI_Rev["Caja de valoración"]
    end

    subgraph "Espacio de entidades en código"
        CSS_Btn[".boton (appFitGym/static/css/estilos.css:92-101)"]
        CSS_Card[".tarjetas (appFitGym/static/css/estilos.css:134-151)"]
        CSS_Badge[".etiqueta (appFitGym/static/css/estilos.css:161-170)"]
        CSS_Filter[".filtros (appFitGym/static/css/estilos.css:236-249)"]
        CSS_Rev[".valoracion (appFitGym/static/css/estilos.css:282-288)"]
    end

    UI_Btn --> CSS_Btn
    UI_Card --> CSS_Card
    UI_Badge --> CSS_Badge
    UI_Filter --> CSS_Filter
    UI_Rev --> CSS_Rev
```

Fuentes: [appFitGym/static/css/estilos.css:92-309](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L92-L309)

---

## 6.3 Conceptos de Django y patrones arquitectónicos

FitGym está estructurado siguiendo la arquitectura Modelo-Vista-Plantilla (MVT) de Django, utilizando vistas basadas en clases y utilidades de internacionalización.

- **`TemplateView`**: vista genérica utilizada para renderizar páginas como la portada (`IndexView`).
- **`ListView`**: vista genérica que gestiona consultas de múltiples objetos y contexto para las listas de ejercicios, grupos musculares y equipamiento.
- **`DetailView`**: vista genérica para obtener un único objeto por su clave primaria (`pk`) y renderizar su plantilla de detalle.
- **`FormMixin`**: mixin combinado con `DetailView` en `EjercicioDetailView` para procesar el formulario de valoraciones (`ValoracionForm`).
- **`i18n_patterns`**: envoltorio de rutas en [`fitgym/urls.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/urls.py) que añade el prefijo de idioma (`/es/`, `/en/`) a todas las rutas de la aplicación.
- **`LocaleMiddleware`**: middleware encargado de determinar el idioma activo del usuario en cada petición HTTP ([README.md:23](https://github.com/Fernius07/fitgym/blob/main/README.md#L23)).

### Mapeo de conceptos arquitectónicos

```mermaid
graph TD
    subgraph "Conceptos del framework Django"
        DF_Home["Vista de portada"]
        DF_List["Vista de listado de colección"]
        DF_Detail["Vista de detalle con formulario"]
        DF_I18N["Enrutamiento y prefijos de idioma"]
    end

    subgraph "Espacio de entidades en código"
        CE_Home["IndexView (appFitGym/views.py)"]
        CE_List["ListView (appFitGym/views.py)"]
        CE_Detail["EjercicioDetailView y FormMixin (appFitGym/views.py)"]
        CE_I18N["i18n_patterns (fitgym/urls.py)"]
    end

    DF_Home --> CE_Home
    DF_List --> CE_List
    DF_Detail --> CE_Detail
    DF_I18N --> CE_I18N
```

Fuentes: [README.md:20-23](https://github.com/Fernius07/fitgym/blob/main/README.md#L20-L23), [appFitGym/models.py:6-60](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py#L6-L60), [appFitGym/static/css/estilos.css:92-309](https://github.com/Fernius07/fitgym/blob/main/appFitGym/static/css/estilos.css#L92-L309)
