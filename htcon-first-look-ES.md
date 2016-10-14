# Primer vistazo del formato htcon
## Creando un archivo htcon
Un archivo **htcon** usa el formato JSON.
El archivo htcon solo podrá contener dos sentencias iniciales, **variables** y **content**. La sentencia **content** es obligatoria mientras que la sentencia **variables** es opcional, en función de la necesidad de añadir alguna variable a nuestro proyecto.
```JSON
{
   "variables" :
   {
      ...
   },
   "content" :
   {
      ...
   }
}
```
Podremos guardarlo en formato **htcon**, pero para poderlo usar correctamente desde algunos editores es preferible guardarlo en formato json.

## Añadiendo htcon a un archivo JSON existente
En caso de querer usar **osn** y/o un **header** en el mismo archivo, declararemos nuestro htcon de la siguiente manera:
```JSON
{
   "htcon" :
   {
      "variables":
      {
         ...
      },
      "content":
      {
         ...
      },
   }
}
```
Al parsear el archivo con más sentencias, detectará el contenido del formato **htcon** de forma correcta, siempre que este se encuentre en los objetos raíz del archivo.