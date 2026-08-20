# Les autres activités du rail

Quatre entrées du rail, en mode Dev, n'ont pas de page à elles. Les voici.

## Synchronisation serveur

Compare un dossier local et un dossier distant, puis transfère ce qui diffère.
Choisissez la connexion, les deux chemins, et le sens.

C'est l'outil à préférer à un `scp` tapé à la main quand vous répétez le même
transfert : la connexion vient de votre liste d'hôtes, et vous relisez la
destination avant d'envoyer.

## Sites

La liste des sites Inklura Manage auxquels votre compte accède. Chaque site
peut ouvrir directement la zone correspondante du portail dans votre
navigateur.

Le **site actif** — sélectionné depuis la puce en haut de la fenêtre — filtre
ce que vous voyez ailleurs : la barre latérale ne montre alors que les
connexions rattachées à ce site, plus celles qui ne le sont à aucun.

## Récents

L'historique de ce que vous avez ouvert : hôtes, scripts, fichiers. Utile pour
retomber sur ce que vous faisiez hier sans le rechercher.

## Éditeur de fichiers

Un éditeur intégré pour les fichiers de configuration que vous ouvrez au fil
d'une session. Coloration syntaxique, numéros de ligne, repliage.

Il n'a pas vocation à remplacer votre éditeur habituel : il existe pour ne pas
avoir à quitter ShellDeck quand vous devez corriger deux lignes dans un
`nginx.conf`.

---

## Les liens `shelldeck://`

Sous Linux, l'installation enregistre en plus un gestionnaire pour les liens
`shelldeck://`. Un lien de cette forme, cliqué depuis un navigateur ou un
courriel, ouvre ShellDeck directement sur l'élément visé — une demande, un
ticket, un hôte — au lieu de vous laisser le chercher.

Si rien ne se passe au clic, votre système n'a pas retenu l'association :
réexécutez le script d'installation, qui la réenregistre. Voir
[Installation](Installation).
