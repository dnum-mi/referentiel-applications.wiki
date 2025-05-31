# Modèle de données

![erd-diagram](https://github.com/user-attachments/assets/47e79215-4eb0-4ebb-bdff-74dc0c4332ae)

Avant prise en compte de la gestion des conformités [#707](https://github.com/dnum-mi/referentiel-applications/issues/707)

### Tables

#### `ExternalRessource`

Colonne | Type | Not Null | Description
|:--|:------:|:-----------:|:----:|
| id | text | ✅ |  |
| link | text | ✅ |  |
| description | text |  |  |
| type | ExternalRessourceType * | ✅ |  |
| applicationId | text | ✅ |  |

#### Table `Hosting`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| label | text |  |  |  |
| applicationId | text | ✅ |  |  |
| hostingOptionId | text |  |  |  |
| CONSTRAINT | Hosting_applicationId_fkey * |  | ✅ |  |
| CONSTRAINT | Hosting_hostingOptionId_fkey * |  | ✅ |  |

#### Table `HostingOption`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| room | text |  |  |  |
| building | text |  |  |  |
| site | text | ✅ |  |  |
| platform | text | ✅ |  |  |
| provider | text | ✅ |  |  |

#### Table `Organization`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| label | text | ✅ |  |  |
| url | text |  |  |  |
| sigle | text |  |  |  |
| parentId | text |  |  |  |
| CONSTRAINT | Organization_parentId_fkey * |  | ✅ |  |

#### Table `actorTypes`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| code | text |  |  |  |
| label | text | ✅ |  |  |
| description | text |  |  |  |

#### Table `actors`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| role | text |  |  |  |
| organizationId | text |  |  |  |
| applicationId | text |  |  |  |
| email | text |  |  |  |
| firstname | text |  |  |  |
| lastname | text |  |  |  |
| actorTypeId | text |  |  |  |
| CONSTRAINT | actors_pkey * |  |  |  |
| CONSTRAINT | actors_actorTypeId_fkey * |  |  |  |
| CONSTRAINT | actors_applicationId_fkey * |  |  |  |
| CONSTRAINT | actors_organizationId_fkey * |  |  |  |

#### `anomalyNotification`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| applicationId | text | ✅ |  |  |
| notifierId | text | ✅ |  |  |
| description | text | ✅ |  |  |
| status | AnomalyNotificationStatus * | ✅ |  |  |
| createdAt | timestamp(3) * |  |  |  |
| updatedAt | timestamp(3) * |  |  |  |
| CONSTRAINT | anomalyNotification_applicationId_fkey * |  | ✅ |  |
| CONSTRAINT | anomalyNotification_notifierId_fkey * |  | ✅ |  |

#### `anomalyNotificationHistory`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| issueNotificationId | text | ✅ |  |  |
| action | text | ✅ |  |  |
| status | AnomalyNotificationStatus * | ✅ |  |  |
| date | timestamp(3) * |  |  |  |
| CONSTRAINT | anomalyNotificationHistory_issueNotificationId_fkey * |  | ✅ |  |

#### `applications`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| label | text | ✅ |  |  |
| shortName | text |  |  |  |
| logo | text |  |  |  |
| description | text | ✅ |  |  |
| purposes | text |  |  |  |
| tags | text |  |  |  |
| metadataId | text | ✅ |  |  |
| ownerId | text | ✅ |  |  |
| targetPopulations | text |  |  |  |
| priorityRestart | priorityRestart * |  |  |  |
| CONSTRAINT | applications_pkey * |  |  |  |
| CONSTRAINT | applications_metadataId_fkey * |  |  |  |
| CONSTRAINT | applications_ownerId_fkey * |  |  |  |

#### `compliances`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| type | ComplianceType * | ✅ |  |  |
| name | text | ✅ |  |  |
| status | ComplianceStatus * | ✅ |  |  |
| validityStart | timestamp(3) * |  |  |  |
| validityEnd | timestamp(3) * |  |  |  |
| scoreValue | text |  |  |  |
| scoreUnit | text |  |  |  |
| notes | text |  |  |  |
| metadataId | text |  |  |  |
| applicationId | text |  |  |  |
| CONSTRAINT | compliances_pkey * |  |  |  |
| CONSTRAINT | compliances_applicationId_fkey * |  |  |  |
| CONSTRAINT | compliances_metadataId_fkey * |  |  |  |

#### `events`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| start | date |  |  |  |
| end | date |  |  |  |
| type | EventType * | ✅ |  |  |
| description | character * |  |  |  |
| metadataId | text | ✅ |  |  |
| applicationId | text | ✅ |  |  |
| CONSTRAINT | events_pkey * |  |  |  |
| CONSTRAINT | events_applicationId_fkey * |  |  |  |
| CONSTRAINT | events_metadataId_fkey * |  |  |  |

#### `labels`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| source | text | ✅ |  |  |
| value | text |  |  |  |
| shortname | text |  |  |  |
| metadataId | text | ✅ |  |  |
| applicationId | text | ✅ |  |  |
| CONSTRAINT | labels_pkey * |  |  |  |
| CONSTRAINT | labels_applicationId_fkey * |  |  |  |
| CONSTRAINT | labels_metadataId_fkey * |  |  |  |

###  `metadata`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| id | text | ✅ |  |  |
| createdAt | timestamp(3) * |  |  |  |
| updatedAt | timestamp(3) * |  |  |  |
| createdById | text | ✅ |  |  |
| updatedById | text | ✅ |  |  |
| dataOwnerId | text |  |  |  |
| CONSTRAINT | metadata_pkey * |  |  |  |
| CONSTRAINT | metadata_createdById_fkey * |  |  |  |
| CONSTRAINT | metadata_dataOwnerId_fkey * |  |  |  |
| CONSTRAINT | metadata_updatedById_fkey * |  |  |  |

### `users`

| Colonne | Type | Not Null | PK | FK |
|---------|------|-----------|----|----|
| keycloakId | text | ✅ |  |  |
| email | text | ✅ |  |  |
| organizationId | text |  |  |  |
| permissions | text | ✅ |  |  |
| CONSTRAINT | users_pkey * |  |  |  |
| CONSTRAINT | users_organizationId_fkey * |  |  |  |


### Objets


#### Objet application
L'objet **Application** sert à représenter les informations relatives à une application.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application | id | Identifiant unique | Identifiant unique de l'application généré par le référentiel des applications. |
| Application | label | Nom complet | Nom complet de l'application - C'est le champ utilisé pour la recherche. |
| Application | shortName | Nom abrégé | Nom abrégé de l'application. |
| Application | description | Description | Description publique de l'application et de son contexte. |
| Application | tags | Tags | Liste d'annotations par tags courts. | 
| Application | purposes | Finalités | Liste des finalités du métier pour l’application, en quelques mots. |


#### Objet application/lifecycle
L'objet **Lifecycle** sert à représenter les informations relatives aux différents moments de vie (cycle de vie) d'une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application/lifecycle | status | Statut de vie | Statut indiquant si l'application est : <br>- en construction ; <br>- en production ; <br>- en décommissionnent ; <br>- ou décommissionné. |


#### Objet application/compliance
L'objet **Compliance** permet de représenter les informations relatives aux conformités d'une applications.

La re-spécification est en cours dans l'issue [707](https://github.com/dnum-mi/referentiel-applications/issues/707)


#### Objet application/actor
L'objet **Actors** sert à représenter les informations relative un acteur pour une applications.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Application/actors | Type d'acteur | Rôle de l’acteur | Rôle jouer par l'acteur dans le cadre de l'application, par exemples : Responsable métier, référent technique, référent d’hébergement, responsable SSI ... |
| Application/actors | email | Mail de l'acteur | Mail professionnel de contact. |
| Application/actors | Organisation | Organisation de rattachement de l'acteur| [Réferentiel DILA](https://www.data.gouv.fr/fr/dataservices/api-annuaire-de-ladministration-et-des-services-publics/) |


#### Objet anomaly-notification
L'objet **Anomaly-notification** sert à représenter les informations relative à un signalement d'anomalie sur les données de l'application.

| Objet | Id | Nom | Description |
|:--|:--:|:--:|:--|
| Anomaly-notification | notifier | Mail du notifiant | Mail professionnel de contact de la personne notifiant l’anomalie. |
| Anomaly-notification | description | Description de l'anomalie | Description de l'anomalie pour cette notification. |
| Anomaly-notification | status | Statut de traitement | Statut de traitement : <br> - À suivre ; <br> - Suivi ; <br> - Traité. |
| Anomaly-notification | createdAt | Date de notification | Date de création de la notification. |
| Anomaly-notification | updatedAt | Dernière mise à jour | Date de dernière mise à jour de la notification. |

