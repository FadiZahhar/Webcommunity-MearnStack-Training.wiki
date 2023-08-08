## D from CRUD
in the ContactState.js Write the Delete contact method

```javascript
 const deleteContact = id => {
    const deleteContact = async id => {
        try {
            await axios.delete(`/api/contacts${id}`);
            dispatch({ 
                type: DELETE_CONTACT, 
                payload: id
            });
        } catch(err) {
            dispatch({
                type: CONTACT_ERROR,
                payload: err.response.msg
             });
        }
    }
```

### Explaining the Method

This code defines a function `deleteContact` that is meant to delete a contact based on its ID. Let's break it down step-by-step:

1. **Function Declaration**: 
   ```javascript
   const deleteContact = id => {...}
   ```

   - This declares a function named `deleteContact` using arrow function syntax. The function takes a single parameter `id` which represents the ID of a contact you wish to delete.

2. **Inner Async Function Declaration**: 
   ```javascript
   const deleteContact = async id => {...}
   ```

   - Inside the `deleteContact` function, there's another function with the same name, which is also declared using arrow function syntax. This inner function is asynchronous, denoted by the `async` keyword. This means it's designed to work with asynchronous operations, specifically Promises.

3. **Try-Catch Block**:
   - This block is used to handle any potential errors that might occur during the asynchronous operations.

4. **Axios DELETE Request**:
   ```javascript
   await axios.delete(`/api/contacts${id}`);
   ```

   - Here, an HTTP DELETE request is made using Axios to the given URL. The `id` parameter is appended to the URL to specify which contact should be deleted.
   - The `await` keyword is used to wait for the Axios request to complete before moving on. This is useful in asynchronous functions to make the code look synchronous and easier to read, while still being non-blocking.

5. **Dispatch Success**:
   ```javascript
   dispatch({ 
       type: DELETE_CONTACT, 
       payload: id
   });
   ```

   - If the Axios delete request is successful, a dispatch is made with an action of type `DELETE_CONTACT` and a payload of `id`. This is typically used in the context of a Redux or React Context API setup to update the state to reflect the deletion.

6. **Catch Block**:
   - If there's an error during the Axios request or any other part of the `try` block, the code inside the `catch` block will run.

7. **Dispatch Error**:
   ```javascript
   dispatch({
       type: CONTACT_ERROR,
       payload: err.response.msg
    });
   ```

   - If an error occurs, a different dispatch is made with a type of `CONTACT_ERROR` and a payload containing the error message. This is used to update the state to reflect that an error occurred.

In summary, this function defines a method to delete a contact by its ID. It sends a DELETE request to an API endpoint and then updates the state accordingly, either to reflect the deletion or to show an error.

### updatig the ContactReducer.js

update the DELETE_CONTACT by the following state

```javascript
case DELETE_CONTACT:
            return {
                ...state,
                contacts: state.contacts.filter(contact => contact.id !== action.payload),
                contacts: state.contacts.filter(contact => contact._id !== action.payload),
                loading: false
            }
```