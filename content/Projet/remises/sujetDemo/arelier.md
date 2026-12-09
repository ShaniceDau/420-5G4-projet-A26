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

## Exercices

### Exercice 1 - Premier déploiement

#### Énoncé

Écrivez le fichier `deployment.yaml` pour lancer l'application dans le cluster. Votre Deployment doit respecter les contraintes suivantes :

- il s'appelle `citations` ;
- il fait tourner **une seule** copie de l'application ;
- ses Pods portent le label `app: citations` ;
- le conteneur utilise l'image `citations:v1`, déjà chargée dans le cluster ;
- le conteneur expose le port sur lequel l'application écoute ;
- l'application reçoit deux variables d'environnement, `POD_NAME` et `NODE_NAME`, qui contiennent respectivement le nom du Pod et le nom du noeud.

#### Squelette du fichier

Partez de ce squelette. Les commentaires indiquent ce que chaque ligne doit contenir.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name:                 # le nom du Deployment
spec:
  replicas:             # le nombre de copies de l'application
  selector:
    matchLabels:
                        # le label qui permet au Deployment de retrouver ses Pods
  template:             # le modèle utilisé pour créer chaque Pod
    metadata:
      labels:
                        # le label collé sur chaque Pod (identique au selector)
    spec:
      containers:
        - name:                 # un nom pour le conteneur
          image:                # l'image à utiliser, avec son tag
          imagePullPolicy:      # comment récupérer l'image (voir ci-dessous)
          ports:
            - containerPort:    # le port sur lequel l'application écoute
          env:
                                # les variables d'environnement (voir ci-dessous)
```

#### Ce qu'il faut savoir

**Le lien entre `selector` et `labels`.** Le Deployment ne crée pas ses Pods « au hasard » : il les retrouve grâce à leur étiquette (label). Le label écrit dans `selector.matchLabels` doit donc être **exactement le même** que celui écrit dans `template.metadata.labels`. Sinon, Kubernetes refuse le fichier.

**Le champ `imagePullPolicy`.** Il accepte trois valeurs :

| Valeur | Comportement |
| :--- | :--- |
| `Always` | Télécharge toujours l'image depuis Internet |
| `IfNotPresent` | Utilise l'image déjà présente sur le noeud, et ne la télécharge que si elle manque |
| `Never` | N'essaie jamais de télécharger l'image |

Réfléchissez : vos images existent seulement dans le cluster, pas sur Internet.

**Le port.** Cherchez dans `app.py` la ligne qui démarre le serveur Flask : le port y est indiqué.

**Les variables d'environnement et la Downward API.** Une variable d'environnement peut avoir une valeur fixe, ou une valeur que Kubernetes remplit lui-même à partir des informations du Pod. Ce second mécanisme s'appelle la **Downward API**. Voici un exemple qui transmet au conteneur **l'adresse IP du Pod** dans une variable appelée `MON_IP` :

```yaml
          env:
            - name: MA_VARIABLE      # une variable avec une valeur fixe
              value: "bonjour"
            - name: MON_IP           # une variable remplie par Kubernetes
              valueFrom:
                fieldRef:
                  fieldPath: status.podIP
```

Le champ `fieldPath` indique quelle information du Pod utiliser. Voici les plus courantes :

| `fieldPath` | Information transmise |
| :--- | :--- |
| `metadata.name` | Le nom du Pod |
| `metadata.namespace` | Le namespace du Pod |
| `spec.nodeName` | Le nom du noeud sur lequel tourne le Pod |
| `status.podIP` | L'adresse IP du Pod |

À vous d'adapter cet exemple pour créer `POD_NAME` et `NODE_NAME`.

#### Vérification

```bash
kubectl apply -f deployment.yaml
kubectl get pods -o wide
kubectl logs -l app=citations
```

Votre exercice est réussi si :

- un Pod dont le nom commence par `citations-` est à l'état `Running` ;
- les logs du Pod montrent que Flask a démarré (ligne `Running on http://...:5000`).

