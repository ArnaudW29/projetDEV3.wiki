Après nous être renseignés sur le fonctionnement de heroku, nous avons conclu qu'il n'était pas nécessaire de mettre en place un serveur https en place. En effet, heroku prodigue des services SSL et permet par défaut d'utiliser https.

## Frontend
Pour le FrontEnd, nous n'avons pas beaucoup de sécurité, mais nous utilisons quand même des validators pour le formulaire de création de compte afin de ne pas avoir par exemple des mots de passe ou nom de compte de 1 caractère ou des adresses e-mail non-conforme et il est aussi impossible d'envoyer un formulaire vide.  
> ##### Voici la liste des conditions (Validators) : 
> * nom de compte obligatoire
> * nom de compte de maximum 20 caractères
> * mots de passe obligatoire
> * mots de passe de 6 caractères minimum et 30 maximum
> * email obligatoire 
> * email conforme (avec @ et .com/be/fr etc)

## Backend

Nous avons créé des middlewares afin de vérifier, côté backend, la validité des informations de formulaires envoyés au serveur express par le biai de notre REST API.

Ceci peu paraître redondant car ces formulaires sont déjà testés du côté frontend (cfr supra). Néanmoins, ces sécurité peuvent facilement être contournées, à l'aide d'outils tels que Postman, en envoyant des requêtes à l'API sans passer par le site internet à proprement parler.

> Il est donc, par exemple, impossible de créer un utilisateur sans avoir précisé les champs obligatoires _username_, _password_ et _email_ dans le body de la requête HTTP.  
> De plus, il est impossible de créer un utilisateur dont le username spécifié existe déjà dans la base de donnée.

## Base de donnée

Nous avons sécurisé l'accès à la base de donnée à l'aide d'un utilisateur administrateur protégé par un mot de passe. Ainsi, il est impossible d'accéder aux données enregistrées sans connaître les identifiants nécessaires.