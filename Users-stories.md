<h1>Users stories:</h1>
<h4>
<code>US1</code> En tant qu’utilisateur j’aimerais avoir accès à une page d’accueil me permettant de voir la liste des jeux.
</h4>
<details>

La page d'accueil (dashboard) est composée de trois éléments : 
* Un header : celui-ci est commun a chaque page de l'application
* Une sidebar : celle-ci est aussi commune à chaque page
* Le dashboard a proprement parler

Utilisateur connecté :

<p align="center">[[assets/IMG/dashboard.png]]</p>

Visiteur non connecté :

<p align="center">[[assets/IMG/dashboard-user-not-connected.png]]</p>

<h2>Dashboard</h2>

Ce dernier propose de cliquer sur 4 icônes différentes (une par jeu: Morpion, 421, Puissance 4 et Gratic Phones).

Lorsqu'un jeu est sélectionné, une nouvelle carte (game-expanded) apparaît en dessous des icônes. Cette carte Comporte quatre éléments : 

* Le titre du jeu sélectionné
* l'image du jeu sélectionné
* La description du jeu sélectionné
* Un bouton

Si un utilisateur est connecté sur l'application web, le bouton de game-expanded propose a l'utilisateur de jouer au jeu sélectionné.
Sinon, le bouton propose au visiteur de se connecter.

Une carte supplémentaire en dessous de game-expanded donne accès au chat général associé au jeu.

<h2>Header</h2>

Le header peut être divisé en deux sections.

Aligné à gauche se trouve un unique bouton donnant le nom de l'application et permettant de retourner au dashboard.

Aligné à droite peuvent se trouver deux ensembles de boutons : 

* Si le visiteur n'est pas conecté, on y retrouve les boutons "Register" et "Login", permettant respectivement d'accéder aux pages de création de compte et de connexion
* Si l'utilisateur est connecté, on y retrouve de droite à gauche : 
    * L'icône de menu permettant de toggle la sidebar
    * L'icône de profile, activant un menu déroulant avec l'option d'accéder à la page de profil ou de se déconecter
    * Si l'utilisateur connecté est administrateur : l'icône admin permettant d'accéder à la page admin
    * L'icône help permettant d'accéder à la page about

<h2>Sidebar</h2>
La Sidebar est activable uniquement dans le cas où l'utilisateur actif est connecté.

Elle présente trois sections : 
* La carte de profil qui reprend les informations principales de l'utilisateur connecté (username, image et email)
* Si un jeu est sélectionné dans le dashboard : la carte de leaderboard qui affiche les meilleurs scores de la communauté pour le jeu sélectionné 
* Si l'utilisateur connecté est administrateur : la carte des logs administratifs qui affiche la liste des reports utilisateur non traités

<h2>Services</h2>

