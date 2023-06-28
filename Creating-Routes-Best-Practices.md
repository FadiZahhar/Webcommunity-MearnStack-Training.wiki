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
2. inside the routes folder, create 3 filews (auth.js,contacts.js,users.js)
3. before writing any code in these files, make sure that you are calling these routes on the server.js that you already created earlier.
