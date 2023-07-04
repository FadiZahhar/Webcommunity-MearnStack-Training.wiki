## Summary

This block of code is generating a JSON Web Token (JWT) for a user. JWTs are a method for securely transmitting information between parties as a JSON object. They are often used for authorization purposes. Here's what each part of the code is doing:

```javascript
const payload = {
    user: {
        id: user.id
    }
}
```
The `payload` is the data that you want to include in the token. In this case, the `payload` is an object that contains a `user` object, which in turn contains an `id` property. The `id` is set to `user.id`, presumably the ID of the user for whom the token is being created.

```javascript
jwt.sign(payload, config.get('jwtSecret'), {
    expiresIn: 360000
},
```
The `jwt.sign()` method is used to create a new JWT. The first argument is the `payload` you want to sign. 

The second argument is the secret key for signing the token. In this case, the secret key is being retrieved from your configuration using `config.get('jwtSecret')`. This secret is necessary to ensure that the token is valid and has not been tampered with.

The third argument is an options object where you can set additional JWT options. Here, `expiresIn: 360000` is used to set the token to expire in 360,000 seconds (or 100 hours). 

```javascript
(err, token) => {
    if(err) throw err;
    res.json({token});
}
);
```
The fourth argument to `jwt.sign()` is a callback function which gets executed after the JWT is created. If an error occurred during the token creation, this function will throw the error. If no error occurred, it will send the created JWT back to the client as a JSON response.

Overall, this code is creating a JWT that includes the user's ID in its payload and sending that token back to the client. The client can then use this token to authenticate subsequent requests.

## Step by step implementation

last time we added the following code on the routes/users.js 

```javascript
    const {name, email, password } = req.body;
    try {
        let user = await User.findOne({email});

        if(user) {
            return res.status(400).json({msg: 'User already exists'});
        }

        // create an instance of user using the user modal
        user = new User({
            name,
            email,
            password
        });

        const salt = await bcrypt.genSalt(10);

        user.password = await bcrypt.hash(password, salt);

        await user.save();
        // temperory message to test it out
        res.send('User saved'); 
    }
    catch(err) {
        console.error(err.message);
        res.status(500).send('Server Error');
    }
```

to continue you need to do the following

1. add a jwtSecret in the backend\config\default.json

```json
{
    "mongoURI": "mongodb+srv://fnzahhar:P@ssword@123@cluster0.mqnpp.mongodb.net/",
    "jwtSecret": "secret"
}
```

2. import the jwt library and the config file at the top

```javascript
const router = express.Router();
const bcrypt = require('bcryptjs');
// new code to add in the routes/users.js
const jwt = require('jsonwebtoken');
const config = require('config');
```

3. remove the temporary message User Saved

```javascript
// temperory message to test it out
        res.send('User saved');
```

4. replaced with a payload variable
```javascript
const payload = {
    user: {
        id: user.id
    }
}
```
The payload is the data that you want to include in the token. In this case, the payload is an object that contains a user object, which in turn contains an id property. The id is set to user.id, presumably the ID of the user for whom the token is being created.

5. create the jwt by using the following method

```javascript
jwt.sign(payload, config.get('jwtSecret'), {
    expiresIn: 360000
},
```
The jwt.sign() method is used to create a new JWT. The first argument is the payload you want to sign.

The second argument is the secret key for signing the token. In this case, the secret key is being retrieved from your configuration using config.get('jwtSecret'). This secret is necessary to ensure that the token is valid and has not been tampered with.

The third argument is an options object where you can set additional JWT options. Here, expiresIn: 360000 is used to set the token to expire in 360,000 seconds (or 100 hours).

6. add the catch error method at the end

```javascript
(err, token) => {
    if(err) throw err;
    res.json({token});
}
);
```

The fourth argument to jwt.sign() is a callback function which gets executed after the JWT is created. If an error occurred during the token creation, this function will throw the error. If no error occurred, it will send the created JWT back to the client as a JSON response.

the jwt.sign complete code is the following 
```javascript
jwt.sign(payload, config.get('jwtSecret'),{
            expiresIn: 360000
        },
        (err,token) => {
            if(err) throw err;
            res.json({token});
        }
        );
```

reference of the code is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Create-And-Respond-With-Json-Web-Token/backend/routes/users.js)

## Results output to test code is worked.

if you tried the user post to register a user, you will find a token as an output

<img width="1204" alt="Screenshot 2023-07-04 at 6 42 05 PM" src="https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/fa5043df-aa78-44e6-b15c-52214cfd7c34">

you may find the postman collection here
[Create-&-Respond-With-JSON-Web-Token.postman_collection.json.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/11950945/Create-.-Respond-With-JSON-Web-Token.postman_collection.json.zip)


[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)