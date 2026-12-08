## À partir de la documentation et de vos tests, schématisez la communication entre votre navigateur et l'application
```
[Navigateur]  --->  localhost:8080
                         │
                         ▼  (tunnel TCP local)
              [Client kubectl port-forward]
                         │
                         ▼  (requête HTTPS / SPDY / WebSocket)
                 [API Server Kubernetes]
                         │
                         ▼  (connexion vers le nœud)
                 [Kubelet du Nœud]
                         │
                         ▼  (réseau local du Pod)
                 [Pod] ──▶ [Conteneur : 8080]
                                  │
                                  ▼
                             [Application]
```

## Que pouvez-vous observer ?
Lors de la suppression d'un pod, le replicaset va automatiquement recréer un nouveau pod

## Pourquoi créer un service qu'on expose ?
On crée un Service et on l'expose afin d'obtenir un point d'entrée réseau stable (adresse IP fixe et nom DNS) accessible depuis l'extérieur du cluster (via un type NodePort ou LoadBalancer), sans dépendre des adresses IP éphémères des Pods

## Schématisez dans un nouveau schéma, la communication entre votre navigateur et l'application.
```
[Navigateur]  --->  http://localhost:<port-hôte>
                         │
                         ▼  (tunnel TCP local)
          [Client kubectl port-forward svc/<nom-du-svc>]
                         │
                         ▼  (requête HTTPS / tunnel vers le cluster)
                 [API Server Kubernetes]
                         │
                         ▼  (point d'entrée stable / VIP)
              [Service : <nom-du-svc>]
               /         │          \
              /  (Load Balancing)    \
             ▼           ▼            ▼
         [Pod 1]      [Pod 2]      [Pod 3]   <── Gérés par le ReplicaSet
        (App :port)  (App :port)  (App :port)      (3 instances jetables)
```