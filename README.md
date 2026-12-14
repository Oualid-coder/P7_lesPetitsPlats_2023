# Les Petits Plats

Site de recettes de cuisine avec un moteur de recherche : une barre de recherche principale et trois filtres par tags (ingrédients, appareils, ustensiles). Projet de formation OpenClassrooms (projet 7), centré sur l'implémentation d'un algorithme de recherche.

L'application est écrite en JavaScript natif (modules ES), sans framework ni étape de build. Les 50 recettes sont stockées dans un fichier local.

## Fonctionnalités

- Affichage des recettes sous forme de cartes : photo, temps de préparation, nom, description, ingrédients et quantités.
- Recherche principale dans le nom, la description et les ingrédients des recettes.
- Trois menus déroulants (Ingrédients, Appareils, Ustensiles), chacun avec son champ de recherche interne ; la sélection d'une option crée un tag.
- Filtres cumulables : chaque tag restreint davantage les résultats ; un tag se retire avec sa croix.
- Compteur de recettes affichées et message « Pas de recettes disponibles » lorsqu'il n'y a aucun résultat.

## Algorithme de recherche

Version présente sur la branche `main`, écrite avec les méthodes de tableau (`filter`, `some`, `includes`).

**Préparation.** Au chargement, `index.js` passe en minuscules les ingrédients, l'appareil et les ustensiles de chaque recette.

**1. Recherche principale** (`filterGlobalSearch` dans `index.js`)

- Déclenchée à chaque saisie dans le champ (événement `input`).
- Le texte saisi est nettoyé (`trim`) et passé en minuscules.
- Champ vide : toutes les recettes sont conservées.
- Sinon, la liste complète est parcourue avec `Array.filter`. Une recette est retenue si le terme est une sous-chaîne (`includes`) :
  - de son nom, ou
  - de sa description, ou
  - d'au moins un de ses ingrédients (`Array.some`).
- La recherche repart toujours de la liste complète, pas du résultat précédent. Le résultat est mémorisé dans `lastSearchResults`.

**2. Filtres par tags** (`applyAllActiveFilters` dans `index.js`, `filterRecipes` dans `factories/filter-recipes.js`)

- Les tags actifs sont conservés dans le tableau `activeFilters` sous la forme `{ type, value }`.
- En partant de `lastSearchResults`, chaque tag est appliqué l'un après l'autre : le résultat est l'intersection de tous les critères (ET logique).
- Selon le type du tag, une recette est retenue si la valeur est une sous-chaîne :
  - d'au moins un ingrédient (`ingredients`) ;
  - d'au moins un ustensile (`ustensils`) ;
  - de l'appareil (`appliance`).

**3. Mise à jour de l'affichage**

- `updateMenu` vide le conteneur, met à jour le compteur et recrée une carte par recette.
- Après une recherche principale, les options des trois menus déroulants sont recalculées à partir des recettes trouvées : valeurs uniques (`Set`) triées par ordre alphabétique.
- Dans un menu déroulant, la liste des options est filtrée à partir de 3 caractères saisis.

### Variante en boucles natives

- `factories/filter-recipes.js` conserve en commentaire une version de `filterRecipes` écrite avec des boucles `for` / `while`.
- La branche `jsnative` contient, dans `factories/filter.js`, une version de la recherche principale écrite avec des boucles `for` et `indexOf`, avec arrêt dès qu'un ingrédient correspond.

## Stack

- HTML, CSS, JavaScript (modules ES chargés par `<script type="module">`).
- Bootstrap 5.3.2 (feuille de style par CDN).
- Polices Google Fonts (Anton, Mulish).

`package.json` ne déclare aucune dépendance sur la branche `main`.

## Architecture

```
.
├── index.html                # Page unique, charge les modules
├── index.js                  # Point d'entrée : état, recherche principale, mise à jour de l'affichage
├── recipes.js                # Données : 50 recettes
├── factories/
│   ├── header.js             # En-tête et barre de recherche principale
│   ├── menu.js               # Carte d'une recette
│   ├── filter-recipes.js     # Menus déroulants, tags et filtrage par tag
│   └── filter.js             # Ancienne fabrique de recherche (non utilisée par index.js)
├── css/styles.css
└── assets/                   # Photos des recettes et images de l'interface
```

## Prérequis

- Un navigateur récent.
- Un serveur HTTP statique : les modules ES ne se chargent pas depuis une page ouverte directement en `file://`.
- Un accès à Internet pour Bootstrap et les polices.

## Installation et lancement

Aucune dépendance à installer et aucun build.

```bash
git clone https://github.com/Oualid-coder/P7_lesPetitsPlats_2023.git
cd P7_lesPetitsPlats_2023
```

Servir ensuite le dossier avec n'importe quel serveur statique, par exemple :

```bash
python3 -m http.server 8000
```

puis ouvrir `http://localhost:8000`.

## Tests

Aucun test. Le script `npm test` de `package.json` est le script par défaut de `npm init`, qui se termine en erreur.

## Variables d'environnement

Aucune.

## Déploiement / CI

Aucune configuration de déploiement ni d'intégration continue dans le dépôt.

## Points à confirmer

- `factories/filter.js` importe `dompurify` par un nom de module nu, alors que `package.json` ne déclare pas cette dépendance sur `main` et qu'aucun bundler n'est utilisé. Ce module, chargé par `index.html` mais non utilisé par `index.js`, ne peut vraisemblablement pas se charger dans le navigateur.
- Dans `factories/filter-recipes.js`, le gestionnaire de clic d'un tag utilise `filterType` et `filterValue`, et le champ de recherche d'un menu déroulant utilise `initialRecipes`, sans que ces identifiants soient définis dans le module : comportement à vérifier dans le navigateur.
- Après une recherche principale, la barre de filtres est reconstruite alors que `activeFilters` est conservé : l'affichage des tags déjà sélectionnés est à vérifier.
- L'en-tête annonce « plus de 1500 recettes » ; le jeu de données en contient 50.
- La branche `jsnative` versionne le dossier `node_modules/`.
- Aucun document de comparaison de performances entre les deux variantes de l'algorithme n'est présent dans le dépôt.
