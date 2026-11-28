# 2.3 Datos iniciales y panel de administración

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/__init__.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/__init__.py)
- [appFitGym/admin.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py)
- [appFitGym/apps.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/apps.py)
- [appFitGym/fixtures/datos.json](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json)

</details>

Esta sección detalla los datos de inicialización proporcionados mediante fixtures JSON de Django (`datos.json`) y la configuración de la interfaz de administración de Django ([`appFitGym/admin.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py)) para gestionar los modelos del dominio (`GrupoMuscular`, `Equipamiento`, `Ejercicio` y `Valoracion`).

---

## 1. Fixture de datos iniciales (`datos.json`)

La aplicación incluye un conjunto de datos predefinido en [`appFitGym/fixtures/datos.json`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json). Este fichero utiliza el formato estándar de serialización de Django para poblar la base de datos SQLite al ejecutar comandos como `python manage.py loaddata datos`.

El fixture define registros para las entidades del dominio:
1. **`appFitGym.grupomuscular`**: grupos musculares (*Pecho*, *Espalda*, *Pierna*, *Hombro*, *Brazo*, *Core*) ([appFitGym/fixtures/datos.json:2-49](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L2-L49)).
2. **`appFitGym.equipamiento`**: tipos de material (*Mancuernas*, *Barra olímpica*, *Poleas*, *Peso corporal*, etc.) ([appFitGym/fixtures/datos.json:50-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L50-L97)).
3. **`appFitGym.ejercicio`**: ejercicios vinculados a grupos musculares mediante clave ajena (`grupo`) y a equipamiento mediante relación muchos a muchos (`equipamiento`) ([appFitGym/fixtures/datos.json:98-278](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L98-L278)).

### Arquitectura de entidades del fixture

El siguiente diagrama mapea los conceptos de dominio de los datos iniciales a sus definiciones JSON de modelo y campos en `datos.json`.

```mermaid
graph TD
    subgraph "Dominio en lenguaje natural"
        A["Grupos musculares"]
        B["Equipamiento"]
        C["Ejercicios"]
    end

    subgraph "Entidades en código: appFitGym/fixtures/datos.json"
        D["appFitGym.grupomuscular - PK 1-6 - Campos: nombre, descripcion"]
        E["appFitGym.equipamiento - PK 1-6 - Campos: nombre, descripcion"]
        F["appFitGym.ejercicio - PK 1-15 - Campos: grupo, nombre, descripcion, popularidad, equipamiento"]
    end

    A --> D
    B --> E
    C --> F
    F -.->|"ForeignKey"| D
    F -.->|"ManyToMany"| E
```

Fuentes: [appFitGym/fixtures/datos.json:1-278](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L1-L278)

---

## 2. Panel de administración de Django (`admin.py`)

El sitio de administración de Django se configura en [`appFitGym/admin.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py). Registra los modelos principales para ofrecer operaciones CRUD sobre la base de datos y aplica columnas y filtros personalizados para las valoraciones (`Valoracion`).

### Registro de modelos

Los modelos básicos se registran directamente usando el método estándar `admin.site.register()` ([appFitGym/admin.py:4-6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L4-L6)):
* `GrupoMuscular` ([appFitGym/admin.py:4](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L4))
* `Equipamiento` ([appFitGym/admin.py:5](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L5))
* `Ejercicio` ([appFitGym/admin.py:6](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L6))

### Personalización de `ValoracionAdmin`

Para las valoraciones (`Valoracion`), se define una subclase personalizada de `admin.ModelAdmin` para mejorar la vista de listado en el panel de administración ([appFitGym/admin.py:9-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L9-L14)):

```python
class ValoracionAdmin(admin.ModelAdmin):
    list_display = ('ejercicio', 'autor', 'puntuacion', 'fecha')
    list_filter = ('puntuacion', 'ejercicio__grupo')
```

* `list_display`: controla las columnas mostradas en el listado de cambios: ejercicio relacionado (`ejercicio`), autor (`autor`), puntuación numérica (`puntuacion`) y fecha (`fecha`) ([appFitGym/admin.py:10](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L10)).
* `list_filter`: habilita el filtrado lateral por puntuación (`puntuacion`) y el filtrado relacional por el grupo muscular del ejercicio (`ejercicio__grupo`) ([appFitGym/admin.py:11](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L11)).

La clase personalizada se registra junto con el modelo ([appFitGym/admin.py:14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L14)):
```python
admin.site.register(Valoracion, ValoracionAdmin)
```

### Arquitectura del panel de administración

El siguiente diagrama relaciona los componentes de la interfaz administrativa con las clases y llamadas en [`appFitGym/admin.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py).

```mermaid
graph TD
    subgraph "Espacio de interfaz de administración"
        A["Registro por defecto de modelos"]
        B["Gestión personalizada de valoraciones"]
    end

    subgraph "Entidades en código: appFitGym/admin.py"
        C["admin.site.register: GrupoMuscular, Equipamiento, Ejercicio"]
        D["ValoracionAdmin (ModelAdmin)"]
        E["list_display: ejercicio, autor, puntuacion, fecha"]
        F["list_filter: puntuacion, ejercicio__grupo"]
    end

    A --> C
    B --> D
    D --> E
    D --> F
```

Fuentes: [appFitGym/admin.py:1-14](https://github.com/Fernius07/fitgym/blob/main/appFitGym/admin.py#L1-L14)
