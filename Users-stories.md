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

Ce dernier propose de cliquer sur 4 icônes différentes (une par jeu: Morpion, 421, Puissance 4 et Gratic Phones). (par exemple https://devgames3.herokuapp.com/images/game_icon/puissance4)

Lorsqu'un jeu est sélectionné, une nouvelle carte (game-expanded) apparaît en dessous des icônes. Cette carte Comporte quatre éléments : 

* Le titre du jeu sélectionné
* l'image du jeu sélectionné (par exemple https://devgames3.herokuapp.com/images/games/garticPhones)
* La description du jeu sélectionné (par exemple https://devgames3.herokuapp.com/description/morpion)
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
* La carte de profil qui reprend les informations principales de l'utilisateur connecté (username, image et email). Seul l'email est récupéré au près de l'api : par exemple https://devgames3.herokuapp.com/users/email/Dax
* Si un jeu est sélectionné dans le dashboard : la carte de leaderboard qui affiche les meilleurs scores de la communauté pour le jeu sélectionné (par exemple : https://devgames3.herokuapp.com/leaderboard/421)
* Si l'utilisateur connecté est administrateur : la carte des logs administratifs qui affiche la liste des reports utilisateur non traités (https://devgames3.herokuapp.com/admin/reports)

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
<details></details>
<h4>
<code>US5</code> En tant qu’utilisateur, j’aimerais pouvoir me connecter à mon compte afin d’y avoir accès.
</h4>
<details></details>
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
<details></details>
<h4>
<code>US17</code> En tant qu’administrateur, j’aimerais pouvoir sanctionner les personnes ayant un mauvais comportement.
</h4>
<details></details>
