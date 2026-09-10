# 📚 Inventaire BD

Application web légère pour gérer une collection de bandes dessinées : suivi des tomes possédés/manquants, complétude des informations, valeur estimée, recherche automatique des métadonnées via Open Library, et sauvegarde/restauration au format JSON.

Un seul fichier HTML autonome (`index.html`), sans dépendance ni backend : tout fonctionne directement dans le navigateur.

## Utilisation en local

1. Cloner ou télécharger ce dépôt.
2. Ouvrir `index.html` dans un navigateur (double-clic, ou un serveur local type `python3 -m http.server`).

## Déploiement sur GitHub Pages

1. Pousser ce dépôt sur GitHub.
2. Aller dans **Settings → Pages**.
3. En **Source**, choisir la branche `main` et le dossier `/ (root)`.
4. Le site sera accessible à l'adresse `https://<utilisateur>.github.io/<nom-du-repo>/`.

## Stockage des données

La collection est sauvegardée dans le `localStorage` du navigateur — les données restent **sur l'appareil de l'utilisateur**, propres à ce navigateur et à ce site. Rien n'est envoyé à un serveur.

Pour changer d'appareil ou faire une sauvegarde de secours, utiliser l'onglet **💾 Sauvegarde** dans l'application : export/import au format JSON.

## Fonctionnalités

- Ajout, édition, duplication et suppression de tomes
- Suivi des tomes manquants et de la complétude des fiches
- Suivi de la valeur estimée (avec niveau de confiance)
- Recherche automatique des métadonnées (titre, auteurs, éditeur, année, couverture) via l'API publique [Open Library](https://openlibrary.org/developers/api)
- Recherche et filtrage par série
- Export/import JSON, remise à zéro de la collection

## Confidentialité

Aucune donnée n'est envoyée à un serveur tiers, à l'exception des requêtes de recherche vers Open Library (titre/ISBN saisis), qui ne contiennent aucune donnée personnelle.

## Licence

Libre d'utilisation, de modification et de partage.
