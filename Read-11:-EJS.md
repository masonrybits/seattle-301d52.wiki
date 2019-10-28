EJS is a simple templating language that lets you generate HTML markup with plain JavaScript.

It's easy to install EJS with NPM. `$ npm install ejs`

We can re-use our codes using EJS partials. Using Partials The syntax to use an EJS partial is: <% include FILENAME %>. The path to the partial is relative to the current file.

We can pass data to views. To echo a single variable, we just use <%= tagline %>. To loop over our data, we will use .forEach.

EJS let's us spin up quick applications when we don't need anything too complex. By using partials and having the ability to easily pass variables to our views, we can build some great applications quickly.
