# Vide.os

- Funcionalidad disponible para cada visitante
- 10 Videos (visitante, título, enlace de Youtube) con mas votos del momento.
- clase Voto con foreign key = Video y con otra foreign.key=user
- clase User(username=)

## Diseño REST y urls.py (1p)

__REST__

| Recurso   | Método | Descripción                                     | Datos                                       |
|-----------|--------|-------------------------------------------------|---------------------------------------------|
| /         | GET    | Página principal con los 10 videos mas votados. | (otra opción: /?format=xml)                 |
| /         | POST   | Formulario para "publicar" un nuevo video.      | url="...(enlace Youtube)..."&username="..." |
| /{vídeo}  | GET    | Página de cada vídeo.                           |                                             |
| /{vídeo}  | POST   | Formulario para votar un vídeo.                 | username="..."                              |
| /main.xml | GET    | Documento XML.                                  |                                             |
| /main.css | GET    | Documento CSS.                                  |                                             |

__urls.py__

```
from django import path
from . import views

urlpatterns = [
     path('', views.homepage, name='homepage')
     path('/main.css', views.display_css, name='css')
     path('/main.xml', views.display_xml, name='xml')
     path('<str:video>', views.display_video, name='video')
]
```

## models.py

```
class Video(models.Model):
     title = models.CharField(max_length=64)
     url = models.URLField()
     username = models.ForeignKey('User')

class Vote(models.Model):
     video = models.ForeignKey('Video')
     username = models.ForeignKey('User')
     date = models.DateTimeField()

class User(models.Model):
     id = models.CharField(max_length=64)
     username = models.CharField(max_length=64)
```

## Cookies 

La gestión de nombres mediante cookies, en efecto, si que se podría hacer, aunque no se solucionaria el problema que conlleva que dos o mas usuarios tengan el mismo nombre, en cuyo caso, solo podrá votar el primero de ellos. En ese caso se podía usar una cookie de sesión para poder identificar a cada persona, aunque no es el caso que nos preguntan. Para simplemente guardan el nombre de usuario en la cookie habría que enviar un "Set-Cookie" parecido a esto:

- Set-Cookie: "Username":XXXXX, "Expiration-Date": "...(fecha X)..."

Se le asigna una "Expiration-Date" a la cookie para que se guarde en almacenamiento estable y no preocuparnos por si el usuario cierra el navegador. Al guardar de esta forma el nombre de usuario, significa que puedes cambiar tu nombre modificando las cookies en tu navegador.

## Interacciones HTTP

- Escenario de partida: página principal y el cliente envía el formulario con la url de un vídeo, sin nombre de usuario, es decir, lo envío antes.

```
- Cliente envía el formulario:
     * POST /213 HTTP/1.1
     * Cookie: "Id": "xb4RxVJYMYmHKJT", "Username":"XXXXX", "Expiration-Date": "11-07-2024"
     * url="..."

- Vide.os le responde:
     * HTTP 200 OK
     * [página principal + vídeo de usuario]

- El cliente necesita cargar los recursos de la página, por lo tanto hace 2 peticiones:
     * (Petición a Trazad.or)
     * GET /1px_image.png HTTP/1.1

     * (Petición a Vide.os)
     * GET /main.css HTTP/1.1
     * Cookie: "Id": "xb4RxVJYMYmHKJT", "Username":"XXXXX", "Expiration-Date": "11-07-2024"

- Trazador le responde:
     * HTTP 200 OK
     * [imagen de 1px]

- Vide.os le responde:
     * HTTP 200 OK
     * [main.css]

- El cliente pulsa en el video:
     * (Petición a Vide.os)
     * GET /main.css HTTP/1.1
     * Cookie: "Id": "xb4RxVJYMYmHKJT", "Username":"XXXXX", "Expiration-Date": "11-07-2024"

- Vide.os le responde:
     * HTTP 200 OK
     * [vídeo]

- Se realiza la mismas peticiones previas para cargar la página entera (main.css y la imagen de 1px z Trazad.or):
     * (Petición a Trazad.or)
     * GET /243.png HTTP/1.1 (imagen distinta -> enunciado)

     * (Petición a Vide.os)
     * GET /main.css HTTP/1.1
     * Cookie: "Id": "xb4RxVJYMYmHKJT", "Username":"XXXXX", "Expiration-Date": "11-07-2024"
```

## Trazad.or

El servidor "Trazad.or" , que previamente ha llegado un acuerdo con "Vide.os", aloja imágenes distintas en todas las páginas de "Vide.os" esto le permite saber cada vez que alguien visita cualquier página de este servicio web. Para explicarlo mejor vamos a describirlo con las interacciones HTTP, centrándonos solo en el servidor "Trazad.or".

- Escenario: el cliente se encuentra en la página principal y le gustaría acceder a la página del primer vídeo mas votado de Vide.os.

```
- El cliente le da click al enlace del vídeo:
     * GET /543 HTTP/1.1
     * Cookie: "Id": "xb4RxVJYMYmHKJT", "Username":" ", "Expiration-Date": "11-07-2024"

- Respuesta de Vide.os:
     * HTTP 200 OK
     * [página del recurso /543]

- Para completar la página, el cliente necesita cargar la imagen de "Trazad.or" 
     * (Petición a Trazad.or)
     * GET /1px_image.png HTTP/1.1

- "Trazad.or" le responde con la imagen, donde aprovecha para contabilizar su visita, aunque desconozca su identidad. En este punto el servidor "tracker" puede aprovechar para enviar una cookie al cliente para identificarlo en futuras ocasiones:
     * HTTP 200 OK
     * Set-Cookie: "Id": "3zJVhVnw4HFBTPN", "Expiration-Date": "11-02-2025"
     * [imagen de 1px]

```






