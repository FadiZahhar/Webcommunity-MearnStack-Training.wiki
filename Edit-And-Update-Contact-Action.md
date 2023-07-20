## Preparing the current state

In this context, the current is typically a state variable that represents the "current" contact being worked on, viewed, or edited. It is used to temporarily hold the contact information that is actively being manipulated or used in your application.

When you call setCurrent(contact), you are dispatching an action of type SET_CURRENT to the reducer. The payload of the action is the contact that you passed to setCurrent.

The reducer, upon receiving this action, would update the current state with the provided contact information. This state update would then cause a re-render of any component that's consuming this context, allowing them to access and display the updated current contact information.

add the folowing method in ContactState.js

```javascript
// Set Current Contact
    const setCurrent = contact => {
        console.log("contact",contact);
        dispatch({type: SET_CURRENT, payload: contact});
    }

 // Clear Current Contact
    const clearCurrent = contact => {
        dispatch({type: CLEAR_CURRENT});
    }

    // Update Contact
    const updateContact = contact => {
        dispatch({type: UPDATE_CONTACT, payload: contact});
    }
```

### adding current on the initialState

don't forget to add current as null in the initialState of ContactState.js

```javascript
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
        }
    ],
    current: null
    };
```

your return provider in the ContactState.js should be like that

```javascript
return (
        <ContactContext.Provider value={{
            contacts: state.contacts,
            current: state.current,
            addContact,
            deleteContact,
            setCurrent,
            clearCurrent,
            updateContact
        }}>
            {props.children}
        </ContactContext.Provider>
    );
```


## update the reducer
in the reducer Update the UPDATE_CONTACT to be like that
```javascript
 case UPDATE_CONTACT:
            return {
                ...state,
                contacts: state.contacts.map(contact => contact.id === action.payload.id ? action.payload : contact )
            }
```

this is a full case of action.typ in the reducer updated so far

```javascript
        case ADD_CONTACT:
            return {
                ...state,
                contacts: [...state.contacts,action.payload]
            }
        case UPDATE_CONTACT:
            return {
                ...state,
                contacts: state.contacts.map(contact => contact.id === action.payload.id ? action.payload : contact )
            }
        case DELETE_CONTACT:
            return {
                ...state,
                contacts: state.contacts.filter(contact => contact.id !== action.payload)
            }
        case SET_CURRENT:
            return {
                ...state,
                current: action.payload
            }
        case CLEAR_CURRENT:
             return {
                ...state,
                current: null
            }
        default:
            return state;
```

## edit button consume the setCurrent
in the ContactItem.js component located at src/components/contacts/ContactItem.js update the edit button with the following method

```jsx
<button className='btn btn-dark btn-sm' onClick={(e) => setCurrent(contact)}>Edit</button>
```

a full reference of the updated code is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Edit-And-Update-Contact-Action/frontend/src/context/contact/ContactState.js)