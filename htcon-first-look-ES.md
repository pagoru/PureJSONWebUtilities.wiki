## Primeros pasos
La primera sentencia en nuestro JSON siempre será **hton**.
```JSON
{
  "hton" : 
  {
     ...
  }
}
```

Dentro, podemos incluir la sentencia **variables**, solo si queremos crear alguna variable para nuestro contenido. No puedes repetir tags, en caso de repetir una, solo la última será parseada.
```JSON
{
  "hton" : 
  {
     "variables" : 
     {
        ...
     },
     ...
  }
}
```

Siempre es necesario declarar la sentencia **content**, que contiene todos los tags.
Necesitarás declarar un nuevo objeto cada vez que quieras añadir un nuevo tag.
```JSON
{
  "hton" : 
  {
     "content" : 
     [
        ...
     ]
  }
}
```