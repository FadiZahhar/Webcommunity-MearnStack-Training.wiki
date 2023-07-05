## what to do
this is the final section of the back end,
you need to continue the backend\routes\contacts.js in creating the update and delete api

1. go to backend\routes\contacts.js and add the following code replacing the edit and delete api

```javascript
// @route   PUT api/contacts:id
// @desc    Update contact
// @access Private
router.put('/:id', auth, async  (req,res) => {
    const { name, email, phone, type } = req.body;

    // build contact object
    const contactFields = {};
    if(name) contactFields.name = name;
    if(email) contactFields.email = email;
    if(phone) contactFields.phone = phone;
    if(type) contactFields.type = type;

    try {
        let contact = await Contact.findById(req.params.id);

        if(!contact) return res.status(404).json({msg: 'Contact not found' });

        // Make sure user owns contact
        if(contact.user.toString() !== req.user.id) {
            return res.status(401).json({ msg: 'Not authorized' });
        }

        contact = await Contact.findByIdAndUpdate(req.params.id, 
            { $set: contactFields}, 
            {new:true});

            res.json(contact);
    } catch (err) {
        console.error(err.message);
        res.status(500).send('Server Error');
    }

});

// @route   DELETE api/contacts:id
// @desc    Delete contact
// @access Private
router.delete('/:id', auth, async (req,res) => {

    try {
        let contact = await Contact.findById(req.params.id);

        if(!contact) return res.status(404).json({msg: 'Contact not found' });

        // Make sure user owns contact
        if(contact.user.toString() !== req.user.id) {
            return res.status(401).json({ msg: 'Not authorized' });
        }

       await Contact.findByIdAndRemove(req.params.id);

       res.json({msg:'Contact removed'})
    } catch (err) {
        console.error(err.message);
        res.status(500).send('Server Error');
    }
});
```

## explaining the code

The code you provided consists of two Express.js router endpoints: a PUT endpoint and a DELETE endpoint. Both endpoints are associated with specific contact IDs and are used to update and delete contacts, respectively.

1. **PUT Endpoint (`router.put('/:id', auth, async  (req,res) => {...}`):** 

    - This code is defining a PUT endpoint at '/:id' of your router, where ':id' is a route parameter that will be replaced by the ID of the contact you want to update. The `auth` middleware is used to authenticate the user making the request.
    
    - It first destructures the `name`, `email`, `phone`, and `type` fields from `req.body` which are the updated values that the user wants to assign to the contact.

    - It then builds a `contactFields` object, which contains all the fields that the user wants to update.

    - In the try-catch block, it uses `Contact.findById` to find the contact with the provided ID in the MongoDB database. If no such contact exists, it sends a 404 status code (Not Found) with a message 'Contact not found'.

    - It then checks if the user making the request is the same user who created the contact (`contact.user.toString() !== req.user.id`). If not, it sends a 401 status code (Unauthorized) with a message 'Not authorized'.

    - If the user is authorized, it uses `Contact.findByIdAndUpdate` to update the contact in the database. The `$set` operation replaces the value of a field with the specified value. `{new: true}` option is used to return the modified document rather than the original.

    - Finally, it sends a JSON response containing the updated contact.

2. **DELETE Endpoint (`router.delete('/:id', auth, async (req,res) => {...}`):**

    - This code defines a DELETE endpoint at '/:id' of your router, where ':id' is a route parameter that will be replaced by the ID of the contact you want to delete. The `auth` middleware is used to authenticate the user making the request.

    - In the try-catch block, it uses `Contact.findById` to find the contact with the provided ID in the MongoDB database. If no such contact exists, it sends a 404 status code (Not Found) with a message 'Contact not found'.

    - It then checks if the user making the request is the same user who created the contact (`contact.user.toString() !== req.user.id`). If not, it sends a 401 status code (Unauthorized) with a message 'Not authorized'.

    - If the user is authorized, it uses `Contact.findByIdAndRemove` to delete the contact from the database.

    - Finally, it sends a JSON response with a message indicating that the contact was removed.

In both endpoints, the try-catch blocks are used for error handling. If an error occurs, the error message is logged to the console and a 500 status code (Internal Server Error) with a message 'Server Error' is sent to the client.

code reference is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Contct-Update-And-Delete-Routes/backend/routes/contacts.js)

## trying the endpoints using postman

to be able to test the update put /api/contacts

you need to make sure that the headers have the Content-Types as application/json and the user-auth-token with the loged in user

<img width="847" alt="Screenshot 2023-07-05 at 2 25 51 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/0572fa54-2a78-42d6-96d2-cc9d57249215">

in the /api/contact you need to add the /id in our case the created user with the id of 64a543381e88731ee9d60347

<img width="350" alt="Screenshot 2023-07-05 at 2 24 58 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/c4d06473-0447-437e-97d9-6cb421717423">

you may select what field you want to update on the body, in our case we will update the phone number

```json
{
    "phone":"961-3-706664"
}
```

<img width="715" alt="Screenshot 2023-07-05 at 2 27 58 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/0766407f-1bfa-44f1-975e-684fa3413039">

once you send the request an updated values will be shown with the new updated phone number

to delete a record and user /api/contacts/:id you may do the same steps of the update, but no need to add any value on the body,
the output of the delete will be the following

<img width="864" alt="Screenshot 2023-07-05 at 2 29 08 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/83bf98ff-cb19-4b75-8fc5-6283a54e77db">

you may find the postman collection here 
[Contact Update & Delete Routes.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11957419/Contact.Update.Delete.Routes.postman_collection.json.zip)


[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)