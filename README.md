# InvoKatastrophe — la machine à invocation

Petit jeu web : on choisit un pseudo et un familier, on clique sur « Invoquer », et la créature apparaît avec son image et son pouvoir. Projet réalisé à Ada Tech School pour travailler les bases du DOM et des événements en JavaScript, sans framework.

## Fonctionnalités

- Formulaire d'accueil : saisie d'un pseudo et choix d'une créature dans une liste.
- Vérification de la saisie : l'invocation ne se lance que si les deux champs sont remplis.
- Écran de résultat : image et description de la créature, avec le pseudo du joueur.
- Bouton « Renvoyer la créature » pour revenir au formulaire.

Les créatures : Dragon-Debug, Renard-Refacto, Chat-Octo, Licorne-CSS et God-Fémy, chacune avec un pouvoir lié au développement.

## Ce que le projet met en pratique

- Sélection d'éléments du DOM (`getElementById`) et modification de leur contenu
- Gestion des événements (`addEventListener`, `preventDefault` sur le formulaire)
- Données stockées dans un tableau d'objets, recherche avec `Array.find()`
- Affichage et masquage de sections avec une classe CSS (`classList.add` / `remove`)

## Stack

HTML, CSS et JavaScript, sans dépendance.

## Lancer le projet

```bash
git clone https://github.com/Ekkrog/machine-a-invocation.git
```

Puis ouvrir `index.html` dans un navigateur.

## Organisation

| Fichier | Rôle |
|---|---|
| `index.html` | Formulaire d'accueil et écran de résultat |
| `script.js` | Données des créatures et logique d'invocation |
| `style.css` | Thème et mise en forme |
| `images/` | Illustrations des créatures |
