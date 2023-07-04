## Summary
This is a typical function to handle a user registration request in a Node.js server using Express, Mongoose, and bcrypt.

```javascript
// destructuring assignment from the request body
const { name, email, password } = req.body;
```

This line is extracting the name, email, and password fields from req.body. This assumes that the client sent a request with these fields in the request body.

```javascript
try {
    let user = await User.findOne({email});
```
Here, the code is querying the database for a user with the provided email. User is assumed to be a Mongoose model representing users in the database.

```javascript
    if(user) {
        return res.status(400).json({msg: 'User already exists'});
    }
```
If a user is found with the provided email, the function sends a response with a 400 status code (which generally indicates a bad request), and a JSON object containing an error message saying the user already exists.

```javascript
    user = new User({
        name,
        email,
        password
    });
```
If no existing user was found with the provided email, it creates a new instance of the User model with the provided name, email, and password.

```javascript
    const salt = await bcrypt.genSalt(10);

    user.password = await bcrypt.hash(password, salt);
```
Here, it's generating a salt using bcrypt and then hashing the provided password with this salt. This hashed password is then assigned to the password field of the user instance. Salting and hashing the password like this is a common way to store passwords securely.

```javascript
    await user.save();
```
This line is saving the new user instance to the database.

```javascript
    res.send('User saved'); 
}
catch(err) {
    console.error(err.message);
    res.status(500).send('Server Error');
}
```
Finally, the function sends a response saying the user was saved. If there was any error at any point in the try block, the function catches it, logs the error message, and sends a response with a 500 status code (which indicates a server error) and a message saying "Server Error".

Overall, this function is designed to handle a user registration request: it checks if a user with the provided email already exists, creates a new user with the provided details if not, hashes the provided password, and saves the new user to the database.

## Step by step implementation

last time we stoped at the users.js in the route folder on the following code

```javascript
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
```

now to proceed with the hashing password with bycript we need to do the following.

1. remove the final line res.send('passed'); and add start by destructing the request body

```javascript
// destructuring assignment from the request body
const { name, email, password } = req.body;
```

2. query the user by email using the model User.findOne method (Mongoose model representing users in the database) , as a best practice always use try catch block.

```javascript
try {
    let user = await User.findOne({email});
```

3. check if user exist, if true return a 400 status with a message User already exists

```javascript
    if(user) {
        return res.status(400).json({msg: 'User already exists'});
    }
```

4. If no existing user was found with the provided email, it creates a new instance of the User model with the provided name, email, and password.

```javascript
    const salt = await bcrypt.genSalt(10);

    user.password = await bcrypt.hash(password, salt);
```

5. save the user to the database

```javascript
    await user.save();
```

6. send a message to the client that used saved, and continue with catch error to console the error message and send a 500 status in case any error accured

```javascript
    res.send('User saved'); 
}
catch(err) {
    console.error(err.message);
    res.status(500).send('Server Error');
}

```
reference for code is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/tree/Hash-Password-And-RegisterRoute);

## Results output to test code is worked.
if you tried the code for once you will find the following results.

<img width="785" alt="Screenshot 2023-07-04 at 6 31 26 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/c46af07b-4fcc-4ce4-a369-bc89ce310337">

if you send the same request for the next time this is the result

<img width="709" alt="Screenshot 2023-07-04 at 6 31 42 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/ff1794e5-c24a-48fa-9ffb-487a34b1b7b0">


you may download the postman collection here
[Hash-Password-And-Register-Routes.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11950821/Hash-Password-And-Register-Routes.postman_collection.json.zip)


[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)