
# Compte rendu TP PetitPanier
Fichiers livrés : `compose.yaml`, `k8s/deployment.yaml`, `k8s/service.yaml`
(le `Dockerfile` et `index.html` viennent de la partie A).
## Palier 1

1.1 : Le bloc Client, c’est la commande docker sur mon PC, et le bloc Server, c’est le moteur qui fait tourner les conteneurs ; si le Server est absent, c’est que Docker Desktop ou le démon ne répond plus.

1.2 : Dans -p 8080:80, 8080 est le port sur ma machine et 80 est le port dans le conteneur.

1.3 : Pour moi, l’image c’est le modèle qu’on garde sur le disque (nginx:alpine avec docker image ls), et le conteneur c’est l’instance lancée avec docker run (j’ai vu les logs et hostname dans essai, puis après docker rm le conteneur a disparu mais l’image est restée).

Défi Palier 1 : Je ne peux pas mettre les deux nginx sur 8081 parce qu’un seul service à la fois peut utiliser ce port sur mon PC, donc j’ai utilisé 8081 et 8082.

## Palier 2

2.2 :Non, EXPOSE 8080 ne suffit pas pour ouvrir la page dans le navigateur, car ça indique seulement le port utilisé dans le conteneur ; pour y accéder depuis mon PC, il faut aussi publier le port avec -p, par exemple docker run -p 8080:8080

2.3 :Le point à la fin de docker build indique le dossier où se trouvent le Dockerfile et index.html, c’est là que Docker construit l’image.
On met 8080:8080 parce que notre nginx écoute en 8080 dans le conteneur, pas en 80 comme l’image du palier 1.

2.4 :Après le build, la page affichait encore la 1.0 parce que le conteneur petitpanier tournait toujours avec l’image 1.0, et construire la 2.0 ne change pas un conteneur déjà lancé.

Defi Palier2:Pour passer à la 2.0, j’ai utilisé : docker stop petitpanier, docker rm petitpanier, puis docker run --name petitpanier -d -p 8080:8080 petitpanier:2.0

J'ai relancé docker build sans rien modifier : l’étape COPY est en CACHED et le build dure environ 1,6 s, parce que Docker réutilise les couches déjà calculées ; la première fois dans mon extrait (1,2 s), c’était surtout le FROM en cache et le COPY qu’il fallait refaire.

## Palier 3 — Compose

### Commandes
```bash
docker compose config          # validation du fichier, aucune erreur
docker compose up -d
docker compose ps              # relancé après 15 s → Up (healthy)
docker compose logs
docker network ls              # réseau petitpanier_default
docker run --rm --network petitpanier_default busybox wget -qO- http://app:8080        # OK : HTML
docker run --rm --network petitpanier_default busybox wget -qO- http://localhost:8080  # Connection refused
docker compose down
```

**3.2 :** `Up` signifie seulement que le processus du conteneur tourne ; `Up (healthy)` signifie que l'application répond réellement à la vérification de santé. La différence vient du bloc `healthcheck:` (ligne `test: ["CMD", "wget", "-qO-", "http://localhost:8080/"]`), exécuté toutes les 10 s.

**3.3 :** Dans le conteneur busybox, `localhost` désigne busybox lui-même, pas le site : chaque conteneur a sa propre pile réseau, et rien n'écoute sur le port 8080 de busybox → `Connection refused`. `app` est le nom du service Compose, résolu par le DNS interne du réseau `petitpanier_default` vers l'IP du conteneur du site.

**Défi 3 :** service `stats` ajouté (nginx:alpine, 8082:80).
`docker compose exec stats wget -qO- http://app:8080` renvoie le HTML de PetitPanier : les deux services sont sur le même réseau et se joignent par leur nom.

## Palier 4 — Premier déploiement Kubernetes

### Commandes
```bash
kind create cluster --name petitpanier
kubectl config current-context        # kind-petitpanier
kubectl get nodes                     # petitpanier-control-plane Ready
kind load docker-image petitpanier:1.0 --name petitpanier
kind load docker-image petitpanier:2.0 --name petitpanier

kubectl apply -f k8s/
kubectl rollout status deployment/petitpanier
kubectl get deploy,pods,svc           # 1 Pod Running 1/1
kubectl get endpoints petitpanier     # une IP:8080
kubectl port-forward service/petitpanier 8080:8080   # terminal 2 → "Version 1.0"
```

