# Paramètres

![Les paramètres](images/settings.png)

`Ctrl+,` ou l'engrenage en bas du rail. Les Paramètres se referment sans
perdre ce que vous étiez en train de faire.

## Général

- **Langue de l'interface** — Système, Français, Anglais. Prend effet
  immédiatement, sans redémarrage.
- **Reconnecter les sessions à l'ouverture** — rouvre les sessions actives au
  prochain lancement.
- **Afficher les notifications** — les bulles d'événements de connexion.
- **Confirmer avant fermeture** — demande confirmation s'il reste des sessions.
- **Mise à jour auto** — vérifie et installe les nouvelles versions.
- **Lancer au démarrage de session** et **Démarrer dans la barre système**.

## Apparence

- **Thème** — Dark, Light, Système, Dracula, Nord, Tokyo Night, Gruvbox,
  Solarized, Catppuccin, One Dark. Le changement est instantané.
- **Taille de police de l'interface** — agrandit toute l'interface.
- **Police de l'interface** — la liste ne propose que des polices sans
  empattement. Les polices à chasse fixe sont réservées au terminal et à
  l'éditeur : dans une interface, elles ralentissent la lecture et élargissent
  chaque libellé.

## Terminal et Éditeur

Police à chasse fixe, taille, hauteur de ligne, style et clignotement du
curseur, thème de couleurs du terminal.

> Ces deux onglets n'apparaissent que pour les comptes qui ont accès au mode
> Dev. Ce n'est pas une restriction arbitraire : sans terminal ni éditeur, ils
> ne régleraient rien.

## IA

- **Activer l'assistant** — coupe tout d'un coup.
- **Moteur** — Claude Code, Codex ou une clé d'API. Le moteur détermine ce que
  le compositeur accepte : un moteur en ligne de commande ne reçoit pas
  d'images, et le menu des pièces jointes le signale.
- **Surfaces** — activez l'assistant seulement là où vous le voulez : support,
  demandes, scripts, terminal, nommage…
- **Niveau d'autonomie** — par capacité. Voir [Assistant IA](Assistant-IA).

Les clés d'API sont enregistrées dans le **trousseau du système**, jamais dans
un fichier de configuration ni dans les journaux. Si l'enregistrement échoue,
ShellDeck vous le dit au lieu d'annoncer un succès.
