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

## Que se passe-t-il ? (liveness prob)
Aller sur le localhost:8080 pour voir la page du pod et aller sur la page liveness
Lorsque le code de retour de la livenessProbe passe en erreur sur /healthy, Kubernetes effectue 3 vérifications espacées de 10 secondes (periodSeconds: 10, failureThreshold: 3). Au bout de 3 échecs consécutifs (~30 s), le kubelet tue et redémarre le conteneur : dans kubectl get pods -w, le Pod garde le même nom mais son compteur RESTARTS augmente. Ce redémarrage coupe la session port-forward et réinitialise kuard à son état sain par défaut (200 OK)

## Quelle est la qualité de service de votre pod (QoS) ? Comment peut-on en être sûr (trouver via kubectl le paramètre qui contient cette information)
`kubectl describe pod <nom-du-pod>` est regardé la ligne QoS Class si elle est a *Guaranteed*

## Allouez de la mémoire jusqu'à dépasser la limite. Que constatez vous dans kuard et dans Kubernetes ?
Le conteneur est tué par manque de mémoire (OOMKilled), le compteur RESTARTS du Pod augmente (et le statut peut passer par OOMKilled ou CrashLoopBackOff si l'erreur se répète).