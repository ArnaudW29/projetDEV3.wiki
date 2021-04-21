# Routes
## Jeux
### Descriptions des jeux [GET]
les routes /description/[:jeu] renvoient la description du jeu spécifié

### Leaderboards des jeux [GET]
Les routes /leaderboard/[:jeu] renvoient le leaderboard du jeu spécifié sous forme d'array d'objets

### Icones [GET]
Les routes /images/game_icon/[:jeu] renvoient l'icone associée au jeu spécifié

### Images du jeu [GET]
Les routes /images/game/[:jeu] renvoient l'image associée au jeu spécifié

## Admin

### Reports [GET]
La route /admin/reports renvoie la liste des reports utilisateurs sous forme d'array d'objet

### Validation d'un report [POST]
Les routes /admin/validate/[:id] valide un report utilisateur

## Utilisateurs

### Tous les utilisateurs [GET]
la route /users renvoie l'entièreté des données utilisateurs

### Données utilisateur [GET]
les routes /users/[:id] renvoie les données utilisateurs associées au user_id spécifié

### Création d'un utilisateur [PUT]
La route /user crée un nouvel utilisateur dans la base de données

### ELO [GET]
Les routes /users/elo/[:id] renvoie l'elo de l'utilisateur associe au user_id spécifé

### ELO [POST]
Les routes /users/elo/[:id] modifient l'elo de l'utilisateur associe au user_id spécifié

### Nouveau meilleur score [POST]
Les routes /users/new-record/[:id]?game=[jeu] mettent a jour le meilleur score de l'utilisateur associé à l'id spécifié pour le jeu spécifié

### Déposer une plainte [PUT]
La route /users/new-report permet de poster un nouveau report utilisateur

### Résultats d'une partie [POST]
La route /users/finished-game?game=[jeu] permet de tenir compte des résultats d'une partie