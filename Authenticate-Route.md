## Writing the code

go to the routes/auth.js and replace the router.post method

```javascript

// @route   POST api/auth
// @desc    Auth user & get token
// @access Public
router.post('/',
```

with the following code

```javascript
// @route   POST api/auth
// @desc    Auth user & get token
// @access Public
router.post('/',[
    check('email','Please include a valid email').isEmail(),
    check('password','Password is required').exists()
], async (req,res) => {
    const errors = validationResult(req);
    if(!errors.isEmpty()) {
        return res.status(400).json({errors: errors.array()});
    }

    const { email, password } = req.body;

    try {
        let user = await User.findOne({email});
        if(!user) {
            return res.status(400).json({msg: 'Invalid Credentials'})
        }

        const isMatch = await bcrypt.compare(password, user.password);
        if(!isMatch) {
            return res.status(400).json({msg: 'Invalid Credentials'});
        }
        // creating the payload
        const payload = {
            user: {
                id: user.id
            }
        }

        jwt.sign(payload, config.get('jwtSecret'),{
            expiresIn: 360000
        },
        (err,token) => {
            if(err) throw err;
            res.json({token});
        }
        );
    }
    catch(err) {
        console.error(err.message);
        res.status(500).send('Server Error');
    }
});
```

don't forget to add the required libraries at the top

```javascript
const express = require('express');
const router = express.Router();
// add the following required libraries
const bcrypt = require('bcryptjs');
const jwt = require('jsonwebtoken');
const config = require('config');
const { check, validationResult } = require('express-validator/check');
```

## code explinatioin

user authentication system implemented in a Node.js application using the Express.js framework and several other libraries such as express-validator, mongoose, bcryptjs, and jsonwebtoken.

Here is a brief explanation of the code:

```javascript
router.post('/',[...], async (req,res) => {...}
```
This is setting up a POST endpoint at the root route of the server ('/'). When a POST request is sent to this route, the function defined within the router.post method is executed.

The second argument to router.post is an array of middleware functions that are executed before the final callback function.

```javascript
check('email','Please include a valid email').isEmail()
```
Checks if the 'email' field in the request is a valid email. If it's not, the message 'Please include a valid email' is added to the error object.

```javascript
check('password','Password is required').exists()
```
Checks if the 'password' field in the request exists. If it's not, the message 'Password is required' is added to the error object.

```javascript
const errors = validationResult(req);
```
Gathers the result of the validations that were performed on the request data by the middleware functions.

```javascript
if(!errors.isEmpty()) {...}
```
Checks if there are any validation errors. If there are, a response with status 400 is sent and the array of errors in JSON format.

let user = await User.findOne({email}); ...: Searches the database for a user with the email provided in the request. User is a mongoose model.

```javascript
const isMatch = await bcrypt.compare(password, user.password)...;
```
Compares the password in the request with the hashed password in the database using bcrypt.

```javascript
const payload = {...} and jwt.sign(payload, config.get('jwtSecret'),{...}
```
Creates a payload object and then signs it with JWT, creating a token. This token can then be used for user authentication.

The catch block at the end is for error handling. If there's an error in the try block, it will be logged and a response with status 500 and the message 'Server Error' will be sent.

```javascript
module.exports = router;
```
The router object is exported, allowing it to be used by other parts of the application.

In summary, this endpoint is a part of a login system. It validates the user's input, checks the user's credentials, and if they are valid, it responds with a JWT token. This token can then be used to authenticate future requests from the client.

code reference is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Authenticate-Routes/backend/routes/auth.js)

## code test using Postman
in progress

[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)