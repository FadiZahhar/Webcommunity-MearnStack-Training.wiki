## Update the Login Component as following

```javascript
import React, { useContext, useEffect, useState } from 'react';
import AlertContext from '../../context/alert/alertContext';
import AuthContext from '../../context/auth/authContext';
import { Navigate } from 'react-router-dom';

const Login = (props) => {
  const alertContext = useContext(AlertContext);
  const authContext = useContext(AuthContext);

  const {setAlert} = alertContext;
  const {login, error, clearErrors, isAuthenticated } = authContext;

  useEffect(() => {
    if(error === 'Invalid Credentials') {
      setAlert(error, 'danger');
      clearErrors();
    }
    // eslint-disable-next-line
  },[error,isAuthenticated,props.history]);

  const [user, setUser] = useState({
    email: '',
    password: ''
  });

  const { email, password } = user;

  const onChange = (e) => setUser({ ...user, [e.target.name]: e.target.value });

  const onSubmit = (e) => {
    e.preventDefault();
    if(email === '' || password === '') {
      setAlert('Please fill in all fields', 'danger');
    } else {
      login({
        email,
        password
      })
    }
  };

  if (isAuthenticated) return <Navigate to='/' />;
  return (
    <div className='form-container'>
      <h1>
        Account <span className='text-primary'>Login</span>
      </h1>
      <form onSubmit={onSubmit}>
        <div className='form-group'>
          <label htmlFor='email'>Email Address</label>
          <input
            id='email'
            type='email'
            name='email'
            value={email}
            onChange={onChange}
            required
          />
        </div>
        <div className='form-group'>
          <label htmlFor='password'>Password</label>
          <input
            id='password'
            type='password'
            name='password'
            value={password}
            onChange={onChange}
            required
          />
        </div>
        <input
          type='submit'
          value='Login'
          className='btn btn-primary btn-block'
        />
      </form>
    </div>
  );
};

export default Login;

```

### explaining the Login.js

This is a Login component in a React application that uses context for state management. Here is a detailed explanation:

1. `const alertContext = useContext(AlertContext);`: Here, the useContext Hook is used to access the alert context, which presumably contains state and functionality related to alerts in the app.

2. `const authContext = useContext(AuthContext);`: This line does the same as above but for the authentication context. This context likely includes state and functions related to user authentication.

3. `const {setAlert} = alertContext;`: This destructures the `setAlert` function from alertContext.

4. `const {login, error, clearErrors, isAuthenticated } = authContext;`: This destructures the `login` function, `error` state, `clearErrors` function, and `isAuthenticated` state from authContext.

5. `useEffect(() => {...},[error,isAuthenticated,props.history]);`: This useEffect hook is set up to run whenever the `error`, `isAuthenticated` properties change. If there's an authentication error (i.e., `error === 'Invalid Credentials'`), an alert is set and errors are cleared.

6. `const [user, setUser] = useState({ email: '', password: '' });`: This uses the useState Hook to set up local state for the user's email and password.

7. `const onChange = (e) => setUser({ ...user, [e.target.name]: e.target.value });`: This function handles changes to the input fields in the form. It updates the state to reflect the user's input.

8. `const onSubmit = (e) => {...};`: This function handles the form submission. It first prevents the default form submission behavior. Then it checks whether the fields are filled, and if they are, it calls the `login` function with the email and password the user entered.

9. `if (isAuthenticated) return <Navigate to='/' />;`: This checks if the user is authenticated and, if they are, navigates them to the main page of the application. 

10. The `return` statement renders the form on the page. It includes fields for the user to enter their email and password and a submit button to submit the form.

This component provides a form for users to log in. It also handles validation (checking that fields are not empty), submission of the form, and error handling. After successful login, the user is redirected to the home page of the application.

you ma find the updated code [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/ae7c677eb99bb3ef443f52d3eefe57132bd26196)