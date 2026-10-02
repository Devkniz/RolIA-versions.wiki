# Cartes et plans

La rubrique **Cartes** réunit deux choses : les **plans** de lieux (donjons, cavernes, villes) dessinés par RolIA, et les **cartes du monde** faites avec Azgaar.

![Un donjon dessiné](images/carte-donjon.png)

## Dessiner un plan

Section **Dessiner un plan** :

1. **Nom du plan** (« Caveau de la Maison Whitlock »).
2. **Type** : donjon (salles et couloirs), caverne, ou ville ou village.
3. **Taille** : petite, moyenne ou grande.
4. **Lieu représenté** : un lieu du canon, ou aucun.
5. **Dessiner**.

Le plan est dessiné par un algorithme à partir d’une **graine** : la même graine redonne le même plan. **Une case vaut 1,50 m.**

## Demander à l’Architecte

Section **Demander à l’Architecte** : décris le lieu en une phrase, puis **Dessiner avec l’Architecte**.

> un caveau sous la Maison Whitlock, une crypte et deux celliers, un puits scellé

L’Architecte choisit le type et la taille, l’algorithme dessine, puis l’Architecte **nomme et décrit les salles**. La liste numérotée des salles s’affiche au-dessus du plan. Tu peux aussi le lui demander dans la discussion (`@Architecte un caveau…`).

## La fiche d’un plan

Elle donne le type, les dimensions en cases et en mètres, la graine, le nombre de salles et le lieu du canon. Tu peux :

- **Renommer** le plan, ou changer le **lieu représenté** ;
- **cliquer une porte** pour en faire un **passage secret** (marqué « S »), et l’inverse ;
- **Redessiner** : nouvelle graine, nouveau plan (les passages secrets marqués sont perdus) ;
- **Supprimer** le plan.

![Une ville dessinée](images/carte-ville.png)

## Exporter

- **Exporter pour Foundry (Universal VTT)** : un fichier `.dd2vtt` avec l’image du plan, les **murs** et les **portes**, à importer dans Foundry VTT avec un module Universal VTT. Les numéros des salles et les passages secrets n’apparaissent pas sur l’image : elle est faite pour être montrée aux joueurs.
- **Exporter l’image du MJ (PNG)** : le plan complet, numéros et passages secrets compris, à imprimer.
- **Pixels par case** (de 20 à 400) règle la finesse de l’image.

![L’image exportée pour la table virtuelle](images/export-foundry.png)

## Les cartes du monde (Azgaar)

Section **Cartes du monde** : [Azgaar’s Fantasy Map Generator](https://github.com/Azgaar/Fantasy-Map-Generator) (licence MIT) est intégré à RolIA et fonctionne hors ligne.

1. **Nouvelle carte du monde** ouvre Azgaar dans sa fenêtre.
2. Fais ta carte, puis dans Azgaar : **Save › .map file**. La carte est rangée dans le dossier de la campagne et apparaît dans la liste.
3. **Ouvrir** la rouvre dans Azgaar ; **Supprimer** l’efface avec son fichier.
4. **Proposer ses lieux au canon** dépose les **régions et villes** de la carte dans ta boîte [Propositions](Propositions). Tu choisis lesquelles entrent au canon.

![Azgaar intégré à RolIA](images/azgaar.png)
