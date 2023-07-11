## Preparing the package.json

## installing the dependencies

## creating the  Folders.

1. Create the following folders inside the frontend folder

```
/src
/public
```

### Folder explanation
The `src` folder in a React.js project is where you typically keep your source code.

When you create a new project using Create React App, a command-line tool for setting up a new React.js project, it automatically generates a `src` directory for you, along with a few other files and directories. Here's a breakdown of what might be inside:

- `App.js`: This is the main component in your application. By default, it returns a simple piece of JSX code, but you can modify it to return whatever you like.

- `index.js`: This is the entry point of your application. It's where you call `ReactDOM.render()` to render your `App` component into the root div element in `index.html`.

- `App.css`: CSS files for styling your application.

- `serviceWorker.js`: This is a JavaScript file used for making your React app work offline and load faster. It's a feature you can opt into if you'd like.( we will not use that on our project)

- `setupTests.js`: This is a file used for setting up tests for your React app.(I removed this from the app, we won't do testing for our react app)

You're free to organize your `src` folder however you like. As your application grows, you might add more subdirectories to `src`, such as `components` for your React components, `services` for your API calls, `utils` for your utility functions, and `styles` for your CSS or SCSS files.

Remember that all JavaScript files in the `src` folder (and subfolders) will be transpiled into browser-compatible JavaScript, minified and bundled together when you run the `npm run build` command. This is because Create React App uses Webpack and Babel under the hood to handle this process.

The `public` folder in a React.js project typically contains the static resources that are not handled by Webpack.

Webpack is a static module bundler for modern JavaScript applications. It's part of the React toolchain and is responsible for transforming and bundling your code.

Here's what might be inside the `public` folder:

- `index.html`: This is the main HTML file for your project. It contains a div with the id of root, which is where your React application is injected and rendered. 

- `favicon.ico`: This is the icon that appears in the browser tab next to your website title. 

- `manifest.json`: This is a JSON file that contains information about your web application, such as name, author, icon, and description. This file is important for Progressive Web Apps (PWAs) as it allows users to 'install' the web app onto their device.

- `robots.txt`: This is a text file webmasters create to instruct web robots (typically search engine robots) how to crawl pages on their website.

- `logo192.png` and `logo512.png`: These are images that are used in the `manifest.json` file.

These files are usually left untouched during the development process. The only file you might modify is `index.html`, for example to set the page title, add meta tags or link external stylesheets or scripts.

Note: All files inside the `public` folder will be copied into the `build` folder unchanged during the build process when you run `npm run build`. These files won't be processed by Webpack and will maintain their file names, so they can be referenced in the code by their actual names.

## Creating the Files

inside the src folder create the following empty files

```
frontend/src/index.js
frontend/src/App.js
frontend/src/App.css
```

download the following zip files, and add them in the public folder 
[Archive.zip](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/files/12013960/Archive.zip)

## Filling index.js
Write the following to frontend/src/index.js

```javascript
import React from 'react';
import ReactDOM from 'react-dom';
import App from './App';

ReactDOM.render(<App />, document.getElementById('root'));
```

### index.js explained
Sure! Let's go through the code line by line:

1. `import React from 'react';`
   
   This line is importing the React library into your file so you can use its functionality. After the release of React 17 and with the new JSX Transform, you might not need to import React explicitly in every file anymore, but it depends on your project setup and React version.

2. `import ReactDOM from 'react-dom';`

   This line is importing the ReactDOM library. ReactDOM provides DOM-specific methods that can be used at the top level of your app. It's mostly used for rendering components into the DOM.

3. `import App from './App';`

   This line is importing the `App` component from the `App.js` file located in the same directory as this file. The `App` component is usually the top-level component in a React application.

4. `ReactDOM.render(<App />, document.getElementById('root'));`

   This line uses the `ReactDOM.render()` method to render the `App` component into a DOM element with the id of 'root'. In most cases, this 'root' element is defined in the `index.html` file in the public directory, and it's the div where your entire React application lives.

   `<App />` is a JSX syntax that represents the `App` component. JSX looks like HTML but is actually JavaScript. React uses JSX for templating instead of regular JavaScript. It's not necessary to use it, but it helps in understanding the code as it is visually easier and also it allows you to write HTML-like syntax.

So in summary, this code is a basic setup for a React application where it imports necessary libraries and the main App component, then renders the App component into the root element in the actual DOM.

### Filling App.js

Write the following code

```javascript
import React from 'react';

import './App.css';

const App = () => {
  return (
    <h1>Front end ready</h1>
  );
};

export default App;
```

### App.js explained

Certainly! Let's break down this piece of code line by line:

1. `import React from 'react';`

   This line is importing the React library into your file. This allows you to use React's functions and components. However, with the new JSX Transform introduced in React 17, it's not always necessary to import React explicitly in every file, depending on your setup.

2. `import './App.css';`

   This line is importing a CSS file named `App.css` that's located in the same directory as this file. The CSS rules in `App.css` will be applied to this component. This is one way to add styling to your React components.

3. `const App = () => {`

   This line is defining a new function component named `App`. This component is a JavaScript function that returns a React element. Function components are simpler and easier to test and understand than class components. They're also more flexible, thanks to hooks.

4. `return (<h1>Front end ready</h1>);`

   Inside the `App` function, there's a `return` statement. This statement returns a React element, which is a lightweight description of what to render. In this case, the `App` component is rendering a `h1` HTML tag with the text "Front end ready".

5. `export default App;`

   This line is exporting the `App` function as the default export of this module. When you `import` from this file, the default export is what you get by default unless you specify a named import. By convention, the main component in a file is often exported as the default.

So in summary, this code is defining a simple React function component named `App` that renders a header text "Front end ready". The component is styled with the rules defined in `App.css`, and the component is exported so that it can be imported and used in other parts of the application.

