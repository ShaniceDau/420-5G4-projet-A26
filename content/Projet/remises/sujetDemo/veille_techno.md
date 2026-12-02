+++
title = "Veille technologique"
weight = 1
+++

## Kubernetes selon un LLM 

La question posée au LLM : *Expliques-moi c'est quoi Kubernetes (sources)*

Selon Claude Kubernetes : *Kubernetes (souvent abrégé « K8s ») est une plateforme open source d'orchestration de conteneurs qui automatise le déploiement, la gestion et la mise à l'échelle des applications conteneurisées. Le nom vient du grec et signifie « timonier » ou « pilote ». C'est d'ailleurs pour ça que le logo est une barre de navire.* [redhat](https://www.redhat.com/en/topics/containers/what-is-kubernetes) [kubernetes](https://kubernetes.io/docs/concepts/overview/)

*Le problème qu'il résout. Un conteneur (avec Docker, par exemple) emballe une application et tout ce dont elle a besoin pour tourner. C'est simple quand on en a un ou deux. Quand on en a des centaines répartis sur des dizaines de serveurs, il faut que quelque chose décide où chacun tourne, le redémarre s'il plante, répartisse le trafic et ajoute des copies quand la charge augmente. C'est ce rôle d'« orchestrateur » que joue Kubernetes. Docker et Kubernetes ne sont donc pas concurrents : il s'agit plutôt d'utiliser Kubernetes avec Docker pour conteneuriser ses applications et les faire tourner à grande échelle.* [google](https://cloud.google.com/learn/what-is-kubernetes?hl=nb)

*Une analogie. Si les conteneurs sont des marchandises dans des boîtes standardisées, Kubernetes est le capitaine du port. Il décide sur quel navire (serveur) placer chaque boîte, il surveille la cargaison et il remplace ce qui tombe à l'eau.*

{{% expand title="**Informations de plus sur Kubernetes selon Claude**"%}}

**Comment c'est organisé**

Un déploiement Kubernetes s'appelle un cluster. Il se divise en deux couches : le plan de contrôle (control plane), qui prend les décisions globales et gère le cluster, et les nœuds de travail (worker nodes), qui exécutent concrètement les applications dans des conteneurs. [redhat](https://www.redhat.com/en/topics/containers/kubernetes-architecture) 
redhat

- **Pods** : c'est la plus petite unité. Chaque application a un ou plusieurs conteneurs, regroupés dans des pods Kubernetes. [redhat](https://www.redhat.com/en/topics/containers/what-is-kubernetes)

- **Plan de contrôle** (le « cerveau ») :
    - API server : il expose l'API Kubernetes et sert de porte d'entrée au plan de contrôle. [k8s](https://www.redhat.com/en/topics/containers/kubernetes-architecture)
    - etcd : c'est la base de données clé-valeur qui contient l'état du cluster. redhat](https://www.redhat.com/en/blog/kubernetes-components)
    - scheduler : il repère les pods qui n'ont pas encore de nœud et assigne chacun à un nœud approprié. [kubernetes](https://kubernetes.io/docs/concepts/overview/components/?WT.mc_id=ravikirans)
    - controller-manager : il fait tourner des boucles de contrôle. Le contrôleur de nœuds, par exemple, détecte quand un nœud tombe et réagit. [kubernetes](https://kubernetes.io/docs/concepts/architecture/?WT.mc_id=ravikirans)

- **Sur chaque nœud** : le kubelet s'assure que les pods tournent, conteneurs compris, et un container runtime exécute les conteneurs. [kubernetes](https://kubernetes.io/docs/concepts/overview/components/) 

**Le principe clé : l'état désiré**

On ne donne pas à Kubernetes une liste d'ordres à exécuter. On lui décrit l'état voulu, par exemple « je veux 3 copies de mon application web ». En pratique, on soumet ces descriptions sous forme de fichiers YAML à l'API Kubernetes, en général avec l'outil en ligne de commande kubectl. Kubernetes distingue l'état désiré et l'état réel, et utilise etcd pour suivre les deux. Si une copie meurt, il en relance une automatiquement pour revenir à l'état demandé. C'est ce qu'on appelle l'« auto-réparation ». [google](https://cloud.google.com/learn/what-is-kubernetes?hl=hr) [redhat](https://www.redhat.com/en/blog/kubernetes-components) 

**Ce qu'il apporte concrètement**
- **Découverte de services et répartition de charge** : Kubernetes peut exposer un conteneur via un nom DNS ou sa propre adresse IP. [kubernetes](https://kubernetes.io/docs/concepts/overview/?pubDate=20261012) 
- **Placement optimisé** : on lui indique combien de CPU et de mémoire chaque conteneur demande, et il les répartit sur les nœuds pour utiliser au mieux les ressources. [kubernetes](https://kubernetes.io/docs/concepts/overview/?pubDate=20261012)
- **Mises à jour contrôlées** : on peut lancer, mettre en pause, reprendre ou annuler un déploiement (rollout). [ibm](https://www.ibm.com/think/topics/kubernetes)
- **Gestion des secrets** : il stocke et gère des informations sensibles comme des mots de passe, des jetons OAuth ou des clés SSH. [kubernetes](https://kubernetes.io/docs/concepts/overview/) 

- **Portabilité**: il fonctionne sur des serveurs physiques, des machines virtuelles, les clouds publics et privés, et les environnements hybrides. [redhat](https://www.redhat.com/en/topics/containers/what-is-kubernetes)

**Un peu d'histoire**

Kubernetes a été développé chez Google et publié en open source en 2014. Il s'inspire de Borg, le système interne de gestion de clusters de Google. En 2015, Google l'a confié à la Cloud Native Computing Foundation (CNCF), qui en a fait son premier projet hébergé en mars 2016. C'est aujourd'hui l'outil d'orchestration de conteneurs le plus utilisé au monde. [google](https://cloud.google.com/learn/what-is-kubernetes?hl=hu)

À noter : Kubernetes est puissant mais assez complexe. Pour une petite application sur un seul serveur, c'est souvent trop. Il devient vraiment utile quand on gère beaucoup de services, qu'on a besoin de haute disponibilité ou que la charge varie beaucoup.

{{% /expand %}}

## À quel point un LLM peut être fiable?

Le prompt utilisé ci-dessus a été fait sur le modèle Claude Opus 5.5. Pour une première explication, la réponse de Claude est bonne, car elle présente la définition avec l'étymologie, le problème qu'il résoud et l'architechture de Kubernetes. Le LLM a présenté aussi les fonctionnalités ansiq ue l'histoire de celui-ci.De plus, la réponse indique une mise en garde sur le le fait que cette technologie ne peut être utilisée sur des petites applications car elle est trop lourde. Claude a fourni des sources de sa réponce à la demande de mon prompt. La plupart des afformations sont rattachées à une page web qui est vérifiable. La réponse du LLm n'est pas forcément complète parce qu'elle n'explique pas comment s'en servir ni à où en est Kubernetes aujourdh'hui.

## Comparaison avec un moteur de recherche

En tapant << c'est quoi Kubernetes >> sur Google, les sites qui ressortent en tête sont les sources que Claude a émis dans sa réponse comme *Red Hat* et *kubernetes.ios*. L'avantage de ce LLM est que les informations sont dans la langue que le prompt a été fait et que c'est adapté à un débutant qui peut lire celles-ci en 1 minute au lieu de 20 minutes. Dans un moteur de recherche on voit chaque source séparément avec sa date et son auteur. 

## Comparaison avec un autre LLM 

Le même prompt qui a été fait sur Claude a été testé sur ChatGPT à l'aide du modèle GPT-6. ChatGPT explque plus à quoi sert Kubernetes et il explique comment utilisé cette technologie. Quant à Claude lui explique plus ce qu'est Kubernetes et comment il fonctionne à l'intérieur (architecture). 

**Avantage de ChatGPT**

La nuance Docker, c'est le point où ChatGPT bat clairement Claude. Il explique que Kubernetes peut utiliser containerd ou CRI-O et n'a pas besoin de Docker Engine, ce qui est exact depuis la v1.24. L'exemple de l'application web, le scénario « un pod tombe et il est remplacé » et les commandes kubectl rendent la réponse plus utile pour quelqu'un qui veut passer à la pratique. Les objets Deployment et Service. Ils sont essentiels pour utiliser Kubernetes et Claude les a pas mis. 

**Avantage de Claude**

Pour l'architecture, ChatGPT ne parle ni du plan de contrôle, ni d'etcd, ni du scheduler. On ne comprend donc pas comment Kubernetes arrive à maintenir l'état désiré. Du coté de la traçabilité Chez Claude, chaque affirmation est reliée à une source précise. Chez ChatGPT, les sources sont collées en bas de section (Kubernetes+1), sans qu'on sache quelle phrase vient de quelle page. Claude signale que Kubernetes n'est pas adapté à tous les projets. ChatGPT reste entièrement positif. L'histoire que Claude donne sur Kubernetes peut être utile pour les notes de cours.

{{% expand title="**La réponse de ChatGPT**"%}}

Kubernetes : explication simple et complète
1. Qu'est-ce que Kubernetes ?
Kubernetes est une plateforme open source qui permet d'automatiser le déploiement, la gestion et la mise à l'échelle d'applications qui fonctionnent dans des conteneurs.

On l'appelle aussi K8s (K + 8 lettres + s).

Concrètement, Kubernetes permet de gérer automatiquement plusieurs conteneurs sur un ou plusieurs serveurs.

Sa principale fonction est de s'assurer que les applications restent disponibles et fonctionnelles, même lorsqu'il y a des problèmes techniques ou une augmentation du nombre d'utilisateurs.

Source : Documentation officielle Kubernetes – Overview.
2. Pourquoi a-t-on besoin de Kubernetes ?
Prenons un exemple.

Imagine que tu développes une application Web composée de trois parties :
- Frontend : React.
- Backend : Node.js.
- Base de données : MySQL.
Tu décides de placer ces différentes parties dans des conteneurs.
seniorproject.sit.kmutt.ac.th
Maintenant, imagine que ton application reçoit 50 000 visiteurs simultanément.

Plusieurs problèmes peuvent survenir :
- Ton serveur peut manquer de ressources.
- Un conteneur peut planter.
- Ton application peut devenir très lente.
- Tu peux avoir besoin de plusieurs copies de ton application.
Sans système de gestion, tu devrais gérer beaucoup de ces opérations manuellement.

Kubernetes automatise une grande partie de ce travail.
3. Comment fonctionne Kubernetes ?
Pour comprendre son fonctionnement, il faut connaître cinq concepts.
cloudoptimo.com
Concept	Définition
Cluster	Ensemble de machines gérées par Kubernetes.
Node	Machine physique ou virtuelle qui exécute les applications.
Pod	Plus petite unité déployable de Kubernetes. Il contient un ou plusieurs conteneurs.
Deployment	Permet de définir et maintenir le nombre de copies d'une application.
Service	Permet aux applications et utilisateurs de communiquer avec les Pods.
Source : Kubernetes – Cluster Architecture et Kubernetes – Workloads.
Comprendre avec un exemple
Supposons que tu souhaites avoir trois copies de ton application.

Tu demandes à Kubernetes :

« Je veux que trois instances de mon application soient toujours disponibles. »

Kubernetes va essayer de maintenir cet état.
Configuration souhaitée
Deployment

3 réplicas demandés
Pod 1
Actif
Pod 2
Actif
Pod 3
Actif
Que se passe-t-il si un Pod tombe en panne ?
Pod 2

En panne
Nouveau Pod

Remplacement
Illustration du mécanisme de remplacement automatique d'un Pod.
Cette capacité est appelée Self-healing (auto-réparation).

Kubernetes peut remplacer un Pod défaillant afin de conserver le nombre d'instances demandé. Kubernetes+1

4. Quelles sont les principales fonctionnalités ?
Fonctionnalité	Utilité
Self-healing	Remplace les instances défaillantes.
Scaling	Augmente ou diminue le nombre d'instances.
Load balancing	Distribue le trafic entre les applications.
Deployment	Déploie les applications et leurs mises à jour.
Rollback	Permet de revenir à une version précédente.
Storage orchestration	Gère le stockage associé aux applications.
Source : Fonctionnalités officielles de Kubernetes.
5. Quelle est la différence entre Docker et Kubernetes ?
C'est probablement la distinction la plus importante à comprendre.
Docker

Permet de construire des images et d'exécuter des conteneurs.
Kubernetes

Permet de gérer et d'automatiser l'exécution de nombreux conteneurs.
Une analogie :
- Docker permet de fabriquer et d'emballer les produits.
- Kubernetes organise leur distribution, leur fonctionnement et leur disponibilité.
Les deux technologies sont complémentaires. Kubernetes peut utiliser différents environnements d'exécution de conteneurs, notamment containerd et CRI-O. Il n'a donc pas besoin de Docker Engine pour exécuter les conteneurs. Kubernetes+1

6. Dans quelles entreprises utilise-t-on Kubernetes ?
Kubernetes est utilisé dans différents secteurs :
- Entreprises technologiques.
- Banques et institutions financières.
- Télécommunications.
- Commerce électronique.
- Services infonuagiques (Cloud).
- Entreprises qui utilisent des architectures microservices.
Il est particulièrement utile lorsque les applications doivent être déployées à grande échelle et rester disponibles.
7. Est-ce que Kubernetes remplace d'autres technologies ?
Non. Voici comment les technologies peuvent travailler ensemble :
Application

React, Node.js, Python, Java...
Docker

Construction des images de conteneurs
Kubernetes

Gestion et orchestration des conteneurs
Infrastructure

Serveurs physiques, machines virtuelles ou Cloud
8. Comment commencer à apprendre Kubernetes ?
Voici trois ressources gratuites pour commencer :
1. Tutoriels officiels Kubernetes : apprendre les bases et réaliser des exercices.
2. Minikube : installer un environnement Kubernetes local.
3. Killercoda : pratiquer dans un terminal directement depuis ton navigateur.
Tu peux aussi apprendre les commandes de base :
# Afficher les informations du cluster
kubectl cluster-info

# Afficher les Pods
kubectl get pods

# Afficher les Nodes
kubectl get nodes

# Créer un déploiement
kubectl create deployment mon-app --image=nginx

# Augmenter le nombre de Pods à 3
kubectl scale deployment mon-app --replicas=3

# Supprimer le déploiement
kubectl delete deployment mon-app
À retenir
Kubernetes est un outil qui automatise la gestion des applications conteneurisées. Il permet de déployer des applications, de gérer plusieurs instances, de remplacer celles qui tombent en panne et de s'adapter aux variations du trafic.

Pour approfondir, je recommande particulièrement ces trois lectures officielles :
- [Overview – Comprendre Kubernetes.](https://kubernetes.io/docs/concepts/overview/?utm_source=chatgpt.com)
- [Cluster Architecture – Comprendre son architecture.](https://kubernetes.io/docs/concepts/architecture/?utm_source=chatgpt.com)
- [Workloads – Comprendre les Pods et Deployments.](https://kubernetes.io/docs/concepts/workloads/?utm_source=chatgpt.com)

{{% /expand %}}

**Source pivot**
La documentation sur [kubernetes.io](https://kubernetes.io/docs/concepts/architecture/) couvre 90% de la synthèse émis par Claude.

## Corpus pour les notes de cours

**Documentation officielle**

**Overview, la vue d'ensemble de Kubernetes**

[https://kubernetes.io/docs/concepts/overview/](https://kubernetes.io/docs/concepts/overview/)

C'est la source pivot de la définition et des fonctionnalités. Les réponses de Claude et de ChatGPT en sont toutes les deux une reformulation.

**Kubernetes Components, les composants d'un cluster**

[https://kubernetes.io/docs/concepts/overview/components/](https://kubernetes.io/docs/concepts/overview/components/)

Elle décrit précisément chaque composant (API server, etcd, scheduler, kubelet, kube-proxy).

**Cluster Architecture**

[https://kubernetes.io/docs/concepts/architecture/](https://kubernetes.io/docs/concepts/architecture/)

Elle explique comment le plan de contrôle et les nœuds communiquent, avec un schéma de référence.

**Workloads : pods, Deployments, etc.**

[https://kubernetes.io/docs/concepts/workloads/](https://kubernetes.io/docs/concepts/workloads/)

Elle couvre les objets que l'on manipule au quotidien.

## Autres sources

**[Chaîne de la communauté Kubernetes](https://www.youtube.com/@KubernetesCommunity)**


Elle est gérée par les contributeurs et contient les enregistrements des réunions des groupes de travail et de l'appel communautaire du jeudi. C'est la source la plus transparente : on voit les décisions se prendre en direct.

**[Aurélie Vache (en français)](https://www.youtube.com/c/AurelieVache)**

Elle vulgarise Kubernetes avec des schémas. Sa chaîne est recommandée dans un support de cours.