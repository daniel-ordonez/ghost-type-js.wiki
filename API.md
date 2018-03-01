# Common functions
**Note:**  _the examples bellow use the object "ghost" to refer an instance of the ghostType class_.
## .type( text ) function
### Description
Makes the ghostType instance start typing the given text inside the html element.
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
Secondly, checks if there is an active **typing loop**.
### Glosary
* queue: is an array that stores the texts written or to be written, each string inside the array is called a _group_. You can check the queue using the read only property ``javascript ghost.queue ``.
* typing loop: is a [Promise](https://developer.mozilla.org/en-US/docs/Web/JavaScript/Reference/Global_Objects/Promise) running a while loop that iterates the queue, and then iterates through each _group_ one by one to type every 