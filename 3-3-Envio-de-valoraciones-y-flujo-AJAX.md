# 3.3 Envío de valoraciones y flujo AJAX

<details>
<summary>Archivos fuente relevantes</summary>

Los siguientes archivos se usaron como contexto para generar esta página de la wiki:

- [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py)
- [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)
- [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)
- [fitgym/settings.py](https://github.com/Fernius07/fitgym/blob/main/fitgym/settings.py)

</details>

## Propósito y alcance

Esta página explica la implementación técnica del envío de valoraciones dentro de la aplicación FitGym. Detalla el formulario basado en modelo `ValoracionForm`, el doble comportamiento de `EjercicioDetailView` ante peticiones (soportando redirecciones HTTP tradicionales y peticiones asíncronas `XMLHttpRequest`), la función auxiliar `es_ajax` y el renderizado dinámico de fragmentos de valoración mediante `JsonResponse` y [`fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html).

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py), [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)

---

## Definición y validación del formulario (`ValoracionForm`)

La capa de formulario para las valoraciones de usuarios se implementa en [`appFitGym/forms.py`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py) mediante `ValoracionForm`, que hereda de `forms.ModelForm` y se enlaza al modelo `Valoracion`.

```python
class ValoracionForm(forms.ModelForm):
    class Meta:
        model = Valoracion
        fields = ['autor', 'puntuacion', 'comentario']
```

([appFitGym/forms.py:7-10](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L7-L10))

### Configuración de campos y widgets

| Campo | Tipo de campo | Tipo de widget | Atributos personalizados / Opciones |
| :--- | :--- | :--- | :--- |
| `autor` | `CharField` | `TextInput` (por defecto) | Etiqueta: `_('Tu nombre')` ([appFitGym/forms.py:12](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L12)) |
| `puntuacion` | `ChoiceField` | `forms.Select` | Opciones: `[(i, '★' * i) for i in range(5, 0, -1)]` (de 5 a 1 estrellas) ([appFitGym/forms.py:17](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L17)) |
| `comentario` | `CharField` | `forms.Textarea` | Atributos: `{'rows': 3}`, Etiqueta: `_('Comentario')` ([appFitGym/forms.py:14-18](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py#L14-L18)) |

Fuentes: [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py)

---

## Enrutamiento y lógica de la vista (`EjercicioDetailView`)

`EjercicioDetailView` hereda de `FormMixin` y `DetailView` para mostrar el detalle de un ejercicio junto con el formulario `ValoracionForm` vacío o ligado a datos enviados ([appFitGym/views.py:49-53](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L49-L53)).

### Gestión de peticiones HTTP POST

Cuando un usuario envía una valoración, el método `post` intercepta la petición:

```python
    def post(self, request, *args, **kwargs):
        self.object = self.get_object()
        form = self.get_form()
        if form.is_valid():
            return self.form_valid(form)
        return self.form_invalid(form)
```

([appFitGym/views.py:64-69](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L64-L69))

1. **`get_object()`**: recupera la instancia `Ejercicio` correspondiente, optimizada con `.select_related('grupo')` ([appFitGym/views.py:55-56](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L55-L56)).
2. **`get_form()`**: instancia `ValoracionForm` con los datos de `request.POST`.
3. **Validación**: delega en `form_valid(form)` o `form_invalid(form)` según la validez del formulario.

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py)

---

## Detección AJAX y renderizado del fragmento

Para soportar envíos fluidos desde el cliente sin recargar la página, la aplicación detecta las peticiones asíncronas usando la función `es_ajax` ([appFitGym/views.py:13-15](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L15)).

### Función auxiliar AJAX

```python
def es_ajax(request):
    return request.headers.get('x-requested-with') == 'XMLHttpRequest'
```

([appFitGym/views.py:13-15](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L13-L15))

### Flujo de envío válido (`form_valid`)

Si el formulario es válido, `form_valid` comprueba si la petición es una llamada AJAX:
* **Si es AJAX (`es_ajax == True`)**:
  1. Crea la valoración asociada a `self.object` con `commit=False` y la persiste en base de datos ([appFitGym/views.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L74)).
  2. Renderiza la nueva valoración en una cadena HTML usando `render_to_string` con [`appFitGym/templates/fragmento_valoracion.html`](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html) ([appFitGym/views.py:76-77](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L76-L77)).
  3. Devuelve un `JsonResponse` con el estado (`ok: True`), el fragmento HTML renderizado, el recuento total actualizado y un mensaje de confirmación traducido ([appFitGym/views.py:78-83](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L78-L83)).
* **Si es tradicional (`es_ajax == False`)**:
  1. Guarda la valoración ([appFitGym/views.py:71-74](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L74)).
  2. Añade un mensaje flash con `messages.success` ([appFitGym/views.py:84](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L84)).
  3. Redirige a la página de detalle del ejercicio con `redirect(self.object)` ([appFitGym/views.py:85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L85)).

```python
    def form_valid(self, form):
        valoracion = form.save(commit=False)
        valoracion.ejercicio = self.object
        valoracion.save()
        if es_ajax(self.request):
            html = render_to_string('fragmento_valoracion.html',
                                    {'v': valoracion}, request=self.request)
            return JsonResponse({
                'ok': True,
                'html': html,
                'total': self.object.valoraciones.count(),
                'mensaje': _('¡Gracias por tu valoración!'),
            })
        messages.success(self.request, _('¡Gracias por tu valoración!'))
        return redirect(self.object)
```

([appFitGym/views.py:71-85](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L71-L85))

### Flujo de envío inválido (`form_invalid`)

Si la validación falla:
* **Si es AJAX (`es_ajax == True`)**: devuelve un `JsonResponse` con `ok: False`, el diccionario de errores del formulario y código HTTP `400` ([appFitGym/views.py:87-89](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L87-L89)).
* **Si es tradicional**: vuelve a renderizar la plantilla de detalle con los errores ligados al formulario ([appFitGym/views.py:90](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py#L90)).

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)

---

## Diagramas arquitectónicos

### Diagrama 1: Flujo de control del envío de valoraciones (de negocio a código)

```mermaid
graph TD
    Client["Navegador del cliente"] -->|"HTTP POST"| URLRouter["appFitGym/urls.py"]
    URLRouter -->|"Despacha"| View["EjercicioDetailView.post()"]

    View -->|"get_form()"| Form["ValoracionForm"]
    Form -->|"Valida"| ValidCheck{{"¿form.is_valid()?"}}

    ValidCheck -->|"Válido"| Save["valoracion.save()"]
    Save --> AjaxCheck{{"¿es_ajax(request)?"}}

    AjaxCheck -->|"True (XMLHttpRequest)"| Render["render_to_string('fragmento_valoracion.html')"]
    Render --> JsonResp["JsonResponse({ok: True, html, total, mensaje})"]
    JsonResp --> Client

    AjaxCheck -->|"False (Tradicional)"| Redirect["redirect(self.object)"]
    Redirect --> Client

    ValidCheck -->|"Inválido"| InvalidAjax{{"¿es_ajax(request)?"}}
    InvalidAjax -->|"True"| JsonErr["JsonResponse({ok: False, errores}, status=400)"]
    InvalidAjax -->|"False"| ReRender["render_to_response(context)"]
```

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py), [appFitGym/urls.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/urls.py)

### Diagrama 2: Mapa de relaciones entre componentes

```mermaid
graph LR
    subgraph subcode["Entidades en código"]
        EDV["EjercicioDetailView"]
        VF["ValoracionForm"]
        ValModel["Valoracion (Modelo)"]
        AjaxHelper["es_ajax()"]
        FragTemplate["fragmento_valoracion.html"]
    end

    EDV -->|"usa"| VF
    VF -->|"enlaza con"| ValModel
    EDV -->|"invoca"| AjaxHelper
    EDV -->|"renderiza"| FragTemplate
```

Fuentes: [appFitGym/views.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/views.py), [appFitGym/forms.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/forms.py), [appFitGym/models.py](https://github.com/Fernius07/fitgym/blob/main/appFitGym/models.py), [appFitGym/templates/fragmento_valoracion.html](https://github.com/Fernius07/fitgym/blob/main/appFitGym/templates/fragmento_valoracion.html)
