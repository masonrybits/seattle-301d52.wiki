The `form` element defines how the data will be sent. All of its attributes are designed to let you configure the request to be sent when a user hits a submit button. The two most important attributes are action and method.The action attribute defines where the data gets sent. Its value must be a valid URL. The method attribute defines how data is sent. The HTTP protocol provides several ways to perform a request; HTML form data can be transmitted via a number of different ones, the most common of which are the GET method and the POST method. Whichever HTTP method you choose, the server receives a string that will be parsed in order to get the data as a list of key/value pairs. 

Common security concerns
* XSS and CSRF
* SQL injection
* HTTP header injection and email injection