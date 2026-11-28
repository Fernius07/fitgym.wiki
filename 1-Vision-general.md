# 1. Visión general

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [README.md](https://github.com/Fernius07/fitgym/blob/main/README.md)
- [db.sqlite3](https://github.com/Fernius07/fitgym/blob/main/db.sqlite3)
- [repositorio.txt](https://github.com/Fernius07/fitgym/blob/main/repositorio.txt)

</details>

## Propósito y alcance

FitGym & Workout es una aplicación web basada en Django desarrollada para la asignatura de Ingeniería Web (grupo IW-BI-09) ([README.md:1-3](https://github.com/Fernius07/fitgym/blob/main/README.md#L1-L3)). La plataforma ofrece un catálogo de ejercicios de fuerza y acondicionamiento, estructurados según los grupos musculares que trabajan y el equipamiento necesario ([README.md:1-3](https://github.com/Fernius07/fitgym/blob/main/README.md#L1-L3)). Esta página de la wiki sirve como punto de entrada de alto nivel para la arquitectura del código de FitGym, resumiendo sus funcionalidades de dominio y su diseño Modelo-Vista-Plantilla (MVT), y enlazando con las páginas hijas de puesta en marcha ([Primeros pasos](#11-primeros-pasos)) y configuración ([Configuración del proyecto](#12-configuración-del-proyecto)).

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

## Subapartados en esta página

Para una documentación técnica más detallada, consulta las siguientes páginas hijas:
- [Primeros pasos](#11-primeros-pasos) — Configuración del entorno, uso de `manage.py`, migraciones de base de datos, carga de fixtures (`datos.json`) y ejecución del servidor de desarrollo.
- [Configuración del proyecto](#12-configuración-del-proyecto) — Desglose detallado de [`fitgym/settings.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py) (aplicaciones instaladas, middleware, configuración de base de datos, endurecimiento de seguridad), junto con los puntos de entrada `wsgi.py` y `asgi.py`.

Fuentes: [README.md:35-68](https://github.com/Fernius07/fitgym/blob/main/README.md#L35-L68)

---

## 1.1 Primeros pasos

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [.gitignore](https://github.com/Fernius07/fitgym/blob/main/.gitignore)
- [appFitGym/fixtures/datos.json](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json)
- [manage.py](https://github.com/Fernius07/fitgym/blob/main/manage.py)

</details>

### Propósito y alcance

Esta página cubre la configuración técnica y el flujo de inicialización del proyecto **FitGym**. Detalla cómo el script administrativo de Django ([`manage.py`](https://github.com/Fernius07/fitgym/blob/main/manage.py)) orquesta la configuración del entorno, cómo las migraciones crean el esquema de base de datos, cómo el fixture de datos iniciales (`datos.json`) rellena las entidades de dominio y cómo iniciar el servidor local de desarrollo.

---

### 1. Utilidad administrativa (`manage.py`)

El punto de entrada para todas las tareas administrativas de línea de comandos en FitGym es [`manage.py`](https://github.com/Fernius07/fitgym/blob/main/manage.py), ubicado en la raíz del repositorio ([manage.py:1-23](https://github.com/Fernius07/fitgym/blob/main/manage.py#L1-L23)).

Al invocarse, `manage.py` ejecuta la función `main()` ([manage.py:7-19](https://github.com/Fernius07/fitgym/blob/main/manage.py#L7-L19)), que realiza dos operaciones críticas:
1. Establece la variable de entorno del módulo de configuración de Django por defecto a `fitgym.settings` mediante `os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'fitgym.settings')` ([manage.py:9](https://github.com/Fernius07/fitgym/blob/main/manage.py#L9)).
2. Importa y ejecuta `execute_from_command_line(sys.argv)` desde `django.core.management` ([manage.py:11-18](https://github.com/Fernius07/fitgym/blob/main/manage.py#L11-L18)), pasando los argumentos de consola para gestionar migraciones, carga de fixtures, tests y ejecución del servidor.

```mermaid
graph TD
    A["Comando CLI: python manage.py comando"] --> B["Función main() en manage.py"]
    B --> C["os.environ.setdefault('DJANGO_SETTINGS_MODULE', 'fitgym.settings')"]
    C --> D["execute_from_command_line(sys.argv)"]
    D --> E["Despachador de comandos de Django"]
```

*Fuentes: [manage.py:1-23](https://github.com/Fernius07/fitgym/blob/main/manage.py#L1-L23)*

---

### 2. Configuración del entorno y dependencias

Para preparar el entorno de desarrollo en local:

1. **Crear y activar un entorno virtual**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```
2. **Instalar dependencias**: asegúrate de que Django y los paquetes necesarios están instalados en tu entorno activo ([manage.py:13-17](https://github.com/Fernius07/fitgym/blob/main/manage.py#L13-L17)).

---

### 3. Migraciones de base de datos

Una vez configurado el entorno, deben crearse las tablas de la base de datos según el historial de migraciones del proyecto. Ejecuta el comando de migración mediante `manage.py`:

```bash
python manage.py migrate
```

Esto interactúa con el motor SQLite configurado en `fitgym.settings`, ejecutando las sentencias SQL de creación de esquema para modelos como `grupomuscular`, `equipamiento`, `ejercicio` y `valoracion`.

*Fuentes: [manage.py:1-23](https://github.com/Fernius07/fitgym/blob/main/manage.py#L1-L23)*

---

### 4. Carga de datos iniciales (`datos.json`)

Para arrancar la aplicación con los datos de dominio iniciales (grupos musculares, tipos de equipamiento, ejercicios y valoraciones), FitGym incluye un fixture JSON en [`appFitGym/fixtures/datos.json`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json).

El fixture define registros para los modelos de la aplicación:
- `appFitGym.grupomuscular` (por ejemplo, Pecho, Espalda, Pierna) ([appFitGym/fixtures/datos.json:3-48](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L3-L48))
- `appFitGym.equipamiento` (por ejemplo, Mancuernas, Barra olímpica) ([appFitGym/fixtures/datos.json:51-96](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L51-L96))
- `appFitGym.ejercicio` (por ejemplo, Press de banca, Flexiones, con claves ajenas a grupos y equipamiento) ([appFitGym/fixtures/datos.json:99-139](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L99-L139))

Carga estos datos en la base de datos ejecutando:

```bash
python manage.py loaddata appFitGym/fixtures/datos.json
```

```mermaid
graph TD
    F["appFitGym/fixtures/datos.json"] -->|"comando loaddata"| G["execute_from_command_line"]
    G --> H["appFitGym.grupomuscular"]
    G --> I["appFitGym.equipamiento"]
    G --> J["appFitGym.ejercicio"]
    H --> K["Base de datos SQLite"]
    I --> K
    J --> K
```

*Fuentes: [appFitGym/fixtures/datos.json:1-139](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json#L1-L139), [manage.py:1-23](https://github.com/Fernius07/fitgym/blob/main/manage.py#L1-L23)*

---

### 5. Ejecutar el servidor de desarrollo

Con las migraciones aplicadas y los datos cargados, inicia el servidor local de desarrollo:

```bash
python manage.py runserver
```

Esto inicia el servidor WSGI ligero de desarrollo gestionado mediante `manage.py` ([manage.py:18](https://github.com/Fernius07/fitgym/blob/main/manage.py#L18)), permitiendo acceder a FitGym en el navegador (normalmente en `http://127.0.0.1:8000/`).

*Fuentes: [manage.py:1-23](https://github.com/Fernius07/fitgym/blob/main/manage.py#L1-L23)*

---

## 1.2 Configuración del proyecto

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py)
- [fitgym/__init__.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/__init__.py)
- [fitgym/asgi.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/asgi.py)
- [fitgym/settings.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py)
- [fitgym/wsgi.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/wsgi.py)

</details>

Esta página detalla la configuración global del proyecto `fitgym`, cubriendo los parámetros básicos de entorno, aplicaciones instaladas, orquestación de middleware, conexión a la base de datos, reglas de internacionalización, endurecimiento de seguridad y puntos de entrada de despliegue en [`fitgym/settings.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py), [`fitgym/wsgi.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/wsgi.py) y [`fitgym/asgi.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/asgi.py).

---

### Ajustes principales y variables de entorno

El directorio base del proyecto se resuelve dinámicamente usando `pathlib.Path` de Python ([fitgym/settings.py:14-17](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L14-L17)). Las variables de entorno controlan parámetros sensibles para seguridad como claves criptográficas, modo de depuración y hosts permitidos.

* `BASE_DIR`: calculado dos directorios por encima de `fitgym/settings.py` ([fitgym/settings.py:17](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L17)).
* `SECRET_KEY`: obtenido con `os.environ.get('DJANGO_SECRET_KEY')` con una clave insegura de respaldo para desarrollo local ([fitgym/settings.py:24-27](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L24-L27)).
* `DEBUG`: evaluado como booleano a partir de `os.environ.get('DJANGO_DEBUG', 'True')` ([fitgym/settings.py:30](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L30)).
* `ALLOWED_HOSTS`: analizado desde una cadena separada por comas en el entorno o establecido por defecto a `['127.0.0.1', 'localhost']` ([fitgym/settings.py:32-36](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L32-L36)).

```mermaid
graph TD
    Env["Variables de entorno"] -->|"DJANGO_SECRET_KEY"| SecKey["SECRET_KEY (fitgym/settings.py:24)"]
    Env -->|"DJANGO_DEBUG"| Dbg["DEBUG (fitgym/settings.py:30)"]
    Env -->|"DJANGO_ALLOWED_HOSTS"| Hosts["ALLOWED_HOSTS (fitgym/settings.py:32)"]
    PathObj["Path(__file__) (fitgym/settings.py:17)"] --> BaseDir["BASE_DIR (fitgym/settings.py:17)"]
    BaseDir --> SQLite["DATABASES default (fitgym/settings.py:86)"]
    BaseDir --> Loc["LOCALE_PATHS (fitgym/settings.py:125)"]
```

*Fuentes: [fitgym/settings.py:14-36](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L14-L36), [fitgym/settings.py:86-91](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L86-L91), [fitgym/settings.py:125](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L125)*

---

### Definición de aplicaciones y pila de middleware

#### Aplicaciones instaladas (`INSTALLED_APPS`)
La configuración `INSTALLED_APPS` registra los paquetes estándar de Django junto con la aplicación local `appFitGym` ([fitgym/settings.py:41-49](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L41-L49)).

* `django.contrib.admin`: interfaz administrativa de backend.
* `django.contrib.auth`: framework de autenticación.
* `django.contrib.contenttypes`: interfaz genérica hacia modelos.
* `django.contrib.sessions`: soporte de middleware para gestión de sesiones.
* `django.contrib.messages`: framework de mensajes flash.
* `django.contrib.staticfiles`: gestión de archivos estáticos.
* `appFitGym`: aplicación local de dominio con modelos, vistas y enrutamiento.

#### Pila de middleware
Las peticiones HTTP entrantes pasan por una secuencia de clases middleware definidas en `MIDDLEWARE` ([fitgym/settings.py:51-61](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L51-L61)). En concreto, `django.middleware.locale.LocaleMiddleware` se sitúa justo después de `SessionMiddleware` para resolver el prefijo de idioma y las preferencias del usuario.

```mermaid
graph TD
    Req["Petición HTTP entrante"] --> Sec["SecurityMiddleware (fitgym/settings.py:52)"]
    Sec --> Sess["SessionMiddleware (fitgym/settings.py:53)"]
    Sess --> Loc["LocaleMiddleware (fitgym/settings.py:55)"]
    Loc --> Com["CommonMiddleware (fitgym/settings.py:56)"]
    Com --> Csrf["CsrfViewMiddleware (fitgym/settings.py:57)"]
    Csrf --> Auth["AuthenticationMiddleware (fitgym/settings.py:58)"]
    Auth --> Msg["MessageMiddleware (fitgym/settings.py:59)"]
    Msg --> XFrame["XFrameOptionsMiddleware (fitgym/settings.py:60)"]
    XFrame --> URLConf["ROOT_URLCONF (fitgym/settings.py:63)"]
```

*Fuentes: [fitgym/settings.py:41-63](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L41-L63)*

---

### Configuración de base de datos e internacionalización

#### Base de datos
La persistencia se apoya en SQLite configurado mediante `DATABASES` ([fitgym/settings.py:86-91](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L86-L91)). El fichero `db.sqlite3` se almacena en la raíz del proyecto (`BASE_DIR`).

#### Internacionalización (i18n)
Los parámetros de localización controlan los idiomas soportados en la interfaz, la configuración regional por defecto y las rutas de los archivos de traducción ([fitgym/settings.py:113-132](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L113-L132)).

* `LANGUAGE_CODE`: fijado en `'es'` como idioma por defecto ([fitgym/settings.py:116](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L116)).
* `LANGUAGES`: expone español (`'es'`, `'Español'`) e inglés (`'en'`, `'English'`) ([fitgym/settings.py:119-122](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L119-L122)).
* `LOCALE_PATHS`: apunta a `BASE_DIR / 'locale'` para los catálogos de traducción compilados ([fitgym/settings.py:125](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L125)).
* `TIME_ZONE`: configurado en `'Europe/Madrid'` ([fitgym/settings.py:127](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L127)).
* `USE_I18N` y `USE_TZ`: habilitados para soportar búsqueda de traducciones y fechas con zona horaria ([fitgym/settings.py:129-131](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L129-L131)).

*Fuentes: [fitgym/settings.py:86-91](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L86-L91), [fitgym/settings.py:113-132](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L113-L132)*

---

### Endurecimiento de seguridad

Se aplican opciones básicas de seguridad globalmente y se activan de forma condicional opciones estrictas de transporte seguro cuando `DEBUG` es `False` ([fitgym/settings.py:140-150](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L140-L150)).

* `SECURE_CONTENT_TYPE_NOSNIFF = True`: evita que el navegador interprete el tipo MIME de una respuesta distinto al declarado ([fitgym/settings.py:141](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L141)).
* `X_FRAME_OPTIONS = 'DENY'`: mitiga ataques de clickjacking impidiendo incrustar páginas en marcos (`frame`/`iframe`) ([fitgym/settings.py:142](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L142)).
* Comprobaciones condicionales en producción (`if not DEBUG:`): activan cookies seguras (`SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`), redirección forzada a SSL (`SECURE_SSL_REDIRECT`) y parámetros de HTTP Strict Transport Security (HSTS) ([fitgym/settings.py:144-150](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L144-L150)).

*Fuentes: [fitgym/settings.py:140-150](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L140-L150)*

---

### Puntos de entrada WSGI y ASGI

Los puntos de entrada de despliegue exponen los objetos WSGI y ASGI estableciendo por defecto la variable de entorno `DJANGO_SETTINGS_MODULE`.

* [`fitgym/wsgi.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/wsgi.py): inicializa la aplicación WSGI mediante `get_wsgi_application()` ([fitgym/wsgi.py:10-17](https://github.com/Fernius07/fitgym/blob/main/fitgym/wsgi.py#L10-L17)).
* [`fitgym/asgi.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/asgi.py): inicializa la aplicación ASGI mediante `get_asgi_application()` ([fitgym/asgi.py:10-17](https://github.com/Fernius07/fitgym/blob/main/fitgym/asgi.py#L10-L17)).

```mermaid
graph TD
    Ext["Servidor externo / Contenedor"] --> WSGI["fitgym/wsgi.py"]
    Ext --> ASGI["fitgym/asgi.py"]
    WSGI --> SetWSGI["os.environ.setdefault (fitgym/wsgi.py:14)"]
    ASGI --> SetASGI["os.environ.setdefault (fitgym/asgi.py:14)"]
    SetWSGI --> AppWSGI["application = get_wsgi_application (fitgym/wsgi.py:16)"]
    SetASGI --> AppASGI["application = get_asgi_application (fitgym/asgi.py:16)"]
```

*Fuentes: [fitgym/wsgi.py:1-17](https://github.com/Fernius07/fitgym/blob/main/fitgym/wsgi.py#L1-L17), [fitgym/asgi.py:1-17](https://github.com/Fernius07/fitgym/blob/main/fitgym/asgi.py#L1-L17)*
