# **Wiki du Projet**

Bienvenue sur le Wiki officiel du projet Référentiel des applications. Utilisez la table des matières ci-dessous pour naviguer à travers la documentation.

---

## Table des Matières
1. [Présentation du Projet](#présentation-du-projet)
2. [Présentation de l'Équipe](#présentation-de-léquipe)
3. [Guide d'Installation](#guide-dinstallation)
4. [Fonctionnalités](#fonctionnalités)
5. [FAQ et Documentation Technique](#faq-et-documentation-technique)
6. [Comment Contribuer](#comment-contribuer)

---

## Présentation du Projet

### Introduction

todo: ecrire une description du projet

### Caractéristiques Clés

todo: ecrire une description du projet

### Technologies Utilisées
- **Langages** : typescript, nodejs
- **Frameworks** :  vue, nesjst
- **Outils** : Docker, Git

### Diagrammes ou Schémas

#### Modèle de données

```mermaid
erDiagram
    Applications }o --o| Applications : "Est parent de"
    Applications }o --o| Tags : "Fait partie de"
    Applications }o --o| Purpose : "A pour objectif"
    Applications }o --o| Conformity : "S'applique à"
    Applications }o --o| Acteur : "Est partie prenante de"

    Applications {
         uuid id
         string label               
         string shortName
         string description
         enum lifecycldeId
    }
     
    Tags {
         uuid id
         string label               
    }
     
    Purpose {
         uuid id
         string label               
    }

    Conformity {
         uuid id
         string label               
    }

    Acteur {
         uuid id
         string label               
    }

    Correction {
         uuid id
         string userId
         string label               
    }
```

##### Dictionnaire

| Objet | Id | Nom | Description |
|--|--|--|--|
| Applications | application | Objet Application | Objet représentant les informations relatives à une applications |
| Applications | id | Identifiant unique | Identifiant unique de l'application généré par le référentiel des applications |
| Applications | label | Nom | Nom de l'application - C'est le champ utilisé pour la recherche |
| Applications | shortName | Nom abrégé | Nom abrégé de l'application |
| Applications | description | Description | Description de l'application |
| Applications | parentId | Relation | Relation vers une application |
| Applications/lifecycle | lifecycle | Objet Cycle de vie | Statut indiquant si l'application est : en construction ; en production ; en décommissionnent ; ou décommissionné |
| Applications/lifecycle | status | Cycle de vie - Statut | Statut indiquant si l'application est : en construction ; en production ; en décommissionnent ; ou décommissionné |
| Applications | tags | Tags | Liste de tags |
| Applications | purposes | Finalités | Liste des finalités métier de l’application |
| Applications/compliances | compliance | Objet Conformité | Objet représentant les informations relatives aux conformités d'une applications |
| Applications/compliances | type | Nom | Description |
| Applications/compliances | name | Nom | Description |
| Applications/compliances | validityEnd | Nom | Description |
| Applications/compliances | validityStart | Nom | Description |
| Applications/compliances | scoreValue | Nom | Description |
| Applications/compliances | scoreUnit | Nom | Description |
| Applications/compliances | notes | Nom | Description |
| Applications/actors | actor | Objet Acteur | Liste d'objets représentant les informations relative aux acteurs d'une applications |
| Applications/actors | role | Rôle de l’acteur | Rôle jouer par l'acteur dans le cadre de l'application (Responsable métier, référent technique, référent d’hébergement, responsable SSI) |

---

## Présentation de l'Équipe

### Introduction de l'Équipe

Voici les membres de l'équipe sur le référentiel des applications !

### Structure de l'Équipe

#### Membres de l'Équipe

**1. [Caroline Robillard](https://github.com/Carolinedanslesnuages)**  
- **Rôle** : [Exemple : Développeuse Fullstack]  

**2. [Léo Poumailloux](https://github.com/KomsteRr)**  
- **Rôle** : 

**3. [Thomas Bernard]**  
- **Rôle** :   

**4. [Mélissa Taileb]**  
- **Rôle** : 

**5. [Baptiste Noleau]**  
- **Rôle** : 

**6. [Hassan Driss)**  
- **Rôle** : 

**7. [Clément Guenais)**  
- **Rôle** : 

**8. [Mathieu Pichon]**  
- **Rôle** : 


---

## Guide d'Installation

### Prérequis
//todo

### Étapes d'Installation
//todo