# create the root folder
you may create a root folder and name it backend.
then .

1. npm init (initialize a package json file)
2. fill the information needed for your project.

then you may install the dependencies shared [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki/Backend-Dependencies).

1st:
install all required dependencies

2nd:
install all required development dependencies

3rd: configure scripts to be able to run a server,

`
"scripts": {
		"start": "node server.js",
		"server": "nodemon server.js"
	},

`


# What is Nodemon
Nodemon is a utility developed to increase productivity when developing a Node.js application. It is a tool that helps develop applications by automatically restarting the node application when file changes in the directory are detected.

When you're developing a Node.js application, typically you would have to stop and restart the server each time you make a change in order for that change to take effect. This can be a bit of a hassle. Nodemon simplifies this process by watching the files in your directory and automatically restarting the server whenever it detects a file has been saved with changes.

This can significantly streamline the development process as it saves you the time and effort of manually stopping and starting the server every time you make a change to your code.

[back to home page](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/wiki)