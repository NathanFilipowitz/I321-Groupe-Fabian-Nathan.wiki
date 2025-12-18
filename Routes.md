# GET - Toutes les pizzas
Notre route **GET** de toutes les pizzas:
- Retourne toutes les pizzas

## Route
`/pizzas`

## Format (Réponse)
```json
{
    "message": "Toutes les pizzas ont bien été trouvées",
    "data": [
        {
            "id": 1,
            "name": "Clasiksss Pepperoniii",
            "price": "1.99",
            "is_offer": 0
        },
        ...
    ]
}
```

---

# GET - Une pizza
Notre route **GET** d'une pizza:
- Retourne une pizza

## Route
`/pizzas/:id`

## Format (Réponse)
```json
{
    "message": "La pizza avec l'id 3 a bien été trouvé !",
    "data": [
        {
            "id": 3,
            "name": "Délice Végétarien",
            "price": "15.90",
            "is_offer": 0
        }
    ]
}
```

---

# GET - Tous les ingrédients
Notre route **GET** de tous les ingrédients:
- Retourne tous les ingrédients

## Route
`/ingrédients`

## Format (Réponse)
```json
{
    "message": "Tous les ingrédients ont bien été trouvées",
    "data": [
        {
            "id": 1,
            "name": "Sauce Tomate"
        },
        ...
    ]
}
```

---

# GET - Pizza du jour
Notre route **GET** de la pizza du jour :

- Retourne la pizza du jour

## Route
`/pizza-du-jour`

## Format (Réponse)
```json
{
    "message": "La pizza du jour a bien été trouvée.",
    "data": [
        {
            "id": 5,
            "name": "Spéciale Chef",
            "price": "12.00",
            "is_offer": 1
        }
    ]
}
```

---

# POST - Créer une pizza
Notre route **POST** pour créer une pizza :

- Ajoute une nouvelle pizza à la base de donnée

## Route
`/pizzas`

## Corps de la requête (Body)
- `name` **requis** ⚠️

```json
{
    "name": "La Reine",
    "price": "14.50",
    "ingredients": ["Sauce Tomate", "Mozzarella", "Champignons"]
}
```

## Format (Réponse)
```json
{
    "message": "La pizza 'La Reine' a bien été créée.",
    "data": [
        {
            "id": 14,
            "name": "La Reine",
            "price": "14.50",
            "is_offer": 0
        }
    ]
}
```

## Justification
Lors de la création d'une pizza, l'API vérifie automatiquement les ingrédients :
- Si l'ingrédient existe déjà (par son nom), il est lié à la pizza.
- Si l'ingrédient n'existe pas, il est créé automatiquement, puis lié par la suite.

---

# POST - Créer un ingrédient
Notre route **POST** pour créer un ingrédient :

- Ajoute un nouvel ingrédient à la base de donnée

## Route
`/ingredients`

## Corps de la requête (Body)
```json
{
    "name": "Champignons"
}
```

## Format (Réponse)
```json
{
    "message": "L'ingrédient Champignons à bien été crée.",
    "data": 23
}
```

---

# PUT - Modifier une pizza
Notre route **PUT** pour modifier une pizza :

- Met à jour les informations d'une pizza via son ID

## Route
`/pizzas/:id`

## Corps de la requête (Body)
- `name`, `price` ou `ingredients` **requis** ⚠️

```json
{
    "name": "La Reine (Version XL)",
    "price": "16.50",
    "ingredients": ["Sauce Tomate", "Mozzarella", "Champignons"]
}
```

## Format (Réponse)
```json
{
    "message": "La pizza 4 a bien été modifiée.",
    "data": "4"
}
```

---

# PUT - Modifier un ingrédient
Notre route **PUT** pour modifier un ingrédient :

- Modifie le nom d'un ingrédient via son ID

## Route
`/ingredients/:id`

## Corps de la requête (Body)
```json
{
    "name": "Champignons de Paris"
}
```

## Format (Réponse)
```json
{
    "message": "Le nom de l'ingrédient No '4' a bien été changé.",
    "data": [
        {
            "id": 4,
            "name": "Champignons de Paris"
        }
    ]
}
```

---

# PUT - Modifier la pizza du jour
Notre route **PUT** pour modifier la pizza du jour :

- Définit ou met à jour la pizza du jour

## Route
`/pizza-du-jour`

## Corps de la requête (Body)
- `name`, `price` ou `ingredients` **requis** ⚠️

```json
{
    "name": "La Reine (Version XL)",
    "price": "16.50",
    "ingredients": ["Sauce Tomate", "Mozzarella", "Champignons"]
}
```

## Format (Réponse)

```json
{
    "message": "La pizza du jour a bien été modifiée.",
    "data": 1
}
```

## Justification
Cette route est dynamique. Elle permet de :
- Changer quelle pizza est "l'offre du jour" en envoyant spécifiant dans le body `new_id`.
- Modifier directement les informations de la pizza qui possède actuellement la variable `is_offer = 1`.

---

# DELETE - Supprimer une pizza
Notre route **DELETE** pour supprimer une pizza :

- Supprime une pizza via son ID

## Route
`/pizzas/:id`

## Format

```json
{
    "message": "La pizza '3' a bien été supprimée.",
    "data": {
        "id": "3"
    }
}
```

---

# DELETE - Supprimer un ingrédient
Notre route **DELETE** pour supprimer un ingrédient :

- Supprime un ingrédient via son ID

## Route
`/ingredients/:id`

## Format

```json
{
    "message": "L'ingrédient avec l'ID '3' a bien été supprimée.",
    "data": "3"
}
```
