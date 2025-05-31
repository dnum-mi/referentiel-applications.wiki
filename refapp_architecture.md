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



## Vue déploiement
 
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


---