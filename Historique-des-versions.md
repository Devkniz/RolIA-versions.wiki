# Historique des versions

Ce qui change pour toi à chaque version de RolIA, de la plus récente à la plus ancienne. RolIA installé (Windows, AppImage) se met à jour tout seul : voir [Installation](Installation#les-mises-à-jour).

## RolIA 0.9.2 · 3 octobre 2026

### Ajouté

- **Découvrir la démo**, sur l’écran des campagnes : une campagne de L’Appel de Cthulhu déjà remplie (PJ, canon, frise, plan, propositions, compte rendu de séance), avec dans chaque rubrique un encart qui explique ce qu’on y voit.
- **Signaler un bug** et **Faire une remarque**, en bas du menu de gauche : un formulaire s’ouvre dans le navigateur, déjà rempli avec la version, le système et le type d’accès à l’IA (jamais la clé).

### Corrigé

- Sous Linux, sur un bureau qu’Electron ne reconnaît pas (i3, Sway, Hyprland…), RolIA ne trouvait pas le trousseau même quand il tournait : il le cherche maintenant par « Secret Service ». Sans aucun trousseau, RolIA dit quoi installer, ou garde la clé sans chiffrement si tu le demandes explicitement (fichier lisible par ton seul compte).

[Télécharger RolIA 0.9.2](https://github.com/Devkniz/RolIA-versions/releases/tag/v0.9.2)

## RolIA 0.9.1 · 3 octobre 2026

### Ajouté

- Le wiki de RolIA, sur le dépôt des installeurs : installation, premiers pas, la liste des fonctionnalités et une page détaillée par rubrique, avec des captures d’écran.
- Chaque page du guide intégré renvoie à sa page du wiki (« Tout le détail dans le wiki »).
- Le connecteur Claude Desktop (`rolia.mcpb`) est joint à chaque version publiée, à côté des installeurs ; il a aussi été ajouté à la 0.9.0. Claude Desktop affiche désormais ses 14 outils et sa vraie version.

### Corrigé

- Les clés Google AI Studio qui commencent par `AQ.` (les seules délivrées par Google depuis fin mai 2026) étaient refusées : elles sont maintenant acceptées.
- La page « Premiers pas » du guide montrait une capture d’une ancienne version des Réglages.

[Télécharger RolIA 0.9.1](https://github.com/Devkniz/RolIA-versions/releases/tag/v0.9.1)

## RolIA 0.9.0 · 1er octobre 2026

Première version publique, pour Windows et Linux, avec mises à jour automatiques.

### Ajouté

- **Campagnes** de Donjons & Dragons 5e (règles 2024), Pathfinder 2e (Remaster) et L’Appel de Cthulhu 7e, chacune dans son dossier.
- **Accès à l’IA** par l’abonnement Claude Pro ou Max, par un compte Google gratuit (clé AI Studio) ou par une clé API Anthropic ou OpenAI ; clés chiffrées par le trousseau du système ; dépenses d’IA du mois affichées.
- **Bibliothèque de règles** : SRD 5.2.1 fourni en français et en anglais, Archives of Nethys pour Pathfinder, import de tes PDF, recherche plein texte.
- **Sage des règles** qui répond en citant le livre et la page, avec des sources cliquables.
- **Agents qui proposent, MJ qui valide** : Architecte du monde, Scénariste, Archiviste, Souffleur et Chroniqueur, appelés par « @ » avec autocomplétion ; le Gardien du canon relit chaque proposition.
- **Boîte Propositions** : valider, retoucher, rejeter avec une raison ; registre des rejets lu par les agents.
- **Canon** : PNJ, PJ, lieux, factions, objets, secrets et fils d’intrigue, avec visibilité (MJ seul, connu des PJ, connu d’un PJ précis), liens et mentions liées ; graphe des relations à disposition figée.
- **Frise** à deux lignes (le monde, les séances), avec calendriers Harptos, Absalom et grégorien, pistes et version des PJ.
- **Fiches de personnage** de L’Appel de Cthulhu 7e, D&D 5e et Pathfinder 2e, avec calculs en direct, jets, phase d’amélioration, montée de niveau guidée, fiche PDF jointe et import Foundry VTT (L’Appel de Cthulhu et D&D).
- **Cartes** : donjons, cavernes et villes générés, dessinés par l’Architecte à partir d’une description, passages secrets, export Universal VTT pour Foundry et PNG ; cartes du monde avec Azgaar intégré, dont les lieux se proposent au canon.
- **Images d’ambiance et portraits** dessinés par ComfyUI sur ton PC, réglage pas à pas, modèles recommandés installés d’un clic, petites cartes graphiques prises en charge.
- **Mode table** : fiches courtes des PJ, notes rapides, « Et maintenant ? » et ses trois suites, compte rendu du Chroniqueur à la clôture.
- **Connecteur Claude Desktop** (MCP) : règles, canon, frise, fiches et séance lisibles depuis Claude, propositions sur autorisation, journal des appels.
- **Interface** : onglets, recherche générale Ctrl K, chat à gauche, à droite, en bas ou dans sa propre fenêtre, panneaux redimensionnables, quatre ambiances, guide intégré et accueil au premier lancement.
- **Installeurs** Windows, AppImage et .deb ; mises à jour automatiques (Windows et AppImage).

[Télécharger RolIA 0.9.0](https://github.com/Devkniz/RolIA-versions/releases/tag/v0.9.0)
