# Shadow

Barre des tâches, Dynamic Island, optimisations Windows et comptes Steam dans un seul programme, pour Windows 10 et 11.

## Installer

Télécharge [Shadow.exe](https://github.com/WhiteShadowX/Shadow-app/releases/latest/download/Shadow.exe), pose-le dans un dossier à toi (pas « Program Files ») et ouvre-le. Au premier lancement, Windows peut afficher « Windows a protégé votre ordinateur », car le programme n'est pas signé : *Informations complémentaires*, puis *Exécuter quand même*.

Les mises à jour s'installent toutes seules.

## Où vont les données

Comptes et réglages restent sur le PC, dans `%APPDATA%\SteamSwitcher`. Shadow ne contacte Internet que pour :

| Service | Quand | Ce qui est envoyé |
| --- | --- | --- |
| GitHub | au lancement, puis toutes les 3 heures | rien d'autre que la demande de mise à jour |
| LRCLIB | paroles activées | titre, artiste et durée du morceau |
| Apple Music | recherche de pochettes activée | titre et artiste |
| Open-Meteo | module Météo affiché | la ville choisie |
| GitHub | module GitHub affiché | le pseudo choisi |

## Crédits

Paroles : [LRCLIB](https://lrclib.net). Icônes de marques : [Simple Icons](https://simpleicons.org) (CC0) et [Lobe Icons](https://github.com/lobehub/lobe-icons) (MIT). Les marques appartiennent à leurs propriétaires.
