# Premiers pas

## Un compte est nécessaire

ShellDeck ne s'utilise pas hors connexion. Au premier lancement, l'écran
d'accueil propose **Se connecter à Inklura Manage** ; la connexion s'ouvre dans
votre navigateur, puis rend la main à l'application.

Il n'y a pas de mode invité : c'est le compte qui détermine ce que vous voyez.

## Les trois modes

Le sélecteur en haut à droite bascule entre les surfaces auxquelles votre
compte a droit. Si vous n'y avez droit qu'à une, le sélecteur n'apparaît pas.

| Mode | Pour qui | Ce qu'on y trouve |
|---|---|---|
| **Utilisateur** | tout le monde | Vos sites, vos demandes, l'accès à Manage |
| **Support** | équipes support Inklura | Le triage des tickets et des demandes |
| **Dev** | équipe plateforme Inklura | Terminaux, SSH, scripts, redirections, éditeur |

Un point qui surprend souvent : **les commandes suivent la surface, pas le
droit**. Un compte qui a accès au mode Dev ne voit pas les commandes de
terminal tant qu'il est en mode Utilisateur. C'est voulu — la palette ne
propose que ce qui existe là où vous êtes.

## Se repérer en mode Dev

- **Le rail** (colonne d'icônes à gauche) liste les activités : connexions,
  terminaux, scripts, redirections, synchronisation, sites, récents, éditeur.
- **Le panneau** juste à côté suit l'activité sélectionnée.
- `Ctrl+B` replie le panneau et garde le rail.
- `Ctrl+Shift+P` ouvre la palette de commandes — le moyen le plus rapide
  d'atteindre n'importe quoi sans chercher dans les menus.

## Si quelque chose manque

Une commande absente n'est jamais un bug d'affichage : c'est que votre compte
ou la surface courante n'y donne pas accès. Changez de mode, ou vérifiez vos
droits auprès de l'équipe.
