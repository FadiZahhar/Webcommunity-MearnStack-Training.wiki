## U From CRUD

write the Update Contact method in the ContactState.js as following

```javascript
 // Update Contact
    const updateContact = async contact => {
        const config = {
            headers: {
                'Content-Type': 'application/json'
            }
        }
        try {
            const res = await axios.put(`/api/contacts/${contact._id}`, contact, config);
            dispatch({
                type: UPDATE_CONTACT, 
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

### Explaining the code

This code defines a function named `updateContact` that is designed to update a contact's information using an API. Let's dissect it step by step:

1. **Function Declaration**:
   ```javascript
   const updateContact = async contact => {...}
   ```

   - Here, we're declaring a function named `updateContact` using the arrow function syntax. It's an asynchronous function (noted by the `async` keyword) which takes a `contact` object as its only parameter. This object likely contains the updated information of the contact.

2. **Configuration Object**:
   ```javascript
   const config = {
       headers: {
           'Content-Type': 'application/json'
       }
   }
   ```

   - This is a configuration object that's commonly used when making HTTP requests with Axios. It specifies that the data being sent in the request body is in JSON format.

3. **Try-Catch Block**:
   - This structure is used to handle potential errors during asynchronous operations. It allows the function to attempt operations inside the `try` block, and if an error is thrown, it's caught in the `catch` block.

4. **Axios PUT Request**:
   ```javascript
   const res = await axios.put(`/api/contacts/${contact._id}`, contact, config);
   ```

   - This line sends an HTTP PUT request using Axios to the given URL endpoint. 
   - The URL incorporates the ID of the contact (`contact._id`) to identify which contact to update.
   - The second argument (`contact`) is the data payload – the updated contact information.
   - The third argument (`config`) is the configuration object we discussed earlier.
   - The `await` keyword means the function will pause until the Axios request completes and then store the response in the `res` constant.

5. **Dispatch Success**:
   ```javascript
   dispatch({
       type: UPDATE_CONTACT, 
       payload: res.data
   });
   ```

   - If the Axios request succeeds, a dispatch function is called. This dispatch updates the application state (likely using Redux or React's Context API). 
   - The action has a type `UPDATE_CONTACT` and its payload is `res.data`, which typically contains the updated contact information returned from the server.

6. **Catch Block**:
   - If there's any error during the execution of the `try` block (e.g., network issues, server errors, etc.), the code inside the `catch` block will run.

7. **Dispatch Error**:
   ```javascript
   dispatch({
       type: CONTACT_ERROR,
       payload: err.response.msg
   });
   ```

   - If an error occurs, a dispatch function is called with a different type, `CONTACT_ERROR`. The payload for this action is the error message obtained from the caught error.

In summary, the `updateContact` function is meant to update a contact's details by making an HTTP PUT request to an API endpoint. Upon successful update, it dispatches the updated data; otherwise, it dispatches an error.


## Working with ContactReducer.js

update the case UPDATE_CONTACT state as following

```javascript
case UPDATE_CONTACT:
            return {
                ...state,
                contacts: state.contacts.map(contact => contact._id === action.payload._id ? action.payload : contact ),
                loading: false
            }
```