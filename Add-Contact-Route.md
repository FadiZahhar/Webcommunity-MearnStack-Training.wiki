## Idea behind.
The idea here is create the Add and Edit contact api routes

1. in the backend\routes\contacts.js

change the router.post to the following code

```javascript
// @route   POST api/contacts
// @desc    Add new contact
// @access Private
router.post('/', [auth, [
    check('name','Name is required')
    .not()
    .isEmpty()
]], async (req,res) => {
    const errors = validationResult(req);
    if(!errors.isEmpty()) {
        return res.status(400).json({errors: errors.array()});
    }

    const { name, email, phone, type} = req.body;

    try {
        const newContact = new Contact({
            name,
            email,
            phone,
            type,
            user: req.user.id
        });

        const contact = await newContact.save();

        res.json(contact);
    } catch(err) {
        console.error(err.message);
        res.status(500).send('Server Error');
    }
});
```

## explaining the add contact api
This code is setting up a POST endpoint in an Express.js server that allows authenticated users to add new contacts. Here's what each part of the code is doing:

1. `router.post('/', [auth, [...]], async (req,res) => {...}`: This defines a POST endpoint at the root route ('/') of your router. The `auth` middleware function is executed first for authentication purposes.

2. `auth`: This middleware function authenticates the user by verifying a JSON Web Token (JWT) that the client should include in the request headers. If the token is valid, the user's details are attached to the `req.user` object. If not, the request is rejected.

3. `check('name','Name is required').not().isEmpty()`: This line uses the `check` middleware from the `express-validator` package to validate the 'name' field in the request body. It checks to ensure that the 'name' field is not empty.

4. `const errors = validationResult(req); if(!errors.isEmpty()) {...}`: This code checks if any validation errors were caught by the `check` middleware. If there are any errors, it sends a response to the client with a 400 status code (Bad Request) and an array of the errors.

5. `const { name, email, phone, type} = req.body;`: This line extracts 'name', 'email', 'phone', and 'type' from the request body.

6. `const newContact = new Contact({...});`: This line creates a new contact instance using the `Contact` model. The new contact's fields are set using the values extracted from the request body, and the 'user' field is set using `req.user.id`.

7. `const contact = await newContact.save();`: This line saves the new contact to the MongoDB database. The `save` method returns a promise that resolves with the saved document, and `await` is used to pause execution of the function until the promise is resolved.

8. `res.json(contact);`: This line sends a response to the client with the saved contact data in JSON format.

9. The `try...catch` block is used for error handling. If an error occurs when trying to save the new contact to the database, the error message is logged to the console and a response with a 500 status code (Internal Server Error) and a 'Server Error' message is sent to the client.

In summary, this endpoint allows an authenticated user to add a new contact to the database. The contact's 'name' field is validated to ensure it is not empty, and if the contact data is valid and the contact is saved successfully, the saved contact data is sent back to the client.

you can find the code reference [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Add-Contact-Route/backend/routes/contacts.js)

## testing the add contact api in postman
in progress

[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)