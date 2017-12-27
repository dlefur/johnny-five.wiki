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

//A la connexion d'Arduino 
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

## Gestion des requêtes côté serveur

La fin du fichier **server.js** indique la gestion des requêtes via **socket.io** côté serveur.

```javascript
//Socket connection handler
io.on('connection', function (socket) {  
    socket.emit('news', { message: "Connection établie !" });
    console.log("socket : " + socket.id);
        
    //Allumage de la led
    socket.on('led:on', function (data) {
        led.on();
        console.log('LED ON RECEIVED');
    });
 
    //Éteignement de la led
    socket.on('led:off', function (data) {
        led.off();
        console.log('LED OFF RECEIVED');
 
    });
});

```

On y voit deux types de sockets : 
* `socket.on()` : le serveur reçoit une requête du client qu'il traite de la façon indiquée.
* `socket.emit()` : le serveur émet une requête vers le client que ce dernier traitera dans le fichier **code.js**.











