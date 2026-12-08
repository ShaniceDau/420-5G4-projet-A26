+++
title = "Notes de cours"
weight = 2
+++

# Introduction à Kubernetes

## 1. Pourquoi Kubernetes ?

Un conteneur, c'est une application emballée avec tout ce dont elle a besoin pour fonctionner : son code, ses bibliothèques et ses réglages. On peut la lancer sur n'importe quelle machine sans rien configurer à la main.

Docker est l'outil le plus connu pour ça. Il sert à construire des images et à lancer des conteneurs. Avec deux ou trois conteneurs, tout va bien. Avec plusieurs dizaines, voire des centaines, ça devient vite ingérable.

Quand une application est découpée en plusieurs parties, comme un frontend, un backend et une base de données, chacune tourne dans un ou plusieurs conteneurs. Les problèmes arrivent vite : un conteneur plante en pleine nuit, le nombre d'utilisateurs double d'un coup, ou une nouvelle version doit sortir sans couper le service. Gérer tout ça à la main, c'est long et risqué.

C'est exactement le problème que Kubernetes règle.

Kubernetes, qu'on abrège souvent en K8s, est une plateforme open source qui automatise le déploiement, la gestion et la mise à l'échelle des applications conteneurisées. Il répartit les applications sur plusieurs machines, les surveille et s'assure qu'elles restent dans l'état que l'administrateur a demandé.

Attention, Kubernetes ne remplace pas Docker. On utilise Docker pour fabriquer les images, puis Kubernetes pour faire tourner les conteneurs sur plusieurs machines. Les deux vont ensemble.

Kubernetes devient vraiment utile quand on doit :

- faire tourner plusieurs copies d'une même application ;
- remplacer automatiquement celles qui tombent en panne ;
- ajouter ou retirer des copies selon la demande ;
- sortir une nouvelle version sans interrompre le service ;
- faire communiquer les différentes parties d'une application.

On le retrouve donc surtout dans les entreprises qui ont des microservices ou des applications qui ne doivent jamais tomber.

## 2. Les concepts fondamentaux de Kubernetes

Cinq notions reviennent partout dans Kubernetes : le cluster, les noeuds, les Pods, l'état désiré et les fichiers YAML.

### 2.1 Le cluster

Un cluster, c'est un groupe de machines qui travaillent ensemble pour faire tourner des applications. Ces machines peuvent être physiques ou virtuelles.

Dans un cluster Kubernetes, il y a deux rôles : le plan de contrôle, qui prend les décisions, et les noeuds de travail, qui font tourner les applications.

Par exemple, une entreprise peut avoir un plan de contrôle et trois noeuds de travail. Kubernetes répartit les applications sur ces trois noeuds pour bien utiliser leurs ressources.

![Un cluster Kubernetes avec son plan de contrôle et ses noeuds](/420-5G4/images/cluster.svg)

### 2.2 Les noeuds

Un noeud (Node), c'est une machine du cluster. Il a ses propres ressources : processeur, mémoire et stockage.

Les applications tournent sur les noeuds de travail. C'est Kubernetes qui choisit sur quel noeud placer chaque application, selon la place disponible et les règles qu'on lui a données.

### 2.3 Les Pods

Le Pod est la plus petite unité que Kubernetes sait déployer. Il contient un ou plusieurs conteneurs qui partagent le même réseau.

Dans la plupart des cas, un Pod ne contient qu'un seul conteneur. Par exemple, une application Node.js tourne dans un conteneur, et ce conteneur est placé dans un Pod.

Il ne faut pas confondre les deux. Le conteneur fait tourner l'application. Le Pod, lui, est l'enveloppe que Kubernetes utilise pour gérer ce conteneur.

En pratique, on ne crée presque jamais de Pods à la main. On passe par des objets comme les Deployments, qui s'en occupent pour nous.

![Différentes compositions de Pods avec un ou plusieurs conteneurs](/420-5G4/images/podsconteneurs.svg)


### 2.4 L'état désiré

C'est sans doute l'idée la plus importante du cours.

Avec Kubernetes, on ne donne pas une liste d'ordres à exécuter. On décrit le résultat qu'on veut obtenir, et Kubernetes se débrouille pour y arriver. Ensuite, il vérifie en permanence que la réalité correspond toujours à ce qu'on a demandé.

Par exemple, on lui dit : « Je veux toujours trois Pods de mon application. » Si un Pod disparaît, Kubernetes le remarque et en recrée un. On revient à trois sans rien faire.

Ça fonctionne un peu comme un thermostat. On règle 21 °C, et il chauffe ou s'arrête tout seul pour garder cette température. Dans Kubernetes, ce sont les contrôleurs qui jouent ce rôle.

