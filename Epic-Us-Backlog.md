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

* EPIC-001 - Gestion du stock : Permet d'afficher les différents produits présents dans le stock, gérer le stock
* EPIC-002 - Gestion du panier : Permet à l'utilisateur de rechercher, ajouter à ses favoris, ajouter à son panier, voir son panier
* EPIC-003 - Gestion des produits : Tout ce qui touche aux produits, de la recherche et le triage à l'ajout au panier et/ou aux favoris. 
* EPIC-004 - Gestion des comptes : Créer, connecter et gérer un compte utilisateur

---

## EPIC-001 - Gestion du stock

---

## EPIC-002 - Gestion du Panier d'Achat  

### Description  
Cette fonctionnalité permet aux utilisateurs de sélectionner et de gérer les produits qu'ils souhaitent acheter.  
Elle inclut l'ajout, la modification, la suppression d'articles dans le panier, ainsi que le calcul dynamique du total de la commande.  

### Problème à résoudre  
Les clients doivent pouvoir constituer et modifier facilement leur sélection de produits avant de finaliser leur achat, assurant ainsi une expérience utilisateur fluide et intuitive.  

### Objectifs  
- Permettre aux utilisateurs d'ajouter des produits au panier depuis la page produit ou la liste de produits.  
- Offrir la possibilité de modifier les quantités ou de supprimer des articles directement depuis le panier.  
- Afficher en temps réel le montant total de la commande, incluant les taxes et les frais éventuels.  

### Critères d’acceptation  
- Un utilisateur peut ajouter un produit au panier en un clic depuis la page produit.  
- Le panier affiche une liste détaillée des articles sélectionnés avec leurs quantités, prix unitaires et sous-totaux.  
- Les modifications de quantités ou les suppressions d'articles sont reflétées instantanément dans le total de la commande.  

---

## EPIC-003 - Gestion des produits
### Description  
Cette fonctionnalités regroupe toutes les fonctionnalités liées aux produits et comment ils sont gérer sur la plateforme, le triage, les filtres, l'ajout au panier ou aux favoris. Ainsi que les interactions qui permettent aux clients de naviguer efficacement parmi les produits


### Problème à résoudre  
 L'utilisateur devrait pouvoir facilement rechercher une catégorie ou un produit et pouvoir ajouter se produit à une liste de favoris ou au panier. Avoir de manière général une bonne expérience utilisateur.
 

### Objectifs  
- Permettre aux clients de rechercher, trier et filtrer pour trouver les produits souhaité le plus facilement possible
- Offrir une expérience utilisateur intuitive
-Favoriser la rétention client en proposant une liste de leurs items favoris pour leur faire gagner du temps
- proposer les produits populaire en page d'accueil

### Critères d’acceptation  
- Les utilisateurs peuvent afficher une liste de produits avec différentes options de tri et filtrage
- Les utilisateurs peuvent ajouter des articles au panier sans être connecté
- les utilisateurs peuvent ajouter des articles aux favoris mais doivent être connecté
- la page d'accueil doit déjà proposer des produits phares
---

## EPIC-004 - Gestion des comptes

---


# 3. User Stories

### US-101- Lister le stock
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

---

### US-102 – Update/delete des produits du stock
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

---

### US-201 : Modifier la quantité d'un produit dans le panier  
**En tant qu'utilisateur, je veux modifier la quantité d'un produit dans mon panier pour ajuster ma commande.**  

- **Description :**  
L'utilisateur doit pouvoir changer la quantité d’un article déjà présent dans le panier sans avoir à le supprimer puis le rajouter.  
- **Critères d’acceptation :**  
  - Chaque produit dans le panier affiche un champ de sélection ou un bouton pour modifier la quantité.  
  - En augmentant ou diminuant la quantité, le sous-total du produit est recalculé dynamiquement.  
  - Une validation empêche les quantités négatives ou supérieures au stock disponible.  
  - Le total général du panier est recalculé automatiquement.  
- **Priorité :** Élevée  

Tâches techniques :
* Vérifier que la quantité ne puisse pas être modifiée si le produit n'est pas disponible en stock en assez grande quantité 
* Empêcher la quantité de passer en négatif
* Si la quantité atteint zéro, afficher un message de validation à l'utilisateur pour le retirer du panier ou le remettre à 1

---

### US-202 : Supprimer un article du panier  
**En tant qu'utilisateur, je veux supprimer un article de mon panier si je ne souhaite plus l'acheter.**  

- **Description :**  
L'utilisateur doit pouvoir retirer facilement un produit de son panier, en un clic.  
- **Critères d’acceptation :**  
  - Chaque article du panier dispose d'un bouton "Supprimer".  
  - En cliquant sur ce bouton, l’article est retiré du panier instantanément.  
  - Le total de la commande est recalculé dynamiquement.  
  - Un message de confirmation ou une option “Annuler” est proposée immédiatement après la suppression.  
- **Priorité :** Élevée  

---

