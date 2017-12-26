Dans cette page, nous expliquerons comment utiliser un de mes projets. Comme exemple on prendre le dossier **Dlf_led** permettant de contrôler une led depuis son navigateur.

On pourra ensuite recommencer avec les autres dossiers **Dlf_xxx**.

## Les fichiers

Les fichiers sont à récupérer [ici](https://github.com/dlefur/johnny-five/tree/master/Dlf_led).
Mais le plus simple est de récupérer [l'ensemble du dépôt](https://github.com/dlefur/johnny-five/archive/master.zip).


## Installation des modules

_Pré-requis : avoir installé NodeJS sur son ordinateur_

Dans un terminal, positionné dans le dossier du projet (**Dlf_led/**), lancer la commande `npm install`.

## Préparation d'Arduino

Pour tous les projets utilisant Johnny-Five, la plaque Arduino doit contenir le programme de communication StandardFirmataPlus á installer depuis le programme Arduino IDE : 

File > Examples > Firmata > StandardFirmataPlus

Pour ce projet, il suffit de brancher une led (avec sa résistance) sur la patte D2.

## Lancement du projet

Dans un terminal, positionné dans le dossier du projet, lancer la commande `npm start` ou `node server.js`.

On pourra voir dans le terminal les messages de console venant du fichier **server.js**.

Dans le navigateur, ouvrir la page **http://localhost:3000/**.

On peut alors normalement allumer et éteindre la led en utilisant les deux boutons.

On peut utiliser les outils de développement du navigateur (F12) pour accéder notamment à la console. On y voit les messages de console venant du client, c'est-à-dire du fichier **code.js**.

## Fermeture du projet

Dans le terminal, taper deux fois **Ctrl+C**.

