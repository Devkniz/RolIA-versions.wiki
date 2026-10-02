# Connecteur Claude Desktop

Le **connecteur** (un serveur MCP) permet à **Claude Desktop**, à **Claude Code** ou à un autre client MCP de lire ta campagne et tes règles, avec ton abonnement Claude. Il ne modifie jamais rien : au plus, il dépose des propositions que tu valides dans RolIA.

![La rubrique Connecteurs et son journal](images/connecteurs.png)

## Installer le connecteur

1. Installe [Claude Desktop](https://claude.ai/download) et connecte-toi.
2. Ouvre RolIA au moins une fois sur ce poste.
3. Télécharge **`rolia.mcpb`** dans les **[Releases](https://github.com/Devkniz/RolIA-versions/releases/latest)**, à côté des installeurs.
4. Double-clique-le : Claude Desktop propose d’installer l’extension RolIA. Laisse vide le « Dossier de données de RolIA » : l’extension le trouve toute seule.

À chaque nouvelle version de RolIA, télécharge le `rolia.mcpb` de la même version et installe-le de la même façon : il remplace l’ancien.

## La rubrique Connecteurs

- **Campagne suivie** : Claude lit la **dernière campagne ouverte** dans RolIA, même quand RolIA est fermée.
- **Ce que Claude peut faire** : par défaut, il lit seulement. Coche **Déposer des propositions (PNJ, lieux, moments de la frise…) dans ta boîte Propositions** pour qu’il puisse proposer et prendre des notes de séance. Chaque proposition est relue par le Gardien, comme celles de l’Architecte.
- **Journal des appels** : chaque appel de Claude, avec l’heure, l’outil, la demande et le résultat (« fait » ou « refusé ou en erreur »). Le journal se met à jour tout seul toutes les 5 secondes ; **Actualiser** le relit tout de suite.

## Ce que Claude peut faire

| Outil | Ce qu’il fait | Écrit ? |
| --- | --- | --- |
| `regle` | Cherche les extraits de tes livres qui répondent à une question de règle | Non |
| `rechercher` | Cherche par mots-clés dans le canon et la frise | Non |
| `lire_extrait` | Rend le texte complet d’une section de livre | Non |
| `lister_livres` | Liste tes livres de règles | Non |
| `lister_canon` | Liste les entités du canon (par type) | Non |
| `lire_entite` | Rend la fiche complète d’une entité | Non |
| `lire_fiche` | Rend la fiche d’un PJ, valeurs calculées comprises | Non |
| `lire_timeline` | Rend la chronologie (filtres : années, séance, états) | Non |
| `lire_moment` | Rend le détail d’un moment | Non |
| `lire_seance` | Rend la séance en cours : date, notes, résumé validé | Non |
| `preparer_suites` | Rassemble ce qu’il faut pour proposer trois suites à la table | Non |
| `proposer_entite` | Dépose un PNJ, un lieu… dans Propositions | Si autorisé |
| `proposer_moment` | Dépose un moment dans Propositions | Si autorisé |
| `noter_seance` | Ajoute une note horodatée à la séance en cours | Si autorisé |

Les outils de lecture acceptent l’option « pour les joueurs » : Claude ne voit alors que ce que les PJ connaissent, et refuse les fiches « MJ seul ».

## Exemples

Dans Claude Desktop :

> Combien de temps dure un repos long ?
>
> Qu’est-ce que les joueurs savent de la Loge du Phare Noir ?
>
> Résume la séance 3 et propose trois suites.
>
> Propose deux PNJ pour le port d’Innsmouth.

Les PNJ proposés arrivent dans la boîte [Propositions](Propositions) de RolIA, avec « proposé par le connecteur ».
