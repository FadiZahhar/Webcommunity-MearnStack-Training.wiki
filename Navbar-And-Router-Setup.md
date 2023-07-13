Sure, here's a step-by-step guide on how to do that.

1. **Creating the Component Folder**: Navigate to your project directory where the `src` folder is located. In this `src` folder, create a new folder and name it `components`. The `components` folder is where you'll store all your React components.

2. **Creating Layout and Pages Folders**: Inside the `components` folder you just created, make two new folders. Name one `layout` and the other `pages`.

3. **Creating `NavBar.js` Inside the Layout Folder**: Now, go into the `layout` folder. Here, create a new JavaScript file and name it `NavBar.js`. This file is where you'll write the code for your navigation bar component.

4. **Creating `Home.js` and `About.js` Inside the Pages Folder**: Next, navigate to the `pages` folder that you created in step 2. Inside this folder, create two new JavaScript files. Name one `Home.js` and the other `About.js`. These files will contain the code for your Home and About pages respectively.

Here's the hierarchy of what you should have now:

```
src
|-- components
    |-- layout
        |-- NavBar.js
    |-- pages
        |-- Home.js
        |-- About.js
```

Now, you're ready to start writing your React code inside these files. Remember to import and export the components properly so they can be used in other parts of your application.

## Writing the NabBar.js

in the NavBar.js add the following code

```javascript
import React from 'react';
import PropTypes from 'prop-types';
import { Link } from 'react-router-dom';

const Navbar = ({title, icon}) => {
    return (<div className='navbar bg-primary'>
        <h1>
            <i className={icon} />{title}
        </h1>
        <ul>
            <li>
                <Link to='/'>Home</Link>
            </li>
            <li>
                <Link to='/about'>About</Link>
            </li>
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

### explaining Navbar.js jsx

The given code defines a functional component called `Navbar` in React. Let's break it down:

1. `import React from 'react';`: This imports the main React library. Every React component must import this.

2. `import PropTypes from 'prop-types';`: This imports the `prop-types` library, which is used to document the intended types of properties passed to components. It also warns in development if the types passed don't match the expected types.

3. `import { Link } from 'react-router-dom';`: This imports the `Link` component from the `react-router-dom` library. `Link` is used to create links in your application where the `to` prop is used to specify the destination URL.

4. `const Navbar = ({title, icon}) => { ... }`: This defines a functional component named `Navbar`. It accepts two props: `title` and `icon`. These props are destructured directly in the function's parameters.

5. `return (<div className='navbar bg-primary'> ... </div>)`: This part of the function returns the JSX to be rendered for this component. The JSX syntax is similar to HTML, but it's actually JavaScript. The `Navbar` component includes a `div` with a class of `navbar bg-primary`, an `h1` element for the title and icon, and an unordered list (`ul`) with two list items (`li`), each containing a `Link` to a different route (`Home` and `About`).

6. `Navbar.propTypes = { ... }`: This is where `PropTypes` are defined for the `Navbar` component. This code is declaring that the `title` prop is required and should be a string, and the `icon` prop should also be a string.

7. `Navbar.defaultProps = { ... }`: This sets default props for the `Navbar` component. If `title` or `icon` aren't provided when the component is used, they'll default to 'Contact Keeper' and 'fas fa-id-card-alt', respectively.

8. `export default Navbar;`: This exports the `Navbar` component as a default export, which means it can be imported in another file without curly braces `{}`.

This `Navbar` component can be used to show a navigation bar on your webpage with links to Home and About pages. The title and icon can be customized when using this component by passing appropriate props.

## preparing the Home.js and About.js

Home.js
```javascript
import React from 'react'

const Home = () => {
  return (
    <div>
      <h1>Home</h1>
    </div>
  )
}

export default Home

```
About.js
```javascript
import React from 'react'

const About = () => {
  return (
    <div>
      <h1>About This App</h1>
      <p className="my-1">
        This is a full stack React app for keeping contacts
      </p>
      <p className="bg-dark p">
        <strong>Version: </strong> 1.0.0
      </p>
    </div>
  )
}

export default About

```

## Creating the Routes on App.js

you need to replace the existing code on the app.js using the react-route-dom, please note that we are using the latest react-route-dom version 6, there are a difference between version 5 and version 6, in the syntax, this is the proper way in doing the routes in app.js

```javascript
import React, {Fragment } from 'react';
import { BrowserRouter, Route, Routes } from 'react-router-dom';
import Navbar from './components/layout/NavBar';
import Home from './components/pages/Home';
import About from './components/pages/About';

import './App.css';

const App = () => {
  return (
    <BrowserRouter>
      <Fragment>
       <Navbar />
       <div className="container">
       <Routes>
          <Route exact path='/' Component={Home} />
          <Route path='/about' Component={About} />
        </Routes>
       </div>
      </Fragment>
    </BrowserRouter>
  );
};

export default App;

```

### Routes explained in App.js

Sure, let's break this down:

1. `import React, {Fragment } from 'react';`: Here, you're importing the React library along with the Fragment component from React. A Fragment is a component that allows you to return multiple elements without wrapping them in an unnecessary outer element.

2. `import { BrowserRouter, Route, Routes } from 'react-router-dom';`: This imports the necessary components for routing from the `react-router-dom` library. `BrowserRouter` is a router component that uses the HTML5 history API to keep your UI in sync with the URL. `Route` and `Routes` are components to configure the application's routes.

3. The following lines import the Navbar, Home, and About components, as well as the main CSS file for the app:

```javascript
import Navbar from './components/layout/NavBar';
import Home from './components/pages/Home';
import About from './components/pages/About';
import './App.css';
```

4. `const App = () => { ... }`: This defines the main `App` component of your application as a functional component. 

5. Inside the `App` component, `BrowserRouter` wraps everything because it uses the HTML5 history API to keep your UI in sync with the URL. 

6. Inside `BrowserRouter`, a `Fragment` is used to group the `Navbar` and a `div` containing `Routes`.

7. `Navbar` component is placed directly inside the `Fragment` which means it will be displayed on all routes.

8. `Routes` component is used to define multiple routes. It contains two `Route` components, one for the home page ('/') and the other for the about page ('/about'). 

9. Each `Route` has a `path` prop to define the URL for that route, and a `Component` prop to specify the component that should be rendered when that route is visited. Please note, as per the latest version of `react-router-dom`, the prop should be `element` and you should pass in the component like so: `element={<Home />}`. In case your code isn't working, this might be a possible reason.

10. `export default App;`: Finally, the `App` component is exported so that it can be used in other files, specifically in `index.js`, where the `App` component is typically rendered to the DOM.

This `App` component sets up the main structure of your app, including the navigation bar and the routes to the different pages.

you can find the code reference [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Navbar-And-Router-Setup/frontend/src/components/layout/NavBar.js)