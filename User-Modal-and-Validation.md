# Summary
We're developing an Express.js application using MongoDB as our database. We're utilizing Mongoose, an Object Data Modeling (ODM) library for MongoDB and Node.js, to model our data. Mongoose allows us to define schemas for our data, providing built-in type casting, validation, query building, and business logic hooks.

## Creating a Mongoose Model
First, we define a schema for our User data using Mongoose, where a user has name, email, password, and date fields.

```javascript
const mongoose = require('mongoose');

const UserSchema = mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    email: {
        type:String,
        required:true,
        unique: true
    },
    password: {
        type: String,
        require:true
    },
    date: {
        type: Date,
        default: Date.now
    }
});

module.exports = mongoose.model('user', UserSchema);
```
Each field in the schema has a type and other properties. The name, email, and password are required fields. The email is also unique, meaning no two users can have the same email. The date field defaults to the current date and time when a new user is created.

## Express Middleware
We're using Express middleware to help handle incoming requests. Specifically, we're using the express.json() middleware to parse incoming JSON payloads into JavaScript objects.

``` javascript
app.use(express.json({extended:false}));
```
This middleware will automatically parse incoming JSON requests into JavaScript objects, making it much easier for our application to deal with.

## Input Validation
Next, we're using the express-validator library to validate and sanitize the user input data. We check if the name is not empty, email is valid, and password is at least 6 characters long.

```javascript
const { check, validationResult } = require('express-validator');

router.post('/',[
    check('name','name is required').not().isEmpty(),
    check('email','Please include a valid email').isEmail(),
    check('password','Please enter a password with 6 or more characters').isLength({min:6})
], (req,res) => {
    const errors = validationResult(req);
    if(!errors.isEmpty()) {
        return res.status(400).json({errors: errors.array()});
    }
    res.send('passed');
});
```
The validationResult(req) function checks for validation errors in the request. If there are any, the server responds with a status code of 400 and the list of errors. If there are no validation errors, the server responds with a simple message 'passed'.

In conclusion, this application is a good starting point for handling user data with proper validation and sanitation in an Express.js application, and modeling the data with Mongoose for storage in MongoDB. This helps ensure that our application data is clean, consistent, and reliable.

# Step by step Implementation
## UserSchema Model Creation
1. create on the root of the backend folder, a new folder name it models
2. create a file with an uppercase U, User.js filename
3. write the code below, please don't copy and paste try to write it and understand the syntax
```javascript
const mongoose = require('mongoose');

const UserSchema = mongoose.Schema({
    name: {
        type: String,
        required: true
    },
    email: {
        type:String,
        required:true,
        unique: true
    },
    password: {
        type: String,
        require:true
    },
    date: {
        type: Date,
        default: Date.now
    }
});

module.exports = mongoose.modelNames('user',UserSchema);
```
This code is written in Node.js using Mongoose, 
which is an Object Data Modeling (ODM) library for MongoDB and Node.js. 
Mongoose provides a straightforward, schema-based solution to model your application 
data and includes built-in type casting, validation, query building, and business logic hooks. 

Here's a breakdown of the provided code:

1. `const mongoose = require('mongoose');`
   
   This line is importing the Mongoose library into your file.

2. `const UserSchema = mongoose.Schema({ ... });`

   Here, you are defining a new schema (model) for users in MongoDB. A schema represents the structure of a particular document within 
   MongoDB, with defined properties for various fields. In this schema, a user has the following fields:

   - `name`: A required string field.
   - `email`: A required string field which is also unique (ensuring that no two users can have the same email).
   - `password`: A required string field.
   - `date`: A date field, which defaults to the current date and time when a new document is created.

3. `module.exports = mongoose.model('user', UserSchema);`
   
   Here, you are defining a model named 'user' with the defined schema and exporting it. A model is a constructor compiled from a Schema. An 
   instance of a model represents a MongoDB document and can be saved and retrieved from the database. The first argument is the singular 
   name of the collection your model is for. Mongoose automatically looks for the plural, lowercased version of your model name.

However, there is a typo in your code: `mongoose.modelNames('user', UserSchema);` should be `mongoose.model('user', UserSchema);` If you run the code as is, you'll get a TypeError because `modelNames` is not a function.

In conclusion, this code is used to create a model for users 
in a MongoDB database using Mongoose in a Node.js application. 
Each user has a name, email, password, and a date they were added to the database.

## Implement a Middleware in the server.js
1. go to server.js file at the root of the backend
2. write the following line below the connect to the database

```javascript
// Connect Database
connectDB();

// Init Middleware
app.use(express.json({extended:false}));
```

This line of code is initializing a piece of middleware for your Express.js application.

`app.use(express.json({extended:false}));`

Let's break it down:

1. `app.use(...)`: `app.use()` is a method used to mount a function to the Express application at every request, regardless of the path or HTTP verb. Essentially, whenever a request is received by the application, the function provided to `app.use()` is run.

2. `express.json({extended:false})`: This function is a built-in middleware function in Express. It parses incoming requests with JSON payloads and is based on `body-parser`. The `express.json()` function returns middleware that only parses JSON. When you pass `{extended: false}` as an option, you're telling it to use the querystring library when parsing URL-encoded data, which is what the URL-encoded data in HTTP requests typically is. This means that it will only support scalar JSON entities and won't support complex entities with nested structures.

In summary, `app.use(express.json({extended:false}));` is an instruction to Express.js to use its built-in JSON middleware. This will automatically parse incoming JSON requests into JavaScript objects, making it much easier for your application to deal with.
   
So, after this line of code, for each incoming HTTP request, if the incoming request's Content-Type is `application/json`, then its JSON body will be parsed and set into `req.body` property, where `req` is the request object provided by Express.js.

## Validate the inputs using express-validate
1. open the routes/users.js 
2. add the required libraries below the express.Router();
```javascript
const router = express.Router();
// added the express validator check 
const { check, validationResult } = require('express-validator/check');
// adding the user model
const User = require('../models/User');
```
3. use the check validator by adding an array [] as a second parameter with check method
```javascript
// @route   POST api/users
// @desc    Register a user
// @access Public
router.post('/',[
    check('name','name is required').not().isEmpty(),
    check('email','Please include a valid email').isEmail(),
    check('password','Please enter a password with 6 or more characters').isLength({min:6})
], (req,res) => {
    const errors = validationResult(req);
    if(!errors.isEmpty()) {
        return res.status(400).json({errors: errors.array()});
    }
    res.send('passed');
});
```

reference for code is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/User-Modal-And-Validation/backend/models/User.js);

## Results output to test code is worked.
if you try to use the users/post method to login you will notice the following out indicating an error of missing arguments
<img width="901" alt="Screenshot 2023-07-04 at 12 09 22 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/7d95742f-fd30-4507-82de-2051ae4b56ca">

click on the headers and set the Content-Type to application/json and click on the Body and set it to raw and fill the following json

```json
{
	"name": "Fadi Zahhar",
	"email": "fnzahhar@gmail.com",
	"password": "password"
}
```

once you click send you will find the following passed message



you may find the postman collection here

![Screenshot 2023-07-04 at 5 48 29 PM](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/b897b3bb-b759-4bb2-ae3f-6c3f73e2cc0d)


also you may find the postman collection here
[User-Model-And-Validation.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11950506/User-Model-And-Validation.postman_collection.json.zip)





[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)