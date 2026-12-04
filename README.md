# kubernetes-workshop-2

# Partie 0

## 0.1

`minikube start -p tp2 --nodes 2`

`kubectl get nodes -o wide`

`kubectl get nodes -o jsonpath='{.items[*].spec.podCIDR}'` -> [source](https://codemia.io/knowledge-hub/path/how_do_you_find_the_cluster_service_cidr_of_a_kubernetes_cluster)

`kubectl get all -n kube-system`

![](assets/0-1.png)

### Questions
- **coredns** sert au DNS interne du cluster, **etcd** sert de base de données KV distribuée au cluster et stocke les états, **kindnet** est le plugin CNI par défaut de minikube et gère le réseau des pods, **kube-apiserver** sert de point d'entrée unique pour l'API et pour utiliser kubectl par exemple, **kube-controller-manager** surveille l'état voulu et actuel des replicasets, statefulsets et autres composants équivalents pour les maintenir, **kube-proxy** gère les règles crées par les Services pour transférer le trafic, **kube-scheduler** choisit simplement les noeuds où déployer chaque Pod, **storage-provisioner** est rajouté par *minikube* pour créer automatiquement les PV.
- Le plugin CNI utilisé correspond au Pod **kindnet** et il est sur chaque noeud pour pouvoir accéder et rediriger le traffic entre les Pods quel que soit le noeud où ils sont déployés.
- Non, `kubectl get pods -A | grep kubelet` ne renvoie rien et en exécutant `docker exec -it [id-du-container] systemctl status kubelet` on a bien l'état d'un service, ce qui signifie que **kubelet** tourne en service sur chaque noeud.

![](assets/0.1-2.png)

## 0.2

Pour créer le namespace, le manifest est [ns.yml](ns.yml) et la commande `kubectl apply -f ns.yml`.

Pour en faire le namespace par défaut utilisé : `kubectl config set-context --current --namespace=tp2` et pour le vérifier : `kubectl config view --minify | grep namespace:`.

![](assets/0.2-1.png)

### Questions

- Cette information est stockée dans le fichier *config*, qui peut se trouver à 3 emplacements différents surveillés par kubectl dans l'ordre expliqué par cet output du `--help` :
![](assets/0.2-2.png)
Généralement et nativement, les outils qui génèrent les confis les places dans le 3ème.

# Partie 1

## 1.1

Pour générer le manifest d'un Pod *nginx* sans écrire de YAML, je le lance via `kubectl run web --image=nginx:1.27` et le récupère en local via `kubectl get pod web -o yaml > 01-pod-web.yml`.

![](assets/1.1-1.png)

On suit le même principe pour le déploiement *web-deploy* :

![](assets/1.1-2.png)

