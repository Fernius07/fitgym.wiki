# 5. Internacionalización y calidad

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/tests.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py)
- [locale/en/LC_MESSAGES/django.po](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po)

</details>

Esta página ofrece una visión general del flujo de internacionalización (i18n) y las prácticas de aseguramiento de la calidad en FitGym & Workout. El sistema soporta dos idiomas (`es` y `en`) mediante el framework de traducciones integrado de Django y garantiza la estabilidad frente a regresiones mediante tests automáticos con la suite de pruebas de Django.

Para los detalles técnicos de las traducciones, consulta [Flujo de traducciones](5-1-Flujo-de-traducciones). Para la cobertura completa de pruebas e instrucciones de ejecución, consulta [Tests](5-2-Tests).

---

## 5.1 Flujo de traducciones

FitGym & Workout gestiona su interfaz multilingüe mediante la infraestructura `gettext` de Django. Las cadenas traducibles en plantillas ([`appFitGym/templates/`](https://github.com/Fernius07/fitgym/tree/main/appFitGym/templates)), vistas Python ([`appFitGym/views.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)) y formularios ([`appFitGym/forms.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py)) se extraen en catálogos de mensajes GNU gettext (`.po`) ubicados en [`locale/en/LC_MESSAGES/django.po`](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po) ([locale/en/LC_MESSAGES/django.po:1-183](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L1-L183)). Estos ficheros de texto se compilan en archivos binarios `.mo` que Django lee en tiempo de ejecución para servir las respuestas traducidas según el prefijo de idioma activo en la URL (`/es/` o `/en/`).

**Flujo i18n: mapeo de traducciones a entidades de código:**

```mermaid
graph TD
    NL["Cadena en lenguaje natural"] --> PO["locale/en/LC_MESSAGES/django.po"]
    PO --> MO["Archivo binario compilado .mo"]
    TPL["appFitGym/templates/base.html"] --> TR["Etiqueta translate"]
    TR --> MO
    FORM["appFitGym/forms.py"] --> GETTEXT["Función de traducción _()"]
    GETTEXT --> MO
```

Fuentes: [locale/en/LC_MESSAGES/django.po:1-184](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L1-L184)

Para consultar los comandos de extracción de catálogos, edición de ficheros `.po` y compilación de `.mo`, ve a [Flujo de traducciones](5-1-Flujo-de-traducciones).

---

## 5.2 Tests

El aseguramiento de la calidad se mantiene mediante una suite de tests automáticos definida en [`appFitGym/tests.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py) ([appFitGym/tests.py:1-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L1-L97)). La clase `FitGymTests` hereda de `django.test.TestCase` ([appFitGym/tests.py:8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L8)) y carga los datos iniciales desde el fixture (`datos.json`) ([appFitGym/tests.py:9](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L9)). La suite verifica respuestas de rutas públicas en ambos idiomas ([appFitGym/tests.py:11-25](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L11-L25)), renderizado en inglés ([appFitGym/tests.py:26-31](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L26-L31)), envío de valoraciones por AJAX ([appFitGym/tests.py:32-56](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L32-L56)), envíos POST sin JavaScript ([appFitGym/tests.py:57-66](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L57-L66)), gestión de errores 404 ([appFitGym/tests.py:75-79](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L75-L79)) y optimización de consultas SQL en la portada ([appFitGym/tests.py:94-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L94-L97)).

**Arquitectura de la suite de tests: mapeo a entidades de código:**

```mermaid
graph TD
    TESTS["appFitGym/tests.py: FitGymTests"] --> T1["test_paginas_publicas_responden()"]
    TESTS --> T2["test_traduccion_ingles()"]
    TESTS --> T3["test_valoracion_por_ajax()"]
    T1 --> URLS["fitgym/urls.py"]
    T2 --> PO_FILE["locale/en/LC_MESSAGES/django.po"]
    T3 --> VIEWS["appFitGym/views.py"]
```

Fuentes: [appFitGym/tests.py:1-98](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L1-L98), [locale/en/LC_MESSAGES/django.po:1-184](https://github.com/Fernius07/fitgym/blob/main/locale/en/LC_MESSAGES/django.po#L1-L184)

Para ver en detalle la cobertura de pruebas, la configuración del fixture y los comandos de ejecución, consulta [Tests](5-2-Tests).
