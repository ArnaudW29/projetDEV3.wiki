Pour installer notre projet, il faut dans un premier temps télécharger les fichiers se trouvant à l'adresse suivante: https://github.com/ArnaudW29/projetDEV3.git

Ensuite, aller dans le dossier et ouvrir un terminal et rentrer les commandes suivantes:

```bash
REM Update le projet Angular pour utiliser les différents designs que propose Angular Matérial
ng add @angular/material
REM Installe Angular Flex-Layout, ce qui permet au site de devenir responsive
npm install --save @angular/flex-layout @angular/cdk
REM Installe express, path, mongoose,cors, body-parser, socket.io et socket.io-client
npm i --save express path mongoose cors body-parser
```

Une fois tout installé, il ne suffit qu'à faire :

```bash
ng build
```

Cela va compiler l'application

Puis ouvrir un autre terminal et faire : 

```bash
nodemon server
```
Cela va lancer le serveur en localhost

Il ne reste plus qu'à s'y connecter sur le port qui sera précisé dans ce terminal 



