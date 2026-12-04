# Rendu — Atelier Kubernetes

**Nom / Prénom :** REMONNAY Max
**Groupe :** RS3

---

## Exercice 1 — Cluster

1. Combien de nœuds affiche `kubectl get nodes` ? Quel est le rôle de chacun ?
   > Le cluster possède 3 nœuds :
   > - k3d-lab-server-0 : control plane, chargé de gérer le cluster et son état.
   > - k3d-lab-agent-0 : worker, chargé d'exécuter les applications.
   > - k3d-lab-agent-1 : worker, chargé d'exécuter les applications.
   >
   > Les trois nœuds sont Ready. Le control plane peut également héberger des pods.

2. Que montre `docker ps` ? Qu'est-ce qu'un « nœud » dans k3d, concrètement ?
   > La commande affiche les conteneurs Docker en cours d'exécution.
   > Dans k3d, chaque nœud Kubernetes est un conteneur Docker
   > exécutant k3s. Un conteneur supplémentaire joue le rôle
   > de load balancer.

## Exercice 2 — Premier déploiement

3. Quels objets Kubernetes ont été créés par `kubectl create deployment` ?
   > Un Deployment, un ReplicaSet et un Pod.
   > Le Deployment gère l'état souhaité de l'application,
   > le ReplicaSet maintient le nombre de pods souhaité
   > et le Pod exécute le conteneur Nginx.
   > La commande kubectl expose crée ensuite un Service.

4. Vous avez supprimé le pod `web-...` : que s'est-il passé, et pourquoi ?
   > Le pod web-68d995574f-69jnm a été supprimé.
   > Kubernetes a automatiquement créé un nouveau pod
   > web-68d995574f-b426b, qui est passé à l'état Running.
   > Le ReplicaSet maintient automatiquement le nombre de
   > réplicas défini dans le Deployment.

## Exercice 3 — Modifier un conteneur en direct

5. Après suppression du pod, votre message « Bienvenue... » a-t-il survécu ? Pourquoi ?
   > Non, car la modification a été effectuée directement
   > dans le système de fichiers du conteneur.
   > Le nouveau pod est recréé à partir de l'image Nginx
   > d'origine, sans les modifications précédentes.

6. Pourquoi le `port-forward` a-t-il cessé de fonctionner après la suppression du pod ?
   > Le port-forward établit une connexion vers un pod précis,
   > même lorsque la commande cible un Service.
   > Lorsque ce pod est supprimé, la connexion est interrompue.
   > Il faut relancer la commande pour établir une nouvelle connexion.

## Exercice 4 — Déclaratif

7. Quelle différence entre `kubectl create` et `kubectl apply` ?
   > kubectl create permet de créer une nouvelle ressource.
   > kubectl apply permet de créer ou de mettre à jour une
   > ressource en fonction de l'état souhaité décrit dans un
   > manifeste YAML.
   > Cette approche permet de versionner et de reproduire
   > la configuration du cluster.

8. À quoi sert le `selector` d'un Service ? Que se passe-t-il s'il ne correspond à aucun pod ?
   > Le selector permet au Service d'identifier les pods
   > vers lesquels rediriger le trafic en fonction de leurs labels.
   > Si aucun pod ne correspond au selector, le Service
   > ne dispose d'aucun endpoint correspondant et ne peut
   > pas transmettre les requêtes à l'application.

## Exercice 5 — Scaling & mises à jour

