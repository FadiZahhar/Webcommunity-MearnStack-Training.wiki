## Preparing the package.json
1. in the backend folder at tthe package.json make sure that the script:{} is as following

```json
"scripts": {
    "start": "node server.js",
    "server": "nodemon server.js",
    "client": "npm start --prefix ../frontend",
    "clientinstall": "npm install --prefix ../frontend",
    "dev": "concurrently \"npm run server\" \"npm run client\""
  }
```

we added the client with npm start --prefix ../frontend

The command `npm start --prefix ../frontend` tells npm to run the `start` script located in the `package.json` file within the `frontend` directory, which is located one directory up from the current location.

Let's break it down:

1. `npm start`: This command runs the `start` script that is specified in the `package.json` file. It's commonly used to start a local development server for a JavaScript application.

2. `--prefix ../frontend`: The `--prefix` option tells npm to change the directory before executing the command. In this case, it's changing to the `frontend` directory that is one level up from the current directory.

So, this command is helpful when you want to start a JavaScript application that's located in a different directory without having to manually navigate (cd) to that directory first.

also we added "clientinstall": "npm install --prefix ../frontend",
you need to execute the npm run clientinstall in the backend folder so it will install all front end dependencies

at the end we added the following
dev": "concurrently \"npm run server\" \"npm run client\""

This line of code is a script within a `package.json` file for a Node.js application, specifically a script named `dev`. This script is using a package called `concurrently` to run two commands at the same time. 

The `concurrently` package is often used in a development environment where you might want to run a server and a client at the same time. This saves you from having to open two separate terminal windows to run both processes. 

Let's break down the script:

1. `concurrently`: This is the npm package that is being used to run multiple commands concurrently (at the same time).

2. `\"npm run server\"`: This is the first command that is being run. It runs the script named `server` that should be defined elsewhere in the `package.json` file.

3. `\"npm run client\"`: This is the second command that is being run. It runs the script named `client` that should also be defined elsewhere in the `package.json` file.

In order for this script to work, there must be `server` and `client` scripts defined in the `scripts` section of your `package.json` file. 

Here's an example of what this might look like:

```json
"scripts": {
  "server": "nodemon server.js",
  "client": "npm start --prefix client",
  "dev": "concurrently \"npm run server\" \"npm run client\""
}
```

In this example, `npm run server` starts the server using `nodemon`, which automatically restarts the server whenever file changes in the directory are detected. `npm run client` starts the client side application (usually a React application), with `--prefix client` indicating that the client side code is in a subdirectory called `client`.

So, when you run `npm run dev`, it will start both the server and client at the same time, in the same terminal, which can be very useful for full-stack JavaScript development.

## creating the Frontend Folders.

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

## Creating the Front end Files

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

## Filling App.js

Write the following code insice frontend/src/app.js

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

## Filling App.css
Write the following css inside frontend/src/App.css

