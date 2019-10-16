# Handlebars
* Written in JavaScript, Handlebars.js is a compiler that takes any HTML and Handlebars expression and compiles them to a JavaScript function. 

* Adding handlebars to your project 
    From File
    <script src="handlebars-v2.0.0.js"></script>

    From CDN
    <script src="https://cdnjs.cloudflare.com/ajax/libs/handlebars.js/2.0.0/handlebars.js"></script>

* The recommended way of adding templates to your page is by including them in <script> tags with a special type. They can contain HTML and text, mixed with Handlebars expressions. Expressions are wrapped in double or triple curly braces {{}}. Expressions tell Handlebars to include the value of variables or to execute helper functions. Any data that you print out in an {{ }} expression, will automatically get HTML escaped by handlebars. 

* Handlebars doesn't allow you to write JavaScript directly within templates. Instead, it gives you helpers. These are JavaScript functions that you can call from your templates, and help you reuse code and create complex templates. To call a helper, just use it as an expression - {{helpername}}.

# Flexbox

* The flexbox layout module provides a more efficient way to lay out, align and distribute space among items in a container, even when their size is unknown and/or dynamic.

* The flexbox layout gives the container the ability to alter its items' width/height (and order) to best fill the available space so that it accommodates to all kind of display devices and screen sizes. A flex container expands items to fill available free space or shrinks them to prevent overflow.