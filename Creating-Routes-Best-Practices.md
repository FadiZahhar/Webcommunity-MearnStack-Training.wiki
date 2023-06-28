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
`
// on server.js this is the code you wrote last time
app.get('/',(req,res) => res.json({msg:'Welcome to Lebanese Web Community'}));
// below this code you need to use these 3 new routes
// Define Routes
app.use('/api/users', require('./routes/users'));
app.use('/api/auth', require('./routes/auth'));
app.use('/api/contacts', require('./routes/contacts'));
`
you may find the final code of the server.js [here]

## explaining the app.use

app.use(): This is a function in Express.js that is used to mount a function or a series of functions at a specific path. The function or series of functions will be executed whenever a request is made to that path or anything that starts with that path. These functions can be middleware that perform actions on the request and response objects, or they can be routing functions that end the HTTP request/response cycle by sending a response to the client.

'/api/users', '/api/auth', '/api/contacts': These are the base paths for different parts of your API. Any request that starts with these paths will be directed to the corresponding routing module. For example, if a client sends a request to http://yourserver.com/api/users, it will be handled by the code in your users routing module.

require('./routes/users'), require('./routes/auth'), require('./routes/contacts'): These lines are loading the routing modules for the corresponding paths. The require() function is a built-in Node.js function that is used to import modules. In this case, it's importing modules that define how requests to different paths should be handled.

So, to put it all together:

app.use('/api/users', require('./routes/users')): This line is saying "When a request starts with /api/users, use the routing rules defined in the ./routes/users module to handle it".

app.use('/api/auth', require('./routes/auth')): This line is saying "When a request starts with /api/auth, use the routing rules defined in the ./routes/auth module to handle it".

app.use('/api/contacts', require('./routes/contacts')): This line is saying "When a request starts with /api/contacts, use the routing rules defined in the ./routes/contacts module to handle it".

Each of these routing modules (users, auth, contacts) is likely to define how to handle different kinds of requests (like GET, POST, PUT, DELETE, etc.) to different paths that start with their base path.

# Explaining the users.js
The comments in the code are giving additional information about the route:

// @route POST api/users: This indicates the HTTP method (POST) and the URL endpoint (api/users) of the route.

// @desc Register a user: This describes what the route is doing - in this case, registering a user.

// @access Public: This denotes the access level of the route. In this case, 
the route is accessible to the public - you don't need to be authenticated to access it.

router.post('/', (req,res) => { res.send('Register a user'); });: 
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