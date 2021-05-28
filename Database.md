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
<img src=https://imgur.com/DbYQbeA.png></p>
<p>
La secondes, "reports", contient les IDs du joueur qui signale et qui est signalés ainsi que leurs usernames et un boolean de validation du ticket pour l'administrateur.
<br><img src=https://imgur.com/JthXfdE.png></p>
<p>
La troisième, "users", contient le username, le password, l'email, le statut admin.
<br><img src=https://imgur.com/6eDSAFG.png></p>