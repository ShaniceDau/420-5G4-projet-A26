+++
title = "Notes de cours"
weight = 2
+++

**Cours : Introduction à Kubernetes**
1. **Pourquoi Kubernetes ?** Rappel sur les conteneurs et Docker, puis les limites qu'on rencontre quand on gère beaucoup de conteneurs à la main : pannes, montée en charge, déploiements.
2. **Les concepts de base** : cluster, noeuds, pods, et le principe de l'état désiré décrit dans des fichiers YAML.
3. **L'architecture** : le plan de contrôle (API server, etcd, scheduler, controller-manager) et les nœuds de travail (kubelet, container runtime).
4. **Les objets essentiels** : Deployment, ReplicaSet, Service, ConfigMap, Secret, Namespace.
5. **Le cycle de vie d'une application** : déploiement, mise à l'échelle, mise à jour progressive (rolling update), retour arrière (rollback), auto-réparation.
6. **L'écosystème** : clusters gérés (GKE, EKS, AKS), Helm et des pistes pour aller plus loin.
