# Campagnes

Une campagne regroupe tout ce qui concerne une table : le canon, la frise, les fiches des PJ, les cartes, les images, les séances et l’historique de la discussion.

![La rubrique Campagne, une campagne ouverte](images/campagne.png)

## Créer une campagne

Rubrique **Campagne** :

1. **Nom de la nouvelle campagne** : le nom qui s’affichera partout.
2. **Le jeu** : Donjons & Dragons 5e (règles 2024), Pathfinder 2e Remaster ou L’Appel de Cthulhu 7e.
3. **Créer**.

Le jeu décide :

| Jeu | Règles | Fiches de PJ | Calendrier de la frise | Ambiance par défaut |
| --- | --- | --- | --- | --- |
| Donjons & Dragons 5e | SRD 5.2.1 fourni (FR et EN) | D&D 5e (2024) | Harptos (Royaumes Oubliés) | Taverne |
| Pathfinder 2e Remaster | Archives of Nethys, en ligne | Pathfinder 2e | Absalom (Golarion) | Taverne |
| L’Appel de Cthulhu 7e | Tes livres (le moteur BRP seulement est connu) | Investigateur | Grégorien | Miskatonic |

## Ouvrir, fermer

- **Ouvrir une campagne…** choisit un dossier `.rolia` existant (le tien, ou un dossier copié d’un autre poste).
- **Fermer la campagne** (dans l’en-tête de la campagne ouverte) avant d’en ouvrir une autre.
- RolIA rouvre la dernière campagne au lancement.

Une seule campagne est ouverte à la fois. Le [connecteur Claude Desktop](Connecteur-Claude-Desktop) lit la dernière campagne ouverte, même quand RolIA est fermée.

## L’en-tête de la campagne

Il montre le nom, le jeu, le chemin du dossier et les **dépenses d’IA du mois** pour cette campagne. Avec ton abonnement Claude, c’est une estimation (voir [Connexion à une IA](Connexion-à-une-IA)).

## Le dossier `.rolia`

Chaque campagne est un dossier dans `Documents/RolIA` :

- la base de la campagne (canon, frise, fiches, séances, discussion) ;
- les fichiers joints : fiches PDF des PJ, images d’ambiance, cartes du monde d’Azgaar.

**Sauvegarde-le** comme tes autres documents. Pour changer de poste, copie le dossier et ouvre-le avec **Ouvrir une campagne…**. Les mises à jour de RolIA convertissent la base si besoin, sans rien perdre.

> Une campagne ne contient jamais tes clés API ni tes livres de règles : ceux-ci restent dans la [bibliothèque](Bibliothèque-et-Sage-des-règles) de ton poste.
