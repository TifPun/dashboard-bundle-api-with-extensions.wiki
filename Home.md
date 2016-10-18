##Features

###In place
- Front-end React.js UI
- Backend Node.js server
 - receive web server url from front-end
 - bundle JSAPI with Dashboard extensions
 - zip the extension bundle 
 - provides an endpoint for downloading the zipped bundle
 - communicate progress with client continuously using Socket.io

###To do
- Front-end UI: 
 - validate web server url 
 - show loading UI/progress bar while server is processing
 - provide UI for downloading the zipped extension bundle
 - show instructions about how to deploy the extension to web server
 - disable the Submit button until server finishes zipping 
- Backend server
 - handles web server URL differently from ArcGIS Portal URL 
 - send the zipped extensions to front-end
 - make processes asynchronous
 - be able to build multiple bundles simultaneously
- Test the app in Windows OS
- Test the app in prod. environment 