```css
+@import url('https://fonts.googleapis.com/css?family=Roboto');

/* Global Styles */
:root {
  --primary-color: #003699;
  --dark-color: #333333;
  --light-color: #f4f4f4;
  --danger-color: #dc3545;
  --success-color: #28a745;
}

* {
  box-sizing: border-box;
  margin: 0;
  padding: 0;
}

body {
  font-family: 'Roboto', sans-serif;
  font-size: 1rem;
  line-height: 1.6;
  background-color: #fff;
  color: #333;
}

a {
  color: var(--primary-color);
  text-decoration: none;
}

a:hover {
  color: #666;
}

ul {
  list-style: none;
}

img {
  width: 100%;
}

/* Utilities */
.container {
  max-width: 1100px;
  margin: auto;
  overflow: hidden;
  padding: 0 2rem;
}

/* Text Styles*/
.x-large {
  font-size: 4rem;
  line-height: 1.2;
  margin-bottom: 1rem;
}

.large {
  font-size: 3rem;
  line-height: 1.2;
  margin-bottom: 1rem;
}

.lead {
  font-size: 1.5rem;
  margin-bottom: 1rem;
}

.text-center {
  text-align: center;
}

.text-primary {
  color: var(--primary-color);
}

.text-dark {
  color: var(--dark-color);
}

.text-center {
  text-align: center;
}

.text-right {
  text-align: right;
}

.text-left {
  text-align: left;
}

/* Cards */
.card {
  padding: 1rem;
  border: #ccc 1px dotted;
  margin: 0.7rem 0;
}

/* List */
.list {
  margin: 0.5rem 0;
}

.list li {
  padding-bottom: 0.3rem;
}

/* Padding */
.p {
  padding: 0.5rem;
}
.p-1 {
  padding: 1rem;
}
.p-2 {
  padding: 2rem;
}
.p-3 {
  padding: 3rem;
}
.py {
  padding: 0.5rem 0;
}
.py-1 {
  padding: 1rem 0;
}
.py-2 {
  padding: 2rem 0;
}
.py-3 {
  padding: 3rem 0;
}

/* Margin */
.m {
  margin: 0.5rem;
}
.m-1 {
  margin: 1rem;
}
.m-2 {
  margin: 2rem;
}
.m-3 {
  margin: 3rem;
}
.my {
  margin: 0.5rem 0;
}
.my-1 {
  margin: 1rem 0;
}
.my-2 {
  margin: 2rem 0;
}
.my-3 {
  margin: 3rem 0;
}

/* Grid */
.grid-2 {
  display: grid;
  grid-template-columns: repeat(2, 1fr);
  grid-gap: 2rem;
}

.grid-3 {
  display: grid;
  grid-template-columns: repeat(3, 1fr);
  grid-gap: 1rem;
}

.grid-4 {
  display: grid;
  grid-template-columns: repeat(4, 1fr);
  grid-gap: 2rem;
}

.grid-2-3 {
  display: grid;
  grid-template-columns: 2fr 3fr;
  grid-gap: 2rem;
}

.btn {
  display: inline-block;
  background: var(--light-color);
  color: #333;
  padding: 0.4rem 1.3rem;
  font-size: 1rem;
  border: none;
  cursor: pointer;
  margin-right: 0.5rem;
  transition: opacity 0.2s ease-in;
  outline: none;
}

.btn-link {
  background: none;
  padding: 0;
  margin: 0;
}

.btn-block {
  display: block;
  width: 100%;
}

.btn-sm {
  font-size: 0.8rem;
  padding: 0.3rem 1rem;
  margin-right: 0.2rem;
}

.badge {
  font-size: 0.8rem;
  padding: 0.2rem 0.7rem;
  text-align: center;
  margin: 0.3rem;
  background: var(--light-color);
  color: #333;
  border-radius: 5px;
}

.alert {
  padding: 0.7rem;
  margin: 1rem 0;
  opacity: 0.9;
  background: var(--light-color);
  color: #333;
}

.btn-primary,
.bg-primary,
.badge-primary,
.alert-primary {
  background: var(--primary-color);
  color: #fff;
}

.btn-light,
.bg-light,
.badge-light,
.alert-light {
  background: var(--light-color);
  color: #333;
}

.btn-dark,
.bg-dark,
.badge-dark,
.alert-dark {
  background: var(--dark-color);
  color: #fff;
}

.btn-danger,
.bg-danger,
.badge-danger,
.alert-danger {
  background: var(--danger-color);
  color: #fff;
}

.btn-success,
.bg-success,
.badge-success,
.alert-success {
  background: var(--success-color);
  color: #fff;
}

.btn-white,
.bg-white,
.badge-white,
.alert-white {
  background: #fff;
  color: #333;
  border: #ccc solid 1px;
}

.btn:hover {
  opacity: 0.8;
}

.bg-light,
.badge-light {
  border: #ccc solid 1px;
}

.round-img {
  border-radius: 50%;
}

/* Forms */
input {
  margin: 1.2rem 0;
}

.form-text {
  display: block;
  margin-top: 0.3rem;
  color: #888;
}

input[type='text'],
input[type='email'],
input[type='password'],
input[type='date'],
select,
textarea {
  display: block;
  width: 100%;
  padding: 0.4rem;
  font-size: 1.2rem;
  border: 1px solid #ccc;
}

input[type='submit'],
button {
  font: inherit;
}

.form-group {
  margin: 1.2rem 0;
}

.form-group input {
  margin: 0.2rem 0;
}

.form-container {
  max-width: 500px;
  margin: 2rem auto;
  overflow: hidden;
  padding: 0 2rem;
}

.form-container h1,
h2,
h3 {
  text-align: center;
}

table th,
table td {
  padding: 1rem;
  text-align: left;
}

table th {
  background: var(--light-color);
}

/* Navbar */
.navbar {
  display: flex;
  justify-content: space-between;
  align-items: center;
  padding: 0.7rem 2rem;
  z-index: 1;
  width: 100%;
  border-bottom: solid 1px var(--primary-color);
  opacity: 0.9;
  margin-bottom: 1rem;
}

.navbar ul {
  display: flex;
}

.navbar a {
  color: #fff;
  padding: 0.45rem;
  margin: 0 0.25rem;
}

.navbar a:hover {
  color: var(--light-color);
}

.navbar .welcome span {
  margin-right: 0.6rem;
}

/* Animation (Add After) */
.item-enter {
  opacity: 0;
}
.item-enter-active {
  opacity: 1;
  transition: opacity 1000ms ease-in;
}
.item-exit {
  opacity: 1;
}
.item-exit-active {
  opacity: 0;
  transition: opacity 1000ms ease-in;
}

/* Mobile Styles */
@media (max-width: 700px) {
  .hide-sm {
    display: none;
  }

  .grid-2,
  .grid-3,
  .grid-4 {
    grid-template-columns: 1fr;
  }

  /* Text Styles */
  .x-large {
    font-size: 3rem;
  }

  .large {
    font-size: 2rem;
  }

  .lead {
    font-size: 1rem;
  }

  /* Navbar */
  .navbar {
    display: block;
    text-align: center;
  }

  .navbar h1 {
    margin-bottom: 0.6rem;
  }

  .navbar ul {
    text-align: center;
    justify-content: center;
  }
}
```

