# Architecture du référentiel des applications

## Modèle de données

```mermaid
erDiagram
    Application |o--o{ Application : "Est apparenté à"
    Application }o--|| Tag : "Est annoté par"
    Application }o--|| Purpose : "A pour finalité"
    Application }o--|| Compliance : "Est en suivi d’application de"
    Application }o--|| Actor : "A pour partie prenante"
    Application ||--|| Lifecycle : "A pour moment de vie"

    Application {
         uuid id
         string label               
         string shortName
         string description
    }
    
    Lifecycle {
         enum status
    }
 
    Tag {
         string text
    }
     
    Purpose {
         string text
    }

    Compliance {
         string name
         enum status
         datetime validityStart
         datetime validityEnd
         string scoreValue
         string scoreUnit
         string notes                
    }

    Actor {
         enum role
         string email               
    }

    Correction {
         string userId
         string label               
    }
```

### Objet application
L'objet **Application** sert à représenter les informations relatives à une applications |

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Applications | id | Identifiant unique | Identifiant unique de l'application généré par le référentiel des applications |
| Applications | label | Nom | Nom de l'application - C'est le champ utilisé pour la recherche |
| Applications | shortName | Nom abrégé | Nom abrégé de l'application |
| Applications | description | Description | Description de l'application |
| Applications | parentId | Relation | Relation vers une application |
| Applications | tags | Tags | Liste de tags |
| Applications | purposes | Finalités | Liste des finalités métier de l’application |

### Objet applications/lifecycle
L'objet **Lifecycle** sert à représenter les informations relatives aux différents moments de vie (cycle de vie) d'une applications |

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Applications/lifecycle | status | Statut de vie | Statut indiquant si l'application est :<br>- en construction ;<br>- en production ;<br>- en décommissionnent ;<br>- ou décommissionné |

### Objet applications/compliances
L'objet **Compliance** sert à représenter les informations relatives aux conformités d'une applications

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Applications/compliances | type | Typologie de la conformité | Description |
| Applications/compliances | name | Nom de la conformité | Description |
| Applications/compliances | status | Statut de la conformité | Statut de la conformité :<br>- conforme ;<br>- partiellement conforme ;<br>- non conforme ;<br>- ou non concerné |
| Applications/compliances | validityStart | Début de validité | Date de début de validité pour la conformité |
| Applications/compliances | validityEnd | Fin de validité |  Date de fin de validité pour la conformité |
| Applications/compliances | scoreValue | Score de conformité | Score d'évaluation de la conformité |
| Applications/compliances | scoreUnit | Unité du score de conformité | Unité du score d'évaluation de la conformité |
| Applications/compliances | notes | Notes publique | Notes publique relatives à la conformités |

##### Objet applications/actors
L'objet **Actor** sert à représenter les informations relative un acteur pour une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Applications/actors | role | Rôle de l’acteur | Rôle jouer par l'acteur dans le cadre de l'application (Responsable métier, référent technique, référent d’hébergement, responsable SSI ...) |
| Applications/actors | email | Mail de l'acteur | Mail professionnel de contact |

---