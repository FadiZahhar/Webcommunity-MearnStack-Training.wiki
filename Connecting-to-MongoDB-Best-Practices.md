# Connection Best Practice

One best practice for managing configuration data such as the MongoDB connection string is to use environment variables. This way, sensitive data like database URLs, passwords, and API keys aren't hard-coded into your application and can be easily changed without modifying the code.

To manage environment variables, you can use the config npm package.

First, install the package with:
(no need to install it, since we already set in the package.json from start)
npm install config
Then, you can create a config folder in your project root directory, and inside the config folder, create a default.json file for default configurations:

```
{
  "mongoURI": "mongodb://localhost:27017/myapp"
}
```
If you have any sensitive data that you don't want to commit to your repository, you can create a custom-environment-variables.json file, also in the config folder. This file maps the names of the environment variables to their locations in the configuration structure:

```
{
  "mongoURI": "MONGO_URI"
}
```
In this case, the mongoURI configuration property will be loaded from the MONGO_URI environment variable.

In your code, you can then use the config package to get the MongoDB connection string:

```javascript
const mongoose = require('mongoose');
const config = require('config');
const db = config.get('mongoURI');

const connectDB = async () => {
  try {
    await mongoose.connect(db, {
      useNewUrlParser: true,
      useUnifiedTopology: true,
      useCreateIndex: true,
      useFindAndModify: false
    });
    console.log('MongoDB Connected...');
  } catch (err) {
    console.error(err.message);
    process.exit(1);
  }
};
```
This approach gives you flexibility and keeps sensitive data out of your code. When deploying your app, you just need to ensure that the environment variables are properly set in the deployment environment. For local development, you could use a package like dotenv to manage your environment variables.

you may find the repo for the following code [here](https://github.com/FadiZahhar/Webcommunity-MearnStack-Training/tree/Connecting-MongoDB)