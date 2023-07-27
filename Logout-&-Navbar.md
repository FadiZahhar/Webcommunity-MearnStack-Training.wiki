## authReducer.js change
add Logout case below auth_error

```javascript
case REGISTER_FAIL:
    case AUTH_ERROR:
      case LOGOUT:
      localStorage.removeItem('token');
      return {
        ...state,

```
## AuthState.js 

update the logoutuser with the correct dispatch

```javascript
const logoutUser = () => dispatch({type: LOGOUT})
```


## NavBar.js Update

1. import the context
```javascript
import React, { Fragment, useContext } from 'react';
import AuthContext from '../../context/auth/authContext'
```

2. consume the context, this is an updated version of the NavBar.js
```javascript
import React, { Fragment, useContext } from 'react';
import PropTypes from 'prop-types';
import { Link } from 'react-router-dom';
import AuthContext from '../../context/auth/authContext'

const Navbar = ({title, icon}) => {
    const authContext = useContext(AuthContext);

    const { isAuthenticated, logout, user } = authContext;

    const onLogout = () => {
        logout();
    }

    const authLinks = (
        <Fragment>
            <li>Hello { user && user.name }</li>
            <li>
                <a onClick={onLogout} href="#!">
                    <i className='fas fa-sign-out-alt'></i> <span className='hide-sm'>Logout</span>
                </a>
            </li>
        </Fragment>
    )

    const guestLinks = (
        <Fragment>
            <li>
                <Link to='/register'>Regiser</Link>
            </li>
            <li>
                <Link to='/login'>Login</Link>
            </li>
        </Fragment>
    )

    return (<div className='navbar bg-primary'>
        <h1>
            <i className={icon} />{title}
        </h1>
        <ul>
            {isAuthenticated ? authLinks : guestLinks}
        </ul>
    </div>)
}

Navbar.propTypes = {
    title: PropTypes.string.isRequired,
    icon: PropTypes.string,
}

Navbar.defaultProps = {
    title: 'Contact Keeper',
    icon: 'fas fa-id-card-alt'
}

export default Navbar;
```

## Navbar explained

This is a `Navbar` component in a React application that uses context for state management. It takes in two props: `title` and `icon`. The `title` prop is required, and if `icon` is not provided, a default value is used. Here is a detailed explanation:

1. `const authContext = useContext(AuthContext);`: The `useContext` Hook is used to access the authentication context. The authentication context likely contains the state of the user's authentication status and functions to manipulate that state.

2. `const { isAuthenticated, logout, user } = authContext;`: Destructures the `isAuthenticated` state, `logout` function, and `user` state from `authContext`.

3. `const onLogout = () => { logout(); }`: Defines a function that will be called when the user clicks the logout button. It calls the `logout` function from the `authContext`.

4. `const authLinks = (<Fragment>...</Fragment>)`: If the user is authenticated, these links will be displayed in the navbar. It greets the user by name and provides a button to log out.

5. `const guestLinks = (<Fragment>...</Fragment>)`: If the user is not authenticated, these links will be displayed in the navbar. It provides links to the Register and Login pages.

6. `{isAuthenticated ? authLinks : guestLinks}`: This line checks if the user is authenticated. If they are, it renders `authLinks`. If not, it renders `guestLinks`.

7. `Navbar.propTypes = { ... }; Navbar.defaultProps = { ... };`: These lines define the prop types and default props for the `Navbar` component. The `title` prop is required, and if `icon` isn't provided, it defaults to `'fas fa-id-card-alt'`.

8. The `return` statement renders the navbar on the page. It includes the icon, title, and either the `authLinks` or `guestLinks`, depending on whether the user is authenticated.

This component is responsible for displaying a navigation bar at the top of the application. It displays different links based on whether the user is authenticated or not, and it provides a way for authenticated users to log out.

you may find a compare code [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/commit/ae7c677eb99bb3ef443f52d3eefe57132bd26196)

