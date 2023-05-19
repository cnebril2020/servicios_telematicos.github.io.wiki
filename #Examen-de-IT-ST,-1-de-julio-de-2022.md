# Encuestam.os

- Cualquier persona sube encuestas, otros contestan.
- No puedes contestar tus encuestas.
- 

## Diseño REST y urls.py (pregunta 1)

__REST__

| Recurso        | Método | Descripción                                    | Datos          |
|----------------|--------|------------------------------------------------|----------------|
| /              | GET    | Página principal con las encuestas.            |                |
| /              | POST   | Votación de encuesta o creación. de una nueva. | question="..." |
| /{comentarios} | GET    | Página de comentarios.                         |                |
| /{comentarios} | POST   | Formulario de comentario.                      | content="..."  |
| /main.css      | GET    | Documento CSS.                                 |                |

__urls.py__

```python
from django import path
from . import views

urlpatterns = [
     path('', views.homepage, name=homepage),
     path('<str:comments>', views.comments, name=comments),
     path('main.css', views.main, name=main),
]
```

## models.py (pregunta 2)

```python
class Vote(models.Model):
     vote = models.ManyToManyField('Survey')
     user = models.ForeignKey('User') 
     response = models.CharField(max_length=1, choices=[(’Y’, ’Yes’), (’N’, ’No’), (’X’, ’I do not know.’)]))

class Survey(models.Model):
     question = models.TextField(max_length=200)
     user = models.ForeignKey('User')

class Comment(models.Model):
     content = models.TextField(max_length=100)
     user = models.ForeignKey('User')
     date = models.DateTimeField()

class User(models.Model):
     id = models.TextField(max_length=15)
```

## Interacciones HTTP (pregunta 3)

- Escenario de partida: página principal (ya se envío cookie) y rellena el formulario "Nueva encuesta". El escenario acaba cuando ve en pantalla su nueva encuesta.

```
- El cliente envía el formulario:
     * (Petición a Encuestam.os)
     * POST / HTTP/1.1
     * Cookie: "Id"="dcEg8FLe2X25cTD", "Expiration-Date"="..."
     * question="..."

- El servidor le responde:
     * HTTP/1.1 200 OK
     * [página principal + imagen(CosasRic.As) + main.css]

- El cliente recibe la página, pero tiene que hacer 2 peticiones mas para completarla.
     * (Petición a CosasRic.As)
     * GET /promocion.png HTTP/1.1
     * Cookie: "Id"="w3mt6VJAHM6fJpc", "Expiration-Date"="..."

     * (Petición a Encuestam.os)
     * GET /main.css HTTP/1.1

- CosasRic.As le responde, puediendo trackerale (potencialmente):
     * HTTP/1.1 200 OK
     * [imagen de promocion]

- El servidor le responde:
     * HTTP/1.1 200 OK
     * [documento css]

- El cliente ya dispone de su pregunta en la pantalla.
```

## Interacciones HTTP (pregunta 4)

- Escenario de partida: 

```

```

## CosasRic.as (pregunta 5)




