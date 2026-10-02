# Les agents

RolIA travaille avec une équipe d’agents spécialisés. Tu leur parles dans un seul fil, la **Discussion**. Ceux qui inventent du contenu ne l’écrivent jamais directement dans ta campagne : tout passe par la boîte [Propositions](Propositions).

![Le bouton « @ » : les agents et des demandes prêtes à envoyer](images/agents-chat.png)

## Qui fait quoi

| Agent | Son travail | Comment l’appeler |
| --- | --- | --- |
| **Sage des règles** | Répond aux questions de règles en citant tes livres | Sans rien ajouter : écris ta question |
| **Architecte du monde** | Propose des PNJ, lieux, factions et objets ; dessine des plans | `@Architecte …` |
| **Scénariste** | Propose des fils d’intrigue, des secrets, des pistes pour la suite | `@Scénariste …` |
| **Archiviste** | Transforme tes notes de séance en moments joués sur la frise | `@Archiviste` suivi de tes notes |
| **Souffleur** | À la table : trois suites contrastées à la situation | `@Souffleur`, ou « Et maintenant ? » en mode table |
| **Gardien du canon** | Relit chaque proposition avant qu’elle t’arrive | Automatique |
| **Chroniqueur** | Écrit le compte rendu de la séance | Automatique, quand tu clos une séance |

## Écrire aux agents

- Un message **sans @** part au Sage.
- **@ en tête de message** : RolIA propose les agents. ↑ ↓ pour choisir, Entrée ou Tab pour compléter, Échap pour fermer la liste. Un agent ne s’appelle qu’en tête de message.
- Le bouton **@** à côté d’**Envoyer** ouvre **Agents et actions possibles** : chaque agent, son rôle, et des exemples qu’un clic place dans la saisie.
- **Ctrl+Entrée** envoie le message.
- Pendant que l’agent écrit, sa réponse s’affiche au fil de l’eau. Une fois finie, son coût apparaît en bas à droite de la bulle.
- L’historique de la discussion est gardé dans la campagne.

### Les liens dans les réponses

- **Les sources** `[1]`, `[2]`… : survol pour voir le livre et la page, clic pour ouvrir l’extrait dans un onglet. La liste des sources est rappelée sous la réponse.
- **Les noms du canon** (un PNJ, un lieu…) deviennent des liens : survol pour l’essentiel (type, visibilité, résumé), clic pour ouvrir la fiche.

## Le Sage des règles

> Comment marche l’avantage ?
>
> Ada peut-elle crocheter cette serrure ?

- Il cherche dans ta [bibliothèque](Bibliothèque-et-Sage-des-règles) (SRD fourni pour D&D, Archives of Nethys pour Pathfinder, tes PDF importés) et **cite la page**. S’il ne trouve pas, il le dit.
- Il connaît la **fiche d’un PJ cité** dans ta question : « Ada peut-elle… » s’appuie sur les valeurs de la fiche d’Ada.

![Une réponse du Sage, avec ses sources](images/sage-citation.png)

## L’Architecte du monde

> @Architecte trois PNJ pour le port
>
> @Architecte un caveau sous la maison, trois salles et un passage secret

- Il propose des **PNJ, lieux, factions et objets**, avec un résumé, une description utilisable en jeu, une raison (« Pourquoi ») et les liens vers le canon existant (« travaille à Maison Whitlock »).
- Demande-lui un lieu à explorer, et il **dessine le plan** (voir [Cartes et plans](Cartes-et-plans)).
- Il lit le canon et le registre des rejets : il ne repropose pas une idée que tu as refusée.

![L’Architecte propose des habitants pour un lieu](images/architecte.png)

## Le Scénariste

> @Scénariste un secret de la gouvernante
>
> @Scénariste deux pistes pour la prochaine séance

Il propose des **fils d’intrigue** et des **secrets** (au canon), et des **pistes** pour la suite (sur la [frise](La-frise), en pointillés).

## L’Archiviste

> @Archiviste Ils sont arrivés au manoir à la nuit tombée. Mme Pell les a reçus…

Colle tes notes de séance après `@Archiviste` : il en fait des **moments joués** pour la frise, avec leur lieu et les personnages présents. Tu les valides dans Propositions, section « Pour la frise ».

![L’Archiviste transforme des notes en moments](images/archiviste.png)

## Le Souffleur

À la table, il propose **trois suites contrastées** d’après tes notes de séance :

- **Dans le plan** : ramène vers les fils prévus, sans forcer ;
- **Conséquence** : ce que le monde fait en réaction aux joueurs ;
- **Imprévu** : une complication cohérente avec le canon.

`@Souffleur` seul s’appuie sur tes notes ; `@Souffleur ils ont fui par la fenêtre` décrit la situation. Voir [Jouer une séance](Jouer-une-séance).

## Le Gardien du canon

Il relit **chaque lot de propositions** avant qu’il arrive dans ta boîte, et ajoute ses remarques sous la proposition. Il repère notamment :

- un nom déjà pris au canon (même sans l’article, ou porté comme autre nom) ;
- un nom presque identique, à une lettre près ;
- une idée déjà rejetée, ou déjà en attente de validation ;
- deux propositions du même lot qui se doublonnent ;
- une contradiction avec ce que dit le canon.

## Le Chroniqueur

Quand tu **clos une séance**, il écrit le compte rendu : un résumé, les moments joués pour la frise, et ce que les PJ ont appris (les fiches du canon dont la visibilité change). Tout arrive dans [Propositions](Propositions).

## Demander depuis une fiche

Les fiches du canon et de la frise ont des boutons qui préparent une demande dans la saisie du chat. Tu peux la retoucher avant d’envoyer.

| Fiche | Boutons |
| --- | --- |
| Lieu | Proposer des PNJ pour ce lieu · Proposer une intrigue ici |
| Faction | Proposer des membres · Proposer un secret |
| PNJ | Proposer ses proches · Proposer un secret |
| PJ | Proposer son entourage · Proposer une intrigue liée à son passé |
| Objet | Proposer où le trouver · Proposer une intrigue |
| Secret, fil d’intrigue | Proposer les PNJ impliqués |
| Moment de la frise | Proposer des suites |

## Ce que les agents respectent

- **La visibilité** : ce qui est « MJ seul » ne fuit pas dans un texte destiné aux joueurs.
- **Le registre des rejets** : une idée rejetée, avec ta raison, ne revient pas.
- **Ton dernier mot** : un agent propose, seul ton clic sur **Valider** change la campagne.
