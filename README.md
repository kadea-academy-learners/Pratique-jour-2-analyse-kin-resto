# Pratique M9 · J2 — Analyser les données de Kin Resto Livraison

Kin Resto veut lancer la livraison à domicile. Avant d'écrire du code, vous analysez les données que l'application doit enregistrer.
Ce dépôt ne contient **aucun code** : vous lisez le cahier des charges et vous complétez `ANALYSE.md`.

## Les fichiers

| Fichier | Rôle |
|---|---|
| `CAHIER-DES-CHARGES.md` | le besoin du client, à lire en entier |
| `ANALYSE.md` | votre analyse, à compléter partie par partie |
| `schema/` | l'image de votre schéma des entités (niveau 2) |

## Méthode

1. Lire `CAHIER-DES-CHARGES.md` une première fois sans rien noter.
2. Le relire en repérant les **noms** (entités ou attributs) et les **verbes** qui relient deux noms (relations).
3. Compléter `ANALYSE.md` dans l'ordre des parties.

## Les commits attendus (au moins un par niveau)

```bash
git add ANALYSE.md
git commit -m "niveau 1 : entités, attributs et dictionnaire de données"
git push

git add ANALYSE.md schema/
git commit -m "niveau 2 : relations et schéma"
git push

git add ANALYSE.md
git commit -m "niveau 3 : cas délicats"
git push
```

## À rendre sur Canvas

Le lien de ce dépôt, et dans le champ texte le niveau atteint (par exemple « Niveau 2 atteint, étape 6 commencée »).
