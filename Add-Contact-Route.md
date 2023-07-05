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
to be able to test the api/contacts post method to add a new contact

you need to make sure that the headers have 2 parameters

1. the Content-type = application/json
2. the x-auth-token = to the logged in user token

in case any of these headers are missing you may not proceed with the test

<img width="931" alt="Screenshot 2023-07-05 at 1 16 35 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/ac47d04b-9093-4928-814a-cfc0eff70947">

also you may fill the body as following

```json
{
    "name":"Fadi Zahhar",
    "email":"info@wmvp.dev",
    "phone": "961-3-706663",
    "type": "professional"
}
```
the output will be like this
<img width="711" alt="Screenshot 2023-07-05 at 1 16 25 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/b5ba7067-4dbd-40b2-b18a-3c7a6cbbc5e6">

if you changed the body like the following as example without the type parameter, the default type should be personal
```json
{
    "name":"newname",
    "email":"fnzahhar@gmail.com",
    "phone": "961-3-706664",
}
```
the output will be like this

<img width="527" alt="Screenshot 2023-07-05 at 1 17 38 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/ca9f16df-08a6-4389-a9db-aaa44bd55cad">

you may find the postman collection here 
[Add Contact Route.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11956822/Add.Contact.Route.postman_collection.json.zip)


[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)