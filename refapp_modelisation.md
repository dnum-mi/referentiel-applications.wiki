# Modèle de données

![erd-diagram](https://github.com/user-attachments/assets/47e79215-4eb0-4ebb-bdff-74dc0c4332ae)

Avant prise en compte de la gestion des conformités [#707](https://github.com/dnum-mi/referentiel-applications/issues/707)



### Objet application
L'objet **Application** sert à représenter les informations relatives à une application.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application | id | Identifiant unique | Identifiant unique de l'application généré par le référentiel des applications. |
| Application | label | Nom complet | Nom complet de l'application - C'est le champ utilisé pour la recherche. |
| Application | shortName | Nom abrégé | Nom abrégé de l'application. |
| Application | description | Description | Description publique de l'application et de son contexte. |
| Application | tags | Tags | Liste d'annotations par tags courts. | 
| Application | purposes | Finalités | Liste des finalités du métier pour l’application, en quelques mots. |


### Objet application/lifecycle
L'objet **Lifecycle** sert à représenter les informations relatives aux différents moments de vie (cycle de vie) d'une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application/lifecycle | status | Statut de vie | Statut indiquant si l'application est : <br>- en construction ; <br>- en production ; <br>- en décommissionnent ; <br>- ou décommissionné. |


### Objet application/compliance
L'objet **Compliance** permet de représenter les informations relatives aux conformités d'une applications.

La re-spécification est en cours dans l'issue [707](https://github.com/dnum-mi/referentiel-applications/issues/707)


### Objet application/actor
L'objet **Actors** sert à représenter les informations relative un acteur pour une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application/actors | Type d'acteur | Rôle de l’acteur | Rôle jouer par l'acteur dans le cadre de l'application, par exemples : Responsable métier, référent technique, référent d’hébergement, responsable SSI ... |
| Application/actors | email | Mail de l'acteur | Mail professionnel de contact. |
| Application/actors | Organisation | Organisation de rattachement de l'acteur| [Réferentiel DILA](https://www.data.gouv.fr/fr/dataservices/api-annuaire-de-ladministration-et-des-services-publics/) |


### Objet anomaly-notification
L'objet **Anomaly-notification** sert à représenter les informations relative à un signalement d'anomalie sur les données de l'application.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Anomaly-notification | notifier | Mail du notifiant | Mail professionnel de contact de la personne notifiant l’anomalie. |
| Anomaly-notification | description | Description de l'anomalie | Description de l'anomalie pour cette notification. |
| Anomaly-notification | status | Statut de traitement | Statut de traitement : <br> - À suivre ; <br> - Suivi ; <br> - Traité. |
| Anomaly-notification | createdAt | Date de notification | Date de création de la notification. |
| Anomaly-notification | updatedAt | Dernière mise à jour | Date de dernière mise à jour de la notification. |

### Objet `ExternalRessource`

|Objet| Colonne | Type | Not Null | Description
|:--|:---------:|:------:|:-----------:|:----:|
|ExternalRessource| id | text | ✅ |  |
|ExternalRessource| link | text | ✅ |  |
|ExternalRessource| description | text |  |  |
|ExternalRessource| type | ExternalRessourceType * | ✅ |  |
|ExternalRessource| applicationId | text | ✅ |  |
