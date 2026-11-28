# 1.1 Primeros pasos

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [.gitignore](https://github.com/Fernius07/fitgym/blob/main/.gitignore)
- [appFitGym/fixtures/datos.json](https://github.com/Fernius07/fitgym/blob/main/appFitGym/fixtures/datos.json)
- [manage.py](https://github.com/Fernius07/fitgym/blob/main/manage.py)

</details>

## Propósito y alcance

Esta página cubre la configuración técnica y el flujo de inicialización del proyecto **FitGym**. Detalla cómo el script administrativo de Django ([`manage.py`](https://github.com/Fernius07/fitgym/blob/main/manage.py)) orquesta la configuración del entorno, cómo las migraciones crean el esquema de base de datos, cómo el fixture de datos iniciales (`datos.json`) rellena las entidades de dominio y cómo iniciar el servidor local de desarrollo.

---

## 1. Utilidad administrativa (`manage.py`)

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

## 2. Configuración del entorno y dependencias

Para preparar el entorno de desarrollo en local:

1. **Crear y activar un entorno virtual**:
   ```bash
   python -m venv venv
   source venv/bin/activate  # En Windows: venv\Scripts\activate
   ```
2. **Instalar dependencias**: asegúrate de que Django y los paquetes necesarios están instalados en tu entorno activo ([manage.py:13-17](https://github.com/Fernius07/fitgym/blob/main/manage.py#L13-L17)).

---

## 3. Migraciones de base de datos

Una vez configurado el entorno, deben crearse las tablas de la base de datos según el historial de migraciones del proyecto. Ejecuta el comando de migración mediante `manage.py`:

```bash
python manage.py migrate
```

Esto interactúa con el motor SQLite configurado en `fitgym.settings`, ejecutando las sentencias SQL de creación de esquema para modelos como `grupomuscular`, `equipamiento`, `ejercicio` y `valoracion`.

*Fuentes: [manage.py:1-23](https://github.com/Fernius07/fitgym/blob/main/manage.py#L1-L23)*

---

## 4. Carga de datos iniciales (`datos.json`)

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

## 5. Ejecutar el servidor de desarrollo

Con las migraciones aplicadas y los datos cargados, inicia el servidor local de desarrollo:

```bash
python manage.py runserver
```

Esto inicia el servidor WSGI ligero de desarrollo gestionado mediante `manage.py` ([manage.py:18](https://github.com/Fernius07/fitgym/blob/main/manage.py#L18)), permitiendo acceder a FitGym en el navegador (normalmente en `http://127.0.0.1:8000/`).

*Fuentes: [manage.py:1-23](https://github.com/Fernius07/fitgym/blob/main/manage.py#L1-L23)*
