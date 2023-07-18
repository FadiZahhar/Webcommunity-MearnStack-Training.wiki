## working on the Context API
since all our actions CRUD oporations need to be done in the Context API concept, first we need to add the deleteContact method in the ContactState.js

below the Delete contact add the following code

```javascript
    const deleteContact = id => {
        dispatch({ type: DELETE_CONTACT, payload: id});
    }
```

add the delete contact in the provider at the end

```javascript
return (
        <ContactContext.Provider value={{
            contacts: state.contacts,
            addContact,
            deleteContact
        }}>
            {props.children}
        </ContactContext.Provider>
```

### working with the Reducer

in the contactReducer add the following DELETE_CONTACT Type in the switch statement below the ADD_CONTACT

```javascript
case DELETE_CONTACT:
            return {
                ...state,
                contacts: state.contacts.filter(contact => contact.id !== action.payload)
            }
```

## Consume the Delete Method
in the CustomItem.js component located at src/components/contact/ folder

make sure you imported the useContext 

```javascript
import React, { useContext } from 'react';
```

also add the following inside the component

```javascript
const ContactItem = ({ contact }) => {
   // add the context api
  const contactContext = useContext(ContactContext);
  // extract the delete method from the context api so you can use it
  const {deleteContact } = contactContext;
```


inside the component you need to create a onDelete method to use the deleteContact(id);

```javascript
 const onDelete = () => {
      deleteContact(id);
    }
```

you may call the method onClick={onDelete} for the Delete Button 

```html
<button className='btn btn-danger btn-sm' onClick={onDelete}>Delete</button>
```

you may find a full updated code reference of the ContactItem.js [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Delete-Contact-From-UI/frontend/src/components/contacts/ContactItem.js)