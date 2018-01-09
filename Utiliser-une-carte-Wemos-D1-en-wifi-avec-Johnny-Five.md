## Le paquets nécessaires

On a besoin en plus des paquets habituels des paquets **firmata** et **etherport-client** : 

```
npm init
npm i --save socket.io
npm i --save express
npm i --save johnny-five
npm i --save firmata
npm i --save etherport-client
```

## Branchement

Pour ce projety qui fait clignoter une led, il suffit de la brancher sur la patte **GPIO 3**.

<span style="color:red"> **Attention : le nom figure en dessous de la plaque !** </span>

<span style=“color:green;”> text goes here</span>


## Le fichier example.js

```javascript 
var five = require("johnny-five");
var EtherPortClient = require("etherport-client").EtherPortClient;
// update host to the IP address for your ESP board
var board = new five.Board({
    port: new EtherPortClient({
        host: "10.0.0.17", // #TODO UPDATE!
        port: 3030
    }),
    timeout: 1e5,
    repl: false
});

board.on("ready", function() {
    console.log("READY!");
    var led = new five.Led(2);
    led.blink(500);
});
```