<h2>Routes users</h2>

Toutes les routes associées à la manipulation d'utilisateur

<code>GET /users/

Get tous les utilisateurs

<br>

```json
[
    {
        "_id": "607701d0b0ecbbef305074fc",
        "username": "TheGregouze",
        "email": "email1@gmail.com",
        "admin": true,
        "warning": 0,
        "blacklist": false,
        "scoreGame1": 50,
        "scoreGame2": 43,
        "scoreGame3": 11,
        "scoreGame4": 57,
        "password": "psw1"
    },
    {
        "_id": "607701f9b0ecbbef305074fe",
        "username": "Dax",
        "email": "email2@gmail.com",
        "admin": true,
        "warning": 0,
        "blacklist": false,
        "scoreGame1": 30,
        "scoreGame2": 41,
        "scoreGame3": 27,
        "scoreGame4": 2,
        "password": "psw2"
    },
    {
        "_id": "6077021bb0ecbbef30507500",
        "username": "Pin1",
        "email": "email3@gmail.com",
        "admin": true,
        "warning": 0,
        "blacklist": false,
        "scoreGame1": 13,
        "scoreGame2": 7,
        "scoreGame3": 10,
        "scoreGame4": 28,
        "password": "psw3"
    },
    {
        "_id": "6077023db0ecbbef30507502",
        "username": "Seb",
        "email": "email4@gmail.com",
        "admin": true,
        "warning": 0,
        "blacklist": false,
        "scoreGame1": 49,
        "scoreGame2": 31,
        "scoreGame3": 4,
        "scoreGame4": 16,
        "password": "psw4"
    },
    {
        "_id": "60927200c08a184e38e95379",
        "username": "Test",
        "email": "test@hotmail.com",
        "password": "Test123",
        "admin": false,
        "warning": 0,
        "blacklist": false,
        "scoreGame1": 0,
        "scoreGame2": 0,
        "scoreGame3": 0,
        "scoreGame4": 0,
        "__v": 0
    }
]
```

<code>GET /users/[:userId]</code>

Get les informations de l'utilisateur spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **userId**      |       n° d'Id de l'utilisateur
 
<br>

```json
{
    "_id": "6077023db0ecbbef30507502",
    "username": "Seb",
    "email": "email4@gmail.com",
    "admin": true,
    "warning": 0,
    "blacklist": false,
    "scoreGame1": 49,
    "scoreGame2": 31,
    "scoreGame3": 4,
    "scoreGame4": 16,
    "password": "psw4"
}
```

<code>DELETE /users</code>

Suppression d'un utilisateur

> **Body** urlencoded
>
> Parameter       |       Value
> ---             |       ---
> **username**    |       username
> **password**    |       password

<br>

```
OK
```

<code>GET /users/username/[:userId]</code>

Get le username de l'utilisateur spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **userId**      |       n° d'Id de l'utilisateur
 
<br>

```json
"TheGregouze"
```

<code>GET /users/email/[:username]</code>

Get l'email de l'utilisateur spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **username**    |       username
 
<br>

```json
"email2@gmail.com"
```

<code>GET /users/isAdmin/[:username]</code>

Get le statut de l'utilisateur spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **username**    |       username
 
<br>

```json
true
```

<code>PUT users/sendReg</code>

Crée un utilisateur

> **Body** urlencoded
> 
> Parameter       |       Value
> ---             |       ---
> **username**    |       username
> **password**    |       password
> **email**       |       username@email.be

<br>

```json
{
    "_id": "60b0ec5777950d0004d1edb6",
    "username": "username",
    "email": "username@email.be",
    "password": "password",
    "admin": false,
    "warning": 0,
    "blacklist": false,
    "scoreGame1": 0,
    "scoreGame2": 0,
    "scoreGame3": 0,
    "scoreGame4": 0,
    "__v": 0
}
```

<code>POST /login/userpsw</code>

Vérifie l'existence d'un utilisateur

> **Body** urlencoded
> 
> Parameter       |       Value
> ---             |       ---
> **username**    |       username
> **password**    |       password

<br>

```json
true
```

<h2>Routes admin</h2>

Toutes les routes associées aux outils administratifs

<code>GET /admin/reports

Get tous les logs administratifs

<br>

```json
[
    {
        "_id": "607702a5b0ecbbef30507503",
        "reporter": "607701d0b0ecbbef305074fc",
        "reported": "607701f9b0ecbbef305074fe",
        "msg": "Il est po gentil",
        "validation": false,
        "reporterUsername": "TheGregouze",
        "reportedUsername": "Dax"
    },
    {
        "_id": "6077038fb0ecbbef30507506",
        "reporter": "6077023db0ecbbef30507502",
        "reported": "607701f9b0ecbbef305074fe",
        "msg": "Il est mauvais. Pas bon aim.",
        "validation": false,
        "reporterUsername": "Seb",
        "reportedUsername": "Dax"
    }
]
```

<h2>Routes games</h2>

Toutes les routes associées aux jeux

<code>GET /description/[:jeu]

Get la description du jeu spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **jeu**         |       nom du jeu

<br>

```json
"C'est un jeu de stratégie ou il faut bien placer son symbole dans une grille afin d'en aligner 3."
```

<code>GET /leaderboard/[:jeu]

Get le leaderboard du jeu spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **jeu**         |       nom du jeu

<br>

```json
[
    {
        "pseudo": "TheGregouze",
        "score": 43
    },
    {
        "pseudo": "Dax",
        "score": 41
    },
    {
        "pseudo": "Seb",
        "score": 31
    },
    {
        "pseudo": "Pin1",
        "score": 7
    }
]
```

<code>GET /images/game_icon/[:jeu]

Get l'icône du jeu spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **jeu**         |       nom du jeu

<br>

<code>GET /images/game/[:jeu]

Get l'image du jeu spécifié

> Paramètre       |       Valeur
> ---             |       ---
> **jeu**         |       nom du jeu