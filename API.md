# .type( text ) function
## Description
Makes the ghostType instance start typing the given text inside the html element.

**Note:**  _the examples bellow use the object "ghost" to refer an instance of the ghostType class_.

### Usage 

``javascript
ghost.type( text );
``

### Parameters
* text: String.
### Returns
* this: ghostType instance.
### Advanced
Once invoked, this function adds the given text to the ghostType instance **queue**. 
The text parameter is optional, if nothing is given nothing will be added to the queue.

Secondly, it starts a new **typing loop** if there's not an active loop yet.


### Glosary
* queue: is an array that stores the strings -also called _groups_- given as parameters in then type() function. You can check the queue using `ghost.queue ``.
* typing loop: is a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) running a loop that iterates each string in the queue, then a nested loop iterates each character in the string to type it.