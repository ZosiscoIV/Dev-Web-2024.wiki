# Résumé coaching 9
```diff
ANALYSE DE SECURITE
+ Le groupe a effectué et documenté sur le wiki une analyse de sécurité correcte, en identifiant les biens à protéger et en estimant les menaces et les risques associés.
+ Le groupe a identifié des contre-mesures adéquates pour l'ensemble des menaces identifiées.  
+ Le groupe connait et documente les limites de son travail de sécurisation (risques résiduels, …)
+ Le groupe a réfléchi au suivi des aspects sécurité du projet tout au long du cycle de vie du projet
+ Un diagramme de flux de données est attendu

SECURISATION	
+ Le groupe a mis en place les éléments de sécurité demandés dans le cadre du cours. Le groupe justifie et implémente correctement les mesures de sécurité au niveau du serveur (Utilisation https, version à jour / patchée, réflexion sur le hardening du serveur -par ex : pas d’autre port ouvert-, gestion des connexions et sessions, disponibilité, …), au niveau logiciel ( Librairies / Framework utilisés à jour, XSS, SQLi,gestion/stockage des mots de passe, ... ) et de la DB ( Inaccessible de l’extérieur, permissions / rôles définis adéquatement, backup, …)

VALIDATION DE LA SECURITE
+ Les étudiants ont utilisé des outils extérieurs pour valider la sécurisation de leur site, et présentent les résultats sur le wiki
+ Les étudiants ont compris, interprété et pris en compte les retours donnés par les outils extérieurs et corrigé les failles de sécurité éventuellement identifiées

ASPECTS LEGAUX	
+ Le wiki présente les contraintes légales auquel est soumis le site web (notamment RGPD)
+ Le wiki présente ce qui a été mis en place, ou aurait dû être mis en place, pour respecter le prescrit légal (traitement des données, backup, …)

```

# 1. Analyse de la sécurité

**Site :** https://l2-9.ephec-ti.be/

## 1.1 Biens à protéger

### Dans le code :
- Les données sensibles (ex : noms d'utilisateur, mots de passe, informations de connexion à la base de données).
- Les entrées utilisateur doivent être validées afin d'éviter les injections malveillantes.
- les cookies

### Dans la base de données :
- Les comptes à haut privilèges (ex : root).
- Les données de payement
- Les données des clients (mdp, identifiants, etc.).

### Sur le serveur :
- Les tokens d'authentification.
- données confidentiel du client (si on utilise http par exemple)
- Les points d'entrée au serveur
- Les certificats et clés privées
- Les fichiers de configuration
- Les logs

## 1.2 Risques

### Code :

#### Variables d'environnement :
- **Menace :** exposition accidentelle des variables sensibles.
- **Probabilité :** élevée.
- **Impact :** très élevé (accès à la base de données).
- **Risque :** élevé.

#### Entrées utilisateur :
- **Menace :** XSS (Cross-site Scripting).
- **Probabilité :** moyenne.
- **Impact :** élevé (vol de données utilisateur).
- **Risque :** élevé.

### Base de données :
- **Menace :** Injections SQL.
- **Probabilité :** élevée.
- **Impact :** très élevé (vol ou suppression de données).
- **Risque :** très élevé.

### Serveur :
- **Menace :** transmission de données sensibles via HTTP.
- **Probabilité :** élevée.
- **Impact :** élevé (usurpation d'identité, vol de données).
- **Risque :** élevé.

#### Classement des risques :
- **S Tier :** Injections SQL
- **A Tier :** XSS, fuite de variables, HTTP non sécurisé

## 1.3 Contre-mesures

### Variables d'environnement
- **Contre-mesure :** Fichier `.env` + ajout au `.gitignore`.
- **Implémenté :** ✅
- **Configuration :** les données sensibles sont accédées via `process.env`.

### Injections SQL
- **Contre-mesure :** Requêtes paramétrées.
- **Implémenté :** ✅

### XSS (Cross-site scripting)
- **Contre-mesure :** DOMPurify pour nettoyer les entrées utilisateur.
- **Implémenté :** Partiellement ✉️

### Authentification / HTTP
- **Contre-mesure :** Utilisation de JWT + HTTPS (front).
- **Implémenté :** En cours ✉️

## 1.4 Suivi de la sécurisation

- Mises à jour régulières des composants (Nginx, Linux, MySQL...)
- Surveillance des logs système et applicatifs.
- Monitoring des ressources serveur.
- Scan de vulnérabilités périodique.
- Backups réguliers et testés.

## 1.5 Diagramme de flux de données
*(à intégrer graphiquement ici ou sur le Wiki)*

# 2. Sécurisation mise en place

- Fichier `.env` pour stocker les variables sensibles ✅
- DOMPurify pour contrer les XSS ✅

### Base de données :
- Utilisateur DB avec droits limités (pas de root) ✅
- Requêtes paramétrées ✅
- Pas d'accès à la DB depuis l'extérieur ✅
- Mots de passe hashés ✅ (Thomas)

### Serveur :
- HTTPS activé ✅ (Théo)
- Authentification via JWT ✅ (Thomas)

# 3. Validation de la sécurité

- Outil utilisé : **OWASP ZAP** pour effectuer des scans de sécurité.
- Possibilité d'un test par un camarade (Robin).

# 4. Cadre légal

## 4.1 Contraintes légales

L'application doit être conforme au **RGPD** (Règlement Général sur la Protection des Données), car nous collectons des informations personnelles (noms, prénoms, etc.).

En cas de faille de sécurité grave, la responsabilité légale peut être engagée si des protections suffisantes n'ont pas été mises en place.

## 4.2 Mise en oeuvre des contraintes

- Pas de cookies de tracking (type Google Analytics).
- Ajout prévu d'une page "Politique de confidentialité".
- Protection des données : pas de stockage en clair, base de données isolée, accès limités.

# 5. Bilan et limites

### Points positifs :
- La base est solide (JWT, HTTPS, DB protégée, fichiers sensibles isolés).
- Les attaques les plus courantes sont traitées (XSS, SQLi).

### Limites actuelles :
- Certaines fonctionnalités sont encore en cours (authentification, nettoyage systématique).
- Pas encore de tests de sécurité automatisés.
- Surveillance continue à améliorer.

### Améliorations possibles :
- Intégration de tests de sécurité dans le CI/CD.
- Mise en place de monitoring temps réel (Sentry, LogRocket...)
- Analyse automatique régulière (Snyk, Dependabot...).