## Préparation d'Arduino IDE

je vous conseille de travaille avec une version récente d'Arduino. la version par défaut d'Arduino IDE sous Ubuntu ne fonctionne pas. Il faut télécharger une version depuis

Dans les préférences d'Arduino IDE, ajouter l'URL : <http://arduino.esp8266.com/stable/package_esp8266com_index.json>.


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

**Attention : le nom figure en dessous de la plaque !**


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
    var led = new five.Led(3);
    led.blink(1000);
});
```