# Modèle de données

![erd-diagram](https://github.com/user-attachments/assets/47e79215-4eb0-4ebb-bdff-74dc0c4332ae)

Avant prise en compte de la gestion des conformités [#707](https://github.com/dnum-mi/referentiel-applications/issues/707)

### Tables

#### `applications`

- **description** : **Liste des applications ou services socles d'une entreprise ou une administration**

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ | Identifiant technique |  
| label | text | ✅ |  nom de l'application |  
| shortName | text |  | nom court de l'application / sigle |  
| logo | text |  |  |  
| description | text | ✅ | description de l'application sous la forme d'un texte libre et enrichi |  
| purposes | text |  | liste des objectifs d'une application  |  
| tags | text |  |  *tag* d'informations qui peut être partagée avec d'autres applications (ex: IA, API,...)|
| metadataId | text | ✅ |  |  
| ownerId | text | ✅ | Identifiant technique sso de l'utilisateur de l'application |  
| targetPopulations | text |  | agents ou citoyens utilisateurs de l'application |  
| priorityRestart | priorityRestart * |  | priorité de redémarrage allant de R0 à R5 |  
| *CONSTRAINT* | *applications_pkey* * |  |  |  
| *CONSTRAINT* | *applications_metadataId_fkey* * |  |  | 
| *CONSTRAINT* | *applications_ownerId_fkey* * |  |  |  

- **écran associé** :

![image](https://github.com/user-attachments/assets/7d365157-5d6e-4a0a-8e51-3ac44ec74388)



#### `Organization`

- **description** : **liste des organisations pour des applications gérées dans l'entreprise ou l'administration**
- :information_source: en l'état la gestion des organisations se base sur le référentiel de la [DILA](https://www.data.gouv.fr/fr/dataservices/api-annuaire-de-ladministration-et-des-services-publics/) 

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  |  
| label | text | ✅ | nom de l'organisation (jusqu'au bureau) |  
| url | text |  |  |  
| sigle | text |  |*non présent dans le référentiel de la dila*  |  
| parentId | text |  |  |  
| CONSTRAINT | Organization_parentId_fkey * |  |  |  

#### `actors`

- **description** : **un acteur est une partie prenante dans la construction et le maintien opérationnel du produit numérique (application ou service socle)**

| Colonne | Type | Not Null | Description |
|---------|------|-----------|----|
| id | text (UUID) | ✅ |  |  
| role | text |  |  |  |
| organizationId | text |  |  identifiant technique de l'organisation|  
| applicationId | text |  | identifiant technique de l'application |  
| email | text |  | courriel personnel ou boite fonctionnelle |  
| firstname | text |  |  prénom de l'acteur|  
| lastname | text |  |  nom de l'acteur|  
| actorTypeId | text |  | type d'acteur |  
| *CONSTRAINT* | *actors_pkey * |  |  |  
| *CONSTRAINT* | *actors_actorTypeId_fkey * |  |  |  
| *CONSTRAINT* | *actors_applicationId_fkey * |  |  |  
| *CONSTRAINT* | *actors_organizationId_fkey * |  |  |  

- **écran associé** :

![image](https://github.com/user-attachments/assets/cce8e858-aa5d-43ec-8891-d8940720c178)


#### `actorTypes`

- **description** : **les types d'acteurs référencés à ce jour**

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  |  
| code¹ | text |  |  code du type d'acteur |  
| label¹ | text | ✅ |  libellé du type d'acteur |  
| description¹ | text |  |  précision sur le libellé si nécécssaire |  

[1] : **Précision pour le libellé du type d'acteur**

| code | label | description|
|:---|:---:|:---:|
| MOA| Maîtrise d’Ouvrage| |
| MOE| Maîtrise d’Œuvre| |
| RSSI| Responsable de la Sécurité des Systèmes d’Information| |
| AA| Architecte Applicatif| |
| AT| Architecte Technique| |
| TMA| Tierce Maintenance Applicative| |
| REP| Responsable d'exploitation opérationel| |
| RTO| Responsable de traitement opérationnel| |
| RSIMM| Responsable des SI Métier et de la Modernisation| |
| CPD| Correspondant à la Protection des Données| |
| CSM| Correspondant Stratégique Métier| Organisme Bénéficiaire|
| PO| Product Owner| |
| PM| Product Manager| |
| HEB| Responsable de l'hébergement| |
| OTHER| Autre| Autre type d’acteur|

#### `Hosting`

- **description**: **Lieu d'hébergement d'une applications**

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  |  
| label | text |  | nom  |  
| applicationId | text | ✅ |  identifiant technique de l'application|  
| hostingOptionId | text |  |  identfiant technique du référentiel des sites d'hébergement|  
| *CONSTRAINT* | *Hosting_applicationId_fkey* * |  |  |  
| *CONSTRAINT* | *Hosting_hostingOptionId_fkey* * |  | |  

#### `HostingOption`

- **description**: **référentiel des sites d'hébergement**
- :information_source: **La liste des sites/types d'hébergement est sur [resana](https://resana.numerique.gouv.fr/public/perimetre/consulter/602333?information=31254501)**.

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  | 
| room | text |  | pièces (un sous ensemble d'un bâtiment) | 
| building | text |  |  bâtiment |  
| site | text | ✅ |  lieu physique |
| platform | text | ✅ | type de plateforme | 
| provider | text | ✅ | fournisseurs d'hébergement| 


#### `anomalyNotification`

- **description**: **informer d'une information erronée ou une précision à apporter sur une application ou service socle**

| Colonne | Type | Not Null | Description |
|:--------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  |  
| applicationId | text | ✅ | identifiant technique de l'application |  
| notifierId | text | ✅ | identifiant technique SSO de l'utilisateur d'une application |  
| description | text | ✅ |  |  
| status | AnomalyNotificationStatus * |  |  |  
| createdAt | timestamp(3) * |  | Date de création de la notification. |  
| updatedAt | timestamp(3) * |  |  Date de mise à jour de la notification.|  
| *CONSTRAINT* | *anomalyNotification_applicationId_fkey* * |  |  |  
| *CONSTRAINT* | *anomalyNotification_notifierId_fkey* * |  |  |  

#### `anomalyNotificationHistory`

- **description** :

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  |  
| issueNotificationId | text | ✅ |  |  
| action | text | ✅ |  |  
| status | AnomalyNotificationStatus * | ✅ |  |  
| date | timestamp(3) * |  |  |  
| *CONSTRAINT* | *anomalyNotificationHistory_issueNotificationId_fkey* * |  | |  

#### `compliances`

- **description** : **les conformités d'une application regroupant les informations de DIMA, PDMA, RGAA, DSFR, RGPD, Homologation**  
- :warning: **La table est en cours de reconstruction (cf. [issue #707](https://github.com/dnum-mi/referentiel-applications/issues/707)**)

#### `events`

- **description** :

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----|
| id | text (UUID) | ✅ |  |  
| start | date |  |  |  
| end | date |  |  |  
| type | EventType * | ✅ | <br> **Valeurs autorisées** <br> - En construction <br> - En production <br> - En décommissionnement <br> - Decommissionnée <br> - Evènements |  
| description | character * |  |  |  
| metadataId | text | ✅ |  |  
| applicationId | text | ✅ |  |  
| *CONSTRAINT* | *events_pkey* * |  |  |  
| *CONSTRAINT* | *events_applicationId_fkey* * |  |  |  
| *CONSTRAINT* | *events_metadataId_fkey* * |  |  |  

#### `labels`

- **description** : **recense l'ensemble des autres libellés alternatifs d'une application ou d'un service socle**

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  |  
| source | text | ✅ | indique la source de l'information |  
| value | text |  | code |  
| shortname | text |  | valeur |  
| metadataId | text | ✅ |  |  
| applicationId | text | ✅ | identifiant technique de l'application |  
| *CONSTRAINT* | *labels_pkey* * |  |  |  
| *CONSTRAINT* | *labels_applicationId_fkey* * |  |  |  
| *CONSTRAINT* | *labels_metadataId_fkey* * |  |  |  

####  `metadata`

- **description** :

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----:|
| id | text (UUID) | ✅ |  |  
| createdAt | timestamp(3) * |  |  |  
| updatedAt | timestamp(3) * |  |  |  
| createdById | text | ✅ |  |  
| updatedById | text | ✅ |  |  
| dataOwnerId | text |  |  |  
| *CONSTRAINT* | *metadata_pkey* * |  |  |  
| *CONSTRAINT* | *metadata_createdById_fkey* * |  |  |  
| *CONSTRAINT* | *metadata_dataOwnerId_fkey* * |  |  |  
| *CONSTRAINT* | *metadata_updatedById_fkey* * |  |  |  

#### `users`

- **description** : **gestion des utilisateurs du produit numérique [referentiel-applications](https://github.com/dnum-mi/referentiel-applications) ainsi que des permissions associées ('read','write','admin','')**. Une permission de type *null* ou *blank* ne donne aucun droit à un utilisateur

| Colonne | Type | Not Null | Description |
|:---------|:------:|:-----------:|:----|
| keycloakId | text | ✅ |  |  
| email | text | ✅ |  |  
| organizationId | text |  |  |  
| permissions | text | ✅ | **Valeurs autoriséees** <br> - read <br> - write <br> - admin <br> - blank |
| *CONSTRAINT* | *users_pkey* * |  |  |  
| *CONSTRAINT* | *users_organizationId_fkey* * |  |  |  


#### `ExternalRessource`

- **description** : **identifie les liens externes associées à une application ou service socle (ex: document, service)**

Colonne | Type | Not Null | Description
|:--|:------:|:-----------:|:----|
| id | text (UUID) | ✅ |  |
| link | text | ✅ |  lien url des documents externes|
| description | text |  |  |
| type | ExternalRessourceType * | ✅ | **Valeurs autorisées** <br> - Documentation <br> - Service <br> - Supervision <br> - Mesure d'audience  |
| applicationId | text | ✅ | identifiant technique de l'application |

- **écran associé** : 

![image](https://github.com/user-attachments/assets/a38bd6ea-672e-4802-9a90-6df4a0b07e60)


:warning: **La définition des objets est en reconstruction**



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

