## Installer NodeJS

NodeJS est l'outil central. Il vaut mieux ne pas utiliser une version trop ancienne pour pouvoir profiter des dernières nouveautés. Pour ma part, je travaille sous Ubuntu avec la version 8.

Une fois l'installation terminée, si tout va bien, dans un  terminal : 
`node -v`
renvoie votre numéro de version.

## Créer un projet

* Commencer par créer un dossier ayant pour nom celui de votre projet. Disons "debuter".

* Aller ensuite dans ce dossier.

* Lancer la commande `npm init`. Pour l'instant, il suffit de répondre en laissant toutes les valeurs par défaut. Cette commande va créer un fichier **package.json** qui servira à lancer votre application mais aussi à gérer les dépendances pour une autre installation.

* Pour ajouter le module **johnny-five** et que cela soit pris en compte dans le fichier **package.json**, il faut lancer la commande `npm i --save johnny-five`. Vous le verrez apparaître désormais comme dépendance dans le fichier précédent.

* Si votre projet utilise d'autres modules, il faut recommencer cette dernière étape.

* Si vous avez repris un fichier **package.json** d'un autre projet, la commande `npm install` installera tous les modules d'un seul coup.

* Le  fichier de configuration a choisi comme nom par défaut de votre script **server.js**. Il faut donc créer ce fichier à la racine de votre projet. Prenons l'exemple donné sur le site officiel : 

```javascript
var five = require("johnny-five"),
    board = new five.Board();

board.on("ready", function() {
  // Create an Led on pin 13
  var led = new five.Led(13);

  // Strobe the pin on/off, defaults to 100ms phases
  led.strobe();
});
```

* Connecter Arduino à l'ordinateur.

* Dans le terminal, positionné dans le dossier du projet, lancer la commande `npm start` ou `node server.js`.

* Si tout va bien, votre led 13 doit clignoter. Bravo !

