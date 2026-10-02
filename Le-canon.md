# Le canon

Le **canon**, c’est ce que tu as validé : la mémoire de la campagne. Les agents s’appuient dessus pour rester cohérents, et le Gardien s’en sert pour relire leurs propositions.

![Une fiche du canon et ses relations](images/canon-relations.png)

## Les types

**PNJ**, **PJ**, **Lieu**, **Faction**, **Objet**, **Secret**, **Fil d’intrigue**.

Les PJ arrivent au canon quand tu crées leur fiche dans [Personnages](Personnages) : on peut ainsi les relier, les placer dans un moment, et le Sage connaît leur fiche.

## La liste

- **Tout**, puis un bouton par type, filtrent la liste. Les raccourcis du menu (sous **Canon**) ouvrent la liste déjà filtrée.
- Chaque carte montre le nom, le type, la visibilité et le résumé. Un clic ouvre la fiche dans un onglet ; l’icône à côté du nom ouvre ses relations.
- **Graphe des relations** ouvre le graphe de tout le canon.

## Ajouter au canon

En bas de la rubrique : le type, le nom, un résumé facultatif (« en une phrase »), puis **Ajouter**. La fiche s’ouvre aussitôt pour la compléter. Ce que tu crées toi-même entre directement au canon, sans passer par Propositions.

## La fiche

- **En-tête** : type, visibilité, autres noms, et « proposé par… » si un agent en est l’auteur.
- **Résumé** et **description**.
- **Liens** : les relations avec les autres fiches, dans les deux sens. Un clic ouvre la fiche liée.
- **Relier** : écris la nature du lien (« travaille à », « craint », « membre de »), choisis l’autre fiche, puis **Relier**.
- **Images d’ambiance** : voir [Images avec ComfyUI](Images-avec-ComfyUI).
- **Sur la frise** : les moments où la fiche apparaît, et **Ajouter un moment** (déjà rempli avec ce lieu, ce personnage ou ce secret).
- **Demander aux agents** : des demandes prêtes pour l’Architecte ou le Scénariste (voir [Les agents](Les-agents#demander-depuis-une-fiche)).

Boutons :

| Bouton | Effet |
| --- | --- |
| **Modifier** | Nom, autres noms (séparés par des virgules), résumé, description, visibilité |
| **Voir ses relations** | Le graphe centré sur cette fiche |
| **Retirer du canon** | Supprime la fiche (après confirmation) |
| **Fiche de personnage** | Pour un PJ : ouvre sa fiche de jeu |

## La visibilité : qui sait quoi ?

| Visibilité | Sens |
| --- | --- |
| **MJ seul** | Les joueurs ne le savent pas |
| **Connu des PJ** | Tout le groupe le sait |
| **Connu d’un PJ précis** | Un seul personnage le sait (tu écris son nom) |

Les agents respectent la visibilité, la **Vue joueurs** du graphe et de la frise masque ce que les PJ ignorent, et le Chroniqueur propose de la changer après chaque séance.

## Les autres noms

Un PNJ peut avoir plusieurs noms (« Dr Hale », « le docteur »). Ils comptent pour les mentions liées, la recherche et le Gardien, qui signale un nouveau nom déjà porté par quelqu’un d’autre.

## Les mentions liées

Partout où un nom du canon apparaît (réponses des agents, résumés et notes des moments), il devient un lien : survol pour l’essentiel, clic pour la fiche.

![Un nom du canon cité dans une réponse](images/canon-mention.png)

## Le graphe des relations

![Le graphe des relations](images/graphe.png)

- Ouvert depuis **Graphe des relations** (tout le canon) ou l’icône d’une fiche (la fiche et ses voisins sur deux niveaux).
- **Les boutons de type** masquent ou montrent PNJ, lieux, factions…
- **Vue joueurs** ne montre que ce que les PJ connaissent.
- **Déplace un nœud** à la souris : il reste à sa place (bordure épaisse).
- **Figer la disposition** fige tous les nœuds ; **Réorganiser** ne replace que les nœuds libres.
- La disposition est enregistrée dans la campagne : chacun retrouve sa place au prochain affichage.
- Un clic sur un nœud ouvre sa fiche.
