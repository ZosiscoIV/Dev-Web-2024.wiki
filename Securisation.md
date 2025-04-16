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

## 1.1 Biens à protéger

[Quels sont les éléments importants qu'il faut absolument sécuriser? Pourquoi? Réfléchissez chaque fois en termes de disponibilité/confidentialité/intégrité.  Vous devriez au minimum aborder : 
- Le code,  
- la DB
- et le serveur. ]

### Dans le code : 
- Les premiers éléments à sécuriser sont les variables environnemental. Tout ce qui concerne les nom de db, nom de user pour la db et les mots de passe associé.
- le code en lui-même, par exemple avec du cross-site scripting ca permettrait d'injecter du code et voler des données à d'autres utilisateurs.
- 

### Dans la DB : 
- les informations personnelle des clients (identifiant et mdp pour les comptes, num de carte bancaire, etc.) qui pourrait servir a du phishing.
- La DB en elle-même, les injections sql peuvent permettre de se connecter en root à la DB (et donc tout supprimer ou voler).

### Dans le serveur :
- les tokens d'identifications aux comptes.
- le serveur en lui-même (avec les attaque DOS).

## 1.2 Risques

[Pour chaque élément, indiquez : 
  - quelles menaces risquent de l'impacter, 
  - avec quelle probabilité 
  - et quel impact de l'attaque qui résulterait de cette menace.  
Classez ces menaces en fonction du risque.]

---
### Dans le code : 
### **var env** : 
- **Menace** : l'exposition des variables au public.
- **probabilité** : élevé, à partir du moment ou les variables sont "sorti" il faut les considérer comme compromise.
- **Impact** : élevé, Si un attaquant accède à ces informations, il peut obtenir un accès total à la base de données 
- **Risque** : élevé, si c'est compromis, c'est la cata.

### **le code** : 
- **Menace** : Injection de script malveillant, ce qui permet de voler des info sensibles à d'autres utilisateurs.
- **probabilité** : moyenne, ça dépend aussi de comment est gèré les info des utilisateurs
- **Impact** :élevé, si des info sont volé, pas bon.  
- **Risque** : élevé.

---

### Dans la DB :
- **Menace** : Injection SQL, qui peut mener a des vol de données et d'autres choses.
- **probabilité** : élevé, c'est considéré comme une des attaques les plus simples à mettre en place et les plus utilisé.
- **Impact** : élevé, si la base de données est compromise c'est la cata, elles contiennent souvent les données sensible. et aussi DOS = pas cool.
- **Risque** : **très** élevé, risque de vol de données d'utilisateurs!

---
### Dans le serveur :
- **Menace** : vol de données via http par exemple.
- **probabilité** : élevé, http est pas sécurisé donc c'est assez simple a récupéré des données qui passent par http.
- **Impact** : élevé, vol de données sensibles, usurpation d'identité.
- **Risque** : élevé.

---


Classement des menaces par risque : 
- S tier : injections sql
- A tier : le reste

## 1.3 Contre-mesures

[Pour chaque menace identifiée plus haut, quelle(s) contre-mesure(s) pourrait-on mettre en place?  Indiquez si vous l'avez implémentée ou non, et si oui : comment?  Décrivez brièvement les configurations mises en place.]

### Variable environnemental : utilisation de fichier .env, ne jamais le commiter (donc le mettre dans un .gitignore. **Implémenté** ✅

**config** : 
- Fichier .env contenant DB_USER, DB_PASSWORD, DB_HOST, etc. 
- Fichier .gitignore contient .env pour éviter les fuites.
- Dans le code pour le backend, utilisation de process.env. exemple : "database: process.env.DB_NAME"

### Injections SQL : Utilisation de requête parametrées (exemple dans le cours) **implémenté** ✅ ⚠️

- requêtes parametré 
- 

### Cross-site Scripting : Valider et  echapper toutes les entrées utilisateur qui se reflète sur la page web, Utilisation de DOMPurify. **Quasi implémenté** ⚠️

**config ** : 
- DOMPurify qui échappe les entrées
- D'autres à vérifier

### Token et HTTP : Utilisation de JSON web token, limité la durée de vie des token d'authentification. Utiliser du HTTPS. **En cours d'implémentation** ⚠️
=> https front ✅

## 1.4 Suivi de la sécurisation

[Au quotidien, comment s'assurer que l'application n'est pas compromise?  Où trouver des informations (logs, monitoring, ...) Qui s'occuperait potentiellement de la surveillance et de la maintenance? Quel est votre interprétation des résultats et quelles mesures ont alors été mises en place ?]

- Mettre a jours les logiciels (nginx, linux, MySQL, etc).
- Surveiller les logs pour toute activité suspecte.
- Monitoring de ressources, si la bande passante grimpe en flèche, c'est pas bon.
- Scan de vulnérabilité régulière.
- Faire des backup régulièrement.

## 1.5 Diagramme de flux de données


# 2. Sécurisation

[Tout ce qui a été mis en place pour sécuriser l'application, le serveur, la DB, ... ]
Pour l'appli : 
- Fichier .env avec toutes les variables sensibles.
- DOMPurify pour le cross-scripting

Pour la DB : 
- Création d'un compte au droit limité pour la DB (pour ne pas utiliser root).
- Utilisation de requêtes paramétrées.
- Isolation de la db avec aucune communication depuis l'extérieur.

Pour le serveur :
- utilisation de HTTPS
- Utilisation de JSON web Token
 
# 3. Validation de la sécurité

[Avez-vous utilisé des outils de vérification de la sécurité de votre application?  Ou avez-vous demandé ou effectué un "pentest" de votre application, par ex. avec un autre groupe? ] 

Je prévois de demander à Robin le hacker si j'ai fini d'ici la, sinon on a utilisé l'application d'OWASP, OWASP ZAP.

# 4. Cadre légal

## 4.1 Contraintes légales

[Présentation des contraintes légales s'appliquant à votre application]

Notre incroyable site web doit respecter plusieurs contrainte légal.

**la super RGPD qui est trop cool** :  Vu que pour notre site on "utilise" leurs nom, prénom, etc. on doit s'y plier.


**Responsabilité légale** :
Comme nous la mentionnée plein de fois Monsieur Schalkwijk, si il y à une faille de sécurité et qu'il est prouvé que on est en faute (parce que on à pas mis des choses assez bonne en place par exemple) on est tenu responsable et j'ai un peu oublié mais ca sent pas bon pour nous.


## 4.2 Mise en oeuvre de ces contraintes

[Explication de ce qui a été mis en place pour respecter le cadre légal dans le cadre de ce projet]

Déjà, tout ce qui à été cité plus haut en terme de sécurité. Ensuite, nous n'utilisons pas de cookies de tracking type Google Analytics. Une page dédiée à la politique de traitement des données sera ajoutée, pour faire plaisir à la RGPD.


# 5. Bilan et Limites

[D'après vous, est-ce que la sécurisation mise en place est suffisante? Pourquoi? Quelles sont les limites ? Et les améliorations à envisager ?]














