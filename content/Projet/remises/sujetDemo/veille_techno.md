+++
title = "Veille technologique"
weight = 1
+++

## Kubernetes selon un LLM 

Selon Claude Kubernetes : *Kubernetes (souvent abrégé « K8s ») est une plateforme open source d'orchestration de conteneurs qui automatise le déploiement, la gestion et la mise à l'échelle des applications conteneurisées. Le nom vient du grec et signifie « timonier » ou « pilote ». C'est d'ailleurs pour ça que le logo est une barre de navire.*

*Le problème qu'il résout. Un conteneur (avec Docker, par exemple) emballe une application et tout ce dont elle a besoin pour tourner. C'est simple quand on en a un ou deux. Quand on en a des centaines répartis sur des dizaines de serveurs, il faut que quelque chose décide où chacun tourne, le redémarre s'il plante, répartisse le trafic et ajoute des copies quand la charge augmente. C'est ce rôle d'« orchestrateur » que joue Kubernetes. Docker et Kubernetes ne sont donc pas concurrents : il s'agit plutôt d'utiliser Kubernetes avec Docker pour conteneuriser ses applications et les faire tourner à grande échelle.*

*Une analogie. Si les conteneurs sont des marchandises dans des boîtes standardisées, Kubernetes est le capitaine du port. Il décide sur quel navire (serveur) placer chaque boîte, il surveille la cargaison et il remplace ce qui tombe à l'eau.*

{{% expand title="**Informations de plus sur Kubernetes selon Claude**"%}}

**Comment c'est organisé**

Un déploiement Kubernetes s'appelle un cluster. Il se divise en deux couches : le plan de contrôle (control plane), qui prend les décisions globales et gère le cluster, et les nœuds de travail (worker nodes), qui exécutent concrètement les applications dans des conteneurs. 
redhat

- **Pods** : c'est la plus petite unité. Chaque application a un ou plusieurs conteneurs, regroupés dans des pods Kubernetes. 

- **Plan de contrôle** (le « cerveau ») :
    - API server : il expose l'API Kubernetes et sert de porte d'entrée au plan de contrôle. 
    - etcd : c'est la base de données clé-valeur qui contient l'état du cluster. 
    - scheduler : il repère les pods qui n'ont pas encore de nœud et assigne chacun à un nœud approprié. 
    - controller-manager : il fait tourner des boucles de contrôle. Le contrôleur de nœuds, par exemple, détecte quand un nœud tombe et réagit. 

- **Sur chaque nœud** : le kubelet s'assure que les pods tournent, conteneurs compris, et un container runtime exécute les conteneurs. 

**Le principe clé : l'état désiré**

On ne donne pas à Kubernetes une liste d'ordres à exécuter. On lui décrit l'état voulu, par exemple « je veux 3 copies de mon application web ». En pratique, on soumet ces descriptions sous forme de fichiers YAML à l'API Kubernetes, en général avec l'outil en ligne de commande kubectl. Kubernetes distingue l'état désiré et l'état réel, et utilise etcd pour suivre les deux. Si une copie meurt, il en relance une automatiquement pour revenir à l'état demandé. C'est ce qu'on appelle l'« auto-réparation ». 

**Ce qu'il apporte concrètement**
- **Découverte de services et répartition de charge** : Kubernetes peut exposer un conteneur via un nom DNS ou sa propre adresse IP. 
- **Placement optimisé** : on lui indique combien de CPU et de mémoire chaque conteneur demande, et il les répartit sur les nœuds pour utiliser au mieux les ressources. 
- **Mises à jour contrôlées** : on peut lancer, mettre en pause, reprendre ou annuler un déploiement (rollout). 
- **Gestion des secrets** : il stocke et gère des informations sensibles comme des mots de passe, des jetons OAuth ou des clés SSH. 

- **Portabilité**: il fonctionne sur des serveurs physiques, des machines virtuelles, les clouds publics et privés, et les environnements hybrides. 

**Un peu d'histoire**

Kubernetes a été développé chez Google et publié en open source en 2014. Il s'inspire de Borg, le système interne de gestion de clusters de Google. En 2015, Google l'a confié à la Cloud Native Computing Foundation (CNCF), qui en a fait son premier projet hébergé en mars 2016. C'est aujourd'hui l'outil d'orchestration de conteneurs le plus utilisé au monde. 

À noter : Kubernetes est puissant mais assez complexe. Pour une petite application sur un seul serveur, c'est souvent trop. Il devient vraiment utile quand on gère beaucoup de services, qu'on a besoin de haute disponibilité ou que la charge varie beaucoup.

{{% /expand %}}