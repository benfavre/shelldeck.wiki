# Installation et mises à jour

## Installer

Une seule commande, selon votre système.

**Linux et macOS**

```bash
curl -fsSL https://shelldeck.1clic.pro/install.sh | bash
```

**Windows**

```powershell
powershell -c "irm shelldeck.1clic.pro/install.ps1 | iex"
```

Le script télécharge la version correspondant à votre système et à votre
processeur, vérifie son empreinte, puis l’installe dans **`~/.shelldeck/bin`**.

> Aucun droit administrateur n’est demandé : tout se passe dans votre dossier
> personnel.

Sous Linux, le script écrit en plus un raccourci dans
`~/.local/share/applications`. Il sert à deux choses : faire apparaître
ShellDeck dans votre menu d’applications, et enregistrer les liens
`shelldeck://` pour qu’ils ouvrent l’application.

Pour désinstaller : supprimez `~/.shelldeck`, et sous Linux
`~/.local/share/applications/shelldeck.desktop`.

### Si `shelldeck` n’est pas trouvé après l’installation

`~/.shelldeck/bin` n’est probablement pas dans votre `PATH`. Ajoutez à votre
`~/.bashrc` ou `~/.zshrc` :

```bash
export PATH="$HOME/.shelldeck/bin:$PATH"
```

Puis rouvrez votre terminal.

### Bibliothèques manquantes sous Linux

Le script vérifie les dépendances système et vous dit lesquelles manquent le
cas échéant. Sur une distribution Debian ou Ubuntu :

```bash
sudo apt install libssl3 libxkbcommon0 libwayland-client0 libvulkan1 \
                 libfontconfig1 libgtk-3-0 libdbus-1-3
```

## Les mises à jour

ShellDeck vérifie s’il existe une nouvelle version **au démarrage**, puis une
fois par heure. Quand une mise à jour est disponible, elle est téléchargée,
son empreinte SHA-256 est vérifiée, et elle remplace l’exécutable en place.

Vous pouvez couper ce comportement : **Paramètres → Général → Mise à jour
auto**. Il n’existe pas de bouton « vérifier maintenant » : avec le réglage
actif, la vérification se fait toute seule ; désactivé, elle ne se fait plus du
tout et vous réinstallez avec la commande ci-dessus quand vous le souhaitez.

### Ce qui se passe si une mise à jour échoue

Rien n’est perdu. L’exécutable précédent est conservé pendant l’échange, et
il est restauré si le remplacement ne se termine pas – sur les trois systèmes.
Une empreinte qui ne correspond pas fait échouer la mise à jour avant toute
écriture.

## Vérifier votre version

**Aide → À propos de ShellDeck**, ou le coin inférieur droit de la fenêtre.
