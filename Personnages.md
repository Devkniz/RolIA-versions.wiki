# Personnages

La rubrique **Personnages** tient les fiches des personnages joueurs, avec les calculs du système de jeu. Chaque PJ est aussi au [canon](Le-canon) : on peut le relier, le placer dans un moment, et le Sage connaît sa fiche.

| L’Appel de Cthulhu 7e | D&D 5e |
| --- | --- |
| ![Une fiche d’investigateur](images/fiche-investigateur.png) | ![Une fiche de D&D 5e](images/fiche-dnd5e.png) |

## Créer un personnage

- **Nom du personnage**, **Joueur** (facultatif), puis **Créer**. La fiche s’ouvre dans un onglet, au format du jeu de la campagne.
- Ou **Importer depuis Foundry** : dans Foundry VTT, clic droit sur l’acteur › **Export Data**, puis choisis le fichier JSON. La fiche arrive remplie. L’import marche pour **L’Appel de Cthulhu 7e** et **D&D 5e** ; pour Pathfinder 2e, il n’est pas encore disponible. Ce qui n’a pas pu être repris est listé dans les notes de la fiche. Les sorts D&D importés arrivent au niveau 0 : corrige-les.

## Ce qui est commun aux trois fiches

- **On modifie sur place** : chaque champ se saisit directement, et les **valeurs dérivées se recalculent pendant la saisie**.
- **Enregistrer** garde les changements, **Annuler** revient à la fiche enregistrée. Tant qu’une saisie n’est pas enregistrée, la fiche ne se recharge pas sous tes doigts.
- **Voir au canon** ouvre l’entité PJ ; l’icône à côté du nom ouvre ses relations.
- **Joindre la fiche PDF** garde l’original (une copie va dans le dossier de la campagne) ; ensuite **Ouvrir la fiche PDF** (avec le lecteur du système) ou **Retirer le PDF**.
- **Images d’ambiance** : le portrait du PJ (voir [Images avec ComfyUI](Images-avec-ComfyUI)).
- **Supprimer** efface le personnage, ses liens au canon et sa place dans les moments (après confirmation).

## L’Appel de Cthulhu 7e : l’investigateur

- **Identité** : métier, âge, sexe, résidence, lieu de naissance.
- **Caractéristiques** (FOR, CON, TAI, DEX, APP, INT, POU, ÉDU) avec leur moitié et leur cinquième, et un bouton 🎲 pour le jet.
- **Points et santé mentale** : PV, PM et SAN (avec maximum et valeur de départ calculés), Chance (avec son jet). Valeurs dérivées : **Impact**, **Carrure**, **Mouvement**.
- **États** : blessure grave, mourant, inconscient, folie temporaire, folie durable.
- **Compétences** avec leur valeur, une **coche d’expérience** et un jet. Coche une compétence réussie en jeu : elle pourra progresser.
- **Armes**, **Équipement**, **Argent et biens** (niveau de vie, espèces, avoirs).
- **Historique** : description, idéologie et croyances, personnes importantes, lieux significatifs, biens précieux, traits, blessures et cicatrices, phobies et manies, tomes, sorts et artefacts, rencontres avec des entités étranges. Plus des **Notes**.

**Les jets** : un clic sur 🎲 lance 1d100 contre la valeur et donne le niveau de réussite : réussite critique, extrême, majeure, ordinaire, échec ou maladresse.

**Phase d’amélioration** (après une séance) : chaque compétence cochée tente de progresser (un d100 au-dessus de la valeur, ou au-dessus de 95 : +1d10). Une compétence qui atteint 90 % rapporte de la SAN. Les coches sont ensuite effacées. Le résultat s’affiche compétence par compétence.

## D&D 5e (règles 2024)

- **Identité et niveau** : espèce, historique, alignement, taille ; les classes avec leur niveau et leur dé de vie ; la sous-classe (au niveau 3).
- **Montée de niveau guidée** : choisis la classe (une des tiennes, ou une nouvelle pour multiclasser) et les PV (valeur fixe ou jet du dé), puis **Gagner un niveau** (ou **Choisir la première classe**). RolIA ajoute les PV, met à jour le bonus de maîtrise et dit ce qui reste à choisir (don, sous-classe) et ce qu’il faut vérifier dans les règles de la classe.
- **Caractéristiques et sauvegardes** : scores, modificateurs, maîtrise des jets de sauvegarde (JS) et leurs bonus.
- **Combat** : PV et PV maximum, PV temporaires, classe d’armure, vitesse en mètres. Calculés : **initiative**, **perception passive**, **DD des sorts** et **attaque des sorts**. Case **Inspiration héroïque**.
- **Compétences** : maîtrise (aucune, maîtrise ou expertise) et bonus calculé.
- **Armes et attaques**, **Sorts** avec les **emplacements** (dépensés et maximum par niveau), **Inventaire** au poids avec la **capacité de charge** (au-delà : « surchargé », vitesse plafonnée), monnaie, **Aptitudes et notes**.

## Pathfinder 2e (Remaster)

- **Identité et niveau** : ascendance, héritage, historique, classe, PV de classe par niveau, PV d’ascendance.
- **Gagner un niveau** : RolIA ajoute les PV et liste ce qui reste à choisir à ce niveau (dons de classe, d’ascendance, de compétence ou généraux, augmentation de compétence, augmentations d’attribut).
- **Attributs** et **attribut clé** de la classe.
- **Perception, sauvegardes et défense** : un rang par ligne (inexpérimenté, qualifié, expert, maître, légendaire) et la valeur calculée, dont la **CA** et le **DD de classe**. Armure (bonus d’objet, plafond de DEX), PV, vitesse.
- **Compétences** : rang et bonus calculé.
- **Armes et attaques**, **Dons**, **Sorts**, **Inventaire** avec l’**Encombrement**, **Notes**.

![Une fiche de Pathfinder 2e](images/fiche-pf2e.png)

## Les PJ ailleurs dans RolIA

- Le **Sage** lit la fiche d’un PJ cité dans ta question.
- En **mode table**, chaque PJ a sa fiche courte (identité et valeurs vitales). Voir [Jouer une séance](Jouer-une-séance).
- Le [connecteur Claude Desktop](Connecteur-Claude-Desktop) peut lire les fiches.
