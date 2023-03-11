APUNTES GENERALES SOBRE APPIs (Aplication Programming Interface):
- Interfaz publica de métodos y funciones que puede usar el usuario.
- Si es una APPI HTTP --> hay que especificar los recursos, los métodos aplicados a los recursos y por último, una pequeña descripción de la acción aplicada al recurso mediante el método. 

EJERCICIO LISTA DE LA COMPRA:
- Se trata de ejemplificar una APPI HTTP intentado hacer una lista de la compra. Esta lista esta implementada de tal forma que tenemos el item que deseamos comprar por un lado, y por otro la cantidad del mismo. Puede haber items con cantidad que sea igual a 0 para actualizar el valor en futuras compras, ya que se entiende que son productos recurrentes. 

- Las funcionalidades de esta APPI son: consultar la lista y añadir, modificar o borrar un item.

| Recurso | Método | Descripción |
| -- | -- | -- |
| / | GET | Devuelve un HTML con todos los items y la cantidad correspondiente de cada uno. |
| /{item } | PUT | Añade o actualiza el {item} a la lista de la compra. El correspondiente valor del item se incluiría en el cuerpo. |
| /{item} | DELETE | Borra el {item} de la lista. |

REST:
- Marca una serie de pautas de estilos sobre como definir la interfaz de nuestra APPI HTTP.
- Cuando se defina una interfaz REST (orientada en recursos) lo primero que hay que pensar es: ¿Qué recursos tengo? y ¿Como cambian de estado estos recursos (métodos)?
- Para definir la interfaz, vamos a tener que definir estos cuatro elementos: recurso, url (se construyen con recursos), métodos (aplicados sobre recursos) y representaciones (de recursos).
- Cada recurso tiene una URL.
<p align=center><a href='https://postimg.cc/m1ZFv3kZ' target='_blank'><img src='https://i.postimg.cc/zvKSR01h/Captura-de-pantalla-2023-03-11-a-las-20-50-34.png' border='0' alt='Captura-de-pantalla-2023-03-11-a-las-20-50-34'/></a></p>
- Las representaciones de un recurso (el estado del recursos es el mismo) se gestionan con la cabecera "Accept: text/x-vcard" usando, en este caso, "x-vcard" para visualizar el mensaje (si el servidor esta capacitado para enviarlo en ese formato). Es muy común usar en la misma APPI al menos dos tipos de formatos, uno para "humanos" usando HTML y otro para "máquinas" usando otro tipo de lenguaje como XML o JSON.  
- Las peticiones dependen únicamente de las propias peticiones, el servidor no obtiene ningún tipo de información externa, ya sea peticiones pasadas u otra cosa.

EJERCICIO LISTA EN LA NEVERA:
- El objetivo de la práctica es implementar la interfaz de una APPI siguiendo el modelo **REST**, donde se pretende elaborar una lista de los items que almacena en la nevera. Esta lista será interactiva para el usuario y tendrá estas funcionalidades: consultar la lista y añadir, modificar o borrar un item. Puede haber items con cantidad que sea igual a 0 para actualizar el valor en futuras compras, ya que se entiende que son productos frecuentes en tu compra. 

| Recurso | Método | Descripción |
| -- | -- | -- |
| / | GET | Devuelve un HTML con todos los items y la cantidad correspondiente de cada uno. |
| /{item} | GET | Devuelve la cantidad de ese "item" en concreto. |
| /{item } | PUT | Añade o actualiza el "item" a la lista de la compra. El correspondiente valor del item se incluiría en el cuerpo. |
| /{item} | DELETE | Borra el "item" de la lista. |


Observamos que, siguiendo el modelo REST, usamos el método GET para consultar el estado de un recurso (en este caso la cantidad). Por otra parte, a la hora de usar POST, lo usamos 