**4.1 :** Le nœud kind est lui-même un conteneur avec son propre runtime (containerd) : il ne voit pas les images stockées dans le Docker de la machine. `kind load` les copie dans le nœud. En entreprise, on pousse l'image dans un registre (Docker Hub, GitLab Registry, Harbor, ECR/ACR…) et le cluster la télécharge (pull) depuis ce registre.

**4.2 :** Le label `app: petitpanier` est l'étiquette qui relie les objets : le Deployment (via `selector.matchLabels`) reconnaît les Pods qu'il gère, et le Service (via `selector`) choisit les Pods vers lesquels envoyer le trafic. Si le selector du Service était différent, il ne trouverait aucun Pod : liste d'endpoints vide, site injoignable alors que les Pods sont Running (cf. panne promo-3).

**4.3 :** L'adresse dans ENDPOINTS est l'IP interne du Pod suivie du port cible (ex. `10.244.0.5:8080`) : c'est là que le Service redirige le trafic. Le Service est de type `ClusterIP`, accessible uniquement depuis l'intérieur du cluster ; `port-forward` crée un tunnel temporaire depuis notre poste (localhost:8080) jusqu'au Service. En production, on utiliserait un Ingress / LoadBalancer.

**Défi 4 :** `kubectl describe pod <pod>` → section Events :
- **Scheduled** : le scheduler a choisi un nœud pour le Pod ;
- **Pulled / « already present on machine »** : l'image est déjà sur le nœud (grâce à `kind load` + `IfNotPresent`), pas de téléchargement ;
- **Created** : le runtime a créé le conteneur `web` ;
- **Started** : le conteneur est lancé (il devient Ready après succès de la readinessProbe).

## Points de contrôle
- [x] `docker compose config` sans erreur
- [x] `docker compose ps` → healthy
- [x] Explication du piège `localhost`
- [x] Cluster `kind-petitpanier` actif
- [x] Pod Running 1/1
- [x] Service avec un endpoint
- [x] Site affiché via port-forward

## Palier 5 — Piloter Kubernetes

### 5.1 — Passer à 3 exemplaires

Le déploiement PetitPanier dispose de 3 Pods opérationnels.

**Résultat observé :**
- Deployment : `petitpanier`
- READY : `3/3`
- UP-TO-DATE : `3`
- AVAILABLE : `3`
- Pods : 3 en état `Running`, avec `1/1` conteneur prêt et `0` redémarrage.

**Conclusion :** le déploiement fonctionne avec 3 réplicas disponibles. La répartition sur différents nœuds reste à vérifier avec `kubectl get pods -o wide`.

### 5.2 — Auto-réparation Kubernetes

Les trois Pods observés sont opérationnels et ne présentent aucun redémarrage.

Cependant, les résultats transmis ne montrent pas directement la suppression d'un Pod et sa recréation automatique.

**Explication :** Kubernetes utilise un ReplicaSet pour maintenir l'état désiré. Si un Pod est supprimé, Kubernetes en crée automatiquement un autre pour conserver les 3 réplicas demandés.

**Preuve de l'auto-réparation :** à compléter avec les résultats de l'exercice 5.2.

### 5.3 — Mise à jour et rollback

L'historique du déploiement affiche deux révisions :

| Révision | CHANGE-CAUSE |
|---|---|
| 2 | none |
| 3 | none |

Deux ReplicaSets sont présents :
- `petitpanier-68bcc7f5c5` : 3 réplicas actifs.
- `petitpanier-b48fc8b5d` : 0 réplica actif.

**Conclusion :** plusieurs révisions du déploiement existent. Le retour effectif de la version 2.0 à la version 1.0 reste à confirmer par les preuves de l'exercice.

Dans `kubectl set image deployment/petitpanier web=petitpanier:2.0`, `web` désigne le nom du conteneur dont on modifie l'image.

---

## Palier 6 — Diagnostic Kubernetes

### État général du déploiement

Les résultats transmis montrent que l'application PetitPanier est opérationnelle :

- Deployment : `petitpanier`
- READY : `3/3`
- UP-TO-DATE : `3`
- AVAILABLE : `3`
- Pods : 3 en état `Running`.
- RESTARTS : `0` pour les trois Pods.

