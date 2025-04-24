# Guide opérationnel du référentiel des applications

## Sauvegarde et restauration de l'application

L'utilisation de l'opérateur [CNPG](https://cloudnative-pg.io/) ainsi que le chart [Helm](https://artifacthub.io/packages/helm/cloudnative-pg/cluster) correspondant facilitent grandement les opérations de sauvegarde/restauration de la base de données.

CNPG utilise l'utilitaire [pgbarman](https://pgbarman.org/) pour ces opérations. Dans notre cas les backups se font sur un S3 mis à disposition par le MI avec un bucket pour les environnements hors production et un bucket pour les environnements de production.

### Sauvegarde

Par défaut, l'opérateur met en place un backup complet toutes les 24h, via le déploiement d'un objet de type ScheduledBackup:
```yaml
apiVersion: postgresql.cnpg.io/v1
kind: ScheduledBackup
metadata:
  labels:
    app.kubernetes.io/managed-by: Helm
    app.kubernetes.io/name: cluster
    app.kubernetes.io/part-of: cloudnative-pg
    helm.sh/chart: cluster-0.2.0
  name: daily-backup
spec:
  backupOwnerReference: self
  cluster:
    name: my-cluster
  immediate: true
  method: barmanObjectStore
  schedule: 0 0 0 * * *
```

En plus de ce backup complet, l'opérateur archive les WAL (Write Ahead Log) de postgresql toutes les 5min.

*Note: il est possible de créer un objet de type Backup à la main pour sauvegarder la base avec une opération de maintenance*

La hiérarchie des objets créés dans le bucket S3 est la suivante:
```txt
S3://dev-r2/db/cnpg-back/{wals,base}

dev-r2: bucket S3
db/: chemin sur le bucket où sont stockés les différents clusters
cnpg-back: nom du cluster cnpg
wals / base: dossier contenant la sauvegarde des WALS ou de la base entière
```

La configuration de ces backups s'effectue de la manière suivante (fichier values.yaml correspondant à l'environnement):
```yaml
cluster:
  mode: standalone # Mode par défaut d'un cluster cnpg
  backups:
    enabled: true # Active les backups
    endpointURL: http://api-minio-refapp.app1hp.d436.dev.forge.minint.fr # URL vers le S3
    s3: # Configuration du S3
      bucket: *env # Nom du bucket, ici il prend le nom de l'environnement
      path: "/db" # Chemin général vers les backups des clusters
    secret:
      create: false
      name: backup-s3 # Secret contenant le AK/SK pour se connecter au S3, à créer via SOPS ou Vault
```

### Restauration

Lors de la création d'un cluster postgresql, il faut définir un mode de fonctionnement du cluster:
- standalone: mode par défaut pour créer ou mettre à jour un cluster
- recovery: permet de démarrer le cluster d'après une sauvegarde
- replica: mode permettant de répliquer un cluster d'après la sauvegarde d'un autre cluster (actif - passif), pas encore fonctionnel

Pour utiliser le mode **recovery** afin de restaurer les données d'un ancien backup il faut, soit remplir les données suivantes dans le fichier values.yaml correspondant à l'environnement que l'on veut restaurer, soit modifier directement ces valeurs dans argoCD

```yaml
cluster:
  mode: recovery # Met le cluster en mode recovery
  recovery:
    method: "object_store" # Format du backup à restaurer, dans notre cas object_store
    endpointURL: http://api-minio-refapp.app1hp.d436.dev.forge.minint.fr # URL vers le S3
    clusterName: cnpg-back # Nom du cluster cnpg
    pitrTarget: # Permet de restaurer une version plus ancienne, laisser vide pour restaurer la dernière
      time: "" # Spécifier la date au format RFC3339
    provider: "s3"
    s3:
      bucket: "prod" # Nom du bucket où est stocké le backup
      path: "/db" # Chemin où sont stockés les différents clusters
    secret:
      create: false
      name: backup-s3 # Secret contenant le AK/SK pour se connecter au bucket S3, créé via SOPS ou Vault
```

**Attention, après la restauration, l'opérateur cnpg va chercher à sauvegarder ces données (pour cela il va s'appuyer sur sa configuration de backup). Si l'endroit de la sauvegarde n'est pas vide ou non créé, l'opérateur va refuser de restaurer les données.**

Une fois la restauration terminée, repasser le cluster en mode **standalone**.

## Accès au S3

Il peut être utile d'avoir un accès graphique à un bucket s3. Pour cela le projet [aws-js-explorer](https://github.com/awslabs/aws-js-s3-explorer/tree/v2-alpha) a été déployé.

Pour s'y connecter, aller sur l'url du S3 et la suffixer de `/explorer/index.html`, puis rentrer les informations de connexion (AK/SK) ainsi que le bucket cible (dans notre cas `refapp-prod`)

![image](https://github.com/user-attachments/assets/555aad91-b59d-44a4-808b-6f937734efeb)

Une page s'affiche permettant de naviguer dans le bucket ainsi que télécharger / uploader des fichiers dessus
![image](https://github.com/user-attachments/assets/9300d7fb-caf5-442f-931d-d868ac99caee)

# Exemple de Chronogramme de bascule

## Actions à réaliser pour une bascule du site actif (R1) au site passif (R2).

- Bascule à la demande 

  - **pré-conditions**:
    - **Il est admis que l'infrastructure d'hébergement est active et disponible sur la région de bascule.**
    - **la console DSO doit être accessible depuis les 2 régions**
    - la version des composants applicatifs (*front-end*,*back-end*,*database*) doivent être identiques
        - Au niveau de la base de données cela nécessite une remontée d'informations indiquant que les bases de données sur le site R1 et R2 sont identiques.
    - l'application sur le  site de la région R2 est fonctionnelle (ingress, services et base de données sont opérationnels)
    - l'application instanciée sur les 2 régions est totalement supervisée (*G2R2, G2R1*)
  - **actions**:
    - &#128100; devops
        - &#128100;[APPLI] Depuis la console DSO accès à argoCD sur R1 et R2
        - &#128100;[APPLI] le devops bascule manuellement le mode du cluster (**replica**) de la base de données R1
        - &#128100;[APPLI] le devops bascule manuellement le mode du cluster (**standalone**) de la base de données R2
            - conséquence sur l'application :
                - accès en lecture seule de la base données sur R1
                - l'utilisateur constate sur le bandeau de l'application que l'accès aux données s'effectue en lecture seule
        - &#128100;[APPLI] le devops demande la changement de DNS ([EXPLOITATION]équipe réseau / H24).
    - &#128100; réseau
        - [EXPLOITATION] effectue le changement de DNS (**attention au délai de propagation du DNS**)
