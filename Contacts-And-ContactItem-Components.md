## Create Contacts and ContactItem component

1. Navigate to the `components` folder in your project directory. This folder is typically located in the `src` directory and holds all the component files for your React application.

2. Inside the `components` directory, create a new directory named `contacts`. This new directory will hold all files related to contact functionality in your application. You can create this directory by right-clicking in the `components` directory and selecting "New Folder" (or using your command line or terminal).

3. Inside the newly created `contacts` directory, create a new file named `Contacts.js`. This file will likely contain the `Contacts` component, which will probably render a list of individual Contact items. You can create this file by right-clicking in the `contacts` directory and selecting "New File" (or using your command line or terminal).

4. Still inside the `contacts` directory, create another file named `ContactItem.js`. This file will likely contain the `ContactItem` component, which will probably represent an individual contact in the list and will likely be used in the `Contacts` component.

These actions set up a structure that will allow you to create components related to the handling of contacts in your application in a clear and organized manner. 

Note: Depending on your code editor or environment, the specific steps to create new folders and files may vary. If you're using a command line or terminal, you can use `mkdir` to create directories and `touch` to create files. If you're using an integrated development environment (IDE) or code editor, you can often create new files and folders by right-clicking in the file explorer.

## inside Contacts.js component

Contacts.js
```javascript
import React, {Fragment, useContext } from 'react';
import ContactItem from './ContactItem';
import ContactContext from '../../context/contact/contactContext';

const Contacts = () => {
    const contactContext = useContext(ContactContext);

    const { contacts } = contactContext;

  return (
    <Fragment>
      {contacts.map(contact => (
        <ContactItem key={contact.id} contact={contact} />
      ))}
    </Fragment>
  );
}

export default Contacts;

```

### Contacts.js explained

This code defines a `Contacts` functional component that renders a list of `ContactItem` components. Let's break it down:

1. `import React, {Fragment, useContext } from 'react';`: This line imports `React`, `Fragment`, and `useContext` from the 'react' library. `Fragment` is a component that lets you return multiple elements, and `useContext` is a hook that lets you access the value of a context.

2. `import ContactItem from './ContactItem';`: This line imports the `ContactItem` component, which is used to render each individual contact in the list.

3. `import ContactContext from '../../context/contact/contactContext';`: This line imports `ContactContext` which was created with React's `createContext` function and allows access to the context (state, dispatch functions) defined in the `ContactState` provider.

4. `const Contacts = () => { ... }`: This is the `Contacts` component itself, defined as a functional component.

5. `const contactContext = useContext(ContactContext);`: Here, the `useContext` hook is used to access the context value from `ContactContext`. This value is whatever was passed to the `value` prop of the `ContactContext.Provider`, which should include your contact state and any functions you need to manipulate it.

6. `const { contacts } = contactContext;`: This line destructures `contacts` from `contactContext`, so you can refer to it directly as `contacts`.

7. The `return` statement renders a `Fragment` with a map of `ContactItem` components for each contact in `contacts`. The `map` function is used to iterate over the `contacts` array and create a new array of `ContactItem` components. For each `contact` in `contacts`, a `ContactItem` is created with a `key` prop of `contact.id` (which helps React optimize re-rendering) and a prop of `contact` that passes the entire contact object to the `ContactItem` component.

8. `export default Contacts;`: This line exports the `Contacts` component as the default export of this file, meaning it can be imported in another file with any name.

The `Contacts` component is responsible for rendering a list of `ContactItem` components and passing the appropriate data to each one. It uses the context API to access the `contacts` data from the `ContactContext` provider.

## ContactItem.js component

```javascript
import React from 'react';
import PropTypes from 'prop-types';


const ContactItem = ({ contact }) => {
    const { id, name, email, phone, type } = contact;

  return (
    <div className='card bg-light'>
      <h3 className="text-primary text-left">
        {name}{' '}
        <span style={{float:'right'}}
         className={'badge ' + (type === 'professional' ? 'badge-success' : 'badge-primary')}>{type.charAt(0).toUpperCase() + type.slice(1)}</span>
      </h3>
      <ul className='list'>
        {email && (<li>
            <i className="fas fa-envelope-open"></i> {email}
        </li>)}
        {phone && (<li>
            <i className="fas fa-phone"></i> {phone}
        </li>)}
      </ul>
      <p>
        <button className='btn btn-dark btn-sm'>Edit</button>
        <button className='btn btn-danger btn-sm'>Delete</button>
      </p>
    </div>
  )
}

ContactItem.propTypes = {
    contact: PropTypes.object.isRequired
  };

export default ContactItem

```

### contactItem.js explained

This code creates a `ContactItem` functional component in React. This component is responsible for rendering a single contact item.

Let's break it down:

1. `import React from 'react';`: This line imports the `React` object from the 'react' library.

2. `import PropTypes from 'prop-types';`: PropTypes allows you to run type checking on the props for a component.

3. `const ContactItem = ({ contact }) => {...}`: This is the declaration of the functional component `ContactItem` that accepts a `contact` prop.

4. `const { id, name, email, phone, type } = contact;`: This destructures `id`, `name`, `email`, `phone`, and `type` from the `contact` object. This makes it more convenient to access these properties of the `contact` object.

5. The `return` statement defines the JSX that this component will render. Each `ContactItem` is rendered inside a `div` with the class `'card bg-light'`. The contact's `name` and `type` are displayed at the top, and the `type` is also given a badge that is either `'badge-success'` or `'badge-primary'`, depending on whether `type` is `'professional'` or not.

6. In the unordered list `ul`, there are two conditional renderings for `email` and `phone`. If `email` or `phone` is provided, a `li` element will be created with the relevant icon and the `email` or `phone` value.

7. Below the contact information, there are two buttons, one for editing the contact and one for deleting the contact. Currently, these buttons do not have any attached functionality.

8. `ContactItem.propTypes = {...}`: Here, propTypes are defined for `ContactItem`. It specifies that the `contact` prop is an object and is required.

9. `export default ContactItem`: This exports the `ContactItem` component as the default export from this module, meaning that it can be imported in another module using the `import` statement.

core reference is [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/blob/Contacts-And-ContactItem-Components/frontend/src/components/contacts/Contacts.js)