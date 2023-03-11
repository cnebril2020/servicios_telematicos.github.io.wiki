EJERCICIO LISTA EN LA NEVERA:
- El objetivo de la práctica es implementar la interfaz de una APPI siguiendo el modelo **REST**, donde se pretende elaborar una lista de los items que almacena en la nevera. Esta lista será interactiva para el usuario y tendrá estas funcionalidades: consultar la lista y añadir, modificar o borrar un item. Puede haber items con cantidad que sea igual a 0 para actualizar el valor en futuras compras, ya que se entiende que son productos frecuentes en tu compra. 

| Recurso | Método | Descripción |
| -- | -- | -- |
| / | GET | Devuelve una lista HTML con todos los items ("uva", "cereza", ...) hipervinculados al recurso correspondiente ("/uva", "/cereza", ...). |
| /{item} | GET | Devuelve la cantidad de ese "item" en concreto. |
| /{item} | POST | Crea o actualiza el "item" a la lista de la nevera, según si existe el recurso en la lista. El formato de esta petición sería algo así: "item=xx&cantidad=yy". Otra función sería eliminar un objeto de la lista haciendo una petición parecida a esto: "POST /{item}?delete=True" |

Observamos que, siguiendo el modelo REST, usamos el método "GET" para consultar el estado de un recurso (en este caso la cantidad). Para simplificar, hemos implementado que se pueda consultar la lista con un "GET /" aunque podríamos englobar todos los "items" en una colección llamada "lista_nevera", accediendo a ellos tal que así: "GET /lista_nevera/{item}".

Si queremos una interacción cliente-servidor usando únicamente HTML no se puede hacer uso de métodos como "PUT" o "DELETE" (usan JavaScript), por esta razón, hemos optado por sustituirlos por "POST" en este ejercicio. Si usamos "POST" en una petición con **query string**, por ejemplo "item=uva&cantidad=3", el servidor responderá con un mensaje en el que puede elegir el nombre del recurso: "HTTP 200 OK <a href=/454>uva</a>". 

El hecho de usar "POST" para poder expresar la página con HTML íntegramente, me permite enviar un formulario en el que pueda cambiar la cantidad de un recurso concreto (en la url del mismo). Por ejemplo: si hago la petición "GET /uva", el servidor me envía la página donde tengo almacenada la cantidad de uvas que tengo y un formulario donde, sí lo relleno con un 5, se enviará un "POST /uva?cantidad=5" actualizando el número en el servidor. Se puede aplicar la misma dinámica con otro formulario permitiendo eliminar el recurso deseado, simulando un "DELETE".


