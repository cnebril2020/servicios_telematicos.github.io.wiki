## Escenario del ejercicio

El escenario que nos ocupa se trata de una página HTML con un contador simple que, cada vez que recargas la página, se le resta 1 a un número de 0 a 5, reiniciándose cada vez que llegas a 0. El contador mas simple, visto en clase, se trataba de un servidor donde se almacenaba la cifra actual y cada vez que le hacían una petición, sin importar quien fuese, se le enviaba la cifra correspondiente en ese momento. Para mejorar esta aplicación, nos gustaría que el servidor fuese capaz de distinguir entre navegadores, pero...¿Cómo se hace? Las soluciones implican cookies, pero implementadas de forma diferente:

1. Cookies de almacenamiento. En este caso, el servidor enviaría un Set-Cookie como "contador=5" y el navegador se la devolverá cada vez que haga una nueva petición. El servidor, una vez le llegue el valor de la cookie: "5", le responderá con otro Set-Cookie "contador=4" con el cuál el cliente sustituirá la cookie previamente guardada. 

Aunque esto es una solución funcional, pocas aplicaciones hoy en día permiten que se almacenen las cookies desde el lado del navegador, pudiendo modificar estas cuando el cliente le parezca conveniente. El uso de este tipo de cookies pueden ser una seria amenaza para la seguridad de la propia página web, aunque en este caso no sea tan relevante ya que solo cambias el número del contador. 


2. Cookies de identificación. Se le asocia una cookie de sesión/identificación a cada cliente y se vincula con su número correspondiente del contador. Como el cliente ya es distinguible entre otros usuarios, simplemente se le baja el contador en la base de datos y cada vez que le hagan peticiones desde ese identificador, se le envía un número menos. Si se conectara otra persona en el proceso, se le asignarioa una cookie de sesión diferente y empezaría su propia cuenta desde 5. En conclusión cada navegador tiene su estado y yo, cada uno de ellos, los almaceno en una base de datos para poder dar servicio simultáneo a varios navegadores/clientes.

## Contador simple con rearranques

En el escenario que vamos a tratar ahora, se propone mantener la misma estructura que el ejercicio visto previamente^1 (con cookies de sesión) pero con una dificultad añadida...¿Qué pasa si el servidor se cae mientras está dando servicio a algún cliente? El cliente espera que el comportamiento de la página , en este caso el contador, prosiga la cuenta por donde lo dejo la última vez. Para que esto se cumpla, el servidor debe guardar la información del cliente en algún sitio externo ya que, la memoria de compilación es volátil (no perdura en el tiempo) y se reinicia cada vez que se para un programa. La información, guarde como se guarde, debe mantenerse en almacenamiento estable (disco duro) para que la información perdure en el tiempo. Cada vez que se inicie el servidor se verificará el disco duro en busca de información útil y, en caso de encontrarla, se enviará el contador por el número correspondiente.  

### Código de la solución

La solución en un ambiente práctica, usando Python, sería algo así:

<img>
1. Haríamos uso del módulo shelve. Permite usar diccionarios (en realidad es una estructura de datos que funciona como un diccionario) que se guardan en almacenamiento estable en el fichero especificado, en este caso, "counters".
<img>
2. En esta parte del código comprobaremos si existe una cookie "id" asignada al diccionario "counters" y, en caso de ser así, le asignaremos un número menor al número ya enviado. En caso contrario, crearemos la clave "id" con valor "5" para que el contador empiece desde cero.




1: cabe destacar que, al contador simple con rearranques, no le afectaría el caso de utilizar cookies de almacenamiento ya que, el control de los datos lo tiene el navegador en este caso, enviándole el número que corresponda en cada caso (el servidor se fía de sus datos). 

