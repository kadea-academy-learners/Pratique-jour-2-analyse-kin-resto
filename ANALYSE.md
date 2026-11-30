# Analyse des données — Kin Resto Livraison

**Nom :** …  
**Niveau atteint :** …

---

## Niveau 1 — Les entités et leurs attributs

### 1. Les entités

Au moins 7 entités. Une entité est un nom au singulier dont on peut compter plusieurs exemplaires.

| Entité | Ce qu'elle représente |
|---|---|
| Client | une personne inscrite qui commande des plats |
| … | … |

### 2. Les attributs et l'identifiant de chaque entité

L'identifiant deviendra la clé primaire : il doit être unique et ne jamais changer.

#### Client

- **Identifiant :** …
- **Attributs :** …

#### …

- **Identifiant :** …
- **Attributs :** …

### 3. Le dictionnaire de données

Types possibles : `texte`, `entier`, `décimal`, `date`, `heure`, `booléen`. Contraintes : obligatoire, unique, valeurs permises.

| Entité | Attribut | Description | Type | Taille | Contraintes | Exemple |
|---|---|---|---|---|---|---|
| Client | `nom` | nom complet du client | texte | 100 | obligatoire | Grâce Mbuyi |
| Client | `email` | adresse e-mail de connexion | texte | 150 | obligatoire, unique | grace.mbuyi@example.cd |
| … | … | … | … | … | … | … |

---

## Niveau 2 — Les relations

### 4. Les relations entre entités

Chaque relation s'écrit dans les deux sens avec un verbe. Type : un-à-un, un-à-plusieurs ou plusieurs-à-plusieurs.

| Entité A | Verbe A → B | Entité B | Verbe B → A | Type |
|---|---|---|---|---|
| Client | passe plusieurs | Commande | est passée par un seul | un-à-plusieurs |
| … | … | … | … | … |

### 5. Le schéma

Rectangles pour les entités, traits avec le verbe pour les relations (à la main en photo, ou sur draw.io). Déposer l'image dans `schema/`.

![Schéma des entités](schema/schema.png)

---

## Niveau 3 — Les cas délicats

### 6. Cinq questions

**1. Où ranger les numéros de téléphone d'un client, puisqu'il peut en avoir plusieurs ?**

- Réponse : …
- Justification : …

**2. Le total d'une commande est-il un attribut à enregistrer ? Pourquoi ?**

- Réponse : …
- Justification : …

**3. Où garder la quantité et le prix facturé d'un plat dans une commande, sachant que le prix du plat change ?**

- Réponse : …
- Justification : …

**4. Une commande a-t-elle toujours un livreur ? Qu'est-ce que cela change dans la relation ?**

- Réponse : …
- Justification : …

**5. L'avis relie un client et un restaurant : est-ce une entité, une relation, ou les deux ?**

- Réponse : …
- Justification : …

---

## Bonus — Deux règles de gestion à ajouter

1. …
2. …