Trois services sont nécessaires au fonctionnement du dashboard : 
* user.service : permet aux composant qui forment le dashboard, le header et la sidebar de savoir immédiatement si un utilisateur est connecté. Permet également d'effectuer une requête à l'API pour récupérer l'email de l'utilisateur connecté (par exemple https://devgames3.herokuapp.com/users/email/Dax)
* active-game.service : permet aux composant qui forment le dashboard et la sidebar de savoir immédiatement quel jeu est sélectionné (if any). Permet également d'effectuer différentes requêtes à l'API : 
    * Récupérer l'icône du jeu actif (par exemple https://devgames3.herokuapp.com/images/game_icon/puissance4)
    * Récupérer l'image du jeu actif (par exemple https://devgames3.herokuapp.com/images/games/garticPhones)
    * Récupérer la description du jeu actif (par exemple https://devgames3.herokuapp.com/description/morpion)
    * Récupérer le leaderboard du jeu actif (par exemple : https://devgames3.herokuapp.com/leaderboard/421)
* admin.service : permet d'effectuer une requête à l'API pour récupérer la liste des reports utilisateur non traités (https://devgames3.herokuapp.com/admin/reports)

Aucune des requêtes API ne devrait échouer. En effet seule la requête pour récupérer l'email de l'utilisateur pourrait échouer (en cas de nom d'utilisateur inconnu), mais le nom d'utilisateur est enregistré sur base de l'input de la page login (user story 5) en cas de connexion réussie, et donc de couple username/password existant.

<h2>Testing<h2>

Seuls les services sont testés.

Utilisation de HttpClientTestingModule et HttpTestingController pour simuler les requêtes API et tester ces fonctions.

Toutes les fonctions y sont testées à l'exception de quelques unes dans le service user : 
* getUsername() : oneliner, peu utile de le tester
* setUsername(username), setAdminStatus(status) : je n'ai pas trouvé la méthode pour tester des observables

</details>
<h4>
<code>US2</code> En tant que visiteur, j’aimerais avoir accès à une description des jeux proposés.
</h4>
<details></details>
<h4>
<code>US3</code> En tant que visiteur j’aimerais avoir accès à une page d’accueil me permettant de voir le classement général des jeux.
</h4>
<details></details>
<h4>
<code>US4</code> En tant que visiteur, j’aimerais pouvoir créer un compte afin de pouvoir accéder au contenu du site.
</h4>
<details>

Visiteur non connecté :
<p><img src="https://imgur.com/jahzVRT.jpg" alt="Visiteur non connecté" width="750"/></p>
On peux voir le "Login" pour accéder a la page.
<br>

Utilisateur connecté :
<p><img src="https://imgur.com/i2tOSGL.jpg" alt="Visiteur connecte" width="750"/> </p>
On peux voir que le "Login" n'est plus disponible, car nous sommes connecté.

On peut avoir accès au register grâce à un lien se trouvant sur la page login servant à se connecter:
<p align="center">[[assets/IMG/login.png]]</p>

## Mise en place de la détection d'erreurs
* Mots de passe de 6 caractères mini et 30 caractères max
* Email aucune limite de caractères mais détection du signe arobase 
* Username de 20 caractères maximal

Tous les champs ont un besoin d'être remplis pour pouvoir envoyer le formulaire.
## Spécificité 
* Possibilité de cacher le mots de passe ou pas grace a l'icone d'oeil
## Services 
2 services sont nécessaires au fonctionnement de la page register :
* user.service permet aux composant qui forment le dashboard, le header et la sidebar de savoir immédiatement si un utilisateur est connecté.
* register.service permet au bon fonctionnement du formulaire,Permet également d'effectuer différente requête à l'API :
    * Encoder les comptes dans la base de donnée ( via l'adresse :  https://devgames3.herokuapp.com/sendReg) 
## Testing

Seuls les services sont testés.

Utilisation de HttpClientTestingModule et HttpTestingController pour simuler les requêtes API et tester ces fonctions.

</details>
<h4>
<code>US5</code> En tant qu’utilisateur, j’aimerais pouvoir me connecter à mon compte afin d’y avoir accès.
</h4>
<details>
Visiteur non connecté :
<p align="center">[[assets/IMG/login.png]]</p>
<br>
Utilisateur connecté :
<p align="center">[[assets/IMG/utilisateurconnecte.png]]</p>
On peux voir que le "Login" n'est plus disponible, car nous sommes connecté.

On peut avoir accès au login grâce à un lien se trouvant sur la page register servant à s'enregistrer sur le site:
<p align="center">[[assets/IMG/register.png]]</p>

## Mise en place de la détection d'erreurs
* Username inexistant, pas enregistré dans la base de données.
* Mot de passe incorrect, pas lié à l'username entré.

## Spécificité 
* Lien menant à la page register.
## Services 
 service est nécessaire au fonctionnement de la page login :
* user.service permet aux composant qui forment le dashboard, le header et la sidebar de savoir immédiatement si un utilisateur est connecté. 
## Testing

Seuls les services sont testés.

Utilisation de HttpClientTestingModule et HttpTestingController pour simuler les requêtes API et tester ces fonctions.

=======
>>>>>>> master

</details>
<h4>
<code>US6</code> En tant qu’utilisateur, j’aimerais pouvoir jouer au 421.
</h4>
<details></details>
<h4>
<code>US7</code> En tant qu’utilisateur, j’aimerais pouvoir jouer au puissance 4.
</h4>
<details></details>
<h4>
<code>US8</code> En tant qu’utilisateur, j’aimerais pouvoir jouer au morpion.
</h4>
<details></details>
<h4>
<code>US9</code> En tant qu’utilisateur, j’aimerais pouvoir jouer à Gartic phone.
</h4>
<details></details>
<h4>
<code>US10</code> En tant qu’utilisateur, j’aimerais avoir une description de chaque jeu.
</h4>
<details></details>
<h4>
<code>US11</code> En tant qu’utilisateur, j’aimerais pouvoir jouer aux différents jeux proposés.
</h4>
<details></details>
<h4>
<code>US12</code> En tant qu’utilisateur, j’aimerais pouvoir jouer une partie privée avec un ami.
</h4>
<details></details>
<h4>
<code>US13</code> En tant qu’utilisateur, j’aimerais pouvoir jouer en ligne contre des inconnus afin de gagner du elo.
</h4>
<details></details>
<h4>
<code>US14</code> En tant qu’utilisateur, j’aimerais pouvoir signaler un utilisateur se comportant mal.
</h4>
<details></details>
<h4>
<code>US15</code> En tant qu’administrateur, j’aimerais avoir accès à la liste des différents signalements.
</h4>
<details></details>
<h4>
<code>US16</code> En tant qu’utilisateur, j’aimerais pouvoir communiquer avec mon adversaire pendant la partie.
</h4>
<details>
<h1> Spécificités</h1>
<ul>
<li>En arrivant sur le site, le chat n'est pas visible par l'utilisateur. Il lui faut cliquer sur une des icones de jeux pour pouvoir rejoindre le chat associé au jeu sélectionné.</li>
<li> Une fois un chat rejoint, le visiteur se voit recevoir un pseudo "Guest" suivi d'un nombre aléatoire afin de pouvoir quand même être reconnu par les autres utilisateurs.</li>
<li> Il a la possibilité de rejoindre les différents salons et de parler dedans.</li>
<li> Un message prévient lors de l'arrivée ou du départ de quelqu'un dans un salon. </li>
<li>En changeant de salon, la "fenêtre de texte" se vide.</li><li> Il est impossible d'envoyer un message vide.</li>
<li> Les utilisateurs d'un salon ne voient pas les messages envoyés dans les autres salons</li>
<li>Quand l'utilisateur se connecte à son compte, le Guest est remplace par son pseudo </li>
</ul>
<h1> Services utilisés </h1>
<ul
<li> User.service</li>
Le user.service est appelé une première fois au chargement de la page, s'il ne retourne pas de pseudo, un guest est attribué
Il est à nouveau appelé quand l'utilisateur se connecte à son compte pour obtenir le pseudo et l'utiliser dans le chat textuel
<li> active-game.service</li>
Utiliser pour changer de salon à chaque fois que l'utilisateur clique sur une icône de jeux
</ul>

Petite vidéo de présentation : https://youtu.be/gm5C5q-SaCE
</details>
<h4>
<code>US17</code> En tant qu’administrateur, j’aimerais pouvoir sanctionner les personnes ayant un mauvais comportement.
</h4>
<details></details>
