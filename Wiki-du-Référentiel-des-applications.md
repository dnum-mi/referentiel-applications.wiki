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

##### Dictionaire

| Objet | Id | Nom | Description |
|--|--|--|--|
| Application | id | Identifiant unique | Identifiant unique de l'application dans le referentiel des applications |
| Application | label | Nom | Nom de l'application - C'est le champ utilisé pour la recherche |
| Application | shortName | Nom abrégé | Nom abrégé de l'application |
| Application | description | Description | Description de l'application |
| Application | lifecycldeId | Cycle de vie Statut | Indicateur indiquant si l'application est en construction, en production ou décomissioné |
| Tags | tags |label | Nom du tag|
| Purposes | objectifs |label | Nom du tag|

---

## Présentation de l'Équipe

### Introduction de l'Équipe

Voici les membresde l'équipe sur le référentiel des applications !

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