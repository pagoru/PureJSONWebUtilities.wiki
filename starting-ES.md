## Primeros pasos con Pure _JavaScript Object Notation_ Web Utilities
### Importando la libreria
Para importar la libreria **PureJSONWebUtilities** en javascript necesitaremos copiar el archivo [parser.js](https://github.com/pagoru/PureJSONWebUtilities/blob/master/project/parser.js) a nuestro directorio del proyecto.

Una vez copiado en nuestro directorio del proyecto, cuando queramos usar nuestra libreria tendremos que importarla.
```JS
const parser = require('parser.js');
```
Una vez importada la libreria, ya podemos empezar a usar sus funciones.

### Parseando html
La función _.html_ nos permitirá parsear código **htcon** (en formato de objeto JSON) a html.
```JS
const parser = require('parser.js');

var json = JSON.parse('{ "content" : [ { "tag" : "a" } ] }');
var html = parser.html(json);
```
Este será el resultado en html.
```HTML
</a>
```

### Parseando css
La función _.css_ nos permitirá parsear código **osn** (en formato de objeto JSON) a css.
```JS
const parser = require('parser.js');

var json = JSON.parse('{ "content" : [ { "tag" : "a", "attributes" : { "color" : "#ccc" } } ] }');
var css = parser.css(json);
```
Este será el resultado en css.
```CSS
a {
   color : #ccc;
}
```