### 2.5 Les fichiers YAML

Pour décrire ce qu'on veut, on écrit des fichiers YAML.

Voici un exemple qui demande trois copies d'une application Nginx :

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mon-application
spec:
  replicas: 3
  selector:
    matchLabels:
      app: mon-application
  template:
    metadata:
      labels:
        app: mon-application
    spec:
      containers:
        - name: nginx
         image: nginx:1.27
         ports:
           - containerPort: 80
```

Quelques repères pour le lire :

- `kind` indique le type d'objet qu'on crée, ici un Deployment ;
- `metadata` contient son nom ;
- `spec` décrit ce qu'on veut ;
- `replicas: 3` demande trois copies de l'application ;
- `image` précise l'image utilisée pour créer les conteneurs.

Pour envoyer ce fichier au cluster :

```bash
kubectl apply -f deployment.yaml
```

Kubernetes reçoit la configuration et crée ce qui manque.

## 3. L'architecture de Kubernetes

Un cluster Kubernetes se divise en deux parties : le Control Plane, qui décide, et les Worker Nodes, qui exécutent.

![Les composants du plan de contrôle et des noeuds de travail](/420-5G4/images/components.svg)


### 3.1 Le Control Plane

Le Control Plane, c'est le cerveau du cluster. Il coordonne tout et surveille l'état des ressources. Il est composé de quatre éléments principaux.

#### API Server (kube-apiserver)

L'API Server est la porte d'entrée du cluster. Tout passe par lui : les commandes des utilisateurs comme les échanges entre les composants.

Quand on tape `kubectl get pods`, par exemple, kubectl envoie une requête à l'API Server, qui renvoie la liste des Pods.

#### etcd

etcd, c'est la mémoire du cluster. Cette base de données clé-valeur garde tout : ce qu'on a demandé, ce qui tourne réellement, la configuration de chaque objet. Si on perd etcd sans sauvegarde, on perd le cluster.

#### Scheduler (kube-scheduler)

Le Scheduler choisit sur quel noeud placer chaque nouveau Pod.

Il regarde la mémoire et le processeur disponibles sur chaque noeud, ainsi que les règles de placement. Si un noeud n'a plus assez de mémoire, il en choisit un autre.

#### Controller Manager (kube-controller-manager)

Le Controller Manager fait tourner les contrôleurs, ceux qui maintiennent l'état désiré.

Ils comparent sans arrêt ce qui tourne avec ce qui a été demandé, et corrigent dès qu'il y a un écart. Le contrôleur d'un ReplicaSet, par exemple, vérifie qu'il y a toujours le bon nombre de Pods.

### 3.2 Les Worker Nodes

Les Worker Nodes, ce sont les machines qui font tourner les applications. On y trouve trois composants.

#### Kubelet

Le Kubelet est un agent installé sur chaque noeud. Il reçoit les consignes du plan de contrôle et vérifie que les conteneurs de ses Pods tournent correctement.

#### Container Runtime

Le Container Runtime lance concrètement les conteneurs. Les plus courants avec Kubernetes sont containerd et CRI-O.

#### Kube-proxy

Kube-proxy gère le réseau des Services. Il met en place les règles qui envoient le trafic vers les bons Pods. Certaines installations le remplacent par d'autres solutions réseau.

## 4. Les objets essentiels de Kubernetes

Dans Kubernetes, tout ce qu'on crée est un objet. Il y en a beaucoup, mais six reviennent tout le temps : Deployment, ReplicaSet, Service, ConfigMap, Secret et Namespace.

### 4.1 Deployment

Le Deployment, c'est l'objet qu'on utilise le plus. Il décrit une application : quelle image utiliser et combien de copies faire tourner.

Si on demande trois copies, Kubernetes s'assure qu'il y en a toujours trois. Le Deployment sert aussi à faire les mises à jour et à changer le nombre de copies.

### 4.2 ReplicaSet

Le ReplicaSet n'a qu'une mission : garder le bon nombre de Pods en marche. Si un Pod disparaît, il en recrée un.

On ne le crée presque jamais soi-même. C'est le Deployment qui le crée et le gère à notre place.

### 4.3 Service

Les Pods sont souvent supprimés et recréés, et leur adresse IP change à chaque fois. Impossible donc de les joindre de façon fiable.

Le Service règle ce problème. Il donne une adresse stable et envoie le trafic vers les Pods qui correspondent à son sélecteur.

Il existe trois types principaux de Services :

- **ClusterIP :** accessible seulement à l'intérieur du cluster. C'est le type par défaut.
- **NodePort :** ouvre un port sur chaque noeud du cluster.
- **LoadBalancer :** rend le Service accessible de l'extérieur grâce à un équilibreur de charge, en général fourni par le cloud.

Dans une application web, un Service peut par exemple donner accès au frontend aux utilisateurs, ou permettre au backend de parler à la base de données.

![Un Service qui sélectionne des Pods grâce à leurs labels](/420-5G4/images/labels.png)


### 4.4 ConfigMap

Une ConfigMap stocke la configuration qui n'est pas sensible : l'adresse d'un serveur, le nom de l'environnement, des paramètres de l'application.

Son intérêt, c'est de sortir la configuration du code. On garde la même image partout, et on change seulement les réglages selon l'environnement.

### 4.5 Secret

Un Secret stocke les informations sensibles : mots de passe, clés API, certificats. On évite ainsi de les écrire directement dans le code.

Attention quand même : un Secret n'est pas chiffré par défaut, il est seulement encodé. Sa sécurité dépend de la configuration du cluster, des droits d'accès et du chiffrement des données. Il faut donc prévoir des protections en plus.

### 4.6 Namespace

Un Namespace sert à découper un cluster en espaces séparés.

Une entreprise peut par exemple créer trois Namespaces : développement, test et production. Chacun a ses propres Deployments, Services et ConfigMaps.

C'est très pratique quand plusieurs équipes partagent le même cluster. Par contre, un Namespace seul ne suffit pas à isoler complètement les équipes sur le plan de la sécurité.

## 5. Le cycle de vie d'une application Kubernetes

Dans Kubernetes, une application passe par plusieurs étapes : on la déploie, on l'agrandit, on la met à jour, on revient en arrière si besoin, et Kubernetes la répare quand elle plante.

### 5.1 Le déploiement

Déployer, c'est demander à Kubernetes de créer tout ce dont l'application a besoin.

On écrit un fichier YAML qui décrit le Deployment, puis on l'applique :

```bash
kubectl apply -f deployment.yaml
```

Pour voir les Pods :

```bash
kubectl get pods
```

Pour voir les Deployments :

```bash
kubectl get deployments
```

Avec ces deux commandes, on vérifie que tout a bien été créé et que les Pods tournent.

### 5.2 La mise à l'échelle (Scaling)

Mettre à l'échelle, c'est augmenter ou réduire le nombre de copies d'une application.

Quand le nombre d'utilisateurs augmente, quelques copies ne suffisent plus à répondre à toutes les demandes. On en ajoute, puis on les retire quand le trafic redescend.

Pour passer de trois à cinq Pods :

```bash
kubectl scale deployment mon-application --replicas=5
```

Kubernetes crée aussitôt les deux Pods qui manquent.

![Un Deployment mis à l'échelle sur plusieurs noeuds](/420-5G4/images/scaling.svg)


On peut aussi automatiser tout ça avec le Horizontal Pod Autoscaler (HPA). Il ajoute ou retire des Pods selon la charge, par exemple l'utilisation du processeur. Pour qu'il fonctionne, il faut que les ressources et les métriques soient bien configurées.

### 5.3 La mise à jour progressive (Rolling Update)

Une mise à jour progressive remplace les anciens Pods par des nouveaux, petit à petit.

Disons qu'on a trois Pods en ancienne version et qu'une nouvelle version est prête. Plutôt que de tout supprimer d'un coup, Kubernetes remplace les Pods un par un. Il en reste toujours qui répondent, donc les utilisateurs ne voient pas de coupure.

![Une mise à jour progressive en cours](/420-5G4/images/rolling.svg)


Pour changer l'image d'un Deployment :

```bash
kubectl set image deployment/mon-application nginx=nginx:1.28
```

Pour suivre la mise à jour :

```bash
kubectl rollout status deployment/mon-application
```

### 5.4 Le retour arrière (Rollback)

Une nouvelle version peut avoir un bogue. Dans ce cas, on veut revenir rapidement à la version d'avant.

Kubernetes garde l'historique des versions d'un Deployment, ce qui rend le retour arrière très simple.

Pour voir l'historique :

```bash
kubectl rollout history deployment/mon-application
```

Pour revenir à la version précédente :

```bash
kubectl rollout undo deployment/mon-application
```

C'est très utile en production. Il faut juste savoir qu'un rollback ne touche pas aux données : si la nouvelle version a modifié la base de données, ces changements restent.

### 5.5 L'auto-réparation (Self-healing)

L'auto-réparation, c'est la capacité de Kubernetes à garder les applications dans l'état demandé, sans intervention.

Si un Pod géré par un Deployment disparaît, son ReplicaSet en recrée un tout de suite.

Kubernetes peut aussi vérifier la santé des applications grâce à des sondes (Probes) :

- **Liveness Probe :** vérifie que l'application fonctionne toujours. Si elle échoue trop souvent, Kubernetes redémarre le conteneur.
- **Readiness Probe :** vérifie que l'application est prête à recevoir du trafic. Tant qu'elle ne l'est pas, le Service ne lui envoie personne.
- **Startup Probe :** vérifie que l'application a fini de démarrer. C'est utile pour celles qui sont longues à se lancer.

## 6. L'écosystème Kubernetes

Kubernetes s'utilise rarement seul. Les fournisseurs de cloud proposent des clusters prêts à l'emploi, et des outils comme Helm simplifient l'installation des applications.

### 6.1 Les services Kubernetes gérés

Gérer soi-même un cluster, c'est beaucoup de travail : les machines, les mises à jour, la sécurité, la disponibilité du plan de contrôle…

C'est pourquoi les grands fournisseurs de cloud proposent des services gérés. Ils s'occupent du plan de contrôle, et on n'a plus qu'à gérer ses applications.

#### Google Kubernetes Engine (GKE)

GKE est le service Kubernetes de Google Cloud. Il propose plusieurs modes, dont Autopilot, où Google prend en charge encore plus de tâches à notre place.

#### Amazon Elastic Kubernetes Service (EKS)

EKS est le service Kubernetes d'Amazon Web Services. Il s'intègre facilement aux autres services d'AWS.

#### Azure Kubernetes Service (AKS)

AKS est le service Kubernetes de Microsoft Azure. Il permet de créer et de gérer des clusters dans l'environnement Azure.

Les trois utilisent le même Kubernetes. Ce qui change, ce sont les outils autour et l'intégration avec le reste de leur cloud.

### 6.2 Helm

Helm est un gestionnaire de paquets pour Kubernetes. On peut le comparer à un magasin d'applications : en une commande, on installe une application complète.

Une application a souvent besoin de plusieurs fichiers : un Deployment, un Service, une ConfigMap… Helm les regroupe dans un paquet appelé Chart, ce qui rend l'installation et les mises à jour beaucoup plus simples.

Voici à quoi ressemble un Chart :

```text
mon-application/
├── Chart.yaml
├── values.yaml
└── templates/
   ├── deployment.yaml
   ├── service.yaml
   └── configmap.yaml
