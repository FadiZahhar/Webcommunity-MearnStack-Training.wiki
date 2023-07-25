in this section we will create 2 main components Login form and Register form,
also we will update the Navbar to be able to route to these forms
and we will consume these new components in the App.js.

you need to create auth folder inside the /frontend/src/components and create to files Loigin.js and Register.js

## Login.js

fill the following code in creating Login.js component as follow:

```javascript
import React, { useState } from 'react';


const Login = () => {

  const [user, setUser] = useState({
    email: '',
    password: ''
  });

  const { email, password } = user;

  const onChange = (e) => setUser({ ...user, [e.target.name]: e.target.value });

  const onSubmit = (e) => {
    e.preventDefault();
    console.log(e.target.value);
  };
  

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

### explaining Login.js

The given code is a React functional component for a simple Login form.

Here's what the individual parts of this code are doing:

1. `import React, { useState } from 'react';`: This line imports the React library and the `useState` hook, which is a built-in hook that allows you to add state to your functional components.

2. `const [user, setUser] = useState({ email: '', password: '' });`: This line initializes state for the `user` object, which has `email` and `password` properties. The `useState` hook returns an array with two elements: the current state value (`user`), and a function to update it (`setUser`).

3. `const { email, password } = user;`: This line destructures the `email` and `password` properties from the `user` object, so they can be accessed directly as variables.

4. `const onChange = (e) => setUser({ ...user, [e.target.name]: e.target.value });`: This `onChange` function updates the state of the `user` object whenever the user types in the input fields. It uses the spread operator (`...`) to make a copy of the current `user` state, and then updates the property that matches the `name` attribute of the input field being changed (`e.target.name`) with the new value (`e.target.value`).

5. `const onSubmit = (e) => {...};`: This `onSubmit` function prevents the default form submission behavior which typically causes a page refresh, and instead it logs the target value of the event to the console. This is a placeholder for a function that would typically handle form submission, such as authenticating the user.

6. The `return` statement in the component renders a form with fields for `email` and `password`, both of which use the `onChange` function to update the component's state as the user types. The form also has a submit button that triggers the `onSubmit` function when clicked.

7. `export default Login;`: This line exports the `Login` component, which allows it to be imported and used in other parts of the application.

## Register.js

fill the following code on Register.js

```javascript
import React, { useState } from 'react';


const Register = () => {

  const [user, setUser] = useState({
    name: '',
    email: '',
    password: '',
    password2: ''
  });

  const { name, email, password, password2 } = user;

  const onChange = (e) => setUser({ ...user, [e.target.name]: e.target.value });

  const onSubmit = (e) => {
    e.preventDefault();
    console.log('Register submit');
  };

  return (
    <div className='form-container'>
      <h1>
        Account <span className='text-primary'>Register</span>
      </h1>
      <form onSubmit={onSubmit}>
        <div className='form-group'>
          <label htmlFor='name'>Name</label>
          <input
            id='name'
            type='text'
            name='name'
            value={name}
            onChange={onChange}
            required
          />
        </div>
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
            minLength='6'
          />
        </div>
        <div className='form-group'>
          <label htmlFor='password2'>Confirm Password</label>
          <input
            id='password2'
            type='password'
            name='password2'
            value={password2}
            onChange={onChange}
            required
            minLength='6'
          />
        </div>
        <input
          type='submit'
          value='Register'
          className='btn btn-primary btn-block'
        />
      </form>
    </div>
  );
};

export default Register;

```

### Register.js explained

The provided code defines a `Register` functional component in React. This component represents a user registration form where users can enter their name, email, password, and confirm their password.

Here's a breakdown of the code:

1. `import React, { useState } from 'react';`: This line is importing the `React` library and `useState` hook from it. The `useState` hook is a function that lets you add React state to function components.

2. `const [user, setUser] = useState({ name: '', email: '', password: '', password2: '' });`: This line is initializing the state for the `user` object with properties `name`, `email`, `password`, and `password2`. The `useState` function returns a pair: the current state value and a function that lets you update it (`setUser`).

3. `const { name, email, password, password2 } = user;`: This line destructures the properties of the `user` object into their own variables for easier access.

4. `const onChange = (e) => setUser({ ...user, [e.target.name]: e.target.value });`: This function is used as an event handler for the form inputs. Whenever the value of an input changes, this function will update the corresponding property in the `user` state object.

5. `const onSubmit = (e) => {...};`: This function is an event handler for the form submission event. It prevents the default form submission behavior (which would cause a page reload) and logs a message to the console.

6. The `return` statement renders the actual form, with four fields (`name`, `email`, `password`, `password2`) and a submit button. The `onChange` attribute on each input field sets up a binding to the `onChange` function, so that whenever the user types into a field, the corresponding property in the `user` state object gets updated. The form has an `onSubmit` attribute that sets up a binding to the `onSubmit` function, which will be executed when the form is submitted.

7. `export default Register;`: This line exports the `Register` component, which allows it to be used in other parts of the application.

In a more complete application, the `onSubmit` function would likely validate the inputs and send them to a server to create a new user account, rather than just logging a message to the console. However, this code is a good starting point for a registration form.

## updating NavBar.js

in the frontend/src/component/layout/NavBar.js update li below About by adding register and login

```jsx
<li>
                <Link to='/register'>Regiser</Link>
            </li>
            <li>
                <Link to='/login'>Login</Link>
            </li>
```

### consuming components in App.js

inside the app.js add the componenets at the top

```javascript
import Register from './components/auth/Register';
import Login from './components/auth/Login';
```

below the link that redirects to About component add the routes to register and login as following

```jsx
          <Route exact path='/register' Component={Register} />
          <Route exact path='/login' Component={Login} />
```

reference for changes between last section and this section you can find it [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/c98b6c3260953c442b70362e72392c99d6d05f09)