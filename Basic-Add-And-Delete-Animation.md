## What is react-transition-group
`react-transition-group` is a popular library for animating elements in a React application as they enter or leave the DOM. It provides a set of components that manage these animations, giving you hooks to specify the styles that should be applied during each phase of the transition.

The main components provided by `react-transition-group` are:

- `Transition`: This is the base component for most transitions. It manages a set of states over time that can be used to define complex animations.

- `CSSTransition`: This is built on top of `Transition` and is used to apply CSS classes at different stages of the transition.

- `TransitionGroup`: This is a state machine for managing a set of `Transition` or `CSSTransition` components in a list. It's useful when you have a dynamic list of items and each item can be added or removed.

- `SwitchTransition`: This component makes it easier to manage transitions between two elements that are swapping places (like in a carousel).

These components use the concept of mounting and unmounting of React components to determine when elements are entering or leaving the DOM, and apply appropriate animations at each stage. With `react-transition-group`, you can add animations to your React app in a declarative way, that fits well with the rest of your React code. As of my knowledge cutoff in September 2021, this library is maintained by the community, not directly by the React team.

## How to use react-transition-group general example
You can use the `react-transition-group` library to add transition animations to your React components when they enter or exit the DOM. Here's a basic example of how to use it:

First, install `react-transition-group` in your project by running:

```
npm install react-transition-group
```

Then you can use it in your components. Here's an example where `CSSTransition` is used to animate a component:

```jsx
import React, { useState } from 'react';
import { CSSTransition } from 'react-transition-group';

import './styles.css';  // Import CSS file where transition styles are defined

function Example() {
  const [showMessage, setShowMessage] = useState(false);

  return (
    <div>
      <button onClick={() => setShowMessage(!showMessage)}>
        Toggle
      </button>
      <CSSTransition
        in={showMessage}
        timeout={300}
        classNames="alert"
        unmountOnExit
      >
        <div>
          Hello, I am a message
        </div>
      </CSSTransition>
    </div>
  );
}

export default Example;
```

In your CSS file (styles.css in this case), define the styles for each stage of the transition:

```css
.alert-enter {
  opacity: 0;
  transform: scale(0.9);
}

.alert-enter-active {
  opacity: 1;
  transform: translateX(0);
  transition: opacity 300ms, transform 300ms;
}

.alert-exit {
  opacity: 1;
}

.alert-exit-active {
  opacity: 0;
  transform: scale(0.9);
  transition: opacity 300ms, transform 300ms;
}
```

In this example:

- We're using the `useState` hook to control whether the message is shown or not.

- The `CSSTransition` component wraps the element that you want to animate. It takes several props:
    - `in`: A boolean that determines whether the component should be "entering" or "exiting".
    - `timeout`: The duration of the transition, in milliseconds.
    - `classNames`: The prefix for the CSS classes to apply to the component. In this case, the classes `alert-enter`, `alert-enter-active`, `alert-exit`, `alert-exit-active` are applied at different stages of the transition.
    - `unmountOnExit`: If true, the component will be unmounted after it finishes exiting.

- When the `showMessage` state is toggled, the `CSSTransition` component applies the CSS classes to animate the element as it enters or exits. The `-enter` classes are applied when the component is entering, and the `-exit` classes are applied when the component is exiting. The `-active` classes are applied during the actual transition.

Remember to adjust this example to suit your specific needs and style preferences. This is a basic example and `react-transition-group` is capable of handling much more complex transitions and animations.

## how to use it in our Contact.js file

1. import the librarby

```javascript
import { CSSTransition,  TransitionGroup } from 'react-transition-group';
```

2. Wrap the Components in the Contacts.js as following

```javascript
  return (
    <Fragment>
      <TransitionGroup>
      ...
    </TransitionGroup>
    </Fragment>
```

3. on each section wrapte the CSSTransition with the concerned parameters

final contacts.js code 
```javascript
import React, {Fragment, useContext } from 'react';
import { CSSTransition,  TransitionGroup } from 'react-transition-group';
import ContactItem from './ContactItem';
import ContactContext from '../../context/contact/contactContext';

const Contacts = () => {
    const contactContext = useContext(ContactContext);

    const { contacts, filtered } = contactContext;

    if(contacts.length === 0) {
      return <h4>Please add a contact</h4>;
    }

  return (
    <Fragment>
      <TransitionGroup>
      {filtered !== null 
      ? filtered.map(contact => (
        <CSSTransition key={contact.id} timeout={500} classNames="item">
        <ContactItem key={contact.id} contact={contact} />
        </CSSTransition>
      ))
      : contacts.map(contact => (
        <CSSTransition key={contact.id} timeout={500} classNames="item">
        <ContactItem contact={contact} />
        </CSSTransition>
      ))
      }
      </TransitionGroup>
    </Fragment>
  );
}

export default Contacts;

```
