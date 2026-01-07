# TP3 — Déploiement Kubernetes

Ce dépôt contient les fichiers nécessaires pour déployer une application simple sur Kubernetes.

## Les commandes kubernetes

![Create a kubernetes deployment from a Docker image](img/img1.png)
![Expose HTTP and HTTPS route using NodePort](img/img2.png)
![Résultat](img/img3.png)

## Explication du fichier Kubernetes YAML

un manifeste YAML décrit des objets Kubernetes (ex. `Deployment`, `Service`).
Au lieu de taper les commandes,le fichier yaml lance automatiquement le deployment et le service une fois configuré.

- **Champs principaux** : `apiVersion`, `kind`, `metadata` (nom, labels), `spec`.
- **Deployment** : `replicas`, `selector`, `template` (pod `metadata` + `spec`), `containers` (`name`, `image`, `ports`, `env`).
- **Service** : `type` (ClusterIP / NodePort / LoadBalancer), `ports` (port → targetPort), `selector`.
