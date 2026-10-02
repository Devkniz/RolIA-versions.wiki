# Images avec ComfyUI

RolIA dessine les **images d’ambiance** des lieux, des PNJ et les **portraits des PJ** avec [ComfyUI](https://www.comfy.org), **sur ton propre PC** : c’est gratuit, sans compte, et ça marche hors ligne. L’IA écrit la description de l’image, ComfyUI la dessine, et l’image est rangée dans le dossier de la campagne.

![Réglages › Images d’ambiance, en quatre étapes](images/reglage-images.png)

## 1. Installer et lancer ComfyUI

Deux versions, au choix :

- **ComfyUI Desktop** : sur [comfy.org](https://www.comfy.org), rubrique Download. Le plus simple.
- **La version portable** : sur GitHub, [Comfy-Org/ComfyUI](https://github.com/Comfy-Org/ComfyUI) (Windows : décompresse l’archive, puis lance `run_nvidia_gpu.bat`).

Lance ComfyUI et **laisse-le ouvert** pendant que tu crées des images.

> Si ComfyUI te propose de te connecter, ignore-le : le compte et ses crédits ne servent qu’à ses services payants (Comfy Cloud, nœuds partenaires), dont RolIA n’a pas besoin.

## 2. Installer un modèle

Il faut au moins un **modèle** (un fichier `.safetensors` dans le dossier `models/checkpoints` de ComfyUI). Dans **Réglages › Images d’ambiance**, étape 1, RolIA propose des **modèles recommandés**, installés d’un clic :

| Modèle | Famille | Taille | Pour qui |
| --- | --- | --- | --- |
| **DreamShaper 8** | SD 1.5 | 2,1 Go | Pour commencer ; toutes les cartes graphiques |
| **Juggernaut XL v9** | SDXL | 7,1 Go | Plus fin ; 8 Go de mémoire vidéo ou plus |

- **Installer** télécharge le modèle directement dans le dossier de ComfyUI (RolIA demande à ComfyUI où il range ses modèles), avec la progression. **Annuler** arrête le téléchargement.
- Le fichier est vérifié (taille et empreinte SHA-256) avant d’être gardé.
- **Licence et conditions d’usage** ouvre la page du modèle.
- Une fois installé, le modèle est aussitôt choisi.

Tu peux aussi installer un modèle à la main : place le fichier dans `models/checkpoints`, puis **Vérifier**.

> Les modèles proposés par les modèles de flux (« templates ») de ComfyUI peuvent ouvrir une fenêtre « Enregistrer sous » au lieu de se télécharger : installe-les plutôt par RolIA ou à la main.

## 3. La mémoire vidéo

Choisis la mémoire de ta carte graphique. RolIA adapte la taille des images et dit comment lancer ComfyUI :

| Mémoire vidéo | Images | Lancer ComfyUI |
| --- | --- | --- |
| **8 Go ou plus** | 512 × 768 (SD 1.5), 1024 × 1024 (SDXL), 25 pas | Normalement |
| **4 à 6 Go** | 512 × 640 (SD 1.5), 768 × 768 (SDXL), 20 pas | Avec `--lowvram` (version portable : à la fin de la ligne de `run_nvidia_gpu.bat`) ; préfère SD 1.5 |
| **Moins de 4 Go, ou pas de carte graphique** | 512 × 512, 15 pas | Avec `--novram`, ou `--cpu` sans carte graphique (`run_cpu.bat`) ; compte plusieurs minutes par image ; SDXL déconseillé |

## 4. Trouver ComfyUI et choisir le modèle

- **Vérifier** cherche ComfyUI Desktop (port **8000**), puis la version portable (port **8188**). S’il utilise un autre port, recopie l’adresse affichée par ComfyUI dans le champ **Adresse**.
- La liste des modèles installés apparaît : choisis le tien, puis **Enregistrer**.

## Créer une image

Dans la fiche d’un **lieu**, d’un **PNJ** (ou de toute fiche du canon) et dans la fiche d’un **PJ**, section **Images d’ambiance** :

1. Facultatif : **Ce que tu veux voir** (« de nuit, sous l’orage »).
2. **Créer une image**. L’IA écrit la description d’après la fiche, ComfyUI dessine : compte jusqu’à quelques minutes.
3. L’image s’ajoute à la galerie de la fiche. La croix la supprime.

Les images sont rangées dans le dossier de la campagne : elles voyagent avec lui.

## Si ça ne marche pas

- **« ComfyUI ne répond pas »** : ComfyUI est-il lancé ? Vérifie l’adresse et le port qu’il affiche.
- **« aucun modèle n’est installé »** : installe un modèle recommandé, puis **Vérifier**.
- **Image très lente ou erreur de mémoire** : choisis une mémoire vidéo plus petite et relance ComfyUI avec l’option indiquée.

Voir aussi [Dépannage](Dépannage).
