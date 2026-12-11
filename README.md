# Frigo anti-gaspi

Petite application web pour limiter le gaspillage alimentaire :

- notez vos aliments et leur date de péremption, ceux qui périment bientôt passent en tête ;
- recettes classées pour finir d'abord ce qui périme, avec une page détaillée par recette ;
- liste de courses des ingrédients manquants, avec les derniers prix relevés par enseigne sur [Open Prices](https://prices.openfoodfacts.org) ;
- scan d'un ticket de caisse, lu directement dans le navigateur.

Site statique (un seul fichier `index.html`), aucune donnée envoyée à un serveur : la liste reste dans le navigateur.

## Crédits et licences

- Données de prix : Open Prices, projet Open Food Facts, sous licence [ODbL](https://opendatacommons.org/licenses/odbl/1-0/). Prix indicatifs, à vérifier en magasin.
- Polices Fraunces et Inter : SIL Open Font License 1.1 (fichiers de licence dans `fonts/`).
- Lecture des tickets : [Tesseract.js](https://github.com/naptha/tesseract.js), licence Apache 2.0, chargé depuis jsDelivr.
- Textes des recettes et illustrations : créés pour ce projet.
