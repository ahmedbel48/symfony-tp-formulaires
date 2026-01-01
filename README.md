
# TP 3 - Formulaire Symfony avec Personnalisation Twig

## Étudiant : Ahmed belouadheh 
## Groupe : E

## Mission
Conversion d'une page HTML de produit en application Symfony utilisant :
- Symfony Form Types avec personnalisation
- Templates Twig
- Bootstrap 5.3

## Fichiers créés
- `src/Entity/Product.php` - Entité Produit avec 8 champs
- `src/Form/OrderType.php` - Formulaire de commande avec quantity et color
- `src/Controller/ProductController.php` - Contrôleur de page produit
- `templates/product/index.html.twig` - Template de page produit

## Fonctionnalités
- Personnalisation des champs de formulaire avec Bootstrap
- Messages Flash pour l'utilisateur
- Design responsive
- Validation des données

## Comment exécuter
1. `make start` - Démarrer le serveur
2. Visiter `http://localhost/product`
3. Utiliser le formulaire pour ajouter le produit au panier

## Technologies utilisées
- Symfony 7
- Doctrine ORM
- Twig
- Bootstrap 5.3
- Symfony Form Component

## Notes
Toutes les exigences du TP ont été implémentées avec succès.