### Vérification du service

Commande de contrôle : `kubectl get endpoints petitpanier`

**Résultat :**

```text
NAME          ENDPOINTS
petitpanier   10.244.0.13:8080,10.244.0.14:8080,10.244.0.15:8080
```

Le service PetitPanier possède trois endpoints correspondant à trois adresses de Pods sur le port 8080.

**Conclusion :** le déploiement principal est opérationnel et le service dispose de trois endpoints. En revanche, ces résultats ne prouvent pas encore la résolution des trois pannes demandées dans le Palier 6.

## Palier 6 — Diagnostic Kubernetes

### Tableau de diagnostic

| Panne | Symptôme | Hypothèse | Commande de preuve et résultat | Correction |
|---|---|---|---|---|
| promo-1 | Pod en `ImagePullBackOff` (0/1) | Image introuvable à cause d'un tag incorrect (`petitpanier:1.O`) ou d'une image absente du nœud kind | `kubectl describe pod <pod-promo-1>` : erreur de récupération de l'image | Corriger le tag en `petitpanier:1.0`, charger l'image dans kind si nécessaire, puis réappliquer le manifeste |
| promo-2 | Pod en `CrashLoopBackOff`, avec augmentation des redémarrages | La commande du conteneur affiche une erreur concernant `PROMO_CODE`, puis se termine avec `exit 1` | `kubectl logs <pod-promo-2> --previous` : message `ERREUR : variable PROMO_CODE absente` | Corriger la commande dans `pannes/panne-2.yaml` pour permettre au serveur de démarrer, puis réappliquer le manifeste |
| promo-3 | Pods `Running` (1/1), mais Service inaccessible | Le sélecteur `app: promo-three` ne correspond pas au label `app: promo-3` des Pods | `kubectl get endpoints promo-3` : aucun endpoint (`<none>`) | Modifier le sélecteur en `app: promo-3`, puis réappliquer le manifeste |

### Preuves du Palier 6

**Promo-1 — Pod opérationnel après correction**

![Preuve promo-1](preuves/palier6/promo1-correction.png.jpeg)

**Promo-2 — Erreur BackOff**

![Preuve promo-2](preuves/palier6/promo2-erreur.png.jpeg)

**Promo-2 et Promo-3 — Vérification après correction**

![Vérification](preuves/palier6/verification-promo2-promo3.png.jpeg)

**Promo-3 — Deux endpoints disponibles**

![Preuve promo-3](preuves/palier6/promo3-endpoints.png.jpeg)

**Question 6.2 — Pourquoi utiliser --previous ?**

Sans `--previous`, `kubectl logs` affiche les logs du conteneur courant, qui peuvent être vides après un redémarrage. L'option `--previous` permet de consulter les logs de l'instance précédente du conteneur afin d'identifier la cause du crash.

**Question 6.3 — Pourquoi les Pods sont Running, mais le site inaccessible ?**

Les Pods sont bien en fonctionnement, mais le sélecteur du Service (`app: promo-three`) ne correspond pas au label des Pods (`app: promo-3`). Le Service ne trouve donc aucun endpoint vers lequel diriger les requêtes. La correction consiste à aligner le sélecteur du Service avec les labels des Pods.



## Palier 7 — Automatiser

### 7.1 — Pipeline CI/CD

L'objectif est d'automatiser les étapes de construction, de vérification et de déploiement de l'application PetitPanier.

| Étape | Commande reprise du TP | Si cette étape échoue |
|---|---|---|
| Build | `docker build -t petitpanier:1.0 .` | L'image Docker n'est pas construite. |
| Test | `docker compose ps` | Si l'application n'est pas healthy, la publication est bloquée. |
| Publish | `kind load docker-image petitpanier:1.0 --name petitpanier` | L'image n'est pas disponible dans le cluster local. |
| Deploy | `kubectl apply -f k8s/` | L'application n'est pas correctement déployée sur Kubernetes. |

**Question 7.1 : Pourquoi utiliser l'identifiant du commit plutôt que latest ?**

L'identifiant du commit permet d'identifier précisément chaque version d'une image Docker. Contrairement à `latest`, il garantit la traçabilité et facilite le retour à une version précédente en cas de problème, comme lors du rollback du palier 5.3.


