+++
title = "Atelier"
weight = 3
+++

## Atelier : TP guidé et progressif

**Type proposé** : des travaux pratiques en autonomie guidée. Chaque participant a son propre cluster local, avec kind ou minikube, et suit une série d'étapes.

**Déroulé** :

1. **Installation** : lancer le cluster local et prendre en main kubectl (get, describe, logs).
2. **Premier déploiement** : déployer une application web simple avec un Deployment.
3. **Exposition** : créer un Service et accéder à l'application.
4. **Résilience** : supprimer un pod à la main et observer Kubernetes le recréer.
5. **Mise à l'échelle** : passer de 1 à 5 réplicas.
6. **Mise à jour et rollback** : changer la version de l'image, puis revenir en arrière.
7. **Configuration** : injecter une variable avec une ConfigMap et un mot de passe avec un Secret.