## Creating the Alert Context

1. in the context folder create a new folder name it alert
2. create 3 usual files (alertContext.js, alertReducer.js, AlertState.js)

### inside alertContext.js

```javascript
import { createContext } from 'react';

const alertContext = createContext();

export default alertContext;

```

### inside the reducer

```javascrit
import { SET_ALERT, REMOVE_ALERT } from '../types';

const alertReducer = (state, action) => {
  switch (action.type) {
    case SET_ALERT:
      return [...state, action.payload];
    case REMOVE_ALERT:
      return state.filter((alert) => alert.id !== action.payload);
    default:
      return state;
  }
};

export default alertReducer;

```

#### explaining the reducer 
The provided code defines a reducer function (`alertReducer`), which is typically used with the `useReducer` hook in React for state management.

A reducer is a pure function that takes the current state and an action, and returns the new state based on the action type. 

Here's a breakdown of the provided `alertReducer`:

1. `import { SET_ALERT, REMOVE_ALERT } from '../types';`: This line imports the `SET_ALERT` and `REMOVE_ALERT` constants from the `../types` file. These constants are used to identify the types of actions that can be dispatched to the reducer.

2. `const alertReducer = (state, action) => {...}`: Here, `alertReducer` is a function that takes two arguments: the current `state` and an `action`. The `state` is expected to be an array of alerts. The `action` is an object that represents what happened, typically having a `type` field that indicates the type of action being performed, and a `payload` field that includes any data related to the action.

3. `switch (action.type) {...}`: The `switch` statement checks the type of the action that was dispatched.

4. `case SET_ALERT: return [...state, action.payload];`: If an action with the type `SET_ALERT` is dispatched, the reducer returns a new state which is a copy of the current state with the action's payload (a new alert) added to it.

5. `case REMOVE_ALERT: return state.filter((alert) => alert.id !== action.payload);`: If an action with the type `REMOVE_ALERT` is dispatched, the reducer returns a new state which is the result of filtering out the alert with an id matching the action's payload from the current state.

6. `default: return state;`: If an action is dispatched that doesn't match any of the defined types, the reducer returns the current state unchanged.

7. `export default alertReducer;`: The `alertReducer` is exported so that it can be used elsewhere in the application.

In summary, this `alertReducer` function manages a list of alerts. It can add new alerts (using the `SET_ALERT` action) or remove existing alerts (using the `REMOVE_ALERT` action).

### working with the state

```javascript
import React, { useReducer } from 'react';
import { v4 as uuidv4 } from 'uuid';
import AlertContext from './alertContext';
import alertReducer from './alertReducer';
import {SET_ALERT, REMOVE_ALERT} from '../types';

const AlertState = props => {
  const initialState = [];

  const [state, dispatch] = useReducer(alertReducer, initialState);

  // Set Alert
  const setAlert = (msg, type, timeout = 5000) => {
    const id = uuidv4();
    dispatch({
      type: SET_ALERT,
      payload: {msg, type, id},
    });

    setTimeout(() => dispatch({type: REMOVE_ALERT, payload: id}), timeout);
  };

  return (
    <AlertContext.Provider
      value={{
        alerts: state,
        setAlert,
      }}>
      {props.children}
    </AlertContext.Provider>
  );
};

export default AlertState;

```

#### explaining the state

The provided code defines a `AlertState` component, a context provider in React that provides a mechanism for child components to have access to shared state without having to pass props down manually at every level.

Here's a breakdown of the `AlertState` component:

1. `import React, { useReducer } from 'react';`: This line imports the `React` library and the `useReducer` hook. `useReducer` is a hook that is typically used for state management in complex cases where there are multiple sub-values or when the next state depends on the previous one.

2. `import { v4 as uuidv4 } from 'uuid';`: This line imports the `v4` function from the `uuid` library and renames it as `uuidv4`. `uuidv4` generates a unique id, which is used to create unique identifiers for alerts.

3. `const initialState = [];`: Here, an initial state for the `useReducer` hook is defined. In this case, it is an empty array, which indicates that there are no alerts initially.

4. `const [state, dispatch] = useReducer(alertReducer, initialState);`: The `useReducer` hook is called with the `alertReducer` function and the `initialState`. This returns the current `state` (which is an array of alerts) and a `dispatch` function (which can be used to dispatch actions to the `alertReducer`).

5. `const setAlert = (msg, type, timeout = 5000) => {...};`: The `setAlert` function is defined. This function dispatches a `SET_ALERT` action with a payload that includes a message, a type, and a unique id for the alert. It then dispatches a `REMOVE_ALERT` action after a timeout (defaulting to 5 seconds) to remove the alert.

