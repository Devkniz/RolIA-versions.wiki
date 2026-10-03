# Connexion à une IA

Les agents de RolIA ont besoin d’une IA pour écrire. Tu choisis laquelle dans **Réglages › Accès à l’IA**. Le choix vaut pour toutes tes campagnes et se change à tout moment.

![Réglages › Accès à l’IA, avec une clé API enregistrée](images/cle-api.png)

## Les accès possibles

### Mon compte Claude (Pro ou Max)

Le plus simple si tu as déjà un abonnement Claude.

- RolIA passe par **Claude Code**, qui doit être installé et connecté à ton compte sur ce poste.
- L’usage est pris sur le crédit « Agent SDK » inclus dans ton abonnement. Tu ne paies rien de plus.
- Le montant « IA ce mois-ci » affiché par RolIA est alors une **estimation**, calculée aux tarifs publics : ce n’est pas une facture.

### Mon compte Google (gratuit)

Pour tester RolIA sans payer.

1. Ouvre [Google AI Studio](https://aistudio.google.com/api-keys) et connecte-toi avec ton compte Google.
2. Clique **Create API key**, puis copie la clé (elle commence par `AQ.` ; une ancienne clé en `AIza` est aussi acceptée).
3. Colle-la dans RolIA et clique **Enregistrer**.

À savoir :

- C’est gratuit et sans carte bancaire, avec des **limites par jour**. Quand elles sont atteintes, RolIA te le dit, et le quota revient le lendemain.
- En version gratuite, Google peut utiliser tes échanges pour améliorer ses produits.
- Pour lever les limites, active la facturation sur ton projet AI Studio : la même clé passe toute seule au niveau payant, sans rien changer dans RolIA, et tes échanges ne servent plus à Google.

> RolIA ne se connecte pas par ton compte Google lui-même (comme le ferait Gemini CLI) : Google l’interdit aux applications tierces. La clé AI Studio est la voie autorisée.

### Mon compte ChatGPT (Plus ou Pro)

Affiché, mais **pas encore disponible**.

### Plus d’options de connexion : les clés API

Dépliée, cette section propose :

- **Une clé API Anthropic** (Claude), facturée à l’usage sur [console.anthropic.com](https://console.anthropic.com).
- **Une clé API OpenAI** (modèles GPT), facturée à l’usage sur [platform.openai.com](https://platform.openai.com).

Colle la clé, puis **Enregistrer**. Une fois enregistrée, RolIA n’en montre que le début et la fin. **Remplacer** change la clé, **Supprimer** l’efface de ce poste.

## Sécurité des clés

- Les clés sont **chiffrées par le trousseau du système** (Windows, ou le trousseau de ton bureau Linux) et ne quittent jamais ce poste, sauf vers le fournisseur concerné.
- Aucune clé n’est enregistrée dans tes campagnes : copier ou partager un dossier `.rolia` ne partage pas ta clé.

## Ce que coûte l’IA

- La barre du haut affiche **IA ce mois-ci**, le total du mois pour la campagne ouverte. L’en-tête de la rubrique Campagne le reprend.
- Chaque réponse d’un agent indique son coût en bas à droite.
- En [mode table](Jouer-une-séance), le coût de la séance s’affiche en haut de l’écran.

Ordre de grandeur mesuré sur une séance de 3 heures avec Claude Sonnet : une quinzaine de questions au Sage, huit appels au Souffleur et le compte rendu du Chroniqueur coûtent environ **0,27 $**.

## En cas de problème

- « Aucune clé enregistrée » : le chat intégré a besoin d’une clé pour l’accès choisi.
- Avec le compte Claude : vérifie que Claude Code est installé et que tu y es connecté (lance `claude` dans un terminal).
- Avec Google : un message de quota signifie que les limites gratuites du jour sont atteintes.

Plus de cas : [Dépannage](Dépannage).
