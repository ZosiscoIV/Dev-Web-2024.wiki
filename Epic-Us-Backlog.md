# Résumé coaching 2b 
```diff
+ Les utilisateurs de l'application sont identifiés et présentés dans le Wiki dans le backlog, éventuellement en utilisant des personas. 
+ Les EPIC(regroupement logique de fonctionnalités) sont définies et décrites pour le projet, un EPIC par étudiant. 
+ Les User stories des EPIC sont listées (pas encore le détail). 
+ Les EPICS s'accompagnent de maquettes pour comprendre l'application visée.
+ Le groupe a défini où il rédigera son Backlog, soit la liste des user stories. Si c'est dans un outil en dehors du wiki, il donne le lien.
```

# 1. Liste des utilisateurs


* Administrateur : Didier, le gérant des magasins

* Client : La clientèle qui veux acheter des produits


# 2. EPICs

* Update du stock : Permet d'afficher les différents produits présents dans le stock, gérer le stock
* Gestion du panier : Permet à l'utilisateur de rechercher, ajouter à ses favoris, ajouter à son panier, voir son panier
* Gestion de la pesée : Permet à l'utilisateur de choisir son produit, calculer son poids, obtenir son prix, imprimer le tiquet
* Gestion des comptes : Créer, connecter et gérer un compte utilisateur



# 3. User Stories

### US-001- Lister le stock
En tant que gérant, je veux visualiser la liste des produits présents dans le stock afin de suivre son évolution. <br>
Valeur pour le client : Cela permet une simplification du suivi du stock <br>
Description : 
* Il faut une liste de tous les produits disponibles dans le stock (nom, quantité, dernière mis à jour)
* Il faut mettre une barre de recherche se faisant sur le nom du produit
* Il faut pouvoir trier les produits sur chacun de ses critères 
<br>

Critères d’acceptation :
* La liste est composée du nom du produit, sa quantité et sa date
* Chaque produit doit pouvoir être retrouver à partir de son nom
* Afficher un message d’erreur si aucun article n’est trouvé
<br>

Taches techniques :
* Intégrer une interface utilisateur pour afficher le stock
* Ajouter une barre de recherche et les fonctionnalité de tri

### US-002 – Update/delete des produits du stock
En tant que gérant, je souhaite modifier la quantité en stock d’un produit afin de maintenir une mise à jour correcte du stock.
<br>Valeur pour le client : Prévention des erreurs de stock.
<br>Description :
* Depuis la liste des produits, permettre de sélectionner un produit et de modifier sa quantité en stock
* Ajouter un champ pour ajouter un nouveau produit
* Ajouter un champ pour supprimer un produit complétement
<br>

Critères d’acceptation :
* La modification, l’aout ou la suppression est enregistrée
* Un message de confirmation doit apparaître après la mise à jour
* Le stock ne peut pas avoir une quantité négative
<br>

Tâches techniques :
* Ajouter un bouton "Modifier" sur chaque ligne du tableau des produits
* Ajouter un bouton "Supprimer" sur chaque ligne du tableau des produits
* Ajouter un bouton "Ajouter nouveau produit" sur le haut du tableau
* Mettre à jour l’API pour gérer les modifications du stock.


### US-003 - Gestion du panier
En tant que client, je souhaite ajouter un produit à mon panier afin de préparer mon achat.
<br>Valeur pour le client : Simplification de la gestion de ses achats.
<br>Description :
* Lorsqu’un produit est affiché, inclure un bouton "Ajouter au panier".
* Mettre à jour dynamiquement la quantité du produit dans le panier.
<br>

Critères d’acceptation :
* Cliquer sur le bouton "Ajouter au panier" augmente la quantité dans le panier.
* Si le produit n’est pas encore dans le panier, il est ajouté avec une quantité de 1.
* Une alerte s’affiche si la quantité en stock n’est pas suffisante.
<br>

Tâches techniques :
* Créer une API pour gérer les ajouts au panier.
* Mettre à jour dynamiquement l’interface utilisateur du panier.
* Gérer les erreurs côté serveur pour vérifier les quantités disponibles.

### US-004- Gestion de la pesée
En tant que client, je souhaite peser mes produits en vrac afin de connaître leur prix total.
<br>Valeur pour le client : Calcul rapide et précis du prix de ses produits.
<br>Description :
* Permettre de sélectionner un produit en vrac dans la liste.
* Afficher un champ permettant d’entrer le poids.
* Calculer dynamiquement le prix en fonction du poids saisi.
<br>

Critères d’acceptation :
* Le prix est calculé et affiché dès que le poids est saisi.
* Afficher un message d'erreur si le poids est invalide (exemple : négatif ou non numérique).
* L’impression du ticket fonctionne uniquement si le poids est valide.
<br>

Tâches techniques :
* Intégrer un formulaire avec un champ "Poids".
* Développer une fonction de calcul du prix.
* Ajouter un bouton "Imprimer ticket" pour générer une facture.

### US-005 - Gestion des comptes
En tant que utilisateur, je souhaite créer un compte afin de pouvoir enregistrer mes informations et mes préférences.
<br>Valeur pour le client : Accès personnalisé et sauvegarde des préférences.
<br>Description :
* Permettre à l'utilisateur de remplir un formulaire avec son email, son mot de passe, et son nom.
* Valider l'email et le mot de passe selon des règles prédéfinies.
* Sauvegarder les informations de l'utilisateur dans une base de données sécurisée.
<br>

Critères d’acceptation :
* Les champs email et mot de passe sont obligatoires.
* Un email de confirmation est envoyé après l'inscription.
* L’utilisateur ne peut pas s’inscrire avec un email déjà utilisé.
<br>

Tâches techniques :
* Créer une API pour l'inscription et la validation des comptes.
* Ajouter une interface utilisateur pour le formulaire d'inscription.
* Configurer un service d'envoi d'email pour les confirmations.

_Mettre ici le lien vers le logiciel que vous utiliser pour définir votre backlog, ou décrire directement les US ici i c'est votre choix._
_Au fur et à mesure de l'avancement di projet, vous complèterez les User Stories. Il est attendu un soin tout particulier pour la description des US personelles. Le nom de l'auteur de l'US est clairement indiqué dans le backlog._

Pour rappel, une US analysée comporte :
- un **nom correct** (Le titre est sous forme "en tant que …, je souhaite… afin de…")
- un **code unique**, il faut pouvoir les **TRIER PAR ORDRE DE PRIORITE** toutes les US du projet, chacune avec un code, numéro ou nom unique, permettant d'ordonner.
- la **valeur** pour le client
- une **description textuelle** claire et complète, accompagnée de maquettes, définissant précisément la US, notamment son début et sa fin.
- les US sont **bien découpées**. Une US devrait porter sur un ajout fonctionnel utile au client. Idéalement une US devrait pouvoir être implémentée en une journée.
- la **référence** aux autres US liées, à faire avant ou après, est indiquée pour bien comprendre le contexte
- les **critères d'acceptation** clairs et complets, sous forme de scénario (voire de checklist), permettant de définir précisément si une US est bien implémentée, complètement (attention aux cas d'erreurs également)

Fournir également avant d'implémenter : 
- une découpe en **tâches techniques** avec les infos nécessaires à l'implémentation, notamment les dépendances techniques de la US : prérequis, endpoints API, tables de la DB, librairies utilisées, 
- la **complexité/durée** estimée, pour aider à planifier le développement et pour comparer par la suite avec l'effort réellement apporté