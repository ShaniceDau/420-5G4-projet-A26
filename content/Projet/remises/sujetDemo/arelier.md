+++
title = "Atelier"
weight = 3
+++

# Déployer une application de citations avec Kubernetes

## Objectif de l'atelier

L'objectif de cet atelier est d'apprendre à :

- créer un cluster Kubernetes local et gratuit avec kind ;
- déployer une application web dans des Pods avec un Deployment ;
- rendre l'application accessible avec un Service ;
- observer l'auto-réparation, la mise à l'échelle, la mise à jour et le retour arrière ;
- configurer l'application avec une ConfigMap et un Secret.

À la fin de l'atelier, une version corrigée des fichiers sera fournie.

## Scénario pédagogique

Pour cet atelier, on utilise une petite application web écrite en Python avec Flask. Elle affiche une citation au hasard et indique quel Pod a répondu, sur quel noeud il tourne et dans quelle version.

L'application est fournie : vous n'avez pas à la programmer. Votre travail consiste à écrire les fichiers Kubernetes qui vont la faire tourner, puis à observer comment Kubernetes se comporte.

Vous allez donc :

- installer les outils et préparer l'application (étapes guidées) ;
- créer votre propre cluster local (étapes guidées) ;
- réaliser six exercices en autonomie, à l'aide des squelettes de fichiers et des explications fournies.

## Étape 1 - Installation des outils

### 1.1 Docker

**Windows** : installez **Docker Desktop** depuis le site officiel de Docker, puis lancez-le. L'icône de la baleine doit apparaître dans la barre des tâches.

> **Windows** : Docker Desktop utilise WSL 2. S'il vous le demande au premier lancement, acceptez l'installation de WSL 2 et redémarrez l'ordinateur.

**Linux (Ubuntu, Linux Mint)** : copiez ces commandes dans le terminal.

```bash
sudo apt-get update
sudo apt-get install -y ca-certificates curl
sudo install -m 0755 -d /etc/apt/keyrings
sudo curl -fsSL https://download.docker.com/linux/ubuntu/gpg -o /etc/apt/keyrings/docker.asc
sudo chmod a+r /etc/apt/keyrings/docker.asc

echo "deb [arch=$(dpkg --print-architecture) signed-by=/etc/apt/keyrings/docker.asc] https://download.docker.com/linux/ubuntu $(. /etc/os-release && echo "$UBUNTU_CODENAME") stable" | sudo tee /etc/apt/sources.list.d/docker.list > /dev/null

sudo apt-get update
sudo apt-get install -y docker-ce docker-ce-cli containerd.io docker-buildx-plugin
```

Pour utiliser Docker sans taper `sudo` à chaque fois :

```bash
sudo usermod -aG docker $USER
```

**Fermez votre session et reconnectez-vous** pour que ce changement soit pris en compte, puis testez :

```bash
docker run hello-world
```

Le message « Hello from Docker! » doit s'afficher.

### 1.2 kubectl et kind

**Windows** (dans PowerShell) :

```powershell
winget install Kubernetes.kubectl
winget install Kubernetes.kind
```

Fermez puis rouvrez PowerShell pour que les commandes soient reconnues.

**Linux** :

```bash
# kubectl (dernière version stable)
curl -LO "https://dl.k8s.io/release/$(curl -L -s https://dl.k8s.io/release/stable.txt)/bin/linux/amd64/kubectl"
sudo install -o root -g root -m 0755 kubectl /usr/local/bin/kubectl
rm kubectl

# kind (dernière version)
curl -Lo kind https://github.com/kubernetes-sigs/kind/releases/latest/download/kind-linux-amd64
sudo install -o root -g root -m 0755 kind /usr/local/bin/kind
rm kind
```

**Linux seulement** : augmentez une limite du système. Sans cela, un cluster de plusieurs noeuds peut afficher l'erreur « too many open files ».

```bash
echo "fs.inotify.max_user_watches = 524288" | sudo tee /etc/sysctl.d/99-kind.conf
echo "fs.inotify.max_user_instances = 512" | sudo tee -a /etc/sysctl.d/99-kind.conf
sudo sysctl --system
```

### 1.3 Vérifier l'installation

```bash
docker --version
kind --version
kubectl version --client
```

Les trois commandes doivent afficher un numéro de version. Si l'une d'elles affiche « commande introuvable », reprenez son installation.

### 1.4 Extensions VS Code (conseillé)

Dans VS Code, ouvrez l'onglet Extensions (**Ctrl + Maj + X**) et installez :

- **Kubernetes** (de Microsoft) : affiche votre cluster, vos Pods et leurs logs dans la barre de gauche ;
- **YAML** (de Red Hat) : propose l'autocomplétion et signale les erreurs dans vos fichiers YAML.

## Étape 2 - Préparation du projet

