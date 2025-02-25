# Résumé coaching 3 
```diff
+ Le groupe montre en démo que backend et frontend choisis sont installés et fonctionnent (au moins les bases).
+ Idéalement le groupe peut également faire le lien pour accéder à la base de données choisie.

+ Le groupe explique dans le wiki quelle est l'architecture et comment le projet est mis en place.
+ Le groupe doit maintenir à jour cette partie au fur et à mesure de l'avancement du projet et des choix effectués, en prévenant le coach.
+ Le schéma DB, ainsi que les autres schémas utiles, seront placés ici (datés!) Et mis à jour au fur et à mesure des changements.
```

# 1. Backend

## 1.1 Organisation du code

[Présentation La structure/hiérarchie des fichiers et dossiers du code source du backend]

## 1.2 Diagramme de classes UML

[Diagramme de classes] 
[Explication textuelle du diagramme de classes]


# 2. Schémas, diagrammes et infos

## 2.1 Diagrammes liés à la base de données

![image](https://github.com/user-attachments/assets/9965bbc2-d632-4042-99c5-547fe4b026ec)

### 1. Tables Principales et Relations

### `tblProduits`
Cette table centralise les informations sur les produits (nom, prix, unité, catégorie et taxe).

- **Champs :**  
  - `id` (PK) : Identifiant unique du produit  
  - `nom` (char(255)) : Nom du produit  
  - `idUnite` (FK) : Unité de mesure du produit (ex : kg, litre)  
  - `prix` (float) : Prix du produit  
  - `idTaxe` (FK) : Taxe appliquée au produit 
  - `idCategorie` (FK) : Catégorie du produit 

- **Relations :**  
  - `idUnite` (FK) → `tblUnite`  
  - `idTaxe` (FK) → `tblTaxe`  
  - `idCategorie` (FK) → `tblCategorie`  


### `tblStock`
Permet de gérer la disponibilité des produits en stock.

- **Champs :**  
  - `idProduit` (PK, FK) : Référence au produit  
  - `quantite` (int) : Quantité en stock  
  - `stock` (boolean) : Indique si le produit est en stock  
  - `dateLivraison` (Date) : Date de réapprovisionnement  

- **Relation :**  
  - `idProduit` (FK) → `tblProduits` (1,1)  

### `tblClients`
Stocke les informations des clients.

- **Champs :**  
  - `id` (PK) : Identifiant du client  
  - `nom` (char(255)) : Nom du client  
  - `prenom` (char(255)) : Prénom du client  
  - `adresseMail` (char(255)) : Adresse email (peut être NULL)  
  - `tel` (char(255)) : Téléphone (peut être NULL)  

### 2. Gestion des Transactions

### `tblCommandes`
Gère les commandes passées par les clients.

- **Champs :**  
  - `idProduit` (PK, FK) : Produit commandé  
  - `idClient` (PK, FK) : Client ayant passé commande  
  - `quantite` (int) : Quantité commandée  
  - `dateCommande` (Date) : Date de la commande  

- **Relations :**  
  - `idProduit` (FK) → `tblProduits`  
  - `idClient` (FK) → `tblClients`  

### `tblFavoris`
Permet aux clients de sauvegarder leurs produits préférés.

- **Champs :**  
  - `idProduit` (PK, FK) : Produit favori  
  - `idClient` (PK, FK) : Client ayant ajouté le produit  

- **Relations :**  
  - `idProduit` (FK) → `tblProduits`  
  - `idClient` (FK) → `tblClients`  

### 3. Structuration et Optimisation

- **Normalisation :**  
  - Éviter la redondance des informations grâce aux clés étrangères (`tblUnite`, `tblTaxe`, `tblCategorie`).
  - Relations bien définies pour assurer l'intégrité des données.

- **Flexibilité et évolutivité :**  
  - Possibilité d'ajouter de nouvelles unités (`tblUnite`), taxes (`tblTaxe`) ou catégories (`tblCategorie`) sans impacter `tblProduits`.
  - `tblStock` permet une gestion fine des disponibilités en magasin.

### Conclusion
Cette conception assure une gestion efficace des produits, clients et commandes tout en permettant l’évolution future du site e-commerce.


## 2.2 Résumé du fonctionnement général de l'application (idéalement avec un schéma)

## 2.3 Autres diagrammes de fonctionnement et d'architecture (ou autres informations utiles)

# 3. Frontend

## 3.1 Organisation du code

[Présentation de la structure/hiérarchie des fichiers et dossiers du code source du frontend]

## 3.2 Apparence

[Quelques screenshots pour montrer le résultat + discussion sur l'évolution depuis les premières maquettes]

