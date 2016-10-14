# Primeros pasos con Pure _JavaScript Object Notation_ Web Utilities
## Importando la libreria
Para importar la libreria **PureJSONWebUtilities** en javascript necesitaremos copiar el archivo [parser.js](https://github.com/pagoru/PureJSONWebUtilities/blob/master/project/parser.js) a nuestro directorio del proyecto.

Una vez copiado en nuestro directorio del proyecto, cuando queramos usar nuestra libreria tendremos que importarla.
```JS
const parser = require('parser.js');
```
Una vez importada la libreria, ya podemos empezar a usar sus funciones.

## Parseando html
La función _.html_ nos permitirá parsear código **htcon** (en formato de objeto JSON) a html.
```JSON
{
   "content" : [ 
      { 
         "tag" : "a" 
      } 
   ] 
}
```
Importaremos nuestro archivo **hton** en javascript.
```JS
//Importamos nuestra libreria
const parser = require('parser.js');
//Importamos la libreria fs de node.js
const fs = require('fs');

//Leeremos el archivo hton en formato JSON anterior
var file = fs.readFileSync('file.hton')
//Parseamos el archivo en formato JSON con el objeto de javascript JSON y el metodo parse
var json = JSON.parse(file);
//Parseamos con el metodo html a texto plano
var html = parser.html(json);

console.log(html);
```
Este será el resultado en html.
```HTML
</a>
```

## Parseando css
La función _.css_ nos permitirá parsear código **osn** (en formato de objeto JSON) a css.
```JSON
{
   "content" : 
   [
      { 
         "tag" : "a", 
         "attributes" : 
         { 
            "color" : "#ccc" 
         } 
      } 
   ] 
}
```
Importaremos nuestro archivo **osn** en javascript.
```JS
//Importamos nuestra libreria
const parser = require('parser.js');
//Importamos la libreria fs de node.js
const fs = require('fs');

//Leeremos el archivo osn en formato JSON anterior
var file = fs.readFileSync('file.osn')
//Parseamos el archivo en formato JSON con el objeto de javascript JSON y el metodo parse
var json = JSON.parse(file);
//Parseamos con el metodo css a texto plano
var css = parser.css(json);

console.log(css);
```
Este será el resultado en css.
```CSS
a {
   color : #ccc;
}
```