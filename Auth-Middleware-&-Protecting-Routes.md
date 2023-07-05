## Creating the Auth Middleware

1. in the root of the backend folder, create a new folder name it middleware
2. create a new file inside the middleware folder name it auth.js
3. add the following code in the auth.js

```javascript
const jwt = require('jsonwebtoken');
const config = require('config');

module.exports = function(req,res,next) {
    // Get token from header
    const token = req.header('x-auth-token');

    // check if not token
    if(!token) {
        return res.status(401).json({msg: 'No tokenm, authorization denied'})
    }

    try {
        const decoded = jwt.verify(token,config.get('jwtSecret'));
        req.user = decoded.user;
        next();
    }
    catch(err) {
        res.status(401).json({msg: 'Token is not valid'});
    }
}
```

## explaining the auth middleware code

This piece of code is a custom middleware function in an Express.js application that is used to authenticate users based on JSON Web Tokens (JWTs). It works as follows:

1. `module.exports = function(req,res,next) {...}`: This exports the middleware function, so it can be used in other parts of the application.

2. `const token = req.header('x-auth-token');`: This line retrieves the JWT from the 'x-auth-token' header of the request. This is a common way to pass JWTs from the client to the server.

3. `if(!token) {...}`: This checks if the token is missing. If it is, it sends a response with a 401 status (Unauthorized) and a message indicating that no token was provided, thus the authorization is denied.

4. `try {...} catch(err) {...}`: The `try...catch` block is used to handle any errors that may occur during token verification.

5. `const decoded = jwt.verify(token,config.get('jwtSecret'));`: Inside the `try` block, the JWT is verified using the `jwt.verify` method. This method checks that the JWT was signed with the secret key that's stored in the configuration. If the token is valid, it is decoded and the resulting object is stored in the `decoded` variable.

6. `req.user = decoded.user;`: The decoded user object is then attached to the `req` object. This means the user's details are now available to any subsequent middleware functions or route handlers.

7. `next();`: This line passes control to the next middleware function or the route handler. This is standard in Express middleware functions.

8. `catch(err) {...}`: If an error occurs during the `jwt.verify` call, it will be caught here, and a response with a 401 status and a message indicating that the token is not valid will be sent.

In short, this middleware is responsible for checking if the request includes a JWT in the 'x-auth-token' header, verifying this token, and if it's valid, making the user's details available in the `req.user` object. If the token is missing or invalid, the request is rejected with a 401 status.

to understand the JWT Token how it works differently from sessions please watch the video [here](https://www.youtube.com/watch?v=hoBSjmrwF1k)
## Consuming the auth middleware
since we developed the middleware we can use it on the user get method (loged IN)

```javascript
// @route   GET api/auth
// @desc    GET logged in user
// @access Private
router.get('/',(req,res) => {
   res.send('Get Logged in User')
```

1. go to the /routes/users.js and find the get logged in user 
2. add the auth middle ware library at the top

```javascript
const config = require('config');
// to add the middleware auth
const auth = require('../middleware/auth');
// code to be added ended
const { check, validationResult } = require('express-validator/check');
```

3. replace the following line of code 
```javscript
res.send('Get Logged in User')
```
with the following code
```javascript
router.get('/',auth, async (req,res) => {
    try {
        const user = await User.findById(req.user.id).select('-password');
        res.json(user)
    } catch(err) {
        console.error(err.message);
        res.status(500).send('Server Error');
    }
```

## Code explanation in using auth middleware
This code is setting up a GET endpoint in an Express.js server that allows authenticated users to retrieve their own user data. Here's what each part of the code is doing:

1. `router.get('/',auth, async (req,res) => {...}`: This is defining a GET endpoint at the root route of the server. When a GET request is made to this route, the middleware function `auth` and then the function inside the `router.get` method will be executed.

2. `auth`: This is a middleware function that checks if the client making the request is authenticated. This is done by verifying a JWT (JSON Web Token) that the client should include in the request headers. If the token is valid, the user's details will be attached to the `req.user` object. If not, the request will be rejected.

3. `const user = await User.findById(req.user.id).select('-password');`: This line is using Mongoose (a MongoDB Object Data Modeling library) to find a user in the database by their ID. The `req.user.id` value was provided by the `auth` middleware. The `.select('-password')` part is ensuring that the user's hashed password is not included in the returned user data.

4. `res.json(user)`: This line sends a response to the client with the user data in JSON format.

5. The `try...catch` block is used to handle any errors that may occur when retrieving the user data from the database. If an error occurs, it will be logged and a response with a status code of 500 and a message of 'Server Error' will be sent to the client.

In summary, this endpoint is used to retrieve the data of the authenticated user. Before the user data is retrieved, the client is authenticated using the `auth` middleware. If the client is authenticated successfully, the user data is retrieved from the database and sent to the client.

code reference is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Auth-Middleware-and-protecting-routes/backend/middleware/auth.js)
## code test in postman
the idea is to use the auth middleware to loged in user.

so we will use the get method of api/users to check if the user is loged in and not.

the auth will make sure that the user is loged in or not, we will use the x-auth-token parameter in the header of the postman, and paste the token received while we register 

<img width="901" alt="Screenshot 2023-07-05 at 11 44 26 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/e4d49921-20fc-400f-94bf-87367c28835c">

if the token is correct we will have the user details

<img width="857" alt="Screenshot 2023-07-05 at 11 40 57 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/25a97431-a03e-4cc2-b498-5630409aaaa5">

in case we changed any value on the token we will have a message that indicate token is not valid

<img width="1147" alt="Screenshot 2023-07-05 at 11 41 42 AM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/cf9c624c-e218-4b93-94c7-be763c8734b8">

you may find the postman collection here
[Auth Middleware & Protecting Routes.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11955899/Auth.Middleware.Protecting.Routes.postman_collection.json.zip)



[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)