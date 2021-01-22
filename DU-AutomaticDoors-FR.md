# DU-AutomaticDoors - Français

## Introduction
Ce script LUA permet d'automatiser l'ouverture d'une ou plusieurs portes / champs de force à l'aide d'un détecteur de zone. 
L'ouverture est protégée par une authentification paramétrable. Chaque passage est enregistré afin de savoir qui est passé et à quelle heure.

Il est possible d'avoir un écran de suivi indiquant quels sont les derniers joueurs à être passés.
- vert : Le joueur a été autorisé à passer.
- rouge : Le joueur n'a pas été autorisé à passer. 
## Installation
### Composants nécessaire
- 1 Progamming Board
- 1 DataBank
- 1 Detection Zone
- x Door(s)...
- x Force Field(s)...

**Optionnel :**
- 1 Screen (Affichage d'authentification)
- 1 Screen (Admin : Log de passage) 
- x Light(s)

### Script
Copier l'ensemble du code disponible sur ce lien [config.json](https://github.com/YnotnA/DU-LUA/blob/main/AutomaticDoors/config.json) >
clique droit sur la **"Progamming Board"** > **"Advanced"** > **"Paste Lua configuration from clipboard"**

### Connexion avec la Programming Board
Il est nécessaire de connecter la **"Detection Zone"** à la sortie **"Detection"** de la **Programming Board**. Le reste des éléments peuvent être connectés dans n'importe quel ordre.

**Information :** L'ordre de connexion des écrans est important : 
1. Affichage d'authentification
2. Admin (Log de passage)

**Résumé**
![](https://github.com/YnotnA/DU-LUA/blob/main/ressources/images/AutomaticDoors-Connexion.jpg)

### Configuration
Afin d'ajouter des joueurs, il est nécessaire de modifier le script.

Clique droit sur la **"Progamming Board"** > **"Advanced"** > **"Edit Lua script"**

Dans la partie **"SLOTS"** > **"library"** > premier **"start()"**

Ajouter autant de ligne que de joueur autorisé ```{"name": "pipou"},```.

Pipou et pipou2 sont des exemples. Il est fortement recommandé de les supprimer.

```
-- Add autorize Player here Example : {"name": "pipou"},
authorizePlayers = [[{
    {"name": "pipou"},
    {"name": "pipou2"},
}]]
```
