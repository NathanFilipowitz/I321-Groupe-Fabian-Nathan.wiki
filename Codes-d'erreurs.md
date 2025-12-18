# Codes d'erreurs
**400 - Bad Request**
Cette erreur survient lorsque les données envoyées sont incomplètes ou invalides.
- Exemple : Créer une pizza sans donner de `name`.
- Exemple : Tenter une modification sans envoyer de nouvelles données.

**404 - Not Found**
Cette erreur survient lorsque la ressource demandée n'existe pas en base de données.
- Exemple : GET /pizzas/999 (ID inexistant).
- Exemple : GET /pizza-du-jour si aucune pizza n'est marquée en promotion.

**500 - Internal Server Error**
Cette erreur survient en cas de problème technique côté serveur ou base de données.
- Exemple : Échec de la suppression des liaisons ingrédients/pizzas.
- Exemple : Erreur d'écriture SQL.