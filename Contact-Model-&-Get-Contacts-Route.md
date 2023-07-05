## Creating the contact model

1. create a new file in the models folder /backend/models/contact.js (name it contact.js)
2. in the contact.js file add the following code

```javascript
const mongoose = require('mongoose');

const ContactSchema = mongoose.Schema({
    user: {
        type: mongoose.Schema.Types.ObjectId,
        ref: 'users'
    },
    name: {
        type: String,
        required: true
    },
    email: {
        type:String,
        required:true,
    },
    phone: {
        type: String,
    },
    type:{
        type: String,
        default: 'personal'
    },
    date: {
        type: Date,
        default: Date.now
    }
});

module.exports = mongoose.model('contact',ContactSchema);
```

## Explaining the Contact model
This code is defining a Mongoose schema and model for a "Contact". Mongoose is an Object Data Modeling (ODM) library for MongoDB and Node.js. It manages relationships between data, provides schema validation, and is used to translate between objects in code and the representation of those objects in MongoDB.

Here's what each part of the code is doing:

1. `const mongoose = require('mongoose');`: This imports the Mongoose library.

2. `const ContactSchema = mongoose.Schema({...})`: This creates a new Mongoose schema, which is a configuration object that specifies the structure of documents within a MongoDB collection. The keys of the object define the names of the properties, and the values define the types of those properties.

3. Within `ContactSchema`, there are several fields:

   - `user`: This is an object that represents a reference to another MongoDB document in the 'users' collection. The `type` is set to `mongoose.Schema.Types.ObjectId`, which is a MongoDB ObjectId, and `ref` is set to 'users', specifying the collection this reference points to.
   
   - `name`, `email`, and `phone`: These fields represent contact information. `name` and `email` are required fields, while `phone` is optional.
   
   - `type`: This is a string field that defaults to 'personal' if no value is provided.
   
   - `date`: This is a date field that defaults to the current date and time if no value is provided.

4. `module.exports = mongoose.modelNames('contact',ContactSchema);`: This line exports a Mongoose model. A Mongoose model is a constructor that takes a name ('contact') and a schema (`ContactSchema`). The model represents a MongoDB collection and the schema is the structure of documents within that collection. There's a typo in your code; it should be `mongoose.model('contact',ContactSchema)`, not `mongoose.modelNames`.

So, in short, this code defines a schema for how contact data is structured in the MongoDB database, and exports a model based on that schema. This model can then be used in other parts of the application to interact with the 'contact' collection in the MongoDB database.

## using the contact.js in the backend/routes/contact.js

to consume the contact.js model in the routes contacts.

1. open the backend/routes/contact.js file
2. in the below of const router add the missing required libraries

```javascript
const router = express.Router();
// libraries to be added
const auth = require('../middleware/auth');
const { check, validationResult } = require('express-validator/check');

const User = require('../models/User');
const Contact = require('../models/Contact');
```

3. in the following get method in the contact.js routes

```javascript
// @route   GET api/contacts
// @desc    Get all users contacts
// @access Private
router.get('/', (req,res) => {
```

4. remove the following line
```javascript
res.send('Get all users contacts');
```

5. replace it with the following lines
```javascript
router.get('/', auth, async (req,res) => {
    try {
    const contacts = await Contact.find({ user: req.user.id }).sort({date: -1});
    res.json(contacts);
    } catch(err) {
        console.log(err.message);
        res.status(500).send('Server Error');
    }
});
```

## code explanation of contact model
his code is setting up a GET endpoint in an Express.js server to retrieve all contacts for a specific authenticated user. Here is a breakdown of what each part of the code does:

router.get('/', auth, async (req,res) => {...}: This code defines a GET endpoint at the root ('/') of your router. The auth argument is a middleware function that is executed before the main function, (req,res) => {...}. This middleware function is responsible for authentication; it verifies if the user is logged in and attaches the user's information to the req.user object.

const contacts = await Contact.find({ user: req.user.id }).sort({date: -1});: This line retrieves all contacts from the MongoDB database associated with the logged-in user. The find method retrieves documents from the 'contacts' collection that match the given query (in this case, { user: req.user.id }). req.user.id is the ID of the currently logged-in user, which was attached to req.user by the auth middleware. The .sort({date: -1}) part sorts the contacts in descending order based on the 'date' field, so the most recent contacts are returned first.

res.json(contacts);: This line sends the contacts data as a JSON response to the client.

The try...catch block is used for error handling. If an error occurs while attempting to fetch the contacts from the database, the error message will be logged to the console and a response with the status code 500 (Internal Server Error) and the message 'Server Error' will be sent to the client.

In summary, this endpoint retrieves all contacts associated with the currently logged-in user from the database and sends them to the client as a JSON response, sorted by date in descending order. The auth middleware ensures that only logged-in users can access this endpoint.

code reference is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Contact-Modals-And-Contacts-Route/backend/models/Contact.js)

## trying the code on postman
to test the get/contacts api , if you send a request without x-auth-token in the header you will have the following message

<img width="748" alt="Screenshot 2023-07-05 at 12 55 30 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/5a37ff2a-6823-4a98-84f4-cb8d295916b4">

since get all contacts need authorization using the auth, jwt token, you need to login to have a token, then pass this token in the headers of a parameter x-auth-tokem 

using the api/users post method to login to have a token
<img width="1221" alt="Screenshot 2023-07-05 at 12 57 16 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/1122ec5f-5ed6-4a08-a109-62aa185727b2">

pass the received token on the headers and send the request you will find the following empty array, since we didn't add any contacts for now

<img width="957" alt="Screenshot 2023-07-05 at 1 00 27 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/35c37227-5a93-41fe-976a-d77098ea8953">

you can find the postman collection here 
[Contact Model & Get Contacts Route.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11956651/Contact.Model.Get.Contacts.Route.postman_collection.json.zip)


[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)