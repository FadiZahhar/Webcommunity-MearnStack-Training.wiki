## Preparing the context Folder and files

1. **Creating the Context Folder**: Inside your `src` folder, create a new folder and name it `context`. The `context` folder will be used to store files related to the context API of React.

2. **Creating the Contact Folder**: Inside your newly created `context` folder, create another folder and name it `contact`. The `contact` folder will contain files related to your contact context.

3. **Creating `contactContext.js`, `contactReducer.js`, and `ContactState.js`**: Inside the `contact` folder, create three new JavaScript files: `contactContext.js`, `contactReducer.js`, and `ContactState.js`. Here's what each of these files will be used for:

   - `contactContext.js`: This file will create a new context for contacts using React's `createContext` method. This context will provide a way to pass data through the component tree without having to pass props down manually at every level.

   - `contactReducer.js`: This file will define a reducer for actions related to contacts. A reducer is a function that determines changes to an application’s state.

   - `ContactState.js`: This file will maintain the state and dispatch functions for the contact context.

4. **Creating `types.js`**: Finally, go back to the `context` folder and create a file named `types.js`. This file will contain constants for your action types that will be used with your contact reducer. 

Here's what your directory structure should look like after following these steps:

```
src
|-- context
    |-- contact
        |-- contactContext.js
        |-- contactReducer.js
        |-- ContactState.js
    |-- types.js
```

This structure will help you manage your application's state using React's context API and the reducer pattern. This can be a great alternative to using a state management library like Redux, especially for smaller applications or specific parts of larger applications.

## inside types.js

```javascript
export const GET_CONTACTS = 'GET_CONTACTS';
export const ADD_CONTACT = 'ADD_CONTACT';
export const DELETE_CONTACT = 'DELETE_CONTACT';
export const SET_CURRENT = 'SET_CURRENT';
export const CLEAR_CURRENT = 'CLEAR_CURRENT';
export const UPDATE_CONTACT = 'UPDATE_CONTACT';
export const FILTER_CONTACTS = 'FILTER_CONTACTS';
export const CLEAR_CONTACTS = 'CLEAR_CONTACTS';
export const CLEAR_FILTER = 'CLEAR_FILTER';
export const CONTACT_ERROR = 'CONTACT_ERROR';
export const SET_ALERT = 'SET_ALERT';
export const REMOVE_ALERT = 'REMOVE_ALERT';
```

### type.js explained

The code you've provided is likely from a `types.js` file or a similar file, which defines action types for a Redux or Context API setup in a React application. These action types are used to describe what's happening in the application. They are constants that will be used in the reducer function to perform the corresponding state transitions based on the actions dispatched. Let's go through each line:

1. `export const GET_CONTACTS = 'GET_CONTACTS';`: This constant is likely used to represent the action type for fetching all contacts from a server or local data.

2. `export const ADD_CONTACT = 'ADD_CONTACT';`: This is used to represent the action type for adding a new contact.

3. `export const DELETE_CONTACT = 'DELETE_CONTACT';`: This is used when deleting a contact.

4. `export const SET_CURRENT = 'SET_CURRENT';`: This could be used to set the current contact, likely for an edit or update operation.

5. `export const CLEAR_CURRENT = 'CLEAR_CURRENT';`: This action type is likely used to clear the current contact from the state after an update or other operation.

6. `export const UPDATE_CONTACT = 'UPDATE_CONTACT';`: This is used to represent the action type for updating a contact.

7. `export const FILTER_CONTACTS = 'FILTER_CONTACTS';`: This would be used to represent the action type for filtering the list of contacts based on certain criteria.

8. `export const CLEAR_CONTACTS = 'CLEAR_CONTACTS';`: This would clear the list of contacts from the state, maybe after a logout or similar operation.

9. `export const CLEAR_FILTER = 'CLEAR_FILTER';`: This is used to clear any active filters on the list of contacts.

10. `export const CONTACT_ERROR = 'CONTACT_ERROR';`: This represents an action type for handling errors related to contact operations.

11. `export const SET_ALERT = 'SET_ALERT';`: This could be used for showing alert messages to the user.

12. `export const REMOVE_ALERT = 'REMOVE_ALERT';`: This would be used to clear the alert message from the state.

Note that these constants themselves don't perform the actions they represent - they're used in the reducer to decide what happens to the state when actions are dispatched with these types, and in action creators to create the corresponding actions.

## inside contactContext.js

```javascript
import { createContext } from 'react';

const contactContext = createContext();

export default contactContext;
```

### contactContext.js explained

The Context API is a way to allow data to be shared between components without having to pass props down manually at every level.

1. `import { createContext } from 'react';`: This line imports the `createContext` function from React. `createContext` is a function that initializes a new context. 

