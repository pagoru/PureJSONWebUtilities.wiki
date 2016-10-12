## First steps
The first statement in our JSON always gonna be **hton**.
```JSON
{
  "hton" : 
  {
     ...
  }
}
```

Inside, we can include the statement **variables**, only if we gonna create some variables in our content. You can't repeat tags, if you repeat one, only the last tag is gonna be parsed.
```JSON
{
  "hton" : 
  {
     "variables" : {
        ...
     },
     ...
  }
}
```

It's always necessary declare the statement **content**, which contains all the tags (html marks).
You need to declare new object every time you need to add new a tag.
```JSON
{
  "hton" : 
  {
     "content" : [
        ...
     ]
  }
}
```

## Adding variables

A variable is a code that will be repeated inside the content, you can also use variables inside variables.
A variable is like normal tag (html mark) 
```JSON
...
"test": {
   "tag": "a",
   "content": "hola"
}
...
```