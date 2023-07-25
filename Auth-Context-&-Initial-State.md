we will crate a a foundational code setup for an authentication system in a React application, and its main purpose is to share and manage authentication-related global state across the application in a structured manner.

to start we need to create a folder in the context folder name it auth

inside this folder in case the files don't exist create the following 3 files

1. authContext.js
2. authReducer.js
3. AuthState.js

inside the authContext create the Context instance as following.

```javascript
import { createContext } from 'react';

const authContext = createContext();

export default authContext;
```

we will work on the reducer on the next section, for now prepare the AuthState.js in adding the following code

```javascript
import React, { useReducer, useContext, useEffect } from 'react';
import AuthContext from './authContext';
import authReducer from './authReducer';

import {
  REGISTER_SUCCESS,
  REGISTER_FAIL,
  USER_LOADED,
  AUTH_ERROR,
  LOGIN_SUCCESS,
  LOGIN_FAIL,
  LOGOUT,
  CLEAR_ERRORS
} from '../types';


// AuthState Provider Component

const AuthState = (props) => {
  const initialState = {
    token: localStorage.getItem('token'),
    isAuthenticated: null,
    loading: true,
    user: null,
    error: null
  };

  const [state, dispatch] = useReducer(authReducer, initialState);
  
  // Load User

  // Register User

  // Login User

  // Logout

  // Clear Errors
  

  return (
    <AuthContext.Provider value={{
        token: state.token,
        isAuthenticated: state.isAuthenticated,
        loading: state.loading,
        user: state.user,
        error: state.error,
    }}>
      {props.children}
    </AuthContext.Provider>
  );
};

export default AuthState;

```

## AuthState.js explained

This JavaScript code is for setting up an Authentication State using the Context API and the useReducer hook in a React application. Let me walk you through the code:

1. `import React, { useReducer, useContext, useEffect } from 'react';`: This line is importing the React library, as well as the `useReducer`, `useContext`, and `useEffect` hooks from the React library.

2. `import AuthContext from './authContext';`: This is importing a Context object from a local file named `authContext.js`. The context object will allow you to share global state across many components.

3. `import authReducer from './authReducer';`: This is importing a reducer function from a local file named `authReducer.js`. This reducer will be used with the `useReducer` hook to manage state changes in response to certain actions.

4. `import {...} from '../types';`: This is importing a set of constants that represent the different types of actions that can be dispatched to the reducer.

5. `const AuthState = (props) => {...}`: This is a functional component named `AuthState` that provides the context to other components. Inside this component, it initializes the state and provides some functions that can dispatch actions to the reducer. It is using the `useReducer` hook to create a `state` object and a `dispatch` function. The `state` object holds the current state, and the `dispatch` function is used to send actions to the reducer. These actions will determine how the state should change.

6. The `return` statement inside the `AuthState` component is using the Context's `Provider` to make the state and `dispatch` function available to all child components. Child components can access these values using the `useContext` hook.

This is a common pattern for managing complex state logic in a React application. This pattern is often used as an alternative to Redux when you want to have a more built-in state management solution. It is a part of what is often called "useReducer + useContext" state management pattern. Note that the code is incomplete, there are comments where action creators are supposed to be implemented: `// Load User`, `// Register User`, `// Login User`, `// Logout`, and `// Clear Errors`.

## Filling the issing types.js actions

make sure that the below REMOVE_ALERT action inside the frontend/src/context/types.js is filled properly with the missing actions 

```javascript
...
export const REMOVE_ALERT = 'REMOVE_ALERT';
export const REGISTER_SUCCESS = 'REGISTER_SUCCESS';
export const REGISTER_FAIL = 'REGISTER_FAIL';
export const USER_LOADED = 'USER_LOADED';
export const AUTH_ERROR = 'AUTH_ERROR';
export const LOGIN_SUCCESS = 'LOGIN_SUCCESS';
export const LOGIN_FAIL = 'LOGIN_FAIL';
export const LOGOUT = 'LOGOUT';
export const CLEAR_ERRORS = 'CLEAR_ERRORS';
```
## consume the AuthState in the app.js
you can consume the context api authState in wrapping the app.js as followin

```javascript
import React, {Fragment } from 'react';
import { BrowserRouter, Route, Routes } from 'react-router-dom';
import Navbar from './components/layout/NavBar';
import Home from './components/pages/Home';
import About from './components/pages/About';

import ContactState from './context/contact/ContactState';
// import the AuthState context api
import AuthState from './context/auth/AuthState';
import './App.css';

// wrap the AuthState as the top of the application
// all the sub components will inherit the functionality of the context
const App = () => {
  return (
    <AuthState>
    <ContactState>
    <BrowserRouter>
      <Fragment>
       <Navbar />
       <div className="container">
       <Routes>
          <Route exact path='/' Component={Home} />
          <Route path='/about' Component={About} />
        </Routes>
       </div>
      </Fragment>
    </BrowserRouter>
    </ContactState>
    </AuthState>
  );
};

export default App;

```
you can find core reference [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/bd90c33a599f6e8edaaf5d686895e0409838a742)