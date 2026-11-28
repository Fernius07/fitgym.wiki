# 5.1 Flujo de traducciones

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py)
- [fitgym/settings.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py)
- [locale/en/LC_MESSAGES/django.mo](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.mo)
- [locale/en/LC_MESSAGES/django.po](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po)

</details>

Esta página detalla el flujo de internacionalización (i18n) y localización implementado en la aplicación FitGym. Cubre el funcionamiento de `gettext` en Django, los ajustes de idioma, la estructura de directorios de traducción y los comandos para generar y compilar los ficheros Portable Object (`.po`) y Machine Object (`.mo`).

---

## 1. Configuración de internacionalización y middleware

FitGym está configurado para soportar múltiples idiomas (español por defecto, con inglés como traducción adicional). Los parámetros principales se definen en [`fitgym/settings.py`](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py).

Concretamente, `USE_I18N` está habilitado y `LOCALE_PATHS` apunta al directorio raíz `locale/` donde residen los catálogos de traducción ([fitgym/settings.py:113-132](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L113-L132)). La resolución del idioma por petición la gestiona `LocaleMiddleware`, inspeccionando el prefijo de URL, cookies o cabeceras del navegador ([fitgym/settings.py:51-61](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L51-L61)).

```mermaid
graph TD
    ClientReq["Petición HTTP del cliente"] --> LocaleMiddleware["django.middleware.locale.LocaleMiddleware"]
    LocaleMiddleware --> Settings["fitgym/settings.py: LANGUAGES y LANGUAGE_CODE"]
    Settings --> ResolveLang["Idioma activo resuelto (es / en)"]
    ResolveLang --> TransCatalog["Catálogo de traducción Django (.mo)"]
```

Fuentes: [fitgym/settings.py:51-61](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L51-L61), [fitgym/settings.py:113-132](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py#L113-L132)

---

## 2. Marcado de cadenas para traducción

El código Python, los formularios y las plantillas marcan sus textos visibles mediante las utilidades de traducción de Django. Por ejemplo, `ValoracionForm` emplea `gettext_lazy` bajo el alias `_` para traducir dinámicamente las etiquetas de los campos del formulario ([appFitGym/forms.py:1-15](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L1-L15)):

```python
from django import forms
from django.utils.translation import gettext_lazy as _
from .models import Valoracion

class ValoracionForm(forms.ModelForm):
    class Meta:
        model = Valoracion
        fields = ['autor', 'puntuacion', 'comentario']
        labels = {
            'autor': _('Tu nombre'),
            'puntuacion': _('Puntuación'),
            'comentario': _('Comentario'),
        }
```

De forma análoga, las plantillas utilizan la etiqueta `{% translate %}` para traducir los textos fijos de la interfaz, correspondiéndose exactamente con las entradas del catálogo ([locale/en/LC_MESSAGES/django.po:29-183](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L29-L183)).

```mermaid
graph TD
    CodeStrings["Código Python / Formularios / Plantillas"] --> Mark["gettext / _() / {% translate %}"]
    Mark --> Makemessages["django.core.management.commands.makemessages"]
    Makemessages --> POFile["locale/en/LC_MESSAGES/django.po"]
```

Fuentes: [appFitGym/forms.py:1-20](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L1-L20), [locale/en/LC_MESSAGES/django.po:1-184](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L1-L184)

---

## 3. Estructura de archivos de traducción (`.po` y `.mo`)

Los catálogos de traducción se guardan dentro de la carpeta `locale/`. Para el inglés (`en`), los ficheros están en [`locale/en/LC_MESSAGES/django.po`](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po) y [`locale/en/LC_MESSAGES/django.mo`](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.mo) ([locale/en/LC_MESSAGES/django.po:1-183](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L1-L183), [locale/en/LC_MESSAGES/django.mo](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.mo)).

- **`django.po`**: fichero de texto editable que contiene las cadenas originales (`msgid`) y sus traducciones (`msgstr`), junto con comentarios que indican en qué vista, formulario o plantilla aparece cada cadena ([locale/en/LC_MESSAGES/django.po:13-183](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L13-L183)).
- **`django.mo`**: fichero binario compilado que el proveedor gettext de Django lee en tiempo de ejecución para obtener máximo rendimiento ([locale/en/LC_MESSAGES/django.mo](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.mo)).

```text
fitgym/
└── locale/
    └── en/
        └── LC_MESSAGES/
            ├── django.po
            └── django.mo
```

Fuentes: [locale/en/LC_MESSAGES/django.po:1-184](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L1-L184), [locale/en/LC_MESSAGES/django.mo](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.mo)

---

## 4. Comandos de mantenimiento

El mantenimiento de los ficheros de traducción se realiza mediante los comandos de administración de Django con `manage.py`:

1. **Extraer o actualizar mensajes**:
   Escanea el código fuente en busca de cadenas traducibles nuevas o modificadas y actualiza el fichero `.po` ([locale/en/LC_MESSAGES/django.po:2](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L2)):
   ```bash
   python manage.py makemessages -l en
   ```

2. **Compilar mensajes**:
   Compila el fichero `.po` legible en el fichero binario `.mo` que utiliza el backend de traducciones ([locale/en/LC_MESSAGES/django.po:3](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L3)):
   ```bash
   python manage.py compilemessages
   ```

Fuentes: [locale/en/LC_MESSAGES/django.po:1-3](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L1-L3)
