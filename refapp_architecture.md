# Architecture du référentiel des applications


## [Modèle C4](https://c4model.com/) : Vue *Context* et *container*

### Context
```mermaid

C4Context
  title Cartographie du système d'informations
  
  Enterprise_Boundary(b0,"Cartographie SI"){
 
     Person(astreinte, "cadre d astreinte", "consulter la fiche du produit <br> et ses interfaces")
     Person(mpssi,"ssi","maintient les informations <br> d'homologation")
     Person(brm,"brm","référence une nouvelle application")
  
     System(b1,"Référentiel des applications","Cartographie <br> du système d'information")
     System_Boundary(b2,"Systèmes Externes"){
      System_Ext(tableur, "tableur collaboratif","grist")
      System_Ext(supervision, "snapvisu","console de supervision")
      System_Ext(console_dso,"console dso","console <br> cloud pi native")
      System_Ext(itop,"itop","gestion des incidents")
      System_Ext(iap,"SSO (passage2 IAP)", "référencement des applications dans passage2")
     }

     Rel(brm,b1,"création")
     Rel(mpssi,b1,"met à jour <br> date,durée,dima,pdma")
     Rel(astreinte,b1,"consulter")
     Rel(tableur,b1,"collecter les <br> données du référentiel")
     Rel(b1,iap,"uses")
 
     BiRel(b1,console_dso,"automatisation du référencement <br> des applications hébergées <br> sur cloud pi native")
     BiRel(b1,supervision,"uses")
     BiRel(b1,itop,"uses")
     
     UpdateElementStyle(brm, $fontColor="red", $lineColor="red", $borderColor="red")
     UpdateRelStyle(brm, b1, $textColor="red", $lineColor="red", $offsetX="5")
     UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")
     
}
  
```

### Container
```mermaid

C4Context
  title Cartographie du système d'informations

  Enterprise_Boundary(coolCover, "Cartographie SI"){
  Person(astreinte, "cadre d astreinte", "consulter la fiche du produit et ses interfaces")
  Person(mpssi,"ssi","maintient les informations d'homologation")
  Person(brm,"brm","référence une nouvelle application")
  
  System_Boundary(b1, "Reférentiel des applications"){
    Container(spa, "UI", "Vue.js", "SPA")
    Container(apim, "API Gateway", "Krakend", "<br> Contrôle d'accès <br> aux ressources API")
    Container(api, "Backend API", "Nest.js", "backend applicatif")
    ContainerDb(db, "Database", "PostgreSQL", "le point <br> de vérité")
  }
 
  System_Boundary(b2,"Systèmes Externes"){
    System_Ext(supervision, "snapvisu","console de supervision")
    System_Ext(console_dso,"console dso","console <br> cloud pi native")
  }
  Rel(astreinte, supervision, "consulter", "<br> GET https")
  Rel(supervision,spa, "consulter par id_application", "<br> GET https")
  Rel(brm,spa,"https") 
  Rel(mpssi,spa,"","<br> GET, PATCH, <br> https/json")
  Rel(spa, apim, "", "<br> POST, GET, PATCH, <br> https/json")
  Rel(apim, api, "", "<br> POST, GET, PATCH, <br> https/json")
  Rel(api,console_dso,"")
  Rel(api, db, "Read/ <br> Write")
  
 UpdateElementStyle(brm, $fontColor="red", $lineColor="red", $borderColor="red")
 UpdateRelStyle(brm, spa, $textColor="red", $lineColor="red", $offsetX="5")
 UpdateLayoutConfig($c4ShapeInRow="3", $c4BoundaryInRow="2")

}
```



## Vue déploiement (draft) 
```mermaid

graph LR;
 client([client RefApp])-. Ingress-managed <br> load balancer / .->ingress[Ingress-Front];
 applications([Applications])-. Ingress-managed <br> load balancer /apim/v2 .->ingress-api[Ingress-Back];
 ingress-->|/|vuejs[vuejs];
 ingress-api-->|/apim/v2 by token JWT|serviceapim[Krakend];
 ingress-api-->|/api|nestjs[nestjs];
 
 subgraph cluster mutualise NP
 subgraph namespace
  ingress;
  ingress-api;
  vuejs;
  nestjs;
  cnpg-postgresql;
  
  serviceapim-->|/api|nestjs
  serviceapim-.->pod1[Pod];
  serviceapim-.->pod2[Pod];
  
  vuejs-.->pod7[Pod];
  nestjs-.->pod3[Pod];
  nestjs-.->pod4[Pod];
  nestjs-->cnpg-postgresql;
  vuejs -->ingress-api;
  cnpg-postgresql-.->pod5[pod];
 end
 end

 
 classDef plain fill:#ddd,stroke:#fff,stroke-width:4px,color:#000;
 classDef k8s fill:#326ce5,stroke:#fff,stroke-width:4px,color:#fff;
 classDef pods fill:#9FC5E8,stroke:#fff,stroke-width:2px,color:#fff;
 classDef cluster fill:#fff,stroke:#bbb,stroke-width:2px,color:#326ce5;
 classDef namespace fill:#fff,stroke:#bbb,stroke-width:4px,color:#cc0000;
 class ingress,ingress-api,serviceapim,nestjs,vuejs,cnpg-postgresql k8s;
 class pod1,pod2,pod3,pod4,pod5,pod7 pods;
 class client,applications plain;
 class cluster cluster;


```

## Modèle de données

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
L'objet **Compliance** sert à représenter les informations relatives aux conformités d'une applications.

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

---