## preparing the setCurrent and Clear Current

since all our actions are on context api, let us start with the reducer this time.

open the contactReducer.js located on the src/context/contact folder and add these methods below the DELETE_CONTACT

```javascript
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
```

set the contactState.js by doing the following.

1. set the initialState in adding current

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
        },
    ],
    current: null
    };
```

then add the methods of set current contact and clear current contact

```javascript
 // Set Current Contact
    const setCurrent = contact => {
        dispatch({type: SET_CURRENT, payload: contact});
    }

    // Clear Current Contact
    const clearCurrent = contact => {
        dispatch({type: CLEAR_CURRENT});
    }
```

dont' forget to add the new methods in the provider at the end

```javascript
    return (
        <ContactContext.Provider value={{
            contacts: state.contacts,
            addContact,
            deleteContact,
            setCurrent,
            clearCurrent
        }}>
            {props.children}
        </ContactContext.Provider>
```

## consuming the context api in the ContactItem.js

update the code in destracting the setCurrent and clearCurrent from contact context

```javascript
const {deleteContact, setCurrent, clearCurrent } = contactContext;
```

update the onDelete method in using the clearCurrent();

```javascript
const onDelete = () => {
      deleteContact(id);
      clearCurrent();
    }
```

consume the setCurrent on the edit button

```jsx
<button className='btn btn-dark btn-sm' onClick={() => setCurrent(contact)}>Edit</button>
```

code reference of the updated ContactItem.js [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Set-And-Clear-Current-Contact/frontend/src/components/contacts/ContactItem.js)