6. `return (<AlertContext.Provider value={{...}}>{props.children}</AlertContext.Provider>);`: The `AlertState` component renders an `AlertContext.Provider`, which allows all child components to have access to the `alerts` state and the `setAlert` function. This is done via the `value` prop on the Provider.

7. `export default AlertState;`: The `AlertState` component is exported, so that it can be used as a Provider at a higher level in the application.

In summary, this `AlertState` component provides a way for child components to access and manipulate a shared state of alerts. This state can be updated by dispatching actions to the `alertReducer`, and changes in state will be automatically propagated to all components that consume the `AlertContext`.

### preparing the Alert.js Component

inside the frontend/src/components/layout create a new file name it Alert.js

inside the Alert.js add the following code

```javascript
import React, { useContext } from 'react';
import AlertContext from '../../context/alert/alertContext';

const Alerts = () => {
  const alertContext = useContext(AlertContext);

  return (
    alertContext.alerts.length > 0 &&
    alertContext.alerts.map(alert => (
      <div key={alert.id} className={`alert alert-${alert.type}`}>
        <i className='fas fa-info-circle' /> {alert.msg}
      </div>
    ))
  );
};

export default Alerts;

```

#### Alert.js explained

The provided code defines a React functional component named `Alerts`. This component is used to display alert messages that are stored in the `AlertContext`.

Here's a breakdown of the `Alerts` component:

1. `import React, { useContext } from 'react';`: This line imports the `React` library and the `useContext` hook. The `useContext` hook is a built-in hook in React that allows you to directly access the value of a context.

2. `import AlertContext from '../../context/alert/alertContext';`: This line imports the `AlertContext`, which is a context that is likely used to store and provide access to alert messages across the app.

3. `const alertContext = useContext(AlertContext);`: Here, the `useContext` hook is used with `AlertContext` to create a variable `alertContext` that holds the current value of `AlertContext`.

4. The `return` statement is using a logical AND (`&&`) operator to conditionally render the alerts. If `alertContext.alerts.length > 0` is true (meaning there are alerts to show), it maps over `alertContext.alerts` and returns a div for each alert. This div contains the alert message and has a class name that includes the alert type. If `alertContext.alerts.length > 0` is false (meaning there are no alerts to show), it doesn't render anything.

5. Each div has a `key` prop with a value of `alert.id`. This is necessary when creating a list of elements in React. It helps React identify which items have changed, are added, or are removed, and it needs to be a unique identifier.

6. Inside the div, an icon is displayed using the `<i>` tag, followed by the alert message (`alert.msg`).

7. Finally, the `Alerts` component is exported for use elsewhere in the application.

In summary, this `Alerts` component is responsible for displaying alert messages that are stored in the `AlertContext`.

### Wrapping the AlertState on App.js

it is not the first time you use context and you should know by now that you need to wrap it between components

this is the final App.js at this state

```javascript
import React, {Fragment } from 'react';
import { BrowserRouter, Route, Routes } from 'react-router-dom';
import Navbar from './components/layout/NavBar';
import Home from './components/pages/Home';
import About from './components/pages/About';
import Register from './components/auth/Register';
import Login from './components/auth/Login';
import Alerts from './components/layout/Alerts';

import ContactState from './context/contact/ContactState';
import AuthState from './context/auth/AuthState';
import AlertState from './context/alert/AlertState';
import './App.css';

const App = () => {
  return (
    <AuthState>
    <ContactState>
      <AlertState>
    <BrowserRouter>
      <Fragment>
       <Navbar />
       <div className="container">
        <Alerts />
       <Routes>
          <Route exact path='/' Component={Home} />
          <Route exact path='/about' Component={About} />
          <Route exact path='/register' Component={Register} />
          <Route exact path='/login' Component={Login} />
        </Routes>
       </div>
      </Fragment>
    </BrowserRouter>
    </AlertState>
    </ContactState>
    </AuthState>
  );
};

export default App;

```

as you noticed that AlertState was wrapped before the BrowserRouter

### Consuming the Alert inside Register.js

inside the Register.js import the following

```javascript
import React, { useContext, useState } from 'react';
import AlertContext from '../../context/alert/alertContext';
```

in the register method use the cpntext and set the aller

```javascript
  const alertContext = useContext(AlertContext);

  const {setAlert} = alertContext;
```

on the submit method add the following condition to set the Alert

```javascript
if(name === '' || email === '' || password === '') {
      setAlert('Please enter all fields', 'danger');
    }
    else if (password !== password2) {
      setAlert('Passwords do not match','danger');
    }
```

you can compare the last section and the current section of code changes [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/d93a8e549023917529a81489afd6169be5ef0f05)