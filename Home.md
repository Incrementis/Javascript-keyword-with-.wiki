# Welcome to the Javascript-keyword-with- wiki!

<sub>This repository is part of a larger <a href="https://github.com/Incrementis/Repository-INDEX-/wiki/Effective-Javascript-Repositories">project!</a></sub>

[:arrow_backward: PREVIOUS PROJECT](https://github.com/Incrementis/Javascript-global-variables-ex-var-/wiki)|
[NEXT PROJECT  :arrow_forward: ](https://github.com/Incrementis/Javascript-closures-fact-one-/wiki)
***

Javascript allows with the keyword [_**with**_](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Statements/with) to call methods in a sequence without using the objects name:

```javascript
with(objectName)
{
   /*Call the methods of "objectName" by only using the methods name.*/
}
```

Even though it is very tempting to employ _**with**_, it should be avoided heavily, because all variables within the definition block are first treated as object elements until the variables are not found inside the object. This could cause unwanted system behaviour and finding the source could be very hard due to no debug error. 

 
## Content
Starting "**index.html**" in a web browser should show a content as seen below.

![ERROR: No image found!](https://github.com/Incrementis/Javascript-keyword-with-/blob/master/wiki_images/Figure1.jpg)

By pressing the button the program generates a sentence randomly. 

The colored areas are just for a better readability in the wiki and are not part of the content. To use the project just download the files and execute "**index.html**". Note that all files should be placed in the same folder so that the functionality of the code is guaranteed.