### US-203 : Mise à jour automatique du total de la commande  
**En tant qu'utilisateur, je veux voir le total de ma commande se mettre à jour automatiquement lorsque je modifie mon panier.**  

- **Description :**  
Le montant total du panier doit être recalculé dynamiquement en fonction des ajouts, modifications et suppressions d'articles.  
- **Critères d’acceptation :**  
  - Le total général (produits + taxes + frais de livraison) est affiché en permanence dans le panier.  
  - Toute modification de la quantité ou suppression d’un article entraîne une mise à jour immédiate du total.  
  - En cas de rupture de stock d’un article, un message d’alerte empêche l’ajout ou l’augmentation de la quantité.
- **Priorité :** Moyenne

---

### US-301 : Rechercher un produits par son nom dans le but de gagner du temps
 
En tant que client, je souhaite pouvoir chercher des produits par nom avec une barre de recherche
<br>Valeur pour le client : recherche rapide des produits.
<br>Description :
* Lorsque l'utilisateur navigue sur notre site d'e-commerce il peut-être vite submerger d'information, une barre de recherche permet de cibler le/les  * articles que l'utilisateur est susceptible de vouloir pour lui faire gagner du temps et rendre sa navigation dans le site plus simple et user-friendly.
* La recherche est disponible via une barre de recherche disponible en permanence dans l'en-tête donc accessible depuis "n'importe quelle page"
* Lorsque l'utilisateur tape un nom de produits, les produits correspondant s'affichent sur la page 
*
<br>

Critères d’acceptation :
* Chaque produits doit pouvoir être retrouver à partir de son nom
* Afficher un message d'erreur si le nom ne correspond à aucun produits
* La liste est composé du nom du produit, de son prix
<br>

Tâches techniques :
*Frontend : 
- Ajouter une barre de recherche
- Afficher les produits filtré dans une liste
* Backend : 
- Retourner les produits correspondant à la recherche

---
### US-302 : Avoir les différentes catégories de produits
**En tant que client, je souhaite pouvoir trier les produits par catégorie afin de ne voir que des produits qui de la catégorie qui m'intéresse m'"intéresse"**

- **Description :**  
un bouton avec un menu déroulant qui permet à l'utilisateur d'afficher les articles appartenant à une catégorie spécifique, Si l'utilisateur clique sur le bouton et choisit la catégorie légumes alors une liste de produits de la catégorie légume s'affichera.
- **Critères d’acceptation :**  
  - Les différentes catégories doivent être  "cliquable" 
  - Lorsqu'une catégorie est sélectionnée, la liste des produits affichés doit être mise à jour
  - Le filtre doit rester actif tant que l'utilisateur ne le désactive pas (avec un bouton "réinitialiser"
- **Priorité :** Moyenne

---
### US-303 : Trier les produits
En tant que client, je souhaite pouvoir filtrer les produits par prix,  afin de ne voir que des produits qui m'"intéresse"
- **Description :**  
un bouton avec un menu déroulant qui permettra de filtrer par prix, et un bouton pour réinitialiser le filtrage. Un filtrage du type : plus petit que ...; plus grand que ...; entre ... et ...; etc.

- **Critères d’acceptation :**  
  - Un bouton permettant d'accéder à un menu avec les différentes options de filtrage
  - lorsqu'un tri est effectué, l'affichage change en accord avec le filtre
  - Un bouton pour réinitialiser le filtre
- **Priorité :** Haute

---

### US-304 : ajouter le produit au panier
En tant que client, je souhaite pouvoir ajouter le produit au panier dans le but de les acheter.
<br>Description :
* un bouton sur le produit qui l'ajoutera au panier, l'utilisateur n'est pas obligé d'avoir un compte pour ajouter au panier mais doit s'en créer un si il veut commander.
- **Critères d’acceptation :**  
  - L'affichage d'un bouton avec un symbole de panier "Ajouter au panier" permettant l'ajout au panier (un utilisateur sans compte doit en être aussi capable)
  - Une notification qui indique que le produit a bien été ajouté au panier
  - une petite fenêtre qui demande la quantité à ajouter au panier
- **Priorité :** Haute

---

### US-305 : ajouter le produit aux favoris
En tant que client, je souhaite pouvoir ajouter le produit aux favoris dans le but d'acceder plus facilement au produit dans le futur.
<br>Description :
* un bouton qui ajoute le produit à la liste des favoris, l'utilisateur pourra ajouter le produit à la liste si il à un compte. Et la liste des favoris que l'on pourra acceder si l'on est connecté à un compte.
- **Critères d’acceptation :**  
  - Doit avoir un bouton permettant d'ajouter ou retirer des favoris
  - Seuls les utilisateurs connecté peuvent ajouter des produits aux favoris
  - le produit est sauvegardée à la liste même après déconnexion de l'utilisateur
- **Priorité :** Moyenne

---

## US-401 - Gestion des comptes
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

---

### US-?0? - Gestion du panier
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






--- 

---

---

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