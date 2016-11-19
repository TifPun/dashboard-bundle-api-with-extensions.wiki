Two ways to create server instance: 

```js
// Method 1 - server created by Node, it returns http server only. See method 2 for https
var express = require("express");
var app = express();
app.set("port", (process.env.PORT || 3000));
var server = app.listen(app.get("port"), function(){
  console.log("Server started: http://localhost:" + app.get("port") + "/");
})
```

```js
// Method 2 - server created by Express; useful if the server will be reused
var express = require("express");
var app = express();
// var server = require("https").Server(app); // create HTTPS server 
var server = require("http").Server(app); // create HTTP server 
server.listen((process.env.PORT || 3000), function () {
  console.log("Server started: http://localhost:" + app.get("port") + "/");
});
```

Reference:
- http://stackoverflow.com/questions/17696801/express-js-app-listen-vs-server-listen
- https://github.com/socketio/socket.io/issues/2075