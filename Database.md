<p><h1>Organisation de la base de données:</h1></p>
<br>
<p>La base de donnée est séparées en trois collections.</p>
<br>
<p>
La première, "games", contient:
<ul>
<li>les libellés des jeux (varchar)</li>
<li>leur description (varchar)</li>
<li>le classement (sous forme d'objet) avec les pseudos des utilisateurs (varchar) et leurs scores (integer)</li>
</ul>
<br>
<details><img src=https://imgur.com/DbYQbeA.png></p></details>
<p>
La secondes, "reports", contient:
<ul>
<li>les IDs du joueur qui signale et qui est signalé (varchar)</li> 
<li>les usernames du joueur qui signale et qui est signalé (varchar)</li>
<li>la validation du ticket pour l'administrateur (boolean)</li>
</ul>
<br>
<details><img src=https://imgur.com/JthXfdE.png></details></p>
<p>
La troisième, "users", contient:
<ul>
<li>le username (varchar)</li>
<li>le password (varchar)</li>
<li>l'email (varchar)</li>
<li>le statut admin (boolean)</li>
<li>le nombre de signalement (integer)</li>
<li>le statut blacklist/whitelist (boolean)</li>
<li>le record effectué sur chaque jeu (integer)</li>
</ul>
<br>
<details><img src=https://imgur.com/6eDSAFG.png></details></p>