# setAuthToken.js

in the src/utils create a new file name it setAuthToken.js

```javascript
import axios from 'axios';

const setAuthToken = token => {
  if (token) {
    axios.defaults.headers.common['x-auth-token'] = token;
    localStorage.setItem('token', token);
  } else {
    delete axios.defaults.headers.common['x-auth-token'];
    localStorage.removeItem('token');
  }
};

export default setAuthToken;
```

## explaining the hook method

the `setAuthToken` function is a utility that sets or removes a default authorization header for all HTTP requests made using Axios.

Axios is a popular, promise-based HTTP client that's often used in JavaScript applications to send asynchronous HTTP requests to REST endpoints.

Here's what's happening in the function:

- If a token is provided as an argument to `setAuthToken`:

  - It sets the token as a default 'x-auth-token' header for all future Axios HTTP requests. This means that whenever you use Axios to send an HTTP request, it will automatically include this header. This is useful for APIs that require authentication: once a user is logged in and you have a token, you can set this token as a default header, and all future requests will be authenticated.

  - It also stores the token in the browser's local storage. Local storage is a way to persist data across browser sessions. Storing the token here means that even if a user closes and reopens their browser, they can still be logged in, because the token is still available to be sent with future requests.

- If no token is provided as an argument to `setAuthToken`:

  - It removes the 'x-auth-token' header from Axios' defaults. This is useful for when a user logs out - you don't want future HTTP requests to be authenticated, as there is no longer a logged-in user.

  - It also removes the token from local storage, effectively logging the user out.

Remember, while storing tokens in local storage can be convenient, it is not without security risks. Tokens stored in local storage can be vulnerable to Cross-Site Scripting (XSS) attacks. Other methods such as storing tokens in HTTP-only cookies can provide added protection. Always consider the security implications for your specific project and use case.

## updating the authReducer USER_LOADED method and AUTH_ERROR
in the authReducer.js add the following action 

```javascript
    case USER_LOADED:
      return {
        ...state,
        isAuthenticated:true,
        loading:false,
        user: action.payload
      }
```

also update the fail action below the Register_Fail add the case AUTH_ERROR
```javascript
case REGISTER_FAIL:
    case AUTH_ERROR:
      localStorage.removeItem('token');
      return {
        ...state,
```

## updating the AuthState.js

1. import the setAuthToken util
```javascript
import setAuthToken from '../../utils/setAuthToken';
```

2. replace the Load user that output console log to the following code

```javascript
  const loadUser = async () => {
    if(localStorage.token) {
        setAuthToken(localStorage.token);
    }

    try {
        const res = await axios.get('/api/auth');
        dispatch({
            type: USER_LOADED, 
            payload: res.data
        });

        loadUser();
    } catch(err) {
        dispatch({type: AUTH_ERROR });
    }
  }
```

### explaining `loadUser` function

- The `loadUser` function is an asynchronous function, denoted by the `async` keyword. This allows the use of the `await` keyword inside the function, which pauses the execution of the function until a Promise is resolved or rejected.

- `if(localStorage.token)`: This line checks if a token is present in the local storage. If it is, it calls the `setAuthToken` function with the token as an argument. `setAuthToken` is a function that sets the default 'x-auth-token' header for all Axios requests to the token value. This is used for authentication of requests.

- The `try` block attempts to execute the code inside it. If an error occurs during the execution of this code, the `catch` block is executed instead.

- `const res = await axios.get('/api/auth');` sends a GET request to the '/api/auth' endpoint. Because this line of code is prepended with the `await` keyword, JavaScript will pause execution of the `loadUser` function until the request is completed and a response is received.

- Once the response is received, it is dispatched to the reducer with a type of `USER_LOADED` and a payload of the response data (`res.data`). This action usually means that the user data was successfully fetched, and the reducer would take this data and store it in the global state.

- `loadUser();` is called, which seems like a recursive call to `loadUser`. However, this line seems out of place and might lead to an infinite loop as `loadUser` keeps calling itself. This could be a mistake in the code. If the intention is to call `loadUser` after the dispatch, it should be done so in an appropriate useEffect hook or lifecycle method where necessary, and with the correct condition to stop the loop.

- The `catch` block is executed if an error is thrown in the `try` block. If an error occurs, it dispatches an action of type `AUTH_ERROR`. This action usually means that there was an error when trying to load the user data, so the reducer would handle this action by usually setting an error message in the global state.

This `loadUser` function is likely part of a larger context or component that provides user authentication functionality in a React application. It helps to load and set the user data into the global state which can be used across the application.

3. replace the clearErrors console log method with the following

```javascript
const clearErrors = () => dispatch({ type: CLEAR_ERRORS})
```

### Explaining the dispatch

The `clearErrors` function is dispatching an action to the reducer with the type `CLEAR_ERRORS`.

In the context of a React application using the useReducer hook or Redux for state management, dispatching an action is how you send specific instructions to the reducer function about what updates should be made to the state.

Here's a breakdown:

- `dispatch`: This function is provided by the useReducer hook (or the Redux store) and is used to send actions to the reducer.

- `{ type: CLEAR_ERRORS }`: This is the action being sent to the reducer. Actions are plain JavaScript objects that must have a `type` property, which indicates the type of action to be performed. The reducer will use this type to determine what updates should be made to the state.

So, when `clearErrors` is called, it sends an action of type `CLEAR_ERRORS` to the reducer. The reducer should then respond to this action by updating the state in a specific way, usually by clearing any error messages currently stored in the state.

The purpose of this function is typically to clear any error messages from the application state, possibly to clean up after an error has been handled or to reset the error state before a new operation is attempted.

## Updating the Files

### App.js

1. import setAuthToken util
2. consume the setAuthToken outside of the App component

```javascript
+import setAuthToken from './utils/setAuthToken';

import './App.css';

if(localStorage.token) {
  setAuthToken(localStorage);
}

const App = () => {
  return (
    <AuthState>
```

### Register.js
1. import Navigate component from react route
```javascript
import { Navigate } from 'react-router-dom';
```

2. bypass a props in the Register component
```javascript
const Register = props => {
```

3. extand the authContext method by adding clearErrors, isAuthenticated
```javascript
const { register, error, clearErrors, isAuthenticated } = authContext;
```

4. update the userEffect to be changed other than error, with isAuthenticated, props.history
```javascript
 useEffect(() => {
    if(error === 'User already exists') {
      setAlert(error, 'danger');
      clearErrors();
    }
    // eslint-disable-next-line
  },[error,isAuthenticated,props.history]);
```

5. put a condition to navigate to root in case the user is not authenticated
```javascript
if (isAuthenticated) return <Navigate to='/' />;
  return (
    <div className='form-container'>
      <h1>
```


### Home.js

1. import the missing 
```javascript
import React, { useContext, useEffect } from 'react'
import AuthContext from '../../context/auth/authContext';

```

2. add before the return the loadUser method using the useEffect
```javascript
  const authContext = useContext(AuthContext);
  const { loadUser } = authContext;

  useEffect(() => {
    loadUser();
    // eslint-disable-next-line
  },[])
```

you may compare the code [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/50d8c2fdf7d9c7ded79299bec48289969321b664)
