# MiStreaming

- Comentar programas de streaming
- Necesario logearse. Página principal --> formulario de logeación.
- User(username, password)
- StreamingService(id, name, description, image[url])

## Diseño REST y urls.py (pregunta 1)

__REST__

| Recurso               | Método | Descripción                                                                                      | Datos                         |
|-----------------------|--------|--------------------------------------------------------------------------------------------------|-------------------------------|
| /                     | GET    | Muestra la página principal con la lista de servicios de streaming seleccionados por el usuario. |                               |
| /                     | POST   | Formulario para logearte.                                                                        | username="..."&password="..." |
| /lista_servicios      | GET    | Muestra la página principal con la lista de TODOS los servicios de streaming.                    |                               |
| /lista_servicios      | POST   | El usuario elige los servicios deseados.                                                         |                               |
| /{servicio_streaming} | GET    | Muestra la página principal con la lista de servicios de streaming con los comentarios.          |                               |
| /{servicio_streaming} | POST   | Formulario para poner un comentario.                                                             | content="..."                 |
| /banner.png           | GET    | Imagen de cabecera.                                                                              |                               |
__urls.py__

```python
from django import path
from . import views

urlpatterns = [
     path('', views.homepage, name=homepage),
     path('service_list', views.service_list, name=service_list),
     path('banner.png', views.banner, name=banner),  # puede configurarse como fichero estático
     path('<str:streaming_service>', views.streaming_service, name=streaming_service),
]
```

## models.py (pregunta 2)

```python
class StreamingService(models.Model):
     id = models.TextField(max_length=15)
     name = models.CharField(max_length=30)
     description = models.TextField()
     url = models.URLField()

class Comment(models.Model):
     username = models.ForeignKey('User')
     streaming_service = models.ForeignKey('StreamingService')
     content = models.TextField()
     date = models.DateTimeField()

class User(models.Model):
     username = models.CharField(max_length=50)
     password = models.TextField(max_length=20)

class Selection(models.Model):
     user = models.ForeignKey('User')
     streaming_service = models.ForeignKey('StreamingService')

class JsonList(models.Model):
     name = models.CharField(max_length=50)
     json_url = models.URLField()
```

## Interacciones HTTP (pregunta 3)

- Escenario de partida: un cliente (sin identificarse) intenta acceder a la página principal, donde inicia sesión y se le muestra su listado.

```
- El cliente intenta acceder a la página principal:
     * (Petición a MiStreaming)
     * GET / HTTP/1.1

- El servidor le responde:
     * HTTP/1.1 200 OK
     * [formulario para identificarse]

- Para completar la página tiene que hacer una petición para la imagen de "tracking.com":
     * GET /123 HTTP/1.1
     * Host: tracking.com

- "tracking.com" le responde:
     * HTTP 200 OK
     * Set-Cookie: "Id":"...", "Expiration-Date":"..."
     * [imagen 1px]

- El cliente le responde rellenando los campos:
     (Petición a MiStreaming)
     * POST /login HTTP/1.1
     * username="..."&password="..."

- El servidor verifica su identidad y le responde con la página principal, es decir, su listado de servicios de streaming:
     * HTTP 200 OK
     * Set-Cookie: "username":"...", "Expiration-Date":"..."
     * [página con listado]

- Para cargar la página completa tiene que volver a hacer la petición a "tracking.com" con un nombre de recurso diferente.
```

## Interacciones HTTP (pregunta 4)

- Escenario de partida: usuario identificado viendo su listado pulsa sobre uno de los links. En esta página envía un comentario. Termina cuando lo ve.

```
- El cliente intenta acceder a la página principal de uno de los servicios de streaming:
     * (Petición a MiStreaming)
     * GET /Youtube HTTP/1.1
     * Cookie: "username":"...", "Expiration-Date":"..."

- El servidor le responde:
     * HTTP 200 OK
     * [página principal de Youtube en MiStreaming]

- El cliente, para completar la página tiene que hacer una petición para la imagen de 1px.
     * GET /981 HTTP/1.1
     * Host: tracking.com

- El servidor "tracking.com" le responde:
     * HTTP 200 OK
     * [imagen 1px]

- El cliente también necesita la imagen de Youtube:
     * GET /213 HTTP/1.1
     * Host: youtube.com

- El servidor "youtube.com" le responde:
     * HTTP 200 OK
     * [imagen youtube]

- Una vez tiene la página de Youtube completa, procede a enviar un comentario:
     (Petición a MiStreaming).  
     * POST /Youtube HTTP/1.1
     * Cookie: "username":"...", "Expiration-Date":"..."
     * content="..."

- El servidor le responde:
     * HTTP 200 OK
     * [página principal de Youtube en MiStreaming + nuevo comentario]

- Por último, para completar la página, necesita hacer una última petición a "tracking.com" con un nombre de recurso diferente y para la imagen de la empresa de streaming.
```

## XML (pregunta 5)

```xml
<?xml version="1.0"?>
<programas>
  <usuario>pepe</usuario>
  <programa>
    <nombre>La cenicienta</nombre>
    <comentarios>
      <comentario>
        <contenido>Me ha gustado mucho</contenido>
        <usuario>Jacinta</contenido>
      </comentario>
      <comentario>
        <contenido>Pichi, picha</contenido>
        <usuario>Gerardo</contenido>
      </comentario>
  </programa>
  <programa>
    <nombre>La Bella y la bestia</nombre>
    <comentarios>
      <comentario>
        <contenido>Me siento identificado... con la bestia</contenido>
        <usuario>Gumersindo</contenido>
      </comentario>
      <comentario>
        <contenido>Que bella es la bella</contenido>
        <usuario>Antonia</contenido>
       </comentario>
  </programa>
</programas>
```



