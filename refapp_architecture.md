# Architecture du référentiel des applications

## Modèle de données

```mermaid
erDiagram
    Applications }o --o| Applications : "Est apparenté à"
    Applications }o --o{ Tags : "Fait partie de"
    Applications }o --o| Purpose : "A pour finalité"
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
         string label               
    }
     
    Purpose {
         string label               
    }

    Conformity {
         uuid id
         string label               
    }

    Acteur {
         string label               
    }

    Correction {
         uuid id
         string userId
         string label               
    }
```

### Objet application

| Objet | Id | Nom | Description |
|--|--|--|--|
| Applications | application | Objet Application | Objet représentant les informations relatives à une applications |
| Applications | id | Identifiant unique | Identifiant unique de l'application généré par le référentiel des applications |
| Applications | label | Nom | Nom de l'application - C'est le champ utilisé pour la recherche |
| Applications | shortName | Nom abrégé | Nom abrégé de l'application |
| Applications | description | Description | Description de l'application |
| Applications | parentId | Relation | Relation vers une application |
| Applications | tags | Tags | Liste de tags |
| Applications | purposes | Finalités | Liste des finalités métier de l’application |

### Objet applications/lifecycle

| Objet | Id | Nom | Description |
|--|--|--|--|
| Applications/lifecycle | lifecycle | Objet Lifecycle | Objet représentant les informations relatives aux Cycle de vie d'une applications |
| Applications/lifecycle | status | Statut de vie | Statut indiquant si l'application est : en construction ; en production ; en décommissionnent ; ou décommissionné |

### Objet applications/lifecycle

| Objet | Id | Nom | Description |
|--|--|--|--|
| Applications/compliances | compliance | Objet Conformité | Objet représentant les informations relatives aux conformités d'une applications |
| Applications/compliances | type | Typologie de la conformité | Description |
| Applications/compliances | name | Nom de la conformité | Description |
| Applications/compliances | status | Statut de la conformité | Statut de la conformité : conforme ; partiellement conforme ; non conforme ; ou non concerné |
| Applications/compliances | validityStart | Début de validité | Date de début de validité pour la conformité |
| Applications/compliances | validityEnd | Fin de validité |  Date de fin de validité pour la conformité |
| Applications/compliances | scoreValue | Score de conformité | Score d'évaluation de la conformité |
| Applications/compliances | scoreUnit | Unité du score de conformité | Unité du score d'évaluation de la conformité |
| Applications/compliances | notes | Notes publique | Notes publique relatives à la conformités |

##### Objet applications/actors
l'objet _actor_ représente les informations relative un acteur pour une applications.

| Objet | Id | Nom | Description |
|--|--|--|--|
| Applications/actors | role | Rôle de l’acteur | Rôle jouer par l'acteur dans le cadre de l'application (Responsable métier, référent technique, référent d’hébergement, responsable SSI ...) |
| Applications/actors | email | Mail de l'acteur | Mail professionnel de contact |

---