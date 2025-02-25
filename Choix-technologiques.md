# Résumé coaching 2c 
```diff
+ Le langage ou le framework choisi pour le backend, puis pour le frontend est décrit. Il s'agit de technologies "intéressantes" dans le cadre du projet.
+ Les spécificités de la technologie choisie sont mises en avant : avantages / inconvénients et comparaison avec minimum deux technologies concurrentes.  
```

# 1. Backend

**Technologie choisie :** **Node.js avec Express.js**  

## 1.1 Justification du choix  

Node.js est un environnement d'exécution JavaScript basé sur le moteur V8 de Chrome, conçu pour créer des applications rapides et évolutives. Express.js, un framework minimaliste pour Node.js, permet de structurer une API efficace et légère.  

### Avantages de Node.js + Express.js  
- **Utilisation d'un seul langage (JavaScript) côté client et serveur**, ce qui simplifie le développement et la maintenance du projet.  
- **Asynchrone et non-bloquant**, idéal pour les applications nécessitant une gestion efficace des requêtes simultanées, comme un site e-commerce.  
- **Écosystème riche**, avec un large choix de bibliothèques via NPM.  
- **Flexibilité**, permettant de choisir et de personnaliser les outils adaptés aux besoins spécifiques.  

### Comparaison avec d'autres technologies  
- **Django (Python) :** Plus structuré et complet, mais impose un changement de langage, ce qui pourrait ralentir l'équipe.  
- **Spring Boot (Java) :** Très robuste pour les grandes applications, mais plus lourd et avec une courbe d'apprentissage plus complexe.  

**Conclusion :** Express.js permet un développement rapide et efficace, tout en restant dans un environnement JavaScript familier.  

---

# 2. Backend : Base de données  

**Technologie choisie :** **MongoDB**  

## 2.1 Justification du choix  

MongoDB est une base de données NoSQL orientée documents, adaptée aux applications modernes nécessitant flexibilité et scalabilité.  

### Avantages de MongoDB  
- **Modèle flexible**, permettant de stocker des données sous forme de documents JSON, facilement manipulables en JavaScript.  
- **Scalabilité horizontale**, adaptée aux applications en croissance.  
- **Intégration fluide avec Node.js**, grâce à des bibliothèques comme Mongoose.  

### Comparaison avec d'autres technologies  
- **PostgreSQL (relationnelle) :** Plus adapté aux systèmes nécessitant une structure stricte, mais moins flexible pour des données évolutives.  
- **MySQL :** Très performant pour les bases relationnelles, mais MongoDB est plus naturel à utiliser en JavaScript.  

**Conclusion :** MongoDB est un choix pertinent pour un projet e-commerce nécessitant flexibilité et performance en JavaScript.  

---

# 3. Frontend  

**Technologie choisie :** **React.js**  

## 3.1 Justification du choix  

React.js est une bibliothèque JavaScript développée par Meta, permettant de construire des interfaces utilisateur dynamiques et réactives.  

### Avantages de React.js  
- **Composants réutilisables**, facilitant la structuration du code pour tout ce qui est des affichages des produits notamment.  
- **Performance élevée**, grâce au Virtual DOM qui optimise les mises à jour, utile notamment pour les changements dans le panier.  
- **Écosystème riche**, avec des outils comme Next.js pour le rendu côté serveur (SSR) et Redux pour la gestion d’état.  

### Comparaison avec d’autres technologies  
- **Vue.js :** Plus simple à apprendre, mais moins utilisé dans les grandes applications complexes.  
- **Angular :** Plus structuré et robuste, mais nécessite plus de configuration et d’apprentissage.  

**Conclusion :** React.js est idéal pour développer une interface moderne, performante et évolutive, tout en restant en JavaScript.  

---

# 4. Autres choix  

- **Gestion de versions :** **GitHub**, pour la collaboration et le suivi du code.  
- **Hébergement backend :** **Vercel** (si Next.js est utilisé) ou **Railway/Render** pour un hébergement Node.js facile et scalable.  
- **Hébergement base de données :** **MongoDB Atlas**, pour une gestion cloud sans maintenance serveur.  
- **Gestion des dépendances :** **npm ou Yarn**, pour une gestion efficace des paquets JavaScript.  
