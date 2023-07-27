## Working with authReducer.js

now we can fill the authReducer.js in the context folder

```javascript
+import {
  REGISTER_SUCCESS,
  REGISTER_FAIL,
  USER_LOADED,
  AUTH_ERROR,
  LOGIN_SUCCESS,
  LOGIN_FAIL,
  LOGOUT,
  CLEAR_ERRORS
} from '../types';

const authReducer = (state, action) => {
  switch (action.type) {
    case REGISTER_SUCCESS:
      localStorage.setItem('token',action.payload.token)
      return {
        ...state,
        ...action.payload,
        isAuthenticated: true,
        loading: false
      };
    case REGISTER_FAIL:
      localStorage.removeItem('token');
      return {
        ...state,
        token:null,
        loading:false,
        user:null,
        error:action.payload
      }
    case CLEAR_ERRORS:
      return {
        ...state,
        error:null
      };

    default:
      throw new Error(`Unsupported type of: ${action.type}`);
  }
};

export default authReducer;
```

##@ explaining this `authReducer` function

This `authReducer` is a function that handles changes to an application's state, particularly concerning user authentication. It's used in the context of React's useReducer hook, a more advanced alternative to the useState hook that gives you more control over complex state logic.

The reducer function accepts two parameters: 

1. `state`: the current state of the application.
2. `action`: an object containing a `type` and optionally a `payload`, which contains new data.

The `action.type` describes what kind of state change you want to make. Based on this `action.type`, the reducer decides how to change the state.

Let's take a look at each case in your `switch` statement:

- `REGISTER_SUCCESS`: This case is triggered when a user registration has succeeded. The user's token is stored in the local storage and added to the state. The state is also updated to mark that the user is authenticated (`isAuthenticated: true`), and the loading status is set to `false`.

- `REGISTER_FAIL`: This case is triggered when a user registration has failed. The user's token is removed from local storage and the `token`, `user`, and `error` values in the state are updated accordingly.

- `CLEAR_ERRORS`: This case is used to clear any error messages from the state.

The `default` case throws an error when the `action.type` doesn't match any of the cases defined in the reducer. This is a common practice to help catch bugs where an action might be dispatched with an incorrect or misspelled type.

Please note that the authReducer is not handling all the types imported at the top of the file (like `USER_LOADED`, `AUTH_ERROR`, `LOGIN_SUCCESS`, `LOGIN_FAIL`, `LOGOUT`). You might want to add these case handling according to your requirements.

## using axios in AuthState and Creating the Reigster User Method

now it is the time to create the regiser user method in the AuthState.js

1. import axios
```javascript
import axios from 'axios';
```

2. below Register User comment add the following method

```javascript
const register = async formData => {
    const config = {
        headers: {
            'Content-Type': 'application/json'
        }
    }

    try {
        const res = await axios.post('/api/users', formData, config);
        dispatch({
            type: REGISTER_SUCCESS,
            payload: res.data
        });
    }
    catch(err) {
        dispatch({
            type: REGISTER_FAIL,
            payload: err.response.data.msg
        });
    }
  }
```

prepare other methods by adding some console.log for those 

```javascript
  // Load User
  const loadUser = () => console.log('loaduser');

 // Login User
  const loginUser = () => console.log('loginuser');

  // Logout
  const logoutUser = () => console.log('logoutuser');

  // Clear Errors
  
  const clearErrors = () => console.log('clearErrors');
```

as always don't forget to add the provider of the new methods in the state

```javascript
<AuthContext.Provider value={{
        loading: state.loading,
        user: state.user,
        error: state.error,
        register,
        loadUser,
        loginUser,
        logoutUser,
        clearErrors
    }}>
      {props.children}
    </AuthContext.Provider>
```

## Consume the register method in Register.js

in the Register.js component import the following

```javascript
import React, { useContext, useEffect, useState } from 'react';
import AuthContext from '../../context/auth/authContext';
```

in the register component consume the context 
```javascript
 const authContext = useContext(AuthContext);
```

extract the methods from the context and consume them in a useeffect on error change
```javascript
 const { register, error, clearErrors } = authContext;

  useEffect(() => {
    if(error === 'User already exists') {
      setAlert(error, 'danger');
      clearErrors();
    }
  },[error])
```

replace the console.log('register submit') with the proper method of the context api
```javascript
    register({
      name,
      email,
      password
    })
```
you may find the updated files changes [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/7c5369e46fa843a8998bae194425e1ab83a75bef)