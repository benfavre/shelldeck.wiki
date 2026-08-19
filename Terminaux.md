# Terminaux

![Un terminal ouvert](images/terminal.png)

## Ouvrir, fermer, naviguer

| | |
|---|---|
| Nouveau terminal | `Ctrl+T` |
| Fermer l'onglet | `Ctrl+W` |
| Onglet suivant / précédent | `Ctrl+Tab` / `Ctrl+Shift+Tab` |

Un terminal ouvert sur un hôte SSH garde sa session tant que l'onglet existe.
**Changer de mode ne détruit pas vos terminaux** : la surface Dev est masquée,
pas fermée, et vos sessions continuent de tourner.

## Diviser l'écran

**Split H** et **Split V** dans la barre d'outils divisent le terminal
horizontalement ou verticalement. Chaque panneau est une session à part
entière.

## Copier, coller, chercher

| | |
|---|---|
| Copier | `Ctrl+Shift+C` |
| Coller | `Ctrl+Shift+V` |
| Rechercher dans la sortie | `Ctrl+F` |
| Effacer l'écran | `Ctrl+L` |

`Ctrl+C` garde son sens habituel : il interrompt la commande en cours, il ne
copie pas. C'est pour ça que la copie utilise `Shift`.

## Taille du texte

Les boutons `−` / `100%` / `+` de la barre d'outils changent la taille du
texte **de ce terminal**. C'est indépendant de la taille de l'interface, qui
se règle dans [Paramètres](Parametres).

## Ce qui se passe quand vous fermez un onglet

Le shell reçoit un signal de fin, il a le temps d'écrire son historique et
d'exécuter ses scripts de sortie, puis il est proprement récupéré. Rien ne
reste en arrière-plan.
