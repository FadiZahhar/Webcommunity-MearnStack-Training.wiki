# Concept
When developing a backend for a web application, it's best to follow a set of best practices for creating and organizing routes. One of these best practices is using message-driven design, also known as event-driven design, where routes are based on the messages (or events) they handle, rather than being tied directly to particular operations.

## Here's how to explain and implement this approach:

1. **Define the messages/events**: Start by defining what messages or events your routes should respond to. These messages are usually aligned with the business or application logic. For example, if you're building a blog platform, some messages might be `CreatePost`, `UpdatePost`, `DeletePost`, `GetPost`, `ListPosts`, etc. Each of these corresponds to an operation that can occur in your system. 

2. **Create corresponding routes**: Once you have defined your messages, create routes that correspond to each one. Each route is a way of triggering the corresponding message or event. In a RESTful system, the HTTP methods (GET, POST, PUT, DELETE, etc.) often correspond to the operations that should be performed (get, create, update, delete, etc.).

3. **Implement message handlers**: Each route should be associated with a message handler, which is a function or method that performs the logic associated with the message. This should be where the core logic of handling the message is done. For instance, the `CreatePost` message handler might involve checking the input data for validity, creating a new post in the database, and returning a success response.

4. **Use middleware for cross-cutting concerns**: Many operations that need to be performed on requests are not specific to a single route or message. These can include things like logging, authentication, error handling, and so on. Rather than repeating this logic in each message handler, it can be abstracted into middleware that is applied to all routes.

5. **Keep routes and handlers small and focused**: As a general rule, each route and its corresponding message handler should be as small and focused as possible. They should do one thing and do it well. This not only makes them easier to understand and maintain, but it also makes it easier to test them in isolation.

6. **Plan for future changes and extensions**: Using message-driven design can make it easier to extend your system in the future. If you need to add a new feature, you can often do so by simply adding a new message and its corresponding handler and route, without needing to modify existing code.

By defining routes based on messages and filling those messages with the proper logic, you can create a well-structured, maintainable, and scalable backend for your application.

## putting the theory into practice.

Following the above best practice in creating our Contact Back End app you need to do the following.

1. inside the Backend folder, create a new folder name it routes
2. inside the routes folder, create 3 files (auth.js,contacts.js,users.js)
3. before writing any code in these files, make sure that you are calling these routes on the server.js that you already created earlier.
```javascript
// on server.js this is the code you wrote last time
app.get('/',(req,res) => res.json({msg:'Welcome to Lebanese Web Community'}));
// below this code you need to use these 3 new routes
// Define Routes
app.use('/api/users', require('./routes/users'));
app.use('/api/auth', require('./routes/auth'));
app.use('/api/contacts', require('./routes/contacts'));
```
you may find the final code of the server.js [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/backend-routes/backend/server.js)
you may find the branch of the routes best practices [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/tree/backend-routes/backend/routes)
## explaining the app.use

app.use(): This is a function in Express.js that is used to mount a function or a series of functions at a specific path. The function or series of functions will be executed whenever a request is made to that path or anything that starts with that path. These functions can be middleware that perform actions on the request and response objects, or they can be routing functions that end the HTTP request/response cycle by sending a response to the client.

'/api/users', '/api/auth', '/api/contacts': These are the base paths for different parts of your API. Any request that starts with these paths will be directed to the corresponding routing module. For example, if a client sends a request to http://yourserver.com/api/users, it will be handled by the code in your users routing module.

require('./routes/users'), require('./routes/auth'), require('./routes/contacts'): These lines are loading the routing modules for the corresponding paths. The require() function is a built-in Node.js function that is used to import modules. In this case, it's importing modules that define how requests to different paths should be handled.

So, to put it all together:

```javascript
app.use('/api/users', require('./routes/users'))
```
This line is saying "When a request starts with /api/users, use the routing rules defined in the ./routes/users module to handle it".

```javascript
app.use('/api/auth', require('./routes/auth'))
```
This line is saying "When a request starts with /api/auth, use the routing rules defined in the ./routes/auth module to handle it".

```javascript
app.use('/api/contacts', require('./routes/contacts')) 
```
This line is saying "When a request starts with /api/contacts, use the routing rules defined in the ./routes/contacts module to handle it".

Each of these routing modules (users, auth, contacts) is likely to define how to handle different kinds of requests (like GET, POST, PUT, DELETE, etc.) to different paths that start with their base path.

## Explaining the users.js
The comments in the code are giving additional information about the route:

// @route POST api/users: This indicates the HTTP method (POST) and the URL endpoint (api/users) of the route.

// @desc Register a user: This describes what the route is doing - in this case, registering a user.

// @access Public: This denotes the access level of the route. In this case, 
the route is accessible to the public - you don't need to be authenticated to access it.

```javascript
router.post('/', (req,res) => { res.send('Register a user'); });
```

