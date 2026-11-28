# 1.2 Configuración del proyecto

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

## Ajustes principales y variables de entorno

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

## Definición de aplicaciones y pila de middleware

### Aplicaciones instaladas (`INSTALLED_APPS`)
La configuración `INSTALLED_APPS` registra los paquetes estándar de Django junto con la aplicación local `appFitGym` ([fitgym/settings.py:41-49](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L41-L49)).

* `django.contrib.admin`: interfaz administrativa de backend.
* `django.contrib.auth`: framework de autenticación.
* `django.contrib.contenttypes`: interfaz genérica hacia modelos.
* `django.contrib.sessions`: soporte de middleware para gestión de sesiones.
* `django.contrib.messages`: framework de mensajes flash.
* `django.contrib.staticfiles`: gestión de archivos estáticos.
* `appFitGym`: aplicación local de dominio con modelos, vistas y enrutamiento.

### Pila de middleware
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

## Configuración de base de datos e internacionalización

### Base de datos
La persistencia se apoya en SQLite configurado mediante `DATABASES` ([fitgym/settings.py:86-91](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L86-L91)). El fichero `db.sqlite3` se almacena en la raíz del proyecto (`BASE_DIR`).

### Internacionalización (i18n)
Los parámetros de localización controlan los idiomas soportados en la interfaz, la configuración regional por defecto y las rutas de los archivos de traducción ([fitgym/settings.py:113-132](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L113-L132)).

* `LANGUAGE_CODE`: fijado en `'es'` como idioma por defecto ([fitgym/settings.py:116](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L116)).
* `LANGUAGES`: expone español (`'es'`, `'Español'`) e inglés (`'en'`, `'English'`) ([fitgym/settings.py:119-122](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L119-L122)).
* `LOCALE_PATHS`: apunta a `BASE_DIR / 'locale'` para los catálogos de traducción compilados ([fitgym/settings.py:125](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L125)).
* `TIME_ZONE`: configurado en `'Europe/Madrid'` ([fitgym/settings.py:127](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L127)).
* `USE_I18N` y `USE_TZ`: habilitados para soportar búsqueda de traducciones y fechas con zona horaria ([fitgym/settings.py:129-131](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L129-L131)).

*Fuentes: [fitgym/settings.py:86-91](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L86-L91), [fitgym/settings.py:113-132](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L113-L132)*

---

## Endurecimiento de seguridad

Se aplican opciones básicas de seguridad globalmente y se activan de forma condicional opciones estrictas de transporte seguro cuando `DEBUG` es `False` ([fitgym/settings.py:140-150](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L140-L150)).

* `SECURE_CONTENT_TYPE_NOSNIFF = True`: evita que el navegador interprete el tipo MIME de una respuesta distinto al declarado ([fitgym/settings.py:141](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L141)).
* `X_FRAME_OPTIONS = 'DENY'`: mitiga ataques de clickjacking impidiendo incrustar páginas en marcos (`frame`/`iframe`) ([fitgym/settings.py:142](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L142)).
* Comprobaciones condicionales en producción (`if not DEBUG:`): activan cookies seguras (`SESSION_COOKIE_SECURE`, `CSRF_COOKIE_SECURE`), redirección forzada a SSL (`SECURE_SSL_REDIRECT`) y parámetros de HTTP Strict Transport Security (HSTS) ([fitgym/settings.py:144-150](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L144-L150)).

*Fuentes: [fitgym/settings.py:140-150](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L140-L150)*

---

## Puntos de entrada WSGI y ASGI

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
