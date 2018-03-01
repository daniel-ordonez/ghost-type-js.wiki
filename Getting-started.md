# Instalation
Download the the ghost-type.js script or get the link from [RawGit](https://rawgit.com/daniel-ordonez/ghost-type-js/master/dist/ghost-type.js) and include it in your project:

```html
<script src="ghost-type.js"></script>
<!-- or -->
<script src="https://rawgit.com/daniel-ordonez/ghost-type-js/master/dist/ghost-type.js"></script>
```
# Basic usage
In your script create a new ghostType object passing as paramenter a string of a valid [selector](https://developer.mozilla.org/en-US/docs/Web/CSS/CSS_Selectors) or an [HTML node](https://developer.mozilla.org/en-US/docs/Web/API/Element) object.

```javascript
let ghost = new ghostType( "#element" );
//or
let element = document.getElementById("element")
let ghost = new ghostType( element );
```
The element given is where the text is going to appear.
Once you created a new ghostType object use the Type function to write the text you want.

```javascript
ghost.Type( "my text" );
```
And it will start typing.

See the [live example](https://codepen.io/daniel-ordonez/full/WMLGQo/) on codepen.io or the [GhostTypeJS](https://daniel-ordonez.github.io/ghost-type-js) page.

For more advanced use, check the [API](https://github.com/daniel-ordonez/ghost-type-js/wiki/API) page.

