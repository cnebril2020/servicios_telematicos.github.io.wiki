## Explora tus cookies (2)

En este ejercicio nos piden comparar el procedimiento de dos servidores distintos y detectar sus diferencias basándonos en sus comportamientos, cookies y el código fuente de cada uno. Los servidores tratan que recuerdes lo que has escrito previamente en el formulario.

Una vez iniciamos los dos servidores y nos conectamos podemos ver que, a primera vista, las páginas HTML enviadas por el servidor son las mismas. Estas contienen un formulario y varios campos que se rellenarán dependiendo de nuestra respuesta, probablemente, a través de las cookies. EL ejercicio nos indica que, para guiarnos mejor en nuestra explicación, utilicemos "Página 1" como nuestra primera interacción con el servidor, "Página 2" con la segunda interacción y "Página 3" como la ultima de estas .

## Diferencias

### Comportamiento

## Servidor 8

En la primera conexión, sin necesidad de escribir nada, ya nos envían una cookie de identificación. Cuando escribimos, en este caso, "Primero" nos envían una segunda cookie --> "content=primero", definida con el query string en la petición ```GET /?content=primero```. Por esta razón en este punto, es decir la "Página 1", no puede desplegar ninguna información de la cookie "content" ya que la acaba de enviar. En cambio el servidor relaciona la qs<sup>1</sup> ("primero") con la cookie "id", la almacena en una base de datos, y posteriormente te envía la página HTML con la información de tu última consulta. 

<a href='https://postimages.org/' target='_blank'><img src='https://i.postimg.cc/0jyv5RX7/image.png' border='0' alt='image' align="center" width="500" 
     height="auto" ></a> 


