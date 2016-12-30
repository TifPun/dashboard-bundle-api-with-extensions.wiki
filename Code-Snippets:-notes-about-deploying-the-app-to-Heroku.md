Heroku was selected to host the app on production environment since it provides some level of free hosting of Node.js app. The following are some key changes made to the code/environment to make the app work with Heroku:

- **Code**
  - Node: server needs to be created using `server = app.listen()` instead of `require("http").Server(app);`, otherwise socket.io will not recognize connection from client
  - React: In production environment (Heroku server), module id is case sensitive. i.e. when trying to load the module `Container.js` (uppercase "C") using `var Container = require("./container");`  (lowercase "c"), Heroku will fail at the build process and will report a "module" not found error 

- **Environment**
  - React: In this project, the app.js file is generated automatically by browserify. But in order for Heroku to work, make sure the app.js file is not ignored by the .gitignore file, otherwise Heroku will fail at the build process and will report a "module" not found error.

- **Deployment**
  - https://devcenter.heroku.com/articles/multiple-environments#advanced-linking-local-branches-to-remote-apps