## Création du serveur

La première partie du code du fichier **server.js** correspond à l'initialisation du serveur.

Il y a également l'appel aux modules.

Cette partie est inchangée dans tous les projets.

```javascript
// server.js
//////////////////////////////////////////////////////
var express        = require('express');  
var app            = express();  
var httpServer = require("http").createServer(app);  
var five = require("johnny-five");  
var io=require('socket.io')(httpServer);
 
var port = 3000; 
 
app.use(express.static(__dirname));
 
app.get('/', function(req, res) {  
        res.sendFile(__dirname + '/index.html');
});
 
httpServer.listen(port);  
console.log('Server available at http://localhost:' + port);  

//////////////////////////////////////////////////////
```

## Configuration d'Arduino

La partie intermédiaire du fichier server.js concerne la configuration d'Arduino.

On y voit notamment ce qu'on fait à la connexion et à la déconnexion de la plaque.

```javascript
//////////////////////////////////////////////////////


var led;
 

 var board = new five.Board(); 

//A la comnnection d'Arduino 
board.on("ready", function() {  
    console.log('Arduino connected');
    led = new five.Led(2); // une led branchée sur D2
});


//A la déconnexion d'Arduino
board.on("exit", function() {  
    console.log('Arduino disconnected');
    led.off();
});
 
```