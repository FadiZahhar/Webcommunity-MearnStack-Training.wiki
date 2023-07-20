to be able to create the filter method first we need to add filterContact and clearFilter in our ContactState.js (context)

```javascript
const filterContacts = text => {
        dispatch({type: FILTER_CONTACTS, payload: text});
    }

    // Clear Filter
    const clearFilter = () => {
        dispatch({type: CLEAR_FILTER});
    }
```

don't forget to add in the initialState below the current a filtered:null

```javascript
],

    current: null,
    filtered: null
    };
```

and at the end of ContactContext.Provider add the new state filtered and filterContacts and clearFilter

```javascript
 <ContactContext.Provider value={{
            contacts: state.contacts,
            current: state.current,
            filtered: state.filtered,
            addContact,
            deleteContact,
            setCurrent,
            clearCurrent,
            updateContact,
            filterContacts,
            clearFilter
        }}>
            {props.children}
        </ContactContext.Provider>
```

## setting the Filter Actions in the Reducer

go to your reducer file contactReducer.js and add these action types before the default

```javascript
 case FILTER_CONTACTS:
            return {
                ...state,
                filtered: state.contacts.filter(contact => {
                    const regex = new RegExp(`${action.payload}`,'gi');
                    return contact.name.match(regex) || contact.email.match(regex);
                })
            }
        case CLEAR_FILTER:
                return {
                   ...state,
                   filtered: null
               }
        default:
            return state;
```

## Create ContactFilter.js Component
inside the components folder, contacts folder create a new file name it ContactFilter.js

add the following code inside the ContactFilter.js

```javascript
import React, { useContext, useEffect, useRef } from 'react';
import ContactContext from '../../context/contact/contactContext';

const ContactFilter = () => {
  const contactContext = useContext(ContactContext);
  const text = useRef('');

  const { filterContacts, clearFilter, filtered} = contactContext;

  useEffect(() => {
    if(filtered === null) {
      text.current.value = '';
    }
  },[])

  const onChange = (e) => {
    if(text.current.value !== '') {
      filterContacts(e.target.value);
    }
    else {
      clearFilter();
    }
  };

  return (
    <form onSubmit={(e) => e.preventDefault()}>
      <input ref={text} type='text' placeholder='Filter Contacts...' onChange={onChange} />
    </form>
  );
};

export default ContactFilter;
```

### Explaining ContactFilter.js

This is a component in React that allows the user to filter through their contacts. Here's an explanation of the key parts of this code:

- **Import Statements**: This code imports several modules from the 'react' library, namely the `React` object, the `useContext`, `useEffect`, and `useRef` hooks. It also imports a `ContactContext` from a relative path, which is the context that provides application state related to the contacts.

- **The ContactFilter Component**: This is a functional component that filters contacts. It uses the `useContext` hook to access the ContactContext, which is assumed to contain methods for filtering and clearing the filter (`filterContacts` and `clearFilter`, respectively), as well as the current filtered list (`filtered`).

- **The useRef Hook**: `useRef` is used to create a reference (`text`) to the input field. This is used to get the current value of the input field in the `onChange` function.

- **The useEffect Hook**: `useEffect` is used to perform side effects in function components. In this case, it's being used to clear the text input field if the filtered contacts list is null. Note that because an empty dependency array (`[]`) is provided, this effect only runs once when the component mounts.

- **The onChange Function**: This function is triggered whenever the text in the input field changes. It checks the current value of the input field (`text.current.value`). If the input field is not empty, it calls `filterContacts`, passing the current value of the input field to filter the contacts. If the input field is empty, it calls `clearFilter` to clear any existing filter.

- **The Return Statement**: This renders a form with an input field for the user to enter their filter query. The `onChange` function is attached to the input field, and `text` is passed as a reference to the input field. The form's `onSubmit` event is prevented from its default action (which would refresh the page) with `e.preventDefault()`.

This component is exported at the end, making it available to be imported by other files in the application.

## Adding ContactFilter.js to Home.js
go to Home.js file src/components/pages/Home.js consume the ContactFilter Component
the final code should be like that

```javascript
import React from 'react'
import Contacts from '../contacts/Contacts';
import ContactForm from '../contacts/ContactForm';
import ContactFilter from '../contacts/ContactFilter';
const Home = () => {
  return (
    <div className="grid-2">
      <div>
      <ContactForm />
      </div>
      <div>
        <ContactFilter />
       <Contacts />
      </div>
    </div>
  )
}

export default Home

```

## Update the contacts.js 
to be able to work with the filter and have results to display properly

1. destract the filtered method from the context api

```javascript
const { contacts, filtered } = contactContext;

    if(contacts.length === 0) {
      return <h4>Please add a contact</h4>;
    }
```

2. at the return value instead of using contacts.map update the return as following

```javascript
 return (
    <Fragment>
      {filtered !== null 
      ? filtered.map(contact => (
        <ContactItem key={contact.id} contact={contact} />
      ))
      : contacts.map(contact => (
        <ContactItem key={contact.id} contact={contact} />
      ))
      }
    </Fragment>
  );
```

you may find the code state especially the contact.js [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Contact-Filter-Form-And-State/frontend/src/components/contacts/Contacts.js)