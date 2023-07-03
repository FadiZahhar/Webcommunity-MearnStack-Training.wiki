# Connection Best Practice

One best practice for managing configuration data such as the MongoDB connection string is to use environment variables. This way, sensitive data like database URLs, passwords, and API keys aren't hard-coded into your application and can be easily changed without modifying the code.

To manage environment variables, you can use the config npm package.

First, install the package with:
(no need to install it, since we already set in the package.json from start)
npm install config
Then, you can create a config folder in your project root directory, and inside the config folder, create a default.json file for default configurations:

```
{
  "mongoURI": "mongodb://localhost:27017/myapp"
}
```
If you have any sensitive data that you don't want to commit to your repository, you can create a custom-environment-variables.json file, also in the config folder. This file maps the names of the environment variables to their locations in the configuration structure:

```
{
  "mongoURI": "MONGO_URI"
}
```
In this case, the mongoURI configuration property will be loaded from the MONGO_URI environment variable.

In your code, you can then use the config package to get the MongoDB connection string

```javascript
const mongoose = require('mongoose');
const config = require('config');
const db = config.get('mongoURI');

const connectDB = async () => {
  try {
    await mongoose.connect(db, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
      useCreateIndex: true,
      useFindAndModify: false
    });
    console.log('MongoDB Connected...');
  } catch (err) {
    console.error(err.message);
    process.exit(1);
  }
};
```

This approach gives you flexibility and keeps sensitive data out of your code. When deploying your app, you just need to ensure that the environment variables are properly set in the deployment environment. For local development, you could use a package like dotenv to manage your environment variables.

you may find the repo for the following code [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Connecting-MongoDB/backend/config/db.js)

## Code explanation

Here's what each part does:

```javascript
const connectDB = async () => {...}
```
This defines an asynchronous function named connectDB. 
Asynchronous functions are functions that return a Promise. This function can be used with the await keyword.

```javascript
try {...}: 
```
This is the start of a try-catch block. 
The code inside the try block is executed, and if an error occurs, 
the execution of the try block is stopped, and control is passed to the catch block.

```javascript
await mongoose.connect(db,{...});
```
This line attempts to establish a connection to a MongoDB database using the Mongoose library. 
The await keyword is used to wait for the Promise returned by mongoose.connect() 
to either resolve (if the connection was successful) or reject (if there was an error). 
The db variable likely contains a string representing the URL of your MongoDB instance.

```javascript
useNewUrlParser: true, useCreateIndex: true, useFindAndModify: false
```
These are options passed to mongoose.connect(). 
useNewUrlParser and useCreateIndex are recommended to avoid deprecation warnings in Mongoose. 
useFindAndModify is set to false to make Mongoose's findOneAndUpdate() and findOneAndDelete() 
use native MongoDB's findAndModify() function.

```javascript
console.log('MongoDB Connected...');
``` 
This line logs a success message to the console if the database connection was established successfully.

```javascript
catch(err) {...}
```
This block catches any errors that occurred in the try block. 
The err object contains information about the error.

```javascript
console.error(err.message);
```
This line logs the error message to the console. 
console.error() is similar to console.log(), but it outputs messages to stderr instead of stdout, 
and it can be helpful for differentiating regular output from error messages.

```javascript
process.exit(1);
```
This line ends the process with a 'failure' code (1) if there was an error. 
By convention, a code of 0 means that the program ended successfully, and any other code indicates an error. 
This is useful when your program is used in scripting or automation, 
as it signals to the calling script or tool that something went wrong.

In summary, this function is used to connect to a MongoDB database using Mongoose, 
and it will log an appropriate message to the console whether the connection was successful or an error occurred.

## changes added to the server.js

```javascript
/* 
* This line imports the Express.js library, 
* which is a popular and lightweight web server framework 
* in Node.js.
*/
const express = require('express');
// adding the config db
const connectDB = require('./config/db');

/*
* Here, an instance of Express is created and assigned to the constant app. 
* This instance has methods for routing HTTP requests, 
* configuring middleware, rendering HTML views, and registering a template engine.
*/
const app = express();

// Connect Database
connectDB();
```
adding the config db and calling it to connect to the database.

you may find the code reference [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Connecting-MongoDB/backend/server.js)

[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)