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