> Le message rouge `WARNING: This is a development server` dans les logs est normal. Flask prévient seulement qu'il utilise un serveur de développement.

#### Questions

1. Sur quel noeud votre Pod a-t-il été placé ?
2. Le nom du Pod contient deux suites de caractères après `citations`. À quoi correspond la première ? (Indice : `kubectl get replicaset`.)

### Exercice 2 - Exposer l'application

#### Énoncé

Écrivez le fichier `service.yaml` pour rendre l'application accessible depuis votre navigateur, à l'adresse **http://localhost:30080**.

Votre Service doit :

- s'appeler `citations` ;
- envoyer le trafic vers les Pods de l'exercice 1 ;
- être de type `NodePort` et utiliser le port ouvert à l'étape 3.1 ;
- rediriger le trafic vers le port de l'application.

#### Squelette du fichier

```yaml
apiVersion: v1
kind: Service
metadata:
  name:                 # le nom du Service
spec:
  type:                 # le type de Service
  selector:
                        # le label des Pods vers lesquels envoyer le trafic
  ports:
    - port:             # le port du Service à l'intérieur du cluster
      targetPort:       # le port du conteneur
      nodePort:         # le port ouvert sur les noeuds
```

#### Ce qu'il faut savoir

**Le `selector`.** Un Service ne connaît pas les Pods par leur nom, qui change sans arrêt. Il envoie le trafic à **tous les Pods qui portent un label donné**. Utilisez le même label qu'à l'exercice 1.

**Les trois ports.** Une requête traverse trois ports avant d'arriver à l'application :

```text
Navigateur -> nodePort -> port -> targetPort -> application
        (sur le noeud) (du Service) (du conteneur)
```

| Champ | Rôle | Où trouver la valeur |
| :--- | :--- | :--- |
| `nodePort` | Le port ouvert sur chaque noeud, accessible depuis l'extérieur | Il doit correspondre au port ouvert dans `kind-config.yaml` (entre 30000 et 32767) |
| `port` | Le port du Service à l'intérieur du cluster | Vous pouvez choisir, la valeur habituelle pour le web est 80 |
| `targetPort` | Le port sur lequel le conteneur écoute | Le même que le `containerPort` de l'exercice 1 |

#### Vérification

- La page **http://localhost:30080** s'affiche dans le navigateur, avec le nom du Pod, le noeud et la version en bas.
- La commande suivante affiche une ligne de texte avec le nom du Pod :

```bash
curl http://localhost:30080/api
```

> **Windows** : dans PowerShell, utilisez `curl.exe` au lieu de `curl`.

### Exercice 3 - Résilience

#### Énoncé

Supprimez le Pod de l'application à la main, et observez la réaction de Kubernetes.

#### Ce qu'il faut savoir

**Surveiller en direct.** L'option `-w` (*watch*) garde la commande ouverte et affiche chaque changement en temps réel. Ouvrez un deuxième terminal et lancez :

```bash
kubectl get pods -w
```

Pour arrêter la surveillance, appuyez sur **Ctrl + C**.

**Supprimer un objet.** La commande `kubectl delete` accepte deux façons de désigner ce qu'on supprime :

```bash
kubectl delete <type> <nom>              # par son nom exact
kubectl delete <type> -l <cle>=<valeur>  # tous les objets qui portent ce label
```

Pour trouver le nom exact d'un Pod, lancez `kubectl get pods`.

#### Vérification

Rafraîchissez la page de l'application après la suppression.

#### Questions

1. Que se passe-t-il dans le terminal de surveillance ?
2. Le nom du Pod affiché sur la page a-t-il changé ? Pourquoi ?
3. Quel objet Kubernetes est responsable de ce comportement ?

### Exercice 4 - Mise à l'échelle

#### Énoncé

Faites passer l'application de 1 à 5 réplicas, puis observez comment les requêtes sont réparties entre les Pods.

#### Ce qu'il faut savoir

**Changer le nombre de copies.** Il existe deux façons de faire :