### 2.1 Structure du dossier

Créez un dossier `atelier-k8s` avec la structure suivante. Les fichiers `.yaml` seront écrits pendant les exercices : créez-les vides pour l'instant.

```text
atelier-k8s/
├── app/
│   ├── app.py
│   └── Dockerfile
├── kind-config.yaml
├── deployment.yaml
├── service.yaml
├── configmap.yaml
└── secret.yaml
```

### 2.2 Cahier des charges de l'application

Écrivez votre application dans `app/app.py`, avec Python et Flask. L'apparence de la page, les couleurs, les polices et les citations sont **libres**. En revanche, pour que la suite de l'atelier fonctionne, l'application doit respecter les règles suivantes.

#### Le serveur

| Exigence | Détail |
| :--- | :--- |
| Langage | Python avec Flask |
| Adresse d'écoute | `0.0.0.0` (voir l'aide plus bas) |
| Port | `5000` |

#### Les adresses (routes)

| Route | Ce qu'elle doit renvoyer |
| :--- | :--- |
| `/` | Une page HTML qui affiche une citation tirée au hasard parmi **au moins 5**, avec son auteur. La page affiche aussi le **nom du Pod**, le **nom du noeud** et la **version** de l'application. |
| `/api` | Une seule ligne de texte (pas de HTML) qui commence par `Servi par : ` suivi du nom du Pod, puis qui contient la version et la citation. Exemple : `Servi par : citations-7d9f8-x2k4p \| Version : v1 \| « ... » (Auteur)` |
| `/admin` | Une page protégée par mot de passe. Le mot de passe est passé dans l'adresse, sous la forme `/admin?mdp=<mot-de-passe>`. Si le mot de passe est correct, la page affiche `Accès autorisé`. Sinon, elle affiche `Accès refusé`. |

#### Les variables d'environnement

L'application ne doit rien écrire « en dur » qui dépend de Kubernetes. Elle lit ces informations dans des variables d'environnement, que Kubernetes remplira pendant les exercices. Respectez **exactement** ces noms, majuscules comprises :

| Variable | Contenu | Valeur par défaut si elle n'existe pas |
| :--- | :--- | :--- |
| `APP_VERSION` | La version de l'application (`v1` ou `v2`) | `v1` |
| `POD_NAME` | Le nom du Pod | Le nom d'hôte de la machine |
| `NODE_NAME` | Le nom du noeud | Un texte comme `inconnu` |
| `TITRE` | Le titre affiché en haut de la page | Un titre de votre choix |
| `COULEUR` | La couleur de fond de la page (code hexadécimal) | Une couleur de votre choix |
| `ADMIN_PASSWORD` | Le mot de passe de la page `/admin` | Aucune : si elle n'existe pas, `/admin` affiche un message qui l'indique |

#### La version 2

Quand `APP_VERSION` vaut `v2`, la page `/` doit afficher une **différence bien visible** : un bandeau « Nouveau », de nouvelles citations, une autre mise en page… C'est vous qui choisissez. Cette différence servira à vérifier la mise à jour de l'exercice 5.

### 2.3 Gabarit de l'application

Partez de ce gabarit pour écrire `app/app.py`. Complétez-le en respectant le cahier des charges de la section 2.2.

```python
import os
import random
import socket

from flask import Flask, request

app = Flask(__name__)


# Configuration et citations


@app.route("/")
def accueil():
    # Page HTML
    ...


@app.route("/api")
def api():
    # Ligne de texte
    ...


@app.route("/admin")
def admin():
    # Page protégée par mot de passe
    ...


# Ne pas modifier
if __name__ == "__main__":
    app.run(host="0.0.0.0", port=5000)
```

> **Pourquoi `0.0.0.0` ?** Par défaut, Flask n'accepte que les connexions venant de la même machine (`127.0.0.1`). Dans un conteneur, les requêtes viennent de l'extérieur : avec `127.0.0.1`, votre application serait injoignable. C'est pour ça que la dernière ligne ne doit pas être modifiée.

### 2.4 Le Dockerfile

Copiez ce contenu dans `app/Dockerfile` (avec un D majuscule et sans extension) :

```dockerfile
FROM python:3.12-slim
WORKDIR /app
RUN pip install --no-cache-dir flask
COPY app.py .
ARG APP_VERSION=v1
ENV APP_VERSION=${APP_VERSION}
EXPOSE 5000
CMD ["python", "app.py"]
```

La ligne `ARG APP_VERSION` permet de fabriquer plusieurs versions de l'image à partir du même code. On s'en sert pour l'exercice 5.

### 2.5 Construire les images

Depuis le dossier `atelier-k8s`, construisez la version 1 et la version 2 :

```bash
docker build -t citations:v1 --build-arg APP_VERSION=v1 ./app
docker build -t citations:v2 --build-arg APP_VERSION=v2 ./app
```

