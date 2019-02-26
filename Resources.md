# Resources
> *Disclaimer* This section and its children is a compendium of resources for the developers, so they can refer to them whenever a problem arises. Therefore it will be written in our native language, Spanish.

## LDFlex
LDFlex nos permite hacer consultas sobre un POD para extraer datos de forma sencilla.

Por ejemplo, para sacar el nombre y los amigos de Don Secundino:

``` javascript
const user = "https://podes1b.solid.community/profile/card#me"
console.log(await solid.data[user].name) //Nombre
console.log(await solid.data[user].friends) //Amigos
```
Podemos probar expresiones LDFlex aquí: [Extraer nombre de un POD](https://solid.github.io/ldflex-playground/#%5B'https%3A%2F%2Fpodes1b.solid.community%2Fprofile%2Fcard%23me'%5D.name)

Repositorio de LDFlex: https://github.com/solid/query-ldflex

Lista de consultas posibles: [Aquí](https://github.com/solid/query-ldflex/blob/master/src/context.json)

## JQuery
JQuery será lo más cómodo que podamos usar para manejar el árbol DOM sin complicarnos la vida con motores de plantillas.

El mejor sitio al que recurrir es la [API de Jquery](https://api.jquery.com/)

## Linked Data Notifications
Para poder utilizar las notificaciones hemos buscado la informacion relativa a este campo en la especificación de SOLID,
esta nos redirige a la especificación de W3C: [Linked Data Notifications](https://www.w3.org/TR/ldn/)
En la página encontraremos además algunos ejemplos que nos podrán ser útiles en el futuro.
