##Features

###In place
- Front-end React.js UI
 - validate web server url 
 - disable the Submit button until server finishes zipping 
 - show loading UI/progress bar while server is processing
 - provide UI for downloading the zipped extension bundle
 - show instructions about how to deploy the extension to web server
- Backend Node.js server
 - receive web server url from front-end
 - handles web server URL differently from ArcGIS Portal URL 
 - bundle JSAPI with Dashboard extensions
 - zip the extension bundle 
 - send the zipped extensions to front-end
 - cancel any ongoing zipping process if client disconnects or if error occurs
 - provides an endpoint for downloading the zipped bundle
 - communicate progress with client continuously using Socket.io

###To do
- Backend server
 - allow multiple clients to connect and get bundle
- Test the app in Windows OS
- Test the app in prod. environment 
- Test the app in HTTPS server

## Notes
- [Code Snippets: Creating server using HTTP module vs. Express](https://github.com/TifPun/dashboard-bundle-api-with-extensions/wiki/Creating-server-using-HTTP-module-vs.-Express)
- [Code Snippets: notes about deploying the app to Heroku](https://github.com/TifPun/dashboard-bundle-api-with-extensions/wiki/Code-Snippets:-notes-about-deploying-the-app-to-Heroku)