Vérifiez que les deux images existent :

```bash
docker images citations
```

Vous devez voir deux lignes : une avec le tag `v1`, une avec le tag `v2`.

> **À retenir** : une image contient une **copie** de `app.py` faite au moment du `docker build`. Si vous modifiez `app.py` plus tard, il faut reconstruire l'image pour que le changement soit pris en compte.

### 2.6 Tester l'image sans Kubernetes

Avant de passer à Kubernetes, vérifiez que l'image fonctionne seule :

```bash
docker run -d -p 5000:5000 --name test citations:v1
curl http://localhost:5000/api
docker rm -f test
```

Le `curl` doit afficher une ligne qui commence par « Servi par : ». Si le conteneur s'arrête tout de suite, affichez la cause avec `docker logs test` avant de le supprimer.

## Étape 3 - Création du cluster local

### 3.1 Configurer le cluster

Copiez ce contenu dans `kind-config.yaml` :

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
nodes:
  - role: control-plane
    extraPortMappings:
      - containerPort: 30080
        hostPort: 30080
  - role: worker
  - role: worker
```

Ce fichier crée un cluster de trois noeuds : un plan de contrôle et deux noeuds de travail. La section `extraPortMappings` relie le port 30080 du cluster au port 30080 de votre ordinateur. Retenez ce numéro, il vous servira à l'exercice 2.

### 3.2 Créer le cluster

```bash
kind create cluster --name atelier --config kind-config.yaml
```

La création prend une à deux minutes. À la fin, kind affiche « Have a nice day! ». kubectl est automatiquement configuré pour parler à ce nouveau cluster.

### 3.3 Charger les images dans le cluster

Les noeuds kind sont des conteneurs isolés : ils ne voient pas les images de votre ordinateur. Il faut les y copier :

```bash
kind load docker-image citations:v1 citations:v2 --name atelier
```

> **Important** : par défaut, Kubernetes essaie de télécharger les images sur Internet. Comme les vôtres n'existent que sur votre ordinateur, il faudra lui indiquer d'utiliser l'image déjà présente. C'est le rôle du champ `imagePullPolicy`, expliqué à l'exercice 1.

### 3.4 Prendre en main kubectl

Essayez ces commandes et lisez attentivement leur résultat :

```bash
kubectl get nodes
kubectl describe node atelier-worker
kubectl get pods -A
kubectl logs -n kube-system -l k8s-app=kube-dns
```

| Commande | Rôle |
| :--- | :--- |
| `kubectl get` | Afficher une liste d'objets |
| `kubectl describe` | Afficher le détail d'un objet et ses événements récents |
| `kubectl logs` | Lire le journal d'un conteneur |
| `-A` | Afficher les objets de tous les namespaces |
| `-n` | Choisir un namespace précis |
| `-l` | Filtrer les objets selon leur label |

> **Question** : dans le résultat de `kubectl get pods -A`, retrouvez les composants du plan de contrôle vus en cours.

### 3.5 Avant de commencer les exercices

- `kubectl get nodes` affiche trois noeuds à l'état `Ready`.
- `docker images citations` affiche les images `v1` et `v2`.
- La commande `kind load docker-image` s'est terminée sans erreur.

## Mémo : écrire un fichier YAML Kubernetes

Tous les objets Kubernetes suivent la même structure de base :

| Champ | Rôle |
| :--- | :--- |
| `apiVersion` | La version de l'API qui gère ce type d'objet |
| `kind` | Le type d'objet (Deployment, Service, etc.) |
| `metadata` | L'identité de l'objet : son nom, ses labels |
| `spec` | La description de l'état désiré |

Les règles du format YAML :

- L'indentation se fait avec des **espaces** (2 par niveau), jamais avec des tabulations.
- Une ligne `cle: valeur` définit une propriété. Une ligne qui se termine par `:` ouvre un bloc, dont le contenu est décalé de 2 espaces.
- Les éléments d'une liste commencent par un tiret `-`.
- Une ligne qui commence par `#` est un commentaire : Kubernetes l'ignore.

Voici un exemple de structure YAML, sans rapport avec Kubernetes, pour bien voir les niveaux :

```yaml
ecole:
  nom: Cégep            # une propriété simple
  cours:                # un bloc qui contient une liste
    - nom: Réseaux      # premier élément de la liste
      heures: 60
    - nom: Kubernetes   # deuxième élément de la liste
      heures: 45
```

Pour appliquer un fichier au cluster :

```bash
kubectl apply -f <nom-du-fichier>.yaml
```

Deux commandes vous aideront si vous bloquez :

```bash
kubectl explain deployment.spec  # décrit les champs d'un objet, niveau par niveau
kubectl <commande> --help        # affiche l'aide et des exemples pour une commande
```

