# Esprits Fortnite – Tracker gratuit

Coche les esprits Fortnite que tu possèdes. **Gratuit, sans compte, sans pub.**
Les 61 esprits de la saison actuelle, dans le même ordre que fortnite.gg, avec les noms en français.

## Comment ça marche
- Clique sur un esprit pour le marquer « Possédé ».
- Ta sélection est **sauvegardée automatiquement** sur ton appareil : tu peux fermer la page ou éteindre ton téléphone, tu la retrouves en revenant.
- Chaque personne a sa propre sauvegarde (elle reste dans son navigateur, rien n'est envoyé sur un serveur).

## Mettre le site en ligne avec GitHub Pages
1. Crée un dépôt sur GitHub (par ex. `esprits-fortnite`), en **Public**.
2. Clique sur **Add file → Upload files**, sélectionne tous les fichiers du dossier (Ctrl+A) et glisse-les dans la page, puis **Commit changes**.
3. Va dans **Settings → Pages**. Dans *Source*, choisis **Deploy from a branch**, branche **main**, dossier **/ (root)**, puis **Save**.
4. Après 1 ou 2 minutes, ton site est en ligne sur `https://TON-PSEUDO.github.io/esprits-fortnite/`.

## Modifier les noms ou ajouter un esprit
Tout est dans `index.html`, dans la liste `ESPRITS` en haut du script.
Chaque ligne : `[id, "nom FR", "nom EN", "famille", "rareté", "variante", saison, "image"]`.
Pour corriger un nom français, change juste le 2e champ.
La liste `ACTUELS` contient les id des esprits de la saison en cours.

Les images viennent de fortnite.gg (© Epic Games). Projet de fan, non affilié à Epic Games.