### App.css explained
This is a comprehensive CSS stylesheet that is styling an entire website or web application. Here's a breakdown of its key parts:

1. `@import url('https://fonts.googleapis.com/css?family=Roboto');`

   This line is importing the 'Roboto' font from Google Fonts.

2. `:root { ... }`

   These are CSS custom properties, or variables, that are being defined at the root level. They can be used anywhere in the stylesheets later.

3. `* { ... }`

   This is a universal selector that selects and styles all elements. Here, it is setting the box model to `box-sizing: border-box;` and setting the `margin` and `padding` properties to `0`.

4. `body { ... }`

   This section contains the base styles for the `body` element, including the font family, font size, line height, background color, and text color.

5. `a { ... }`, `a:hover { ... }`

   These sections style the anchor tag and its hover state.

6. `.container { ... }`

   This is a utility class to center content and give it a maximum width.

7. `.x-large { ... }`, `.large { ... }`, `.lead { ... }`

   These are text utility classes to easily apply different font sizes.

8. `.text-center { ... }`, `.text-right { ... }`, `.text-left { ... }`

   These are text alignment utility classes.

9. `.card { ... }`, `.list { ... }`

   These are classes to style card-like elements and list elements.

10. `.p { ... }`, `.p-1 { ... }`, `.p-2 { ... }`, `.p-3 { ... }`, ...

    These are utility classes for applying padding and margin.

11. `.grid-2 { ... }`, `.grid-3 { ... }`, `.grid-4 { ... }`, `.grid-2-3 { ... }`

    These are classes to create simple grid layouts.

12. `.btn { ... }`, `.btn:hover { ... }`, ...

    These classes style buttons with various properties and states.

13. `.badge { ... }`, `.alert { ... }`

    These classes style badge-like elements and alert messages.

14. `input { ... }`, `input[type='text']`, `input[type='email']`, ...

    These sections style various form elements.

15. `.navbar { ... }`, ...

    This section styles a navbar element.

16. `@media (max-width: 700px) { ... }`

    This is a media query to adjust styles for screen sizes of 700px or less. These are mobile styles that take effect when the screen size is small.

These are the primary components of this CSS file. It provides a good example of how to structure a CSS file for a modern web application, with custom properties, reset styles, typography styles, component styles, utility classes, and responsive styles.

once all code added. you may open the terminal and go to the backend folder and run 
```
npm run dev
```
you will notice that both backend and front end will start

Please note that the front end dependencies are 2 years old and use node version 14, you may have the latest version of nodejs and this will break your app for not working.

to be able to use a node versioning , you need to use nvm to select the node version to run the code and the command is 
```
nvm use 14
```

if you don't have nvm installed on your machine, please see the following [article](https://heynode.com/tutorial/install-nodejs-locally-nvm/) what is nvm and how to install it and use it in your machine.

in case everything works you will find the following output on your localhost:3000

![Screenshot 2023-07-11 at 2 46 35 PM](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/assets/8089881/dff16647-f35a-4b91-8b5e-45872f0db7a8)