- modifier la valeur de `replicas` dans `deployment.yaml`, puis appliquer de nouveau le fichier ;
- utiliser la commande `kubectl scale`, dont voici la syntaxe générale :

```bash
kubectl scale <type> <nom> --replicas=<nombre>
```

**Voir la répartition.** Le navigateur garde souvent la même connexion ouverte et tombe toujours sur le même Pod. Pour envoyer plusieurs requêtes indépendantes, utilisez une boucle dans le terminal.

Linux :

```bash
for i in $(seq 1 10); do curl -s http://localhost:30080/api; done
```

Windows (PowerShell) :

```powershell
1..10 | ForEach-Object { curl.exe -s http://localhost:30080/api }
```

#### Vérification

- `kubectl get pods -o wide` affiche 5 Pods à l'état `Running`.
- La boucle affiche des noms de Pods différents.

#### Questions

1. Sur quels noeuds les 5 Pods ont-ils été placés ? Quel composant a fait ce choix ?
2. Quel objet répartit les requêtes entre les Pods ?
3. Redescendez à 2 réplicas. Que deviennent les autres Pods ?

### Exercice 5 - Mise à jour et retour arrière

#### Énoncé

**Partie A.** Mettez à jour l'application vers l'image `citations:v2`, en suivant la progression de la mise à jour. La page doit ensuite afficher un bandeau vert et la version `v2`.

**Partie B.** Consultez l'historique des versions du Deployment, puis revenez à la version précédente.

**Partie C (bonus).** Demandez une mise à jour vers l'image `citations:v3`, qui n'existe pas. Observez l'état des Pods et testez l'application. Réparez ensuite la situation.

#### Ce qu'il faut savoir

**Changer l'image d'un Deployment.** La commande `kubectl set image` remplace l'image d'un conteneur. Sa syntaxe générale :

```bash
kubectl set image deployment/<nom-du-deployment> <nom-du-conteneur>=<image>:<tag>
```

Le nom du conteneur est celui que vous avez écrit dans le champ `name` de la section `containers`, à l'exercice 1.

**Suivre et gérer les déploiements.** La famille de commandes `kubectl rollout` regroupe tout ce qui concerne les versions d'un Deployment. Toutes s'écrivent sous la forme `kubectl rollout <sous-commande> deployment/<nom>` :

| Sous-commande | Rôle |
| :--- | :--- |
| `status` | Suit la progression d'une mise à jour en direct |
| `history` | Affiche la liste des versions (révisions) du Deployment |
| `undo` | Revient à la révision précédente |
| `restart` | Recrée tous les Pods, sans changer de version |
| `pause` / `resume` | Met en pause ou reprend une mise à jour |

**Comprendre une erreur.** Quand un Pod ne démarre pas, la commande `kubectl describe pod <nom-du-pod>` affiche tout en bas une section `Events`. Elle explique presque toujours la cause du problème.

Gardez le terminal de surveillance (`kubectl get pods -w`) ouvert pendant tout l'exercice.

#### Questions

1. Pendant la partie A, tous les Pods ont-ils été remplacés en même temps ?
2. Dans la partie C, dans quel état se trouvent les nouveaux Pods ? Que dit la section `Events` de `kubectl describe` ?
3. L'application était-elle encore accessible pendant la partie C ? Comment l'expliquez-vous ?

### Exercice 6 - Configuration avec une ConfigMap et un Secret

#### Énoncé

**Partie A.** Créez une ConfigMap nommée `citations-config` qui contient deux valeurs :

- `TITRE` : le titre affiché en haut de la page ;
- `COULEUR` : la couleur de fond de la page, en code hexadécimal (par exemple `#` suivi de 6 caractères, choisis avec un sélecteur de couleurs).

**Partie B.** Créez un Secret nommé `citations-secret` qui contient le mot de passe de la page d'administration, sous le nom `ADMIN_PASSWORD`.

