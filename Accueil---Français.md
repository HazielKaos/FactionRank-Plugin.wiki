## Introduction

Faction-Rank est un plugin de classement faction compatible avec Faction, Faction-UUID et savage Faction

## Fonctionnalités

Stockage des informations:
  
- **SQLite** (stockage interne)
- **MySQL** (stockage externe)

Commandes :

- **frank** - Affiche le classement faction
- **farank** -Commande de base pour l'administration
- **farank reset** - Remet a zéro le classement faction
- **farank unregister <faction>** - Blacklist une faction du classement (ex faction staff)
- **farank register <faction>** - Whitelist une faction dans le classement (ex faction staff)
- **farank addpoints <faction> <point>** - Ajoute des points a la faction
- **farank removepoints <faction> <point>** - Retire des points a la faction
- **farank purge <faction>** - Remet a zéro les stats d'une faction

Permissions :

- **frank** - Aucune
- **farank** - frank.admin

## Panel web

**Uniquement** compatible avec l'utilisation d'une base de donnée (mode de stockage SQL)

Fonctionnalités :

- **Affichage** - Du classement des faction avec une fonction de tri et de nombre de faction par page
- **API** - Permet de récupérer un fichier json comprenant le classement faction pour afficher sur un autre site ou une autre page

**API **:

https://monsite.com/frank-web/api.php?&top= **< nombre de factionMax >**?&order=**< asc/desc >**?&display=**< full/name >**

top = Nombre de faction a afficher dans le json **doit etre un entier**
order = sens du fichier json asc du mieux classé au moins bien classé, desc l'inverse
display = information contenu sur la faction (Full : nom, claim, membres, kill, points, total) (Name: nom, total)
