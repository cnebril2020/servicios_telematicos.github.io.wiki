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

----------------------------------
## Analogía agencia de viajes
El servidor tiene que identificar de alguna manera al cliente, hagamos la analogía en la vida real:

Vamos a imaginar que nos encontramos en una agencia de viajes y tenemos que atender a un hipotético cliente que requiere de nuestros servicios. El cliente nos consulta sobre un destino y nosotros le ofrecemos información pero...¿Que pasa si no se decide en la primera consulta? El objetivo de la agencia es recordar al cliente para relacionarlo con su antiguo destino pero...¿Cómo lo hacemos? Nos imaginamos que, de forma análoga con el servidor, el agente no dispone de ningún tipo de memoria pero sí de una "base de datos": un bloc de notas. De forma general nos encontramos con dos tipos de soluciones:

1. El servidor no necesita información del cliente.

2. El servidor necesita información del cliente.

### Solución tipo 1 --> no client info
La solución mas simple que podemos pensar es, por ejemplo, escribir en una hoja de papel el destino deseado y entregárselo al cliente. Este se llevaría el papel a su casa y, en caso de volver, simplemente le entregaría el papel al agente para seguir gestionando el viaje. En esta solución el agente no tiene que apuntar información de ningún tipo, ya que el cliente le facilita el trabajo.

### Solución tipo 2 --> client info
Si no queremos utilizar el recurso anterior, necesariamente dependemos de algún tipo de información sobre el cliente para poder distinguirlo en un futuro con próximos usuarios. Aquí entra en juego el bloc de notas, aunque hay varias opciones sobre lo que apuntar:

1. Identificador de cada usuario. Le hacemos una pregunta personal al usuario para distinguirle del resto, por ejemplo: el nombre. 

2. Pequeña descripción del cliente. Escribimos en el bloc de notas los rasgos físicos mas característicos de la persona que requiere asesoramiento.

En este tipo de solución necesitamos una base de datos donde relacionaremos el identificador, ya sea el nombre o la descripción, con su destino.



## Inconvenientes sobre las soluciones
En la solución tipo 1 nos viene a la cabeza un problema básico: el cliente no trae el papel de los presupuestos o la información contenida está modificada, pudiendo causar problemas de privacidad (puede saber si otro usuario esta interesado en ese destino).

Por otra parte, en las tipo 2, nos encontramos un problema de precisión ya que la descripción del cliente puede confundirse con otra e incluso, que esta sea la intención del consumidor. En el caso que le preguntemos por su nombre, por ejemplo, la cuestión está en saber si el usuario nos miente o no. Realmente que nos mienta o no con su nombre no es tan relevante, lo importante es que siempre se identifique con el mismo.


## Server - navegador
Volviendo al tema que nos concierne, la aplicación web, es muy parecido a la analogía propuesta. En la solución tipo 1, el navegador enviará un GET con el destino donde quiere viajar y el servidor, a la hora de responderle con un HTML con el presupuesto, le enviará un Set-Cookie: "destination=Hawaii" (cookie de almacenamiento). En caso de que el cliente vuelva a consultar la ficticia página web, el cliente le enviará la cookie almacenada al servidor, dando pie a este para mostrarle el destino deseado. Esta cookie equivale al papel entregado en la situación propuesta anteriormente, donde lo importante es el destino.



En caso de usar un identificador personal (en el ejemplo anterior: el nombre), cuando el servidor le envía el HTML con el importe, se incluirá un Set-Cookie: "id=27383947NF" (cookie de identificación), muy parecido a la interacción anterior. Por ultimo se relaciona el destino del usuario con su identificador con la base de datos ya mencionada, es decir, aquí lo primordial es el número identificativo.

En cambio, la solución tipo 2 con la pequeña descripción, se conoce como 'fingerprinting' y consiste en agrupar una serie de características comunes a tu usuario. Estas cualidades son muy diversas e individualmente pueden no decir mucho, pero en conjunto crean un perfil muy completo sobre ti. El servidor puede distinguirte por: el usuario con que te has logeado, tu ip, tu resolución de pantalla, el sistema operativo, a qué páginas te conectas, etcétera. Una vez el servidor conoce que eres tú, contrasta los datos en su base de datos, y envía el HTML con el antiguo destino consultado.

