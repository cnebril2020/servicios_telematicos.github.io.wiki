# Comentam.os

- Funcionalidad disponible para cada visitante
- Cookies de sesión para trazado de usuarios del sitio
- Noticias (autor, titulo, enlace, fecha) -> con fecha para saber cuáles son de las últimas 24h
- Comentarios (foreign.key=Noticias, fecha). 
- Recurso en formato JSON.
- Imagen de 1px que se sirve desde Trazad.or con la misma URL
- Visitante = navegador con su propia conf. de cookies.

## Diseño REST y urls.py (1p)

__REST__

| Recurso         | Método | Descripción                                                                      | Datos                     |
|-----------------|--------|----------------------------------------------------------------------------------|---------------------------|
| /               | GET    | Se sirve la página principal donde se muestran las noticias de las últimas 24h.  |                           |
| /               | POST   | Formulario para añadir otra noticia. Limitado a un POST al día por cada usuario. | titulo="..."&enlace="..." |
| /{noticia}      | GET    | Se despliega la noticia con su correpondiente título, en caso de existir         |                           |
| /{noticia}      | POST   | Formulario para añadir comentario.                                               | comentario=".."           |
| /{noticia}.json | GET    | Se descargará la noticia en cuestión en formato JSON.                            |                           |
| /main.css       | GET    | Documento de CSS donde se define el estilo de la página.                         |                           |

__urls.py__

```
from django import path
from . import views

urlpatterns = [
     path('', views.homepage),
     path('main.css', views.display_css),
     path('<str:news_item>', views.display_news),
     path('<str:news_item>.json', views.display_json)
]
```

## models.py

```
class NewsItem(models.Model):
     author = models.ForeignKey('User')
     title = models.CharField(max_length=64)
     url = models.CharField(max_length=64)
     date = models.DateTimeField()

class Comment(models.Model):
     author = models.ForeignKey('User')
     content = models.TextField()
     news_item = models.ForeignKey('NewsItem')
     date = models.DateTimeField()

class User(models.Model):
     id = models.CharField(max_length=64)
```

## Cookies 

Ya que la página principal del sitio esta disponible para todo el mundo, no necesitamos distinguir a todos nuestros visitantes, únicamente aquellos que deseen publicar una noticia o comentario. Debido al límite de noticas y comentarios en nuestra página, necesitamos saber que usuario ha publicado qué y, en concreto, en qué momento. Por esto solo se enviará la cookie cuando un usuario quiera participar activamente en nuestro foro noticiero haciendo uso de nuestros formularios. La cookie tendría este aspecto:

- Id="...(combinación alfanumérica de X dígitos)...", "Expiration-date"="...(fecha X)..."

El "Id" sera el campo "id" definido en la clase "User" en models.py

Definimos una "Expiration-date" concreta ya que, sin ella, la cookie no se guardaría en almacenamiento estable, haciendo imposible la tarea de distinguir a un usuario ya que, si este cierre su navegador, esta cookie desaparecerá.

## Interacciones HTTP

- Escenario: viendo la página de la noticia y va a enviar una noticia. 
- Extra: se da por hecho que nunca ha tenido interacción previa con los formularios anteriormente. Cachés no funcionan.

```
Petición del cliente:

- Envío de formulario al servidor:
     * POST /534 HTTP/1.1
     * ...
     * comentario="..."

- Respuesta del servidor con la cookie:
     * HTTP/1.1 200 OK 
     * Set-Cookie: Id="...(combinación alfanumérica de X dígitos)...", "Expiration-date"="...(fecha X)..."
     * [Página de la noticia con el comentario]

- Para completar la página, el cliente debe pedir la imagen de 1px de Trazad.or y el documento css (Comentam.os):
     * (Petición Trazad.or)
     * GET /1px_img.png HTTP/1.1

     * (Petición Comentam.os)
     * GET /main.css HTTP/1.1
     * Cookie: Id="...(combinación alfanumérica de X dígitos)...", "Expiration-date"="...(fecha X)..."

- Respuesta de Trazad.or:
     * HTTP/1.1 200 OK 
     * [Imagen de 1px]

- Respuesta de Comentam.os:
     * HTTP/1.1 200 OK 
     * [documento css]

- Nuevo comentario por parte del mismo usuario:
     * POST /534 HTTP/1.1
     * ...
     * comentario="..."

- Respuesta de Comentam.os:
     * HTTP/1.1 403 Forbidden
     * [página de la noticia + comentario + error]

- El cliente, para completar la página, vuelve a realizar las mismas peticiones previas añadiendo el error correspondiente:
     * (petición imagen Trazad.or)
     * (petición css Comentam.os)

```

## JSON

```
{
"author": "r7JdSJUEziM2NcQ"
"titulo": "La noticia mas importante",
"url": “https://notici.as/noticia-importante”,
"comentarios": [{"author": "7BMA9S6r4HTrfbk", "content": “Qué interesante”, "news_item": "La noticia mas importante", "date": "22-06-2023"},
                {"author": "6n6p7Xhqhq92GhV", "content": “Pues a mi no me lo parece”, "news_item": "La noticia mas importante", "date": "22- 
                 06-2023"}
"date": "22-06-2023"
}
```






