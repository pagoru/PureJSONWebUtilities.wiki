# Tag
Un **tag** de **htcon** es el equivalente directo a las _marcas de html_. Estos tags solo pueden contener dentro el **tag**, los **attributes** y el **content**, siendo solo obligatorio el **tag**. 

Las sentencias **attributes** y **content** son opcionales dentro de un **tag** .
```JSON
...
{
   "tag" : "a",
   "content" : "Hola mundo!",
   "attributes" :
   {
      "color" : "#FFFFFF"
   }
}
...
```

## Tag
La sentencia **tag** es obligatoria para definir el nombre del conjunto de información. Se recomienda el uso de nombres reconocidos en _html_ para que la web pueda ser reconocida por el máximo de navegadores posible.

Nombres de tags reconocidos por html:
```HTML
a, b, i, div, head, body...
```

Nombres de tags no reconocidos por html:
```HTML
arriba, almendra, teclado, esquina, publicidad...
```


## Attributes (Atributos)
Las sentencias **attributes** solo pueden contener información de texto o un valor númerico. En caso de introducir un valor númerico, el parser siempre añadirá **px** al final para identificar que nos estamos refiriendo a pixeles.

En caso de querer especificar una unidad por defecto a los valores númericos, añadiremos la sentencia **default-unit** entre nuestros atributos.
```JSON
...
{
   "tag" : "a",
   "attributes" : {
      "default-unit" : "%",
      "href" : "https://example.com",
      "height" : 8
   },
   "content" : "Hola mundo!"
}
...
```
```HTML
<a href="https://example.com" height="8%">Hola mundo!</a>
```
El atributo **style** puede contener más atributos dentro que solo podrán contener texto o un valor númerico.
```JSON
...
{
   "tag" : "a",
   "attributes" : {
      "href" : "https://example.com",
      "style" : {
         "margin" : 8,
         "color" : "#FFF000"
      }
   },
   "content" : "Hola mundo!"
}
...
```
```HTML
<a href="https://example.com" style="margin: 8px; color: #FFF000">Hola mundo!</a>
```


## Attributes
### Default type
### Style type
## Content
### Emtpy content
You can declare an empty tag if you don't declare the statement _content_.
```JSON
...
{
   "tag": "br"
}
...
```
You can also declare the statement _content_ with a **null**.
```JSON
...
{
   "tag": "br",
   "content" : null
}
...
```
That's the html result in both cases.
```HTML
<br/>
```
***
You can also declare an empty tag with some attributes.
```JSON
...
{
   "tag": "iframe",
   "attributes" : {
      "src" : "https://example.com"
   }
}
...
```
And this the result.
```HTML
<iframe src="http://example.com"/>
```
### Text content
### Tag content