This line sets up an HTTP POST route handler at the root of the router. 
When a POST request is made to the path that this router is mounted at (in this case, 
it's suggesting the router will be mounted at api/users), this function is triggered. 
The req and res parameters represent the HTTP request and response objects, respectively. 
Right now, this function simply sends back a string response 'Register a user'. 
In a complete implementation, this would contain logic to register a new user, 
such as validating the request data and saving a new user to the database.
Please note that in a real-world application, you'd typically see this route performing actions 
such as validating input data, hashing passwords for security, and storing user information in a database. 
This code is a simplified representation and only sends a static text response.

you may find the code reference [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/backend-routes/backend/routes/users.js)

### postman output of the users

#### api/users

<img width="988" alt="Screenshot 2023-06-29 at 1 53 18 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/382f69c1-f176-4bcd-bd5e-044ff22ae7cd">


## explaining the auth.js
This code defines two API endpoints for an Express.js application using the Express Router. Here's what each part of the code does:

```javascript
const express = require('express');
```
This line uses Node.js's require function to import the Express.js module. Express.js is a web application framework for Node.js that simplifies various aspects of creating a web server, including handling HTTP requests and responses.

const router = express.Router();: This line creates a new instance of an Express Router. Routers in Express.js are used to define groups of routes (endpoints) in your application.

```javascript 
// @route GET api/auth...
```
These are comments describing the purpose of the following route handler. This is not standard across all JavaScript or Express applications, but it is a common practice to document your API endpoints. Here, @route shows the HTTP method (GET or POST) and the route's path, @desc provides a short description of the route's purpose, and @access specifies who can access this route (Public or Private).

```javascript
router.get('/', (req, res) => {...
``` 
This defines a route handler for HTTP GET requests. When the server receives a GET request at the path associated with this router (in your previous code snippet, this path would be /api/auth), it executes the provided function, which takes the request and response objects as arguments. The function simply responds with the string 'GET logged in user'.

```javascript
router.post('/', (req, res) => {... 
```
This defines a route handler for HTTP POST requests. When the server receives a POST request at the path associated with this router, it executes the provided function, which responds with the string 'Log in user'.

```javascript
module.exports = router;
```
This line makes the router object available to other files in the Node.js application. When another file requires this one, they get this exported router object. This is how the routes defined here get connected to the main Express application in another file.

In summary, this code defines two endpoints for an API: one for getting the logged-in user (which will likely be expanded to include more logic in a real-world application) and another for authenticating a user and getting a token (which, again, would have more logic in an actual application).

### Postman output of auth

#### /api/auth get method
<img width="801" alt="Screenshot 2023-06-29 at 1 58 00 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/acbb6588-ca08-43ec-89e3-43d3e5ac2c0a">

#### /api/auth post method
<img width="845" alt="Screenshot 2023-06-29 at 2 01 29 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/493e9a59-38ef-4520-84b6-a96b7643f5bb">


## explaining the contact.js
Here's what each part of the code does:

```javascript
const express = require('express');
``` 
This line imports the Express.js library.

```javascript
const router = express.Router();
``` 
This line creates a new router object, which can be used to add middleware and route handlers.

```javascript
router.get('/', (req,res) => { res.send('Get all users contacts'); });
``` 
This is a route handler for a GET request at the path '/'. 
When the server receives a GET request at this path, it sends the string 'Get all users contacts' as a response. 
In a full implementation, this route would retrieve and return all contacts for a particular user.

```javascript
router.post('/', (req,res) => { res.send('Add new contact'); });
``` 
This is a route handler for a POST request at the path '/'. 
When the server receives a POST request at this path, 
it sends the string 'Add new contact' as a response. 
In a full implementation, this route would add a new contact to the database for a particular user.

```javascript
router.put('/:id', (req,res) => { res.send('Update contact'); });
```
This is a route handler for a PUT request at the path '/:id'. The :id is a route parameter, 
and its value can be accessed in the route handler with req.params.id. 
When the server receives a PUT request at this path, it sends the string 'Update contact' as a response. 
In a full implementation, this route would update the information for a specific contact.

```javascript
router.delete('/:id', (req,res) => { res.send('Delete contact'); });
```
This is a route handler for a DELETE request at the path '/:id'. 
Like the PUT route, the :id is a route parameter. 
When the server receives a DELETE request at this path, 
it sends the string 'Delete contact' as a response. In a full implementation, 
this route would delete a specific contact.

```javascript
module.exports = router;
```
This line exports the router object so it can be used in other parts of the application.

The comments above each route (such as 
// @route GET api/contacts) provide additional information about the route but don't affect how the code runs. 
These comments show the HTTP method and path for the route, a description of what the route does, and the access level for the route.

In a real-world application, this router would be imported into another file and connected to an app instance using something like app.use('/api/contacts', router);. 
This would mean that the routes defined in this router would actually be at the path '/api/contacts', 
'/api/contacts/:id', etc.

### Postman output of contacts

#### /api/contacts get method
<img width="751" alt="Screenshot 2023-06-29 at 2 07 17 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/c2d7b43d-7310-4387-a458-5d31554f2b57">

### /api/contacts post method
<img width="837" alt="Screenshot 2023-06-29 at 2 08 06 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/9de50495-6e46-4568-b2a0-caa39e66854a">

### /api/contacts/:id update method
<img width="730" alt="Screenshot 2023-06-29 at 2 08 37 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/496fcbcd-bfb5-4098-be2d-1fc5e4977195">

### /api/contacts/:id delete method
<img width="911" alt="Screenshot 2023-06-29 at 2 08 58 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/44765ab3-5c2c-4de9-8556-8788dccd24dc">

You may download and unzip the postman collection here
[Routes-Best-Practices.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11957496/Routes-Best-Practices.postman_collection.json.zip)



[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)