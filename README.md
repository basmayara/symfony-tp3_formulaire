# TP 3 - Formulaires Symfony

## Étudiant
Basma Bouhraoua

## Sujet
Création d'une page produit avec formulaire Symfony pour ajouter au panier.

## Description du projet
Ce TP consiste à :
- Créer un formulaire Symfony avec un `FormType` personnalisé (`AddToCartType`).
- Afficher la page produit avec Bootstrap.
- Gérer l'ajout au panier et afficher un message flash.

## Structure du projet
- `src/Controller/ProductController.php` : Contrôleur de la page produit.
- `src/Form/Type/AddToCartType.php` : Formulaire Symfony pour ajouter au panier.
- `templates/product/index.html.twig` : Vue Twig pour la page produit.
- `config/routes/product.yaml` : Définition de la route `/product`.

## Instructions pour lancer le projet
1. Cloner le repository.
2. Installer les dépendances :

```bash
composer install
