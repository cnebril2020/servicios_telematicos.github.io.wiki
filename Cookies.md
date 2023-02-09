Estructura del query string (qs):
* ?nombre = valor & nombre2 = valor2 --> "?" es un separador

si el navegador envia una cookie es porque el servidor previamente le ha mandando una cookie. Las cookies son creadas en el servidor.
El navegador envia cookies al servidor con la misma url que previamente le ha mandado una cookie.

el navegador del profesor habia intercambiado cookies en el mismo puerto pero con otra apliación, por eso dispone en almacenamiento de varias cookies. 
Si una cookie expira, no se debe enviar (lo que dice la norma), pero borrarla es opcional. Hay 2 opciones para establecer una fecha limite en las cookies: 
1. poner una fecha
2. no poner nada: en este caso se especifica en "Expires/Max-Age": "Session" --> que significa que no expira.
--> recordar que, cuando una cookie vence su fecha, lo único obligatorio es que no se manden al servidor.

Set-Cookie: de servidor a navegador y el navegador, casi siempre, tiene que obedecer. Es mas cuando se usa AdBlock o algo parecido si le indica al navegador que no siempre le haga caso al servidor.

Si el servidor envia una cookie "nombre=" (valor nulo) la norma dice que el navegador debe eliminar la cookie, aunque no siempre es así y hay que estar preparado desde el lado del servidor.

la cookie la recibes por un canal cifrado, ahora se almacenó y se envia en claro al poner la url "http://xxxxxx.com" y yo quería que se mantuviese cifrada. Esto se puede solucionar añadiendo el campo: "Secure" --> significa, no me envies la cookie, excepto si el canal esta cifrado.

existen limites para las cookies --> 30 o 50 cookies del mismo dominio y como mucho ocupan 4KBytes (cada una). Se evitar problemas de seguridad de estabilidad de servicio.


------------> fingerprinting: táctica del servidor para reconocerte cuando no quieres serlo