### 7.2 — Workflow n8n

**Objectif :** Automatiser l'envoi d'une notification à l'équipe lorsqu'un déploiement de PetitPanier échoue.

**Workflow proposé :**

Webhook GitHub → IF (statut = failed) → Slack (#petitpanier-ops)

**Description des nœuds :**

1. Webhook GitHub : reçoit les informations sur l'état du pipeline CI/CD.
2. IF : vérifie si le déploiement a échoué (statut = failed).
3. Slack : si la condition est vraie, envoie une notification dans le canal #petitpanier-ops. Sinon, le workflow se termine sans envoyer de message.

**Message d'alerte :**

"Échec du déploiement PetitPanier. Le pipeline CI/CD a échoué. Veuillez consulter les logs GitLab pour identifier le problème."

**Sécurité des identifiants :**

Les identifiants et tokens de connexion sont stockés dans les Credentials de n8n et ne sont pas inscrits directement dans le workflow.

### 7.3 — Nettoyage

Les ressources Kubernetes et le cluster local
PetitPanier ont été supprimés.

Commandes exécutées :
- kubectl delete -f k8s/
- kind delete cluster --name petitpanier
- kind get clusters
- docker compose down

Résultat : le cluster petitpanier n'apparaît
plus dans la liste des clusters kind.

![Preuve du nettoyage](preuves/palier7/palier7-nettoyag.png)

### Synthèse finale — CI/CD, n8n et nettoyage

Ce TP nous a permis de découvrir les principales étapes du déploiement et de l'automatisation d'une application avec Docker, Docker Compose et Kubernetes.

**1. Automatisation avec CI/CD**

Nous avons identifié les quatre étapes principales d'un pipeline CI/CD : build, test, publish et deploy.

- **Build :** construire une image Docker de l'application PetitPanier.
- **Test :** vérifier le bon fonctionnement de l'application avant son déploiement.
- **Publish :** rendre l'image disponible pour l'environnement de déploiement, notamment avec `kind load` dans notre cluster local.
- **Deploy :** déployer l'application sur Kubernetes à l'aide de `kubectl apply -f k8s/`.

L'utilisation d'un identifiant de commit Git pour taguer les images permet d'assurer la traçabilité des versions et de faciliter le retour en arrière (rollback) en cas de problème.

**2. Automatisation des alertes avec n8n**

Nous avons conçu un workflow n8n permettant d'alerter automatiquement l'équipe DevOps lorsqu'un pipeline de déploiement échoue.

Le workflow proposé est le suivant :

**Webhook GitHub → IF (statut = failed) → Notification Slack (#petitpanier-ops)**

Cette automatisation permet de détecter les échecs et de prévenir rapidement l'équipe afin qu'elle puisse intervenir.

Les identifiants et tokens d'accès doivent être conservés dans le gestionnaire sécurisé des credentials de n8n et non directement dans le code source.

**3. Nettoyage de l'environnement**

Le nettoyage du cluster Kubernetes local a été préparé à travers les commandes suivantes :

```bash
kubectl delete -f k8s/
kind delete cluster --name petitpanier
kind get clusters
docker compose down
```

Ces commandes permettent de supprimer les ressources Kubernetes, de détruire le cluster local et d'arrêter les éventuels services Docker Compose, tout en conservant les fichiers du projet et les images Docker.

La vérification finale consiste à s'assurer que le cluster `petitpanier` n'apparaît plus dans le résultat de `kind get clusters`.

**4. Bilan général**

Ce TP nous a permis de comprendre le cycle de vie d'une application conteneurisée, depuis la création de son image Docker jusqu'à son déploiement dans Kubernetes.

Nous avons également étudié la gestion de plusieurs réplicas, l'auto-réparation des Pods, les mises à jour, les rollbacks et le diagnostic des pannes.

Enfin, le Palier 7 nous a permis de comprendre comment intégrer ces opérations dans un pipeline CI/CD et comment utiliser n8n pour automatiser la surveillance des déploiements.

**Conclusion :** l'association de Docker, Kubernetes, CI/CD et n8n contribue à rendre les déploiements plus reproductibles, plus fiables et plus faciles à superviser, tout en réduisant les interventions manuelles.