**Partie C.** Modifiez votre Deployment pour que l'application reçoive toutes les valeurs de la ConfigMap et du Secret sous forme de variables d'environnement. Profitez-en pour passer à 3 réplicas.

**Partie D.** Changez la couleur dans la ConfigMap et appliquez le fichier. Observez la page, puis trouvez comment faire prendre en compte la nouvelle couleur.

**Partie E.** Affichez le contenu de votre Secret avec `kubectl get secret citations-secret -o yaml`. Essayez de retrouver le mot de passe à partir de ce que vous voyez.

#### Squelettes des fichiers

`configmap.yaml` :

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name:                 # le nom de la ConfigMap
data:
                        # une ligne par valeur, sous la forme CLE: "valeur"
```

`secret.yaml` :

```yaml
apiVersion: v1
kind: Secret
metadata:
  name:                 # le nom du Secret
type: Opaque
stringData:
                        # une ligne par valeur, sous la forme CLE: "valeur"
```

#### Ce qu'il faut savoir

**Les noms des clés.** L'application lit des variables d'environnement précises. Vérifiez dans `app.py` les noms utilisés dans les `os.environ.get(...)` : les clés de votre ConfigMap et de votre Secret doivent être écrites **exactement** de la même façon, majuscules comprises.

**ConfigMap ou Secret ?** Les deux fonctionnent de la même façon. La différence : le Secret est prévu pour les informations sensibles. Dans un Secret, le champ `stringData` permet d'écrire la valeur en clair : Kubernetes l'encode lui-même.

**Injecter les valeurs dans le conteneur.** Il existe deux méthodes. Voici un exemple avec une ConfigMap appelée `ma-config`, qui contient une clé `LANGUE` :

```yaml
          # Méthode 1 : une variable à la fois (dans la section env)
          env:
            - name: LANGUE
              valueFrom:
                configMapKeyRef:
                  name: ma-config
                  key: LANGUE

          # Méthode 2 : toutes les clés d'un coup (nouvelle section envFrom)
          envFrom:
            - configMapRef:
                name: ma-config
