## Read From CRUD

The "Read" operation in a CRUD application refers to the process of retrieving data from a database or another persistent storage system. In the context of a web application, this typically involves making a GET request to a server-side application, which then fetches the data from the database and returns it to the client.

Let's take an example of reading contact data from an API using a React application:

```javascript
import React, { useEffect, useState } from "react";
import axios from 'axios';

const ContactList = () => {
    const [contacts, setContacts] = useState([]);

    useEffect(() => {
        const fetchData = async () => {
            try {
                const response = await axios.get('/api/contacts');
                setContacts(response.data);
            } catch (err) {
                console.error(err);
            }
        };

        fetchData();
    }, []);

    return (
        <div>
            {contacts.map(contact => (
                <div key={contact.id}>
                    <h2>{contact.name}</h2>
                    <p>{contact.email}</p>
                </div>
            ))}
        </div>
    );
};

export default ContactList;
```

Here's a breakdown of the key parts:

1. The `useState` hook is used to create a piece of state (`contacts`) to store the contact data. `setContacts` is the function we use to update this state.

2. The `useEffect` hook is used to run some code when the component mounts. The empty array (`[]`) as the second argument means this effect will only run once, similar to `componentDidMount` in a class component.

3. Inside `useEffect`, we define and call an asynchronous function `fetchData`. This is necessary because `useEffect` itself cannot be asynchronous.

4. Within `fetchData`, we use the `axios.get` function to send a GET request to the '/api/contacts' endpoint.

5. If the GET request is successful, the response data is stored in the `contacts` state variable by calling `setContacts`.

6. If there's an error with the request, it is logged to the console.

7. In the render method, we map over the `contacts` array to display each contact's name and email. 

Remember that the actual URL you'd use for the GET request and the fields you'd access in the response would depend on your specific API.

This example is quite basic and in a real-world application, you might have more complex state and error handling, possibly using a state management library like Redux or React Query.

## Back to our code
we will start from the State

1. fix contacts:null, instead of contacts:[] in the initial state
2. create the Get Contact method as following

```javascript
// Get Contacts
    const getContacts = async () => {
        try {
            const res = await axios.get('/api/contacts');

            dispatch({
                type: GET_CONTACTS,
                payload: res.data
            });
        } catch(err) {
            dispatch({
                type: CONTACT_ERROR,
                payload: err.response.msg
            });
        }
    }
```

### explaining the Get Contact method
The provided code is an example of an asynchronous function in JavaScript (more specifically in a React-Redux context), that fetches contact data from a server. Here's a detailed explanation:

```javascript
// Get Contacts
const getContacts = async () => {
```
This declares an asynchronous function named `getContacts`. The `async` keyword allows the function to be paused with the `await` keyword while waiting for a promise to resolve.

```javascript
    try {
        const res = await axios.get('/api/contacts');
```
Here, `axios.get('/api/contacts')` is used to send an HTTP GET request to the '/api/contacts' endpoint. This is done to retrieve the contacts from the server. The `await` keyword is used to pause execution of the function until the request is complete. The response from the request is then stored in the `res` constant.

```javascript
        dispatch({
            type: GET_CONTACTS,
            payload: res.data
        });
```
After receiving the response, an action is dispatched to the Redux store (assuming Redux is being used for state management). The action is an object that includes a `type` property and a `payload` property. The `type` property (`GET_CONTACTS`) is used by the Redux reducer to determine how to update the state. The `payload` property (`res.data`) contains the actual contact data that was returned from the server.

```javascript
    } catch(err) {
        dispatch({
            type: CONTACT_ERROR,
            payload: err.response.msg
        });
    }
```
If an error occurs at any point within the `try` block, execution will immediately shift to the `catch` block. This dispatches an action to the Redux store with a type of `CONTACT_ERROR` and a payload containing the error message returned from the server. This can be used to update the state in the store to indicate that an error occurred.

```javascript
}
```
This closes the `getContacts` function. 

In summary, the `getContacts` function sends a GET request to fetch contact data from the server and then dispatches an action to the Redux store with the response data (or an error message if an error occurred).

## Clear Contact method
add the following code for the Clear Contact method

```javascript
// Clear Contacts
    const clearContacts = () => {
        dispatch({ type: CLEAR_CONTACTS });
    }
```

### code explained
The function `clearContacts` is a simple function that is used to dispatch an action to the Redux store. Here's a breakdown of this piece of code:

```javascript
// Clear Contacts
const clearContacts = () => {
```
This is declaring a function named `clearContacts`. This function does not take any arguments.

```javascript
    dispatch({ type: CLEAR_CONTACTS });
```
The `dispatch` function is used to send an action to the Redux store. The action is an object with a `type` property. In Redux, an action is an object that describes what should change in your application's state. The `type` property is typically a string that gives the action a name, and it is used by the reducer function to determine how the state should be updated. 

In this case, the action has a type of `CLEAR_CONTACTS`. This suggests that when the reducer receives this action, it will clear or reset the contacts in the state. The specific behavior would be defined in the reducer function in response to this action type. 

```javascript
}
```
This line closes the `clearContacts` function. 

In summary, the `clearContacts` function dispatches an action of type `CLEAR_CONTACTS` to the Redux store, which should result in clearing the contacts from the application state, depending on how the reducer function is implemented to handle this action type.

don't forget to update your state provider at the end with the new methods

```javascript
            getContacts,
            clearContacts
        }}>
            {props.children}
        </ContactContext.Provider>
```

## Reducer updates
repeating , repeating , repeating make sure your reducer is updated as following

```javascript
CONTACT_ERROR,
    CLEAR_CONTACTS
  } from '../types';

 switch (action.type) {
        case GET_CONTACTS:
            return {
                ...state,
                contacts: action.payload,
                loading: false
            }
case CLEAR_CONTACTS:
            return {
                ...state,
                contacts: null,
                filtered: null,
                error: null,
                current: null
            }
```

## Update your Navbar.js
```javascript
import ContactContext from '../../context/contact/contactContext';

...

const Navbar = ({title, icon}) => {
    const authContext = useContext(AuthContext);
     // add the contact context to use it
    const contactContext = useContext(ContactContext);

...

// extract the clearcontact to use it in the logout method
 const { clearContacts } = contactContext;

 const onLogout = () => {
        logout();
        clearContacts();
    }



```

## update Contact.js component as following

```javascript
// add useEffect
import React, {Fragment, useContext, useEffect } from 'react';
...
// import the spinner component
import Spinner from '../layout/Spinner';
...
// export all methods from contact context
const { contacts, filtered, getContacts, loading } = contactContext;

// update the following
useEffect(() => {
      getContacts();
      //esling-disable-next-line
    },[])

    if(contacts !== null && contacts.length === 0 && !loading) {
      return <h4>Please add a contact</h4>;
    }

return (
    <Fragment>

      {contacts !== null && !loading ? (      <TransitionGroup>
      {filtered !== null 
      ? filtered.map(contact => (
        <CSSTransition key={contact._id} timeout={500} classNames="item">
@ -27,7 +33,8 @@ const Contacts = () => {
        </CSSTransition>
      ))
      }
      </TransitionGroup>
      </TransitionGroup>) : <Spinner/>}

    </Fragment>
```

a compare version between the Add and Get can be found [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/c04232ea10f3bd4b4f80f8c304a6b8c83badae88)