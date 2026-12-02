
# Compte rendu TP PetitPanier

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

**Remarque :** Dans ce TP, `kind load` remplace localement l'étape de mise à disposition de l'image. Dans un véritable pipeline CI/CD, cette étape utiliserait un registre d'images avec `docker push`.


### 7.2 — Workflow n8n

**Objectif :** Automatiser l'envoi d'une notification à l'équipe lorsqu'un déploiement de PetitPanier échoue.

**Workflow proposé :**

Webhook GitLab → IF (statut = failed) → Slack (#petitpanier-ops)

**Description des nœuds :**

1. Webhook GitLab : reçoit les informations sur l'état du pipeline CI/CD.
2. IF : vérifie si le déploiement a échoué (statut = failed).
3. Slack : si la condition est vraie, envoie une notification dans le canal #petitpanier-ops. Sinon, le workflow se termine sans envoyer de message.

**Message d'alerte :**

"Échec du déploiement PetitPanier. Le pipeline CI/CD a échoué. Veuillez consulter les logs GitLab pour identifier le problème."

**Sécurité des identifiants :**

Les identifiants et tokens de connexion sont stockés dans les Credentials de n8n et ne sont pas inscrits directement dans le workflow.

### 7.3 — Nettoyage

À compléter.

### Synthèse finale — CI/CD, n8n et nettoyage

À compléter.