9. Sur quels nœuds se trouvent vos 3 réplicas ? Collez la sortie de `kubectl get pods -l app=site -o wide`.

   > Lors du scaling initial, les trois réplicas étaient
   > répartis sur les trois nœuds du cluster :
   > - k3d-lab-agent-0
   > - k3d-lab-agent-1
   > - k3d-lab-server-0
   >
   > Cette répartition a évolué lors des opérations de maintenance.

   Sortie enregistrée lors du scaling :

   ```
   NAME                    READY   STATUS    RESTARTS   AGE   IP          NODE               NOMINATED NODE   READINESS GATES
   site-5b8fcb4b8b-n6qxc   1/1     Running   0          23s   10.42.1.5   k3d-lab-server-0   <none>           <none>
   site-5b8fcb4b8b-qnjcc   1/1     Running   0          23s   10.42.0.7   k3d-lab-agent-0    <none>           <none>
   site-5b8fcb4b8b-s9h5r   1/1     Running   0          81s   10.42.2.8   k3d-lab-agent-1    <none>           <none>
   ```

10. Avec l'image `nginx:9.99`, quel statut avait le pod ? Quelle commande vous a donné la cause ?
    > Le pod site-5db7b787cc-d8qdb est passé successivement
    > aux états ErrImagePull et ImagePullBackOff.
    > Les commandes kubectl describe pods -l app=site
    > et kubectl get events --sort-by=.lastTimestamp
    > ont permis d'identifier la cause : l'image nginx:9.99
    > n'existe pas dans le registre Docker Hub.

11. Pendant la panne, le site restait-il accessible ? Pourquoi ?
    > Oui. Les tests avec curl sur localhost:8080 et depuis
    > le Deployment web ont retourné correctement la page HTML.
    > Kubernetes a conservé les anciens pods fonctionnels
    > utilisant nginx:1.28 pendant l'échec du Rolling Update.
    > La commande kubectl rollout undo deploy/site a ensuite
    > permis de revenir à la version fonctionnelle.

## Exercice 6 — Portainer & Mario

12. URL publique de votre Mario :
    > https://jubilant-palm-tree-5wrrrg5qg6wcv647-8585.app.github.dev/

13. Retrouvez le Deployment `mario` en ligne de commande. Portainer et `kubectl` parlent-ils au même composant ? Lequel ?
    > La commande kubectl get deploy mario -o yaml permet
    > de retrouver le Deployment mario et sa configuration.
    > Le pod mario-5cfb955858-bpq2t est opérationnel.
    > Portainer et kubectl communiquent tous les deux avec
    > le Kubernetes API Server.
    > Portainer fournit une interface graphique tandis que
    > kubectl fournit une interface en ligne de commande.

## Bonus (facultatif)

14. Bonus réalisés et remarques :

    > **Bonus A — Ingress**
    >
    > Un Ingress utilisant Traefik a été configuré afin
    > d'accéder au site depuis le port 8081.
    > Après suppression d'un pod, le site est resté accessible
    > grâce aux autres réplicas disponibles.
    >
    > **Bonus B — Probes et ressources**
    >
    > Une readinessProbe HTTP a été configurée sur le port 80.
    > Les ressources suivantes ont été définies :
    > - CPU demandé : 50m.
    > - CPU maximal : 100m.
    > - Mémoire demandée : 32 Mi.
    > - Mémoire maximale : 64 Mi.
    >
    > En configurant temporairement la probe sur /nope,
    > le nouveau pod est resté Running mais non Ready.
    > Il n'était donc pas utilisé pour recevoir le trafic.
    > Après correction du chemin, le Deployment est redevenu
    > entièrement opérationnel.
    >
    > **Bonus C — Maintenance d'un nœud**
    >
    > La commande kubectl drain a permis de placer
    > k3d-lab-agent-0 en maintenance.
    > Les pods ont été évincés puis recréés sur les autres nœuds.
    > La commande kubectl uncordon a ensuite réactivé le nœud.
    > Les pods existants ne sont pas revenus automatiquement
    > sur le nœud réactivé.
    >
    > **Bonus D — Namespace prod**
    >
    > Un namespace prod a été créé.
    > Les manifestes du site y ont été déployés.
    > Le namespace contient son propre Deployment, son Service,
    > sa ConfigMap et ses trois réplicas opérationnels.
    > Les ressources sont distinctes de celles du namespace default.

---

**Score obtenu avec `./scripts/check.sh` :** 18 / 18

