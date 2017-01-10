Heroku was selected to host the app on production environment since it provides some level of free hosting of Node.js app. The following are some key changes made to the code/environment to make the app work with Heroku, as well as notes about the deployment process:

- **Code**
  - Node: server needs to be created using `server = app.listen()` instead of `require("http").Server(app);`, otherwise socket.io will not recognize connection from client
  - React: In production environment (Heroku server), module id is case sensitive. i.e. when trying to load the module `Container.js` (uppercase "C") using `var Container = require("./container");`  (lowercase "c"), Heroku will fail at the build process and will report a "module" not found error 

- **Environment**
  - React: In this project, the app.js file is generated automatically by browserify. But in order for Heroku to work, make sure the app.js file is not ignored by the .gitignore file, otherwise Heroku will fail at the build process and will report a "module" not found error.
  - packson.json: To make sure the client React app is up-to-date when the app runs, the `browserify` function was moved to the `postinstall` script. 

- **Running app locally**
  - call `heroku local web` and the app can be accessed using http://localhost:5000/

- **Deployment**
  - Heroku needs to be installed and config in the machine. When the installation and config are done, code needs to be added and pushed through the command prompt/Terminal. Typically the following Git commands will be called to do the push:
    - `git add .`
    - `git commit -m "commit comment"`
    - `git push heroku master` // assuming that the code is on master branch and will be pushed to master
    - // A new remote named `heroku` with the master branch will be created on the cloud 
    - If the push needs to come from a non-master branch, call `git push heroku <branchName>:master` instead
  - When the push is done successfully, the app URL can be found from the Heroku Dashboard and the app can be accessed using the Heroku URL e.g. https://morning-taiga-57506.herokuapp.com/.
  - Ref: https://devcenter.heroku.com/articles/multiple-environments#advanced-linking-local-branches-to-remote-apps