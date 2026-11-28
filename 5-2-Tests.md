# 5.2 Tests

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/tests.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py)

</details>

## Propósito y alcance

La suite de tests de FitGym valida las funcionalidades principales de la aplicación, incluyendo el enrutamiento con internacionalización (i18n), las respuestas multilingües, la integridad del fixture de datos iniciales, el envío de formularios por AJAX y mediante POST estándar, el manejo de errores y el rendimiento de consultas a base de datos. Todas las pruebas están en [`appFitGym/tests.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py) y heredan de la clase `TestCase` de Django ([appFitGym/tests.py:1-8](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L1-L8)).

---

## Ejecución de la suite de tests

Para ejecutar la suite completa de tests, utiliza el comando estándar de Django desde la raíz del proyecto:

```bash
python manage.py test
```

El corredor de tests carga automáticamente el fixture `datos.json` (`fixtures = ['datos']`) declarado en la clase `FitGymTests`, poblando la base de datos de pruebas con las entidades iniciales ([appFitGym/tests.py:8-9](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L8-L9)).

---

## Arquitectura de la suite y métodos de test

La suite se organiza en una clase principal, `FitGymTests`, que cubre las distintas capas de la aplicación ([appFitGym/tests.py:8-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L8-L97)).

| Nombre del método de test | Funcionalidad / Comportamiento probado | Referencia al código |
| :--- | :--- | :--- |
| `test_paginas_publicas_responden` | Verifica código 200 y prefijo de idioma en las vistas públicas para `'es'` y `'en'`. | [appFitGym/tests.py:11-24](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L11-L24) |
| `test_traduccion_ingles` | Comprueba las cadenas traducidas al inglés y la etiqueta `<html lang="en">`. | [appFitGym/tests.py:26-30](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L26-L30) |
| `test_valoracion_por_ajax` | Valida el envío correcto por AJAX, la estructura JSON devuelta y el guardado en BD. | [appFitGym/tests.py:32-43](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L32-L43) |
| `test_valoracion_ajax_con_errores` | Comprueba respuesta HTTP 400 y diccionario de errores ante datos inválidos por AJAX. | [appFitGym/tests.py:45-55](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L45-L55) |
| `test_valoracion_sin_javascript` | Prueba el envío POST estándar sin cabeceras AJAX, verificando redirección y mensaje. | [appFitGym/tests.py:57-65](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L57-L65) |
| `test_datos_iniciales_todas_las_entidades` | Confirma la carga de datos iniciales (15 ejercicios y valoraciones existentes). | [appFitGym/tests.py:67-69](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L67-L69) |
| `test_raiz_redirige_a_espanol` | Asegura que la URL raíz (`/`) redirige al idioma por defecto en español (`/es/`). | [appFitGym/tests.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L71-L74) |
| `test_paginas_inexistentes_devuelven_404` | Comprueba que IDs inexistentes en vistas de detalle devuelven HTTP 404. | [appFitGym/tests.py:75-78](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L75-L78) |
| `test_portada_muestra_mas_popular_por_grupo` | Valida que `destacados` en portada contiene el ejercicio más popular de cada grupo. | [appFitGym/tests.py:80-87](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L80-L87) |
| `test_traduccion_detalle_ingles` | Comprueba las cadenas traducidas en la vista de detalle de ejercicio en inglés. | [appFitGym/tests.py:89-93](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L89-L93) |
| `test_consultas_portada` | Verifica la eficiencia SQL en portada usando `assertNumQueries(1)`. | [appFitGym/tests.py:94-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L94-L97) |

Fuentes: [appFitGym/tests.py:1-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L1-L97)

---

## Escenarios de prueba detallados

### 1. Tests de internacionalización y enrutamiento
Los tests garantizan que los prefijos de idioma (`/es/`, `/en/`) se resuelven correctamente con `i18n_patterns` y que el cambio de contexto de traducción funciona como se espera:
* `test_paginas_publicas_responden`: recorre ambos idiomas y comprueba que las rutas inversas (`index`, `ejercicios`, `grupos`, `equipamientos` y vistas de detalle) devuelven `200 OK` ([appFitGym/tests.py:11-24](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L11-L24)).
* `test_raiz_redirige_a_espanol`: envía una petición GET a `/` y comprueba la redirección a `/es/` ([appFitGym/tests.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L71-L74)).

### 2. Envío de valoraciones y flujo AJAX
FitGym soporta envíos tanto asíncronos (AJAX) como síncronos para las valoraciones (`Valoracion`):
* `test_valoracion_por_ajax`: simula un POST con `headers={'x-requested-with': 'XMLHttpRequest'}` ([appFitGym/tests.py:32-37](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L32-L37)). Verifica respuesta JSON con `ok: True`, HTML renderizado e incremento del contador ([appFitGym/tests.py:38-43](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L38-L43)).
* `test_valoracion_ajax_con_errores`: envía datos inválidos por AJAX esperando un código HTTP `400` y las claves de error de cada campo ([appFitGym/tests.py:45-55](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L45-L55)).
* `test_valoracion_sin_javascript`: envía el formulario sin cabeceras AJAX, comprobando que la vista redirige y guarda la valoración de forma síncrona ([appFitGym/tests.py:57-65](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L57-L65)).

### 3. Test de optimización de consultas
Para evitar problemas de rendimiento N+1 en la portada, la suite mide las consultas ejecutadas en base de datos:
* `test_consultas_portada`: utiliza el gestor de contexto `assertNumQueries(1)` de Django para garantizar que cargar la portada ejecuta exactamente una consulta SQL ([appFitGym/tests.py:94-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L94-L97)).

---

## Diagrama: mapeo de la suite de tests a entidades en código

El siguiente diagrama conecta los conceptos de prueba definidos en `FitGymTests` con sus implementaciones en el código:

```mermaid
graph TD
    subgraph "Conceptos lógicos de prueba"
        A["Enrutamiento público y prefijo de idioma"]
        B["Envío de valoraciones por AJAX"]
        C["Optimización de consultas de destacados en portada"]
        D["Integridad del fixture de datos"]
    end

    subgraph "Entidades en código (appFitGym/tests.py)"
        E["FitGymTests.test_paginas_publicas_responden"]
        F["FitGymTests.test_traduccion_ingles"]
        G["FitGymTests.test_valoracion_por_ajax"]
        H["FitGymTests.test_valoracion_ajax_con_errores"]
        I["FitGymTests.test_consultas_portada"]
        J["FitGymTests.test_datos_iniciales_todas_las_entidades"]
    end

    A --> E
    A --> F
    B --> G
    B --> H
    C --> I
    D --> J
```

Fuentes: [appFitGym/tests.py:1-97](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L1-L97)

---

## Diagrama: secuencia de validación de valoraciones por AJAX

Este diagrama de secuencia ilustra el flujo de control validado por `test_valoracion_por_ajax` y `test_valoracion_ajax_con_errores`:

```mermaid
sequenceDiagram
    participant T as "FitGymTests"
    participant C as "Client"
    participant V as "EjercicioDetailView"
    participant F as "ValoracionForm"
    participant DB as "Base de datos"

    T->>C: "client.post(url, data, headers={'x-requested-with': 'XMLHttpRequest'})"
    C->>V: "Petición POST con cabecera AJAX"
    V->>F: "Valida los datos del formulario"

    alt "Formulario válido"
        F->>DB: "Guarda instancia Valoracion"
        DB-->>V: "Objeto guardado"
        V->>C: "JsonResponse({'ok': True, 'html': fragmento_renderizado})"
        C-->>T: "Respuesta 200, verifica contenido JSON"
    else "Formulario con errores"
        F-->>V: "ValidationError"
        V->>C: "JsonResponse({'errores': [...]}, status=400)"
        C-->>T: "Respuesta 400, verifica claves de error"
    end
```

Fuentes: [appFitGym/tests.py:32-55](https://github.com/Fernius07/fitgym/blob/main/appFitGym/tests.py#L32-L55)
