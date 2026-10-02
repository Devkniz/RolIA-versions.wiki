# Installation

Les installeurs sont publiés dans les **[Releases](https://github.com/Devkniz/RolIA-versions/releases/latest)** de ce dépôt. Prends toujours la dernière version.

## Windows

1. Télécharge `RolIA-…-win-x64.exe` et lance-le.
2. L’installeur n’est pas signé. Si Windows affiche « Windows a protégé votre ordinateur », clique **Informations complémentaires**, puis **Exécuter quand même**.
3. RolIA s’installe pour ton compte et se lance. Les mises à jour suivantes arrivent toutes seules.

## Linux

Deux formats, au choix :

| Format | Pour qui | Mises à jour |
| --- | --- | --- |
| `RolIA-…-linux-x86_64.AppImage` | Toutes les distributions (conseillé) | Automatiques |
| `RolIA-…-linux-amd64.deb` | Debian, Ubuntu et dérivées | À la main : réinstalle la version suivante |

**AppImage** : rends le fichier exécutable (`chmod +x RolIA-*.AppImage`, ou clic droit › Propriétés › Autoriser l’exécution), puis lance-le. Sur Ubuntu 24.04 et plus récent, s’il refuse de démarrer, installe `libfuse2` : `sudo apt install libfuse2t64`.

**.deb** : `sudo apt install ./RolIA-*.deb`, puis lance RolIA depuis le menu des applications.

## macOS

Pas encore publié.

## Les mises à jour

RolIA (Windows et AppImage) cherche une nouvelle version quelques secondes après son lancement, puis la télécharge en arrière-plan.

- Quand elle est prête, un bouton **Version x.y.z prête · Redémarrer** apparaît dans la barre du haut. Un clic, et RolIA redémarre sur la nouvelle version. Sinon, elle s’installe au prochain lancement.
- **Réglages › Mises à jour** montre la version installée, ce que fait la mise à jour en cours, et le bouton **Vérifier maintenant**.
- Les mises à jour ne touchent **jamais** à tes campagnes.

Ce qui change d’une version à l’autre : [Historique des versions](Historique-des-versions).

## Où sont mes données ?

- **Les campagnes** : un dossier `.rolia` par campagne dans `Documents/RolIA`. Sauvegarde-les comme tes autres fichiers, ou copie le dossier pour reprendre une campagne sur un autre poste.
- **Les réglages, la bibliothèque de règles et les clés API** restent dans le dossier de données de l’application, sur ce poste. Les clés sont chiffrées par le trousseau du système.

## Ce qu’il faut à côté

- **Une IA** : un abonnement Claude Pro ou Max, un compte Google (gratuit) ou une clé API. Voir [Connexion à une IA](Connexion-à-une-IA).
- **Facultatif** : [ComfyUI](Images-avec-ComfyUI) pour dessiner les images d’ambiance sur ton PC, [Claude Desktop](Connecteur-Claude-Desktop) pour interroger ta campagne depuis Claude.

Suite : [Premiers pas](Premiers-pas).
