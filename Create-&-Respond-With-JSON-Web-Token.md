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

## Results output to test code is worked.

[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)