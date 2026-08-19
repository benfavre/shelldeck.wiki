# Mode Support

Réservé aux équipes support d'Inklura. C'est le poste de triage : les tickets
d'un côté, les demandes de l'autre.

![L'accueil du mode Support](images/support-accueil.png)

## Les quatre compteurs

Tickets ouverts, SLA à risque, non assignés, demandes visibles. Ils sont
cliquables : chacun ouvre la liste correspondante, déjà filtrée.

Le bloc **Commencer le triage** met en avant les urgences et les éléments sans
propriétaire — l'ordre dans lequel prendre les choses quand la file est
longue.

## Un fil de ticket

C'est là que se passe l'essentiel du travail.

![Un fil de ticket](images/support-ticket.png)

Le fil mélange plusieurs natures d'événements, chacune reconnaissable :

- les **messages** du client et de l'équipe ;
- les **notes internes**, visibles seulement côté support ;
- les **événements système** — par exemple un dispatch vers une instance ;
- l'indication qu'un collègue est **en train de rédiger**, pour éviter que deux
  personnes répondent en même temps.

### Le brouillon IA

Quand l'assistant propose une réponse, elle apparaît comme **brouillon**, pas
comme message. Rien n'est envoyé au client tant que vous n'avez pas tranché :

| Bouton | Effet |
|---|---|
| **Régénérer** | Redemande une proposition |
| **Modifier** | Reprend le texte dans le compositeur pour le retravailler |
| **Rejeter** | Écarte le brouillon |
| **Publier** | Envoie la réponse au client |

C'est le principe général de l'assistant dans ShellDeck : il prépare, vous
décidez. Voir [Assistant IA](Assistant-IA).

### Quand un envoi échoue

Un message qui n'est pas parti est marqué **Échec d'envoi** et porte son propre
bouton **Réessayer**. Il n'est ni perdu, ni silencieusement supprimé.

### Le compositeur

`Entrée` envoie, `Maj+Entrée` passe à la ligne. Le sélecteur à droite choisit
la nature de ce que vous écrivez — une réponse au client ou une note interne.

## Les demandes

![L'onglet Demandes](images/support-demandes.png)

Même logique que les tickets, avec ses propres filtres : **Toutes**,
**À traiter**, **En cours**, **Résolues**. Choisissez une demande dans la liste
pour lire le fil, commenter, ou changer son statut.

Un ticket peut être **converti en demande** quand il relève du suivi produit
plutôt que du support courant.
