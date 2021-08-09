## 1. Integrantes
* Oldani Joaquin
* Pautasso Nicolas
* Jacobsen Agustin

## 2. Idea
Con nuestro grupo vamos a llevar adelante la idea de una pagina web para la organización de eventos sociales, salidas de amigos, etc.
La propuesta inicial se basa en que un usuario pueda crear o colaborar en un evento, pudiendo intervenir en los siguientes aspectos : 
* Lista de invitados.
* Tareas a realizar -> Con posibilidad de asignar invitados como responsables de manera directa o aleatoria.
* Ubicación.
* Division de gastos.
* Titulo del evento y descripción del mismo.
* Compartir en redes sociales.

## Evaluación de TPs de 2020
## 1. **MyLittlePixel**

### Aspecto positivos 👍🏻
* Utilizaron Docker. Esta muy bueno que hayan implementado esta tecnologia por las ventajas que nos da a la hora de escalar rapidamente en instancias nuestro sitio.
* El estilo de la pagina esta muy interesante.

### Negativo 👎🏻 
* Esta desordenado el repo, no parece tener implementado algun patron de arquitectura de software conocido. Esto hace que un 3ro no pueda colaborar facilmente con el repo por no comprender como esta organizado.
* El diseño no es responsive. Solo soporta modo desktop.
* 7.5 segundos demora la request AJAX que trae el lienzo. Se entiende que puede ser generada por estar deployada en Heroku, pero el payload de la response pesa 140KB y para un dispositivo mobile es mucho.
* El modelado no parece correcto. Se utilizo un Array para el color pudiendo utilizar simplemente un string con el codigo hexadecimal.
* La api parece estar abierta al publico por lo que puede sufrir un ataque DDOS facilmente. 
* No parecen haberse usado PRs, todos los commits estan en el branch master.
* La sintaxis usada en JS es bastante antigua. No hay presencia de arrow functions, se utilizan var, no se utilizan features de ES6, etc.
* No se utiliza la api async/await.
* Hay gran cantidad de files vacios. 

## 2. **MyLittlePixel**

### Aspecto positivos 👍🏻
* Utilizaron Docker. Esta muy bueno que hayan implementado esta tecnologia por las ventajas que nos da a la hora de escalar rapidamente en instancias nuestro sitio.
* El estilo de la pagina es prolijo.
* El diseño es responsive.
* La performance del sitio es buena, segun Core Web Vitals.

### Negativo 👎🏻 
* Es medio complicado el nombre. Se nos dificulto recordarlo y pronunciarlo. 
* Algunos assets no cargan.
* No parecen haberse usado PRs, todos los commits estan en el branch master.
* Hay gran cantidad de files vacios. 

### Ranking





