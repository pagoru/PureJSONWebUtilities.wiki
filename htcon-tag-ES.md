## What the f*** is a tag?
A **htcon tag**, formerly known in html as a _mark_, is the first step inside **variables** or **content** to do something with our **htcon** json.
You can add attributes, content, like text or more tags inside.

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