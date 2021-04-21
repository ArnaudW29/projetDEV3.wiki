# Routes
## Jeux
### Descriptions des jeux [GET]
les routes /description/[jeu] renvoient la description du jeu spécifié sous forme de chaîne de caractère.

### Leaderboards des jeux [GET]
Les routes /leaderboard/[jeu] renvoient le leaderboard du jeu spécifié sous forme d'array d'objets

### Icones [GET]
Les routes /images/game_icon/[:id] renvoient l'icone associée à l'id spécifié

### Images du jeu [GET]
Les routes /images/game/[:id] renvoient l'image associée à l'id spécifié

## Admin

### Reports [GET]
La route /admin/reports renvoie la liste des reports utilisateurs sous forme d'array d'objet

### Validation d'un report [POST]
Les routes /admin/validate/[:id] valide un report utilisateur

## Utilisateurs

### Données utilisateur
la route /users/[:id] renvoie les données utilisateurs associées au user_id spécifié sous forme d'objet

### Usernames [GET]
La route /users/[:id] renvoie le nom d'utilisateur associé au user_id spécifié sous forme de chaîne de caractère

### ELO [GET]
Les routes /users/elo/[:id] renvoie l'elo de l'utilisateur associe au user_id spécifé sous forme de nombre

### Nouveau meilleur score [POST]
Les routes /users/new-record/[jeu]/[:id] mettent a jour le meilleur score de l'utilisateur associé à l'id spécifié pour le jeu spécifié

### Déposer une plainte [POST]
La route /users/new-report/[sait pas trop comment implémenter ça] permet de poster un nouveau report utilisateur

### Résultats d'une partie [POST]
La route /users/new-game/[pareil, sait pas exactement comment l'agencer] permet de tenir compte des résultats d'une partie