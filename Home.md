# Cabina de votación 
Nuestro trabajo consistirá en realizar el apartado de cabina de votación que consiste en permitir mediante el uso de un conjunto de métodos la posibilidad de que los usuarios puedan votar anónimamente teniendo en cuenta las restricciones posibles que puedan existir.

## Tecnologías usadas
**Subsistema**: Cabina de votación <br/>
**Lenguaje/Herramienta**: Javascript con Node.js <br/>
**Sistema de gestión de bibliotecas**: npm <br/>
**Bibliotecas**: <br/>
   restify: 6.3.4 <br/>
   rest: 2.0.0 <br/>
   lodash: 4.17.4 <br/>
   async: 2.6.0 <br/>
**Necesita Base de datos**: No <br/>

## Puntos de acceso al exterior
Se ofrecerán los siguientes puntos al exterior:
* Acceso a encuesta: El usuario debe estar registrado. Se comprobará que el usuario no ha realizado una votación sobre esta encuesta y se mostrarán las preguntas que compone la encuesta así como las posibles respuestas de las preguntas de la encuesta.
* Votación de encuesta: El usuario debe estar registrado. Se comprobará, al aportar el id de la encuesta a votar, si el usuario puede realizar el voto a la encuesta. En el caso de que tenga acceso, se encriptará la votación y se confirmará el envío del voto.

## Puntos de acceso usados por este módulo
Se usarán las siguentes funcionalidades de otros módulos del proyecto:
* Autentificación: Se comprobará que el usuario está registrado y se comprobarán sus permisos y anteriores votos, para comprobar si ha votado varias veces.
* Guardado de votos: Se debe tener acceso al guardado de votos, al necesitar persistir esta información para mostrar los resultados.
* Obtencion de encuestas: Se necesitará obtener datos sobre la encuesta según el id aportado. Se necesitarán las preguntas, posibles respuestas, votantes posibles, nombre y descipción de la encuesta.