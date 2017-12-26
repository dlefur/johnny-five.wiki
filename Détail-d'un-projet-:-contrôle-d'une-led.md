## Les fichiers

Les fichiers sont à récupérer [ici](https://github.com/dlefur/johnny-five/tree/master/Dlf_led).

Il faut placer ces fichiers dans un dossier propre à ce projet.

## Installation des modules

_Pré-requis : avoir installé NodeJS sur son ordinateur_

Dans un terminal, positionné dans le dossier du projet, lancer la commande `npm install`.

## Préparation d'Arduino

Pour tous les projets utilisant Johnny-Five, la plaque Arduino doit contenir le programme de communication StandardFirmataPlus á installer depuis le programme Arduino IDE : 

File > Examples > Firmata > StandardFirmataPlus

Pour ce projet, il suffit de brancher une led (avec sa résistance) sur la patte D2.

## Lancement du projet

Dans un terminal, positionné dans le dossier du projet, lancer la commande `npm start` ou `node server.js`.

On pourra voir dans le terminal les messages de console venant du script **server.js**.

Dans le navigateur, ouvrir la page **http://localhost:3000/**


