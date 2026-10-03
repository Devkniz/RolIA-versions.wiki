# Dépannage

## Installation

**Windows dit « Windows a protégé votre ordinateur ».**
L’installeur n’est pas signé. Clique **Informations complémentaires**, puis **Exécuter quand même**.

**L’AppImage ne démarre pas (Ubuntu 24.04 ou plus récent).**
Installe `libfuse2` : `sudo apt install libfuse2t64`. Vérifie aussi que le fichier est exécutable (`chmod +x RolIA-*.AppImage`).

**La version .deb ne se met pas à jour.**
C’est normal : le .deb ne se met pas à jour tout seul. Télécharge la nouvelle version et réinstalle-la (`sudo apt install ./RolIA-*.deb`). L’AppImage, elle, se met à jour toute seule.

**« RolIA ne se met pas à jour. »**
Réglages › Mises à jour › **Vérifier maintenant**. Le message dit ce qui se passe (à jour, téléchargement, prête, erreur). Une version téléchargée s’installe au prochain redémarrage, ou tout de suite avec **Redémarrer et installer**.

**« Le cœur de l’application ne répond pas. Redémarre RolIA. »**
Ferme RolIA complètement et relance-le. Si le message revient, signale-le (voir plus bas).

## Accès à l’IA

**« Aucune clé enregistrée. Le chat intégré en a besoin. »**
L’accès choisi demande une clé : colle-la dans Réglages › Accès à l’IA, puis **Enregistrer**. Voir [Connexion à une IA](Connexion-à-une-IA).

**Sous Linux : « Aucun trousseau trouvé », la clé n’est pas enregistrée.**
RolIA chiffre les clés avec le trousseau de ton bureau et refuse de les garder en clair. Installe et lance un trousseau compatible « Secret Service » : `gnome-keyring` (paquet du même nom), ou KeePassXC avec l’intégration Secret Service activée. Puis relance RolIA. Sous KDE, c’est KWallet qui sert. L’abonnement Claude, lui, n’a pas besoin de clé.

Si tu ne peux pas installer de trousseau, coche **Enregistrer quand même, sans chiffrement** sous le champ de la clé : elle est alors gardée dans un fichier que seul ton compte peut lire, et les Réglages affichent « (sans trousseau) ». Toute personne ou tout programme utilisant ton compte pourra la lire.

**Avec « Mon compte Claude », les agents ne répondent pas.**
RolIA passe par Claude Code : il doit être installé sur ce poste et connecté à ton compte Pro ou Max. Lance `claude` dans un terminal pour vérifier ta connexion.

**Avec Google, un message parle de quota.**
Les limites gratuites du jour sont atteintes ; elles reviennent le lendemain. Pour les lever, active la facturation sur ton projet AI Studio : la même clé passe au niveau payant.

**Le montant « IA ce mois-ci » ne correspond pas à ma facture.**
Avec ton abonnement Claude, c’est une estimation aux tarifs publics : l’usage est pris sur le crédit de l’abonnement. Avec une clé API, c’est un calcul à partir des jetons consommés ; la facture du fournisseur fait foi.

## Règles et Sage

**L’import d’un PDF échoue, ou le Sage ne trouve rien dans un livre.**
Le PDF doit contenir du texte. Un scan (des images de pages) ne peut pas être lu : il faut une version texte, ou un PDF passé par une reconnaissance de caractères.

**Pathfinder : le Sage ne cite rien.**
Les règles de Pathfinder viennent d’Archives of Nethys, en ligne : vérifie ta connexion à Internet. Les fiches déjà consultées restent en cache.

**L’Appel de Cthulhu : le Sage répond de mémoire.**
Seul le moteur BRP est connu : importe tes livres dans la [Bibliothèque](Bibliothèque-et-Sage-des-règles).

## Propositions et canon

**Une proposition validée a perdu un lien.**
Le lien visait un nom absent du canon : RolIA l’a signalé (« Liens à faire à la main »). Pose-le depuis la fiche, avec **Relier**.

**Un agent repropose une idée que j’ai rejetée.**
Donne une raison précise au rejet : les agents la lisent. Le Gardien signale aussi les idées déjà rejetées.

## Images (ComfyUI)

**« ComfyUI ne répond pas ».**
ComfyUI doit être lancé. **Vérifier** essaie le port 8000 (ComfyUI Desktop) puis 8188 (version portable) ; s’il en utilise un autre, recopie son adresse dans le champ **Adresse**.

**« aucun modèle n’est installé ».**
Installe un modèle recommandé dans Réglages › Images d’ambiance, ou place un fichier `.safetensors` dans `models/checkpoints`, puis **Vérifier**.

**Une image prend très longtemps, ou ComfyUI plante.**
Choisis une mémoire vidéo plus petite dans le réglage, et lance ComfyUI avec l’option indiquée (`--lowvram`, `--novram` ou `--cpu`). Préfère un modèle SD 1.5. Voir [Images avec ComfyUI](Images-avec-ComfyUI).

**Un modèle proposé par ComfyUI ouvre une fenêtre « Enregistrer sous ».**
C’est un problème connu des modèles de flux de ComfyUI : installe le modèle par RolIA (modèles recommandés) ou à la main.

## Cartes

**Ma carte Azgaar n’apparaît pas dans la rubrique.**
Dans Azgaar, enregistre avec **Save › .map file** : c’est ce fichier que RolIA range dans la campagne.

**Les passages secrets ont disparu.**
**Redessiner** change de graine et refait le plan : les passages secrets marqués sont perdus. Marque-les à nouveau.

## Connecteur

**Claude Desktop ne voit pas ma campagne.**
Le connecteur lit la dernière campagne ouverte dans RolIA : ouvre-la une fois. La rubrique Connecteurs dit quelle campagne il suit.

**Claude ne peut pas déposer de propositions.**
Coche **Déposer des propositions…** dans la rubrique Connecteurs. Le journal des appels montre les refus.

## Signaler un problème

En bas du menu de gauche, sous les rubriques :

- **Signaler un bug** ouvre, dans ton navigateur, le formulaire « Signaler un bug » du dépôt de RolIA ;
- **Faire une remarque** ouvre le formulaire des idées et des améliorations.

RolIA y remplit seul la version, le système et le type d’accès à l’IA (jamais ta clé). Il te reste à dire ce que tu faisais et ce que tu as vu ; une capture d’écran aide beaucoup. Il faut un compte GitHub (gratuit).

Les formulaires sont **publics** : n’y colle jamais de clé API, ni ce que tu veux garder secret de ta campagne.
