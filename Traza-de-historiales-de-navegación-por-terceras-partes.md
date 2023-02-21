# Traza de historiales de navegación por terceras partes

Imaginémonos que una empresa propietaria de una red social, dedicada compartir contenido audiovisual creados por la propia comunidad, quiere saber cuantos espectadores **únicos** tienen sus vídeos al día. Esta empresa sabe que a mayor afluencia de gente consumiendo sus vídeos, mayor interés tendrán las marcas anunciantes que les financian gran parte de sus proyectos. 

Las empresas que quieren publicitarse en esta red social quieren saber con **certeza** cuantos usuarios únicos se conectan en la página, por lo que no pueden fiarse de los datos obtenidos en esta plataforma audiovisual...¿Cual sería un método fiable para las empresas anunciantes?

## Trazado de UNA página

Para controlar la afluencia de gente en una página concreta desde una tercera parte, en este caso las empresas interesadas en vender un producto, es relativamente sencillo. Como usuario, cuando te conectas a una página, se realiza un GET al servidor pertinente el cual te despliega en pantalla un HTML con recursos cargables automáticamente. Estos recursos pueden estar destinados a un server de tracking, el cual sirve como intermediario entre tú y la página que te conectas, para poder tener un control sobre la cantidad de personas que se conectan en una página concreta. Este servidor te enviará el recurso y un Set-Cookie: "Id=X", por ejemplo, y así logrará distinguirte de otros usuarios en futuras ocasiones.

Esto es posible ya que existe una colaboración previa por la empresa propietaria de la red social con las empresas publicitarias, debido a que les permiten que los usuarios se redireccionen a su server de **trazado**. 


## Trazado en VARIAS páginas

Para que una empresa trace tu historial de búsquedas en general basta con aplicar la mecánica previa, aunque con una serie de modificaciones. En este caso, se haría una especificación según el recurso que quieres obtener y según la página que estas consultando, por ejemplo: GET /S1-image1.png (el usuario se ha conectado a la página S1 pidiendo el recurso "image1.png"). De este modo el "tracking server" implementaría una base de datos con, por ejemplo:

1. Un identificador único asignado al usuario a través de un Set-Cookie.
2. Todos las páginas web a las que te has conectado.
3. Recursos obtenidos.
4. Fecha de las conexiones.
5. ...

Es importante destacar que el servidor que lleva a cabo estos perfiles de navegación tiene que ponerse de acuerdo con cada una de las páginas a las cuales quiere hacer el trazado, esencialmente, para saber a qué páginas accede y cómo identifica sus recursos. 

Actualmente existen bastantes servidores de este tipo que se dedican a recopilar información de numerosas páginas web simultáneamente y que, además, comparten información entre ellos generando perfiles mas completos.

## Anonimato

Hasta ahora lo que hemos visto son historiales de navegación relacionadas con una cookie en el navegador completamente anónima, pero...¿Cómo conseguimos relacionar la información con una identidad personal?

Realmente si nos registráramos en un servidor de tracking ya estaría respondida la pregunta ya que, cuando le envíes tu cookie identificativa la vinculará con tus datos personales que le acabas de proporcionar y listo. Esta opción no es muy realista ya que nadie se registra en este tipo de sitios, en cambio, si nos registramos en una página que nos interesa y comparte datos con estos "trackers" el resultado sería el mismo. El procedimiento exacto sería el siguiente:

1. Envías una petición creándote la cuenta: GET /?user=carlosnj&pass=hola1234&mail=carlosnebril@gmail.com
2. La página en cuestión te responde con un HTML con un recurso a obtener en el servidor "tracker": HTML (T.com/**Identificador_Unico**.png)
3. Recordemos que el servidor que traza la información tiene una base de datos con los siguiente campos: id del usuario, página solicitada y nombre del recurso. En este caso como el nombre del recurso el único, lo relaciona con su ID.
4. La página y el servidor intercambian información y este, como último paso, vincula los datos personales con su ID creando un perfil ligado a una persona.