2. `const contactContext = createContext();`: This line uses `createContext` to create a new context. This context object (`contactContext`) is what's used to share specific data across all levels of your application.

3. `export default contactContext;`: This line exports `contactContext` so it can be used by other components. This `contactContext` can now be imported in any component file and used to share state/data across the application using React's Context API. You can use it with the `Context.Provider` and `Context.Consumer` components (or the `useContext` hook) to share and access data in different parts of your component tree.

Note: When `createContext()` is called, it returns an object with two React components in it: a `Provider` and a `Consumer`. The `Provider` component is used higher in the tree and accepts a prop called `value`. Any deep component tree can access this `value` using the `Consumer` component. In function components, the `useContext` hook is used to consume the context value.

## inside the ContactState.js

```javascript
import React, {useReducer} from 'react';
import uuid from 'uuid';
import ContactContext from './contactContext';
import contactReducer from './contactReducer';
import {
    GET_CONTACTS,
    ADD_CONTACT,
    DELETE_CONTACT,
    SET_CURRENT,
    CLEAR_CURRENT,
    UPDATE_CONTACT,
    FILTER_CONTACTS,
    CLEAR_CONTACTS,
    CLEAR_FILTER
  } from '../types';

  const ContactState = props => {
    const initialState = {
        contacts:[
        {
            id: 1,
            name:'Jill Johnson',
            email:'jil@gmail.com',
            phone:'111-111-1111',
            type:'personal'
        },
        {
            id: 2,
            name:'Sara Watson',
            email:'sara@gmail.com',
            phone:'222-222-2222',
            type:'personal'
        },
        {
            id: 3,
            name:'Harry White',
            email:'sara@gmail.com',
            phone:'222-222-2222',
            type:'personal'
        },
    ]
    };

    const [state,dispatch] = useReducer(contactReducer, initialState);

    // Add Contact

    // Delete Contact

    // Set Current Contact

    // Clear Current Contact

    // Update Contact

    // Filter Contacts

    // Clear Filter

    return (
        <ContactContext.Provider value={{
            contacts: state.contactss
        }}>
            {props.children}
        </ContactContext.Provider>
    );
  }

  export default ContactState;
```

### ContactState.js explained

Sure, here's an explanation of the code you posted:

1. `import React, {useReducer} from 'react';`: This line imports React and the `useReducer` hook. `useReducer` is usually preferable to `useState` when you have complex state logic that involves multiple sub-values or when the next state depends on the previous one.

2. `import uuid from 'uuid';`: The `uuid` library is imported, which allows you to create unique identifiers. However, it doesn't seem to be used in the provided code snippet.

3. `import ContactContext from './contactContext';`: This imports the `ContactContext` you created using `createContext()`.

4. `import contactReducer from './contactReducer';`: This imports the `contactReducer` function which will handle changes to your state based on the dispatched actions.

5. Then, action types are imported from '../types'.

6. `const ContactState = props => { ... }`: This is the definition of your `ContactState` component which serves as the provider for the contact context in your application.

7. `const initialState = {...}`: The `initialState` object is defined, which is the starting point for your state.

8. `const [state,dispatch] = useReducer(contactReducer, initialState);`: The `useReducer` hook is used to manage your component's state. It takes your `contactReducer` and `initialState` as arguments and returns the current state (`state`) and a `dispatch` function.

9. The commented lines (e.g., `// Add Contact`, `// Delete Contact`, etc.) seem to be placeholders for functions that dispatch actions to your reducer to update your state.

10. The `return` statement includes the `ContactContext.Provider` which makes the contact state available to all child components. The value prop is set to the current state, making it accessible to all child components.

11. `{props.children}`: This line renders whatever is passed into `ContactState` as children. This is usually where you'd render the rest of your app, thus providing them access to your state.

12. `export default ContactState;`: The `ContactState` component is exported so it can be used elsewhere in the application.

Note that while the state (contacts) is provided to the component tree, there are no functions to update that state (like adding or deleting a contact). You would need to define these in your `ContactState` component and include them in your `value` prop for the `ContactContext.Provider` to actually change your state.

## Using the Contact Context in our app

update the app.js in importing the context and wrap it above all components

```javascript
import React, {Fragment } from 'react';
import { BrowserRouter, Route, Routes } from 'react-router-dom';
import Navbar from './components/layout/NavBar';
import Home from './components/pages/Home';
import About from './components/pages/About';

import ContactState from './context/contact/ContactState';
import './App.css';

const App = () => {
  return (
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
  );
};

export default App;

```

ContactState: This wraps the entire application and provides all the child components with access to the state and functions defined in ContactState, using the Context API.

code reference is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Contacts-Context-And-Global-State/frontend/src/context/contact/contactContext.js)