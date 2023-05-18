# Red social muy simple

- Comentarios -> ningún límite, asociados a un nombre de usuario.
- Users -> previamente logeados.

## Diseño REST y urls.py 

__REST__

| Recurso     | Método | Descripción                                | Datos         |
|-------------|--------|--------------------------------------------|---------------|
| /           | GET    | Página principal con todos los comentarios |               |
| /           | POST   | Formulario con un nuevo comentario.        | content="..." |
| /{username} | GET    | Todos los comentarios de un usuario.       |               |

__urls.py__

```
from django import path
from . import views

urlpatterns = [
     path('', views.homepage, name=homepage),
     path('/<str:username>', views.user_comments, name=user_comment),
]
```

## models.py

```
class Comment(models.Model):
     author = models.ForeignKey('User')
     content = models.TextField()
     date = models.DateTimeField()

class User(models.Model):
     username = models.CharField(max_length=50)
```
