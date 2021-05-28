<h2>Frontend</h2>

Utilisation de la commande native ```ng test``` pour lancer karma et executer les fichiers sepc.ts.

Nous avons décidé de ne tester que les services

Testés : 
* service user
* service active-game
* service admin

Non testés : 
* service chat (service existant mais non implémenté et non utilisé)
* register service
* sidebar service

Code Coverage :

```
ng test --no-watch --code-coverage
```

<p align="center">[[assets/IMG/front-end-code-coverage.png]]</p>

cfr dossier /coverage dans la structure du projet pour plus d'informations sur les tests effectués

<h2>Backend</h2>

Utilisation de la commande native ```npm test``` pour lancer mocha (```npm install --save mocha```) et executer les tests unitaires.

La majorité des routes de l'API sont testées

Non testées :
* Les routes images (GET game icon et GET game image)
* Les routes associées au login et au register

L'implémentation et l'interaction avec la base de donnée MongoDB n'est pas testée. Les middlewares ne sont pas testés non plus.

Code coverage (utilisation de nyc ```npm i --save-dev nyc``` pour récupérer les détails) : 

<p align="center">[[assets/IMG/back-end-code-coverage.png]]</p>