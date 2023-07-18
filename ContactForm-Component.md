## Creating the Contact Form Component

open the Components folder, contacts folder and make sure that ContactForm.js exist, in case not create the file.

```
\frontend\src\components\contacts\ContactForm.js
```

add the following code inside ContactForm.js

```javascript
import React, { useContext, useState } from 'react';
import ContactContext from '../../context/contact/contactContext';

const initialContact = {
  name: '',
  email: '',
  phone: '',
  type: 'personal'
};

const ContactForm = () => {
  const contactContext = useContext(ContactContext);
  const [contact, setContact] = useState(initialContact);



  const { name, email, phone, type } = contact;

  const onChange = (e) =>
    setContact({ ...contact, [e.target.name]: e.target.value });

    const onSubmit = e => {
        e.preventDefault();
        contactContext.addContact(contact);
        setContact(initialContact)
    }
  return (
    <form onSubmit={onSubmit}>
      <h2 className='text-primary'>
        Add Contact
      </h2>
      <input
        type='text'
        placeholder='Name'
        name='name'
        value={name}
        onChange={onChange}
      />
      <input
        type='email'
        placeholder='Email'
        name='email'
        value={email}
        onChange={onChange}
      />
      <input
        type='text'
        placeholder='Phone'
        name='phone'
        value={phone}
        onChange={onChange}
      />
      <h5>Contact Type</h5>
      <input
        type='radio'
        name='type'
        value='personal'
        checked={type === 'personal'}
        onChange={onChange}
      />{' '}
      Personal{' '}
      <input
        type='radio'
        name='type'
        value='professional'
        checked={type === 'professional'}
        onChange={onChange}
      />{' '}
      Professional
      <div>
        <input
          type='submit'
          value="Add Contact"
          className='btn btn-primary btn-block'
        />
      </div>

    </form>
  );
};

export default ContactForm;

```

### Explaining the ContactForm.js

This is a React component for a contact form. It uses React's functional component syntax along with some of React's built-in Hooks - `useState` and `useContext`. Here's a breakdown of the different parts:

**Imports:**

- `import React, { useContext, useState } from 'react';` imports the React library, as well as the useContext and useState Hooks from React. These hooks allow for using state and context within functional components, which was previously only available in class-based components.

- `import ContactContext from '../../context/contact/contactContext';` imports a context object that was likely defined in the `contactContext.js` file.

**Initial State:**

- The `initialContact` object is used to set the initial state of the contact form.

**Component Definition:**

- `const ContactForm = () => {...}` defines the `ContactForm` functional component. Inside the component:

   - `const contactContext = useContext(ContactContext);` uses the `useContext` Hook to access the `ContactContext`, which allows the component to access the values provided by the nearest `ContactContext.Provider` up the tree.

   - `const [contact, setContact] = useState(initialContact);` uses the `useState` Hook to create state variables for the contact and a function to update it (`setContact`). The initial state is set to `initialContact`.

   - `const { name, email, phone, type } = contact;` destructures the `contact` state object into individual variables for easier use.

   - The `onChange` function updates the `contact` state whenever an input field changes, and the `onSubmit` function prevents the form's default submission behavior, calls a `addContact` function (which is likely provided by the `ContactContext.Provider`) with the current contact as an argument, and then resets the `contact` state to the initial state.

**JSX Return Statement:**

- The `return` statement of the component renders a form that includes fields for name, email, phone, and type. Each field is tied to a piece of state through its `value` prop and updates that piece of state through its `onChange` prop. The form's `onSubmit` prop is tied to the `onSubmit` function defined earlier.

**Export:**

- `export default ContactForm;` exports the `ContactForm` component as the default export of the module, so it can be imported and used in other parts of the application.
   
Overall, this is a straightforward contact form component in React that follows modern best practices for managing state in functional components.

## Adding the addContact Method in /src/context/contacts/ContactState.js

you need to update the code by doing the folllowing

1. replace import uuid from 'uuid'; with the proper use import {v4 as uuid} from 'uuid';
2. add below the add contact the following code
```javascript
const addContact = contact => {
        contact.id = uuid;
        dispatch({type: ADD_CONTACT, payload: contact});
    }
```

3. update the contactContext provider at the end by adding the addContact method 
```javascript
return (
        <ContactContext.Provider value={{
            contacts: state.contacts
            contacts: state.contacts,
            addContact
        }}>
            {props.children}
        </ContactContext.Provider>
```
a complete sample of the ContactState.js you may find [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/6ef0eff62fa84bfac88f9da832db6080eea842f6#diff-65ea93d67ef001a87bcff609b5cc792d38a4ac88572676f062a56b7f233353c5)

## Create the contactReducer.js

in the folder /src/context/contact/ContactReducer.js , in case the file don't exist create the file.

add the following code on the ContactReducer.js

```javascript
import {
    GET_CONTACTS,
    ADD_CONTACT,
    DELETE_CONTACT,
    SET_CURRENT,
    CLEAR_CURRENT,
    UPDATE_CONTACT,
    FILTER_CONTACTS,
    CLEAR_FILTER
  } from '../types';

const contactReducer = (state, action) => {
    switch (action.type) {
        case (ADD_CONTACT):
            return {
                ...state,
                contacts: [...state.contacts,action.payload]
            }
        default:
            return state;
    }
}
  export default contactReducer;
```

### ContactReducer.js Explained

This is a Redux-like reducer function in JavaScript that is typically used in conjunction with React's useReducer hook or in a Redux-based state management solution. It's written for managing contact-related actions in your application.

**Imports:**

The first import statement is importing a list of constants that are used to identify specific types of actions related to contacts. These types are then used in the reducer function to determine what action to take based on the dispatched action type.

**Reducer Definition:**

The `contactReducer` function is a reducer function that accepts the current state and an action as arguments. It then uses a switch statement to check the `type` of the action and perform the appropriate state update based on that type.

Here's a breakdown of the code inside:

- `state` is the current state that the reducer function is operating on. It is expected to be an object that contains a `contacts` array among its properties.
  
- `action` is an object that contains information about what happened. It must have a `type` property and can optionally have a `payload` property that carries some data.
  
- The `switch` statement is used to handle different types of actions. In this code, only `ADD_CONTACT` action is handled:

    - When the `ADD_CONTACT` action is dispatched, a new contact (provided as `action.payload`) is added to the `contacts` array in the state. The spread operator (`...`) is used to create a new array that includes all the previous contacts as well as the new one. This ensures that the state is not mutated directly (which is important in Redux and React's useReducer hook) but rather a new state is returned.

    - For any other action type, the `default` case is executed, which just returns the current state without any modifications.

**Export:**

`export default contactReducer;` exports the `contactReducer` function as the default export of the module, so it can be imported and used elsewhere in your application.

It's worth noting that this is a simplified example and doesn't cover all the imported action types. Typically, you'd have a `case` in your `switch` statement for each action type you've imported, defining how the state should be updated for each action.