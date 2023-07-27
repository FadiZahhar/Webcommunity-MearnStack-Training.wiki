## introduction

In a React application, a "private route" or "protected route" is a type of route that only permits access to a particular component if a user is authenticated or meets certain criteria. If the user isn't authenticated, they are typically redirected to a sign-in page or shown a message.

Here is a simple example of how you might implement a PrivateRoute component using React Router:

```jsx
import React from 'react';
import { Route, Redirect } from 'react-router-dom';

const PrivateRoute = ({ component: Component, ...rest }) => {
  const isAuthenticated = // Add your authentication check logic here
  
  return (
    <Route
      {...rest}
      render={props =>
        isAuthenticated ? (
          <Component {...props} />
        ) : (
          <Redirect to="/login" />
        )
      }
    />
  );
};

export default PrivateRoute;
```

In this example, PrivateRoute is a wrapper around the standard Route component from React Router. If `isAuthenticated` is true, it renders the component that was passed in; otherwise, it redirects the user to a login page.

You would use this PrivateRoute component in place of the standard Route component for routes that you want to protect:

```jsx
<PrivateRoute path="/protected" component={ProtectedComponent} />
```

In a real application, the `isAuthenticated` variable could be based on whether there's a valid session token or user object in your app's state or in local storage, or any other mechanism your app uses for authentication.

## how to create our private route

create a new folder inside the components name it routing /frontend/src/components/routing

inside the routing folder create a new file and name it PrivateRoute.js

enter the following code in the PrivateRoutes.js

```javascript
import React, { useContext } from 'react';
import { Navigate } from 'react-router-dom';
import AuthContext from '../../context/auth/authContext';
import Spinner from '../../components/layout/Spinner';

const PrivateRoute = ({ component: Component }) => {
  const authContext = useContext(AuthContext);
  const { isAuthenticated, loading } = authContext;
  if (loading) return <Spinner />;
  if (isAuthenticated) return <Component />;
  return <Navigate to='/login' />;
};

export default PrivateRoute;

```

### PrivateRoute.js explained

This is a 'PrivateRoute' component that is used to create a protected route, one that only allows access to users who are authenticated.

Let's break down what each part does:

1. `import React, { useContext } from 'react';`: This line is importing the React library and the useContext hook from React. The useContext hook is used to allow you to access data from the context provider. 

2. `import { Navigate } from 'react-router-dom';`: Navigate is a component from the react-router-dom library that allows for declarative navigation.

3. `import AuthContext from '../../context/auth/authContext';`: This imports the AuthContext, which is presumably the context provider for authentication in your app.

4. `import Spinner from '../../components/layout/Spinner';`: This imports a Spinner component that is probably used to show a loading spinner while waiting for some data.

5. `const authContext = useContext(AuthContext);`: This line uses the useContext hook to get the current value of AuthContext. This will be an object with whatever values have been provided via the AuthContext.Provider component somewhere higher up in the component tree.

6. `const { isAuthenticated, loading } = authContext;`: This destructures the `isAuthenticated` and `loading` values from the authContext. `isAuthenticated` is likely a boolean indicating whether the user is currently authenticated, while `loading` is likely a boolean indicating whether the authentication status is currently being loaded from the server or some other asynchronous process.

7. `if (loading) return <Spinner />;`: If the `loading` flag is true, the component renders a Spinner, indicating that the authentication status is still being loaded.

8. `if (isAuthenticated) return <Component />;`: If the user is authenticated, the component renders the component passed as a prop. 

9. `return <Navigate to='/login' />;`: If the user is not authenticated and not loading, the user is redirected to the '/login' path.

10. `export default PrivateRoute;`: The PrivateRoute component is exported so that it can be used in other parts of the application.

This component is used to ensure that only authenticated users can access certain parts of your application. If the user is not authenticated, they are redirected to the login page. If the authentication status is being loaded, a loading spinner is shown.

## Creating a spinner components

you need to have a spinner.gif put it inside /components/layout folder and also create the Spinner.js file

create the spinner component as following

```javascript
import React from 'react';
import spinner from './spinner.gif';

const Spinner = () => (
  <img
    src={spinner}
    style={{ width: '200px', margin: 'auto', display: 'block' }}
    alt='Loading...'
  />
);

export default Spinner;

```

### explaining

The purpose of a Spinner component in a React application is to provide a visual indicator to the user when some kind of processing or request is happening in the background. For example, you might show a spinner while data is being fetched from an API, indicating to the user that the application is still working and the data will be displayed soon. This is an important part of user interface design and improves user experience by providing feedback about what's happening in the application.

Let's examine the provided code:

```javascript
import React from 'react';
import spinner from './spinner.gif';

const Spinner = () => (
  <img
    src={spinner}
    style={{ width: '200px', margin: 'auto', display: 'block' }}
    alt='Loading...'
  />
);

export default Spinner;
```

This code defines a Spinner component that renders an image of a spinner (presumably an animated GIF).

Here is what each line does:

1. `import React from 'react';` This line imports the React library, which is necessary for defining and working with React components.

2. `import spinner from './spinner.gif';` This line imports an animated GIF file that provides the visual of the spinner.

3. `const Spinner = () => (` This line defines a new functional component called Spinner.

4. The next lines are a JSX fragment that gets returned by the Spinner component:

   - `<img` The beginning of an image tag.
   - `src={spinner}` The `src` attribute of the image is set to the imported spinner GIF, which will be the source file for the image.
   - `style={{ width: '200px', margin: 'auto', display: 'block' }}` Here we are inline styling the image. The spinner will have a width of 200 pixels, the margin is set to 'auto' (centers the spinner horizontally), and display is set to 'block' (places the spinner on its own line).
   - `alt='Loading...'` The `alt` attribute is used to provide alternative text for the image if it cannot be displayed. This is also useful for accessibility.

5. `export default Spinner;` This line exports the Spinner component as the default export of this module, allowing it to be imported and used in other parts of your application.

## consuming the private Route

to be able to consume the private route you need to do the following in the app.js

import the private route
```javascript
import PrivateRoute from './components/routing/PrivateRoute';
```

consume the private route with the component need to be rendered as private

```javascript
 <PrivateRoute exact path='/' Component={Home} />
```

final code of the App.js so far

```javascript
import React, {Fragment } from 'react';
import { BrowserRouter, Route, Routes } from 'react-router-dom';
import Navbar from './components/layout/NavBar';
import Home from './components/pages/Home';
import About from './components/pages/About';
import Register from './components/auth/Register';
import Login from './components/auth/Login';
import Alerts from './components/layout/Alerts';
import PrivateRoute from './components/routing/PrivateRoute';

import ContactState from './context/contact/ContactState';
import AuthState from './context/auth/AuthState';
import AlertState from './context/alert/AlertState';
import setAuthToken from './utils/setAuthToken';

import './App.css';

if(localStorage.token) {
  setAuthToken(localStorage);
}

const App = () => {
  return (
    <AuthState>
    <ContactState>
      <AlertState>
    <BrowserRouter>
      <Fragment>
       <Navbar />
       <div className="container">
        <Alerts />
       <Routes>
          <PrivateRoute exact path='/' Component={Home} />
          <Route exact path='/about' Component={About} />
          <Route exact path='/register' Component={Register} />
          <Route exact path='/login' Component={Login} />
        </Routes>
       </div>
      </Fragment>
    </BrowserRouter>
    </AlertState>
    </ContactState>
    </AuthState>
  );
};

export default App;

```

you may compare between last section and the current section code changes [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/10dc1271547becd09de6088d489dc10f85ca89c1)