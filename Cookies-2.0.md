Stack overflow --> use it (ask and answer)

GET /? qs (where the cookie is)
POST --> the cookie is in the body

## Correción ejercicio

necesario expiration-date --> necesario setear alguno para que se guarde en el disco duro y no en memoria y dure mucho

el navegador guarda, de donde viene la cookie, y el propio valor de la cookie. Esto se almacena en el amacenamiento de las herramientas del desarrollador.

el servidor, lo primero que hace, es mirar si le han enviado alguna cookie, y si es asi le envia el formulario y el destino anterior del cliente.

en el caso del identificador, el servidor genera un número único para cada cliente y se lo envía al cliente. Para saber el destino del usuario, cuando le llegue la cookie al servidor, comparará en su base de datos y le enviará el destino.

Cuando el servidor no quiere que modifiques los cambios desde el navegador, le tenemos que enviar cookies con contenido no sensible. Ejemplo saldo cuenta bancaria, si te lo envian como coookie, tu lo cambias y eres rico. En el caso de la agencia de viajes nos gustaría la solucion mas óptima que es, prescindir de la base de datos y enviar el viaje directamente en la cookie (nos da igual que el cliente nos modifique).

La base de datos es información y suele ser preciada, puedes explotar esta misma (ofertar viajes, ...). La base de datos te hace mas facil ofrecer servicio a un cliente en varios navegadores.

Si en las cookies identificativas les asignamos numeros secuenciales --> es muy fácil conocer la información de otro usuario (cambias tu id por 1 mas y ya) o incluso saber un identificador (si te acabas de conectar y te han dado el id=15 me conecto por primera vez y, como me ha dado el id=20 se que el id esta entre estos 2)

- Apuntar lo de las probabilidades.

id --> numero suficientemente grande en relación a los usuarios y calculados de forma no determinista, es decir, aleatoriamente. Los ordenadores usan arquitectura determinista,es decir, no aleatorio (necesitamos fuente de aletoriedad --> fecha por ejemplo o pantalla de lava gigante para generar entropía).

Para logearnos en google usamos varias cookies de identificación, tal y como hemos visto en el ejemplo de la agencia.

Navegación privada --> usa una jarra de cookies diferente a la sesión normal por lo tanto es como si fuese un navegador nuevo.

EL servidor no discrimina entre sesiones --> da servicio mientras tengas la cookie de identificación, esto es lo mas importante, puedes hacer todo lo que un usario logeado. Es por esto que en algunos sitios para cambiar la contraseña te pide la antigua, por si te roban la cuenta que al menos no te echen de estas. Por eso en los bancos te piden contraseñas para todo, porque no se fia que no te hayan robado las cookies. Esto se llama transplante de cookies --> probar.

Ejercicio: como el servidor discrimina entre los usuarios, es decir, como sabe si te han copiado la cookie.

Para deslogear podemos pensar que, siemplemente hay que enviar una cookie de autentificación vacía para anular la sesión, pero esto no hay que hacerlo. Para hcer log-out no hace falta anular la cookie, lo importante es sacarlo de las de la tabla de sesiones activas.

Ejercicio para el proximo día. Parecido al del anterior día pero con un servidor que nos dan. Mirar interacciones de Red y un poco de código fuente.

