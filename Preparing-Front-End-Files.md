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