```

Pour un Secret, le principe est identique : on remplace `configMapKeyRef` par `secretKeyRef`, et `configMapRef` par `secretRef`.

La section `envFrom` se place au même niveau que `env`, dans le conteneur. Les deux sections peuvent coexister.

**Quand l'application lit-elle ses variables ?** Les variables d'environnement sont lues **une seule fois**, au démarrage du conteneur. Pensez-y pour la partie D, et relisez le tableau des sous-commandes `kubectl rollout` de l'exercice 5.

**Le base64.** Le base64 est une façon d'écrire du texte avec un jeu de caractères limité. Ce n'est **pas** un chiffrement : n'importe qui peut le décoder. Sous Linux et macOS :

```bash
echo "<texte-encode>" | base64 -d
```

#### Vérification

- La page affiche votre titre et votre couleur.
- `curl "http://localhost:30080/admin?mdp=mauvais"` affiche « Accès refusé ».
- `curl "http://localhost:30080/admin?mdp=<votre-mot-de-passe>"` affiche « Accès autorisé ».

> **Windows** : dans PowerShell, utilisez `curl.exe` au lieu de `curl`.

Pour vérifier la valeur réellement reçue par un Pod :

```bash
kubectl exec deploy/citations -- printenv COULEUR
```

#### Questions

1. Lors de la partie C, les changements faits à la main dans les exercices précédents (nombre de réplicas, version de l'image) ont-ils été conservés ? Pourquoi ?
2. Pourquoi la nouvelle couleur ne s'affiche-t-elle pas tout de suite à la partie D ?
3. Un Secret Kubernetes est-il vraiment secret ? Que faudrait-il ajouter en production ?

## Récapitulatif des commandes utiles

| Action | Commande | Description |
| :--- | :--- | :--- |
| Construire l'image | `docker build -t citations:v1 --build-arg APP_VERSION=v1 ./app` | Fabrique l'image de l'application |
| Créer le cluster | `kind create cluster --name atelier --config kind-config.yaml` | Lance un cluster de trois noeuds |
| Charger les images | `kind load docker-image citations:v1 citations:v2 --name atelier` | Copie les images dans le cluster |
| Appliquer un fichier | `kubectl apply -f <fichier>.yaml` | Crée ou met à jour des objets |
| Lister | `kubectl get pods -o wide` | Affiche les Pods et leur noeud |
| Surveiller | `kubectl get pods -w` | Affiche les changements en direct |
| Détailler | `kubectl describe pod <nom-du-pod>` | Affiche le détail et les événements |
| Journaux | `kubectl logs <nom-du-pod>` | Affiche les logs d'un Pod |
| Explorer un objet | `kubectl explain deployment.spec` | Décrit les champs disponibles |
| Obtenir de l'aide | `kubectl <commande> --help` | Affiche l'aide et des exemples |
| Supprimer le cluster | `kind delete cluster --name atelier` | Supprime le cluster (vos fichiers et vos images sont conservés) |

## Problèmes fréquents

| Problème | Piste |
| :--- | :--- |
| `docker: command not found` ou erreur de connexion à Docker | Docker n'est pas lancé. Sous Windows et macOS, démarrez Docker Desktop. Sous Linux, vérifiez que vous vous êtes reconnecté après la commande `usermod`. |
| `La commande « build » n'a pas été trouvée` | Le mot `docker` manque au début de la commande. |
| `the Dockerfile cannot be empty` | Le Dockerfile n'a pas été enregistré. Vérifiez son contenu avec `cat app/Dockerfile`. |
| Conteneur en `Exited (0)` juste après son démarrage | `app.py` est vide ou incomplet. Vérifiez-le avec `wc -l app/app.py`, puis reconstruisez l'image. |
| `erreur de syntaxe près du symbole inattendu « newline »` | Vous avez recopié les signes `< >` d'une commande. Remplacez tout le texte entre `< >` par votre valeur. |
| `no such file or directory` pour un fichier `.yaml` | Le fichier n'existe pas dans le dossier courant. Vérifiez avec `ls` que vous êtes bien dans `atelier-k8s`. |
| `kind` ou `kubectl` introuvable sous Windows | Fermez et rouvrez PowerShell après l'installation. |
| Pod en `ErrImagePull` ou `ImagePullBackOff` | L'image n'est pas dans le cluster, ou Kubernetes essaie de la télécharger. Relisez l'étape 3.3 et le champ `imagePullPolicy`. |
| Pod en `CrashLoopBackOff` | L'application plante au démarrage. Consultez `kubectl logs <nom-du-pod>`. |
| Page inaccessible sur le port 30080 | Le cluster a été créé sans `kind-config.yaml`, ou le Service ne trouve pas les Pods. Vérifiez les labels. |
| Le nom du Pod ne change pas dans le navigateur | Le navigateur réutilise la même connexion. Utilisez la boucle de l'exercice 4. |
| Une modification de `app.py` ne s'affiche pas | Reconstruisez l'image, rechargez-la avec `kind load`, puis recréez les Pods. |
| `error converting YAML to JSON` | Erreur d'indentation. Vérifiez qu'il n'y a pas de tabulation. |
| `too many open files` (Linux) | Appliquez la commande de l'étape 1.2 qui augmente les limites du système. |

## Variante avec minikube

Si vous préférez minikube à kind, seules trois commandes changent :

| Action | kind | minikube |
| :--- | :--- | :--- |
| Créer le cluster | `kind create cluster --name atelier --config kind-config.yaml` | `minikube start --nodes 3` |
| Charger les images | `kind load docker-image citations:v1 citations:v2 --name atelier` | `minikube image load citations:v1` puis `minikube image load citations:v2` |
| Accéder à l'application | `http://localhost:30080` | L'adresse donnée par `minikube service citations --url` |

Le fichier `kind-config.yaml` ne sert pas avec minikube.

## Corrigé

[Télécharger le corrigé (.zip)](/420-5G4/fichiers/atelier-k8s-corrige.zip)