```

`Chart.yaml` décrit le paquet, `values.yaml` contient les paramètres qu'on peut modifier, et le dossier `templates` contient les modèles des fichiers Kubernetes.

Helm est surtout pratique quand on doit installer la même application dans plusieurs environnements.

## 7. Conclusion

Kubernetes automatise tout ce qui serait trop long ou trop risqué à faire à la main avec des conteneurs.

Si on ne retient qu'une chose, c'est le principe de l'état désiré : on décrit ce qu'on veut, et Kubernetes s'occupe du reste. C'est grâce à lui que les applications peuvent se mettre à l'échelle, se mettre à jour et se réparer toutes seules.

L'atelier permet de mettre tout ça en pratique sur votre propre cluster.

## 8. Bibliographie et sources

1. Kubernetes, **Overview - Présentation générale de Kubernetes**  
https://kubernetes.io/docs/concepts/overview/

2. Kubernetes, **Cluster Architecture - Architecture d'un cluster** 
https://kubernetes.io/docs/concepts/architecture/

3. Kubernetes, **Kubernetes Components - Composants du cluster**  
https://kubernetes.io/docs/concepts/overview/components/

4. Kubernetes, **Pods - Concepts et fonctionnement des Pods** 
https://kubernetes.io/docs/concepts/workloads/pods/

5. Kubernetes, **Workloads - Gestion des applications et des charges de travail**  
https://kubernetes.io/docs/concepts/workloads/

6. Kubernetes, **Services, Load Balancing, and Networking**  
https://kubernetes.io/docs/concepts/services-networking/

7. Kubernetes, **Configuration - ConfigMaps et Secrets** 
https://kubernetes.io/docs/concepts/configuration/

8. Kubernetes, **Horizontal Pod Autoscaling** 
https://kubernetes.io/docs/tasks/run-application/horizontal-pod-autoscale/

9. Kubernetes, **Liveness, Readiness and Startup Probes**  
https://kubernetes.io/docs/concepts/configuration/liveness-readiness-startup-probes/

10. Helm, **Introduction to Helm**  
https://helm.sh/docs/intro/introduction/

11. Google Cloud, **Google Kubernetes Engine Documentation**  
https://cloud.google.com/kubernetes-engine/docs

12. Amazon Web Services, **Amazon Elastic Kubernetes Service Documentation**  
https://docs.aws.amazon.com/eks/

13. Microsoft Azure, **Azure Kubernetes Service Documentation**  
https://learn.microsoft.com/azure/aks/