# Compte rendu — Partie B (paliers 3 et 4) — Hugo

Fichiers livrés : `compose.yaml`, `k8s/deployment.yaml`, `k8s/service.yaml`
(le `Dockerfile` et `index.html` viennent de la partie A).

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
