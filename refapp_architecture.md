# Architecture du référentiel des applications

## Modèle de données

```mermaid
erDiagram
    Application |o--o{ Application : "Est apparenté à"
    Application }o--|| Tag : "Est annoté par"
    Application }o--|| Purpose : "A pour finalité"
    Application }o--|| Compliance : "Est en suivi de"
    Application }o--|| Actor : "A pour partie prenante"
    Application ||--|| Lifecycle : "A pour moment de vie"
    Application }o--|| Anomaly-notification : "A des signalements sur les données"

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

    Actor {
         enum role
         string email               
    }

    Compliance {
         enum type
         string name
         enum status
         datetime validityStart
         datetime validityEnd
         string scoreValue
         string scoreUnit
         string notes                
    }

    Anomaly-notification {
         email notifier 
         string description
         enum status
         dateTime createdAt
         dateTime updatedAt
    }
```


### Objet application
L'objet **Application** sert à représenter les informations relatives à une application.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application | id | Identifiant unique | Identifiant unique de l'application généré par le référentiel des applications. |
| Application | label | Nom complet | Nom complet de l'application - C'est le champ utilisé pour la recherche. |
| Application | shortName | Nom abrégé | Nom abrégé de l'application. |
| Application | description | Description | Description publique de l'application et de son contexte. |
| Application | parentId | Relation | Relation vers une application. |
| Application | tags | Tags | Liste d'annotations par tags courts. | 
| Application | purposes | Finalités | Liste des finalités du métier pour l’application, en quelques mots. |


### Objet application/lifecycle
L'objet **Lifecycle** sert à représenter les informations relatives aux différents moments de vie (cycle de vie) d'une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application/lifecycle | status | Statut de vie | Statut indiquant si l'application est : <br>- en construction ; <br>- en production ; <br>- en décommissionnent ; <br>- ou décommissionné. |


### Objet application/compliance
L'objet **Compliance** sert à représenter les informations relatives aux conformités d'une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application/compliance | type | Typologie de la conformité | Typologie de la conformité si elle est de type : <br>- règlementaire ; <br>- norme & standard  ; <br>- politique numérique ; <br>- contractuelle ; <br>- sécurité ; <br>- données personnelles. |
| Application/compliance | name | Nom de la conformité | Nom court de la conformité, par exemples : RGPD, RGAA, CRPA, Homologation SSI ... |
| Application/compliance | status | Statut de la conformité | Statut de la conformité : <br>- conforme ; <br>- partiellement conforme ; <br>- non conforme ; <br>- ou non concerné. |
| Application/compliance | validityStart | Début de validité | Date de début de validité pour la conformité. |
| Application/compliance | validityEnd | Fin de validité |  Date de fin de validité pour la conformité. |
| Application/compliance | scoreValue | Score de conformité | Score d'évaluation de la conformité. |
| Application/compliance | scoreUnit | Unité du score de conformité | Unité du score d'évaluation de la conformité. |
| Application/compliance | notes | Notes publique | Notes publique relatives à la conformités. |


### Objet application/actor
L'objet **Actor** sert à représenter les informations relative un acteur pour une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application/actor | role | Rôle de l’acteur | Rôle jouer par l'acteur dans le cadre de l'application, par exemples : Responsable métier, référent technique, référent d’hébergement, responsable SSI ... |
| Application/actor | email | Mail de l'acteur | Mail professionnel de contact. |


### Objet anomaly-notification
L'objet **Anomaly-notification** sert à représenter les informations relative à un signalement d'anomalie sur les données de l'application.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Anomaly-notification | notifier | Mail du notifiant | Mail professionnel de contact de la personne notifiant l’anomalie. |
| Anomaly-notification | description | Description de l'anomalie | Description de l'anomalie pour cette notification. |
| Anomaly-notification | status | Statut de traitement | Statut de traitement : <br> - À suivre ; <br> - Suivi ; <br> - Traité. |
| Anomaly-notification | createdAt | Date de notification | Date de création de la notification. |
| Anomaly-notification | updatedAt | Dernière mise à jour | Date de dernière mise à jour de la notification. |

---