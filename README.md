# kubernetes-workshop-2

BONNAIRE Lucas

[Lien vers le Git](https://github.com/CORT1N/kubernetes-workshop-2.git)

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

Pour créer le namespace, le manifest est [00-namespace.yml](00-namespace.yml) et la commande `kubectl apply -f ns.yml`.

Pour en faire le namespace par défaut utilisé : `kubectl config set-context --current --namespace=tp2` et pour le vérifier : `kubectl config view --minify | grep namespace:`.

![](assets/0.2-1.png)

### Questions

- Cette information est stockée dans le fichier *config*, qui peut se trouver à 3 emplacements différents surveillés par kubectl dans l'ordre expliqué par cet output du `--help` :
![](assets/0.2-2.png)
Généralement et nativement, les outils qui génèrent les confis les places dans le 3ème.

# Partie 1

## 1.1

Pour générer le manifest d'un Pod *nginx* sans écrire de YAML, je le lance via `kubectl run web --image=nginx:1.27 --dry-run=client -o yaml > 01-pod-web.yml`.

J'avais d'abord réellement déployé sans le **dry-run** et ensuite `kubectl get` le manifest, mais il contenait des metadatas provenant du cluster provoquant des erreurs dans la suite du TP, je suis donc passé sur une génération du YAML locale pour éviter ces champs inutiles et bloquants.

On suit le même principe pour le déploiement *web-deploy* avec `kubectl create deployment web-deploy --image=nginx:1.27 --replicas=3 --dry-run -o yaml > 02-deployment-web.yml`.

## 1.2

Impératif : on ordonne à Kubernetes de **créer** le Pod via `kubectl create -f 01-pod-web.yml` et il tombera en erreur à la seconde tentative car il n'a aucun point de comparaison.

![](assets/1.2-1.png)

Déclaratif : on ordonne à Kubernetes de **comparer** le fichier qu'on lui donne avec ce qui tourne sur le cluster via `kubectl apply -f 01-pod-web.yml` et de cette manière, il ne tombera pas en erreur car il aura un point de comparaison sur lequel se baser pour soit prévenir l'administrateur que rien n'est à changer soit faire les modifications nécessaires.

![](assets/1.2-2.png)

Après l'ajout d'un label, l'API nous montre que sa déclaration a été modifiée mais que le pod n'a pas redémarré (un label ne le nécessite pas) :

![](assets/1.2-3.png)

### Questions

- L'approche impérative ordonne comme son nom l'indique au cluster sans lui donner de valeur de comparaison tandis que l'approche déclarative donne le même ordre en donnant le fichier comme état cible de la ressource voulue.
- L'approche déclarative et recommandée en production car ces fichiers deviennent la source de vérité et valeur de référence, peut être versionnés et permettent le travail en équipe sur une infrastructure Kubernetes.
- Comme dit ci-dessus, le versioning permet de travailler en équipe, mais surtout de retrouver très facilement un état antérieur en réappliquant un précédent commit.

# Partie 2

## 2.1

![](assets/2.1-1.png)

![](assets/2.1-2.png)

### Questions

- On voit le port 80 en écoute depuis *writer* alors que nginx tourne dans un autre container car dans un Pod, les containers partagent le même **namespace réseau**
- Le Pod a une seule IP si l'on exclut localhost. Celle d'*eth0* appartient au Pod et est partagée par ses containers.
- Si 2 containers du même Pod veulent écouter sur le même port, le plus "rapide" allouera le port mais le second entrera en erreur et le Pod finira par passer en **CrashLoopBackOff**.
- On ne peut pas déployer 5 nginx avec 1 seul writer avec ce Pod, il y en aura forcément 5-5. Il n'existe aucun moyen de répliquer 1 container précis d'un Pod. Cela fonctionnerait quand même en donnant `replicas=5` mais ça multiplierait les *emptyDir* et les writer qui y écrivent, ce qui serait inutile. La "règle d'or" se traduit donc par : il faut absolument éviter de regrouper des containers dans un même Pod sauf s'ils sont fortement couplés.

## 2.2

![](assets/2.2-1.png)

![](assets/2.2-2.png)

![](assets/2.2-3.png)

J'ai changé la commande exécutée par l'initContainer par ça : `command: ["sh", "-c", "echo 'je plante'; exit 1"]`

![](assets/2.2-4.png)

### Questions

- Sans erreur, le Pod se met en *Init:0/1* puis *PodInitializing* puis *Running* et avec erreur il passe après la première étape en *Init:Error* puis *Init:CrashLoopbackOff* puis il recommence un cycle.
- Non, le container nginx n'a jamais démarré car il loop sur l'erreur de l'initContainer avant.
- Charger des fichiers avant le démarrage ou arranger des droits d'écriture sur un répertoire peuvent être une utilité propre à l'initContainer.

# Partie 3

## 3.1

![](assets/3.1-1.png)

![](assets/3.1-2.png)

![](assets/3.1-3.png)

### Questions

- Seule la première des 3 commandes filtrées par label est *equality-based* (=), les deux autre sont *set-based* (keywords).
- Les labels servent à relier les objets Kubernetes entre eux, en modifier peut donc modifier le comportement des applications et du cluster. Une autre commande, nécessitant d'ailleurs un argument pour en écraser représente donc un garde-fou à mon avis.

![](assets/3.1-4.png)

## 3.2

![](assets/3.2.png)

### Questions

- Premièrement, quand on supprime un pod un nouveau est Scheduled. Ensuite, on peut déduire que le Pod supplémentaire a été intégré aux cibles du Replicaset mais la cible étant 3 replicas, il a donc supprimé celui qui était de trop. Ensuite, en retirant le label cible d'un des Pods, il est sorti du Replicaset, toujours nécessitant 3 replicas donc il a recréé un Pod qu'il considérait manquant.
- Le Pod dont on a retiré le label n'est plus surveillé par le Replicaset donc il est vivant "seul", s'il est supprimé il ne sera pas remplacé.
- On ne crée jamais de Replicaset directement car il ne sait faire que N pods en vie, il ne sait pas modifier leur comportement comme le fait un Deployment.

# Partie 4

## 4.1

![](assets/4.1.png)

### Questions

- *maxSurge* représente le nombre maximum de Pods supplémentaires/temporaires à déployer durant une mise à jour par exemple, *maxUnavailable* représente le nombre maximum de Pods pouvant être indisponibles durant une mise à jour par exemple.
- Ne pas définir de *limits* veut dire permettre à l'application d'allouer toutes les ressources du noeud sur lequel elle est déployée.

## 4.2

![](assets/4.2.png)

### Questions

- Il y a maintenant 2 Replicaset et l'ancien est conservé pour garder le template en mémoire, ce qui rend possible un `kubectl rollout undo`.
- Le cycle représente : création d'un nouveau Pod, attente de son readinessProbe, suppression d'un des anciens, et ce cycle se répète autant de fois que de Pods nécessaires au Replicaset.

## 4.3

![](assets/4.3-1.png)

1. Les pods qui étaient déjà présents sont restés en *Running* et le premier nouveau Pod visant à atteindre l'état voulu de la nouvelle révision est passé en *ErrImagePull*, ce qui veut dire que l'image n'existant pas il reste bloqué sans réussir à télécharger l'image demandée.
2. L'application est toujours disponible grâce au `maxSurge: 1`, car comme ce nouveau Pod ne devient jamais *Ready*, `maxUnavailable: 0` lui interdit de supprimer le moindre ancien Pod.
3. ![](assets/4.3-2.png)
4. `kubectl rollout undo deployment/api`

### Questions

- `maxUnavailable: 0` lui interdit de supprimer le moindre ancien Pod.
- *Recreate* aurait d'abord supprimé les 4 anciens pods, ce qui aurait rendu instantanément l'application indisponible. Cette option reste pertinente lorsque deux instances ne doivent absolument pas être démarrées en même temps comme une base de données accédant à un volume en *ReadWriteOnce* par exemple.

## 4.4

![](assets/4.4.png)

Comme expliqué dans la partie précédente, il a supprimé tous les anciens pods avant de déployer les nouveaux à cause du *Recreate*.

# Partie 5

## 5.1

![](assets/5.1-1.png)

![](assets/5.1-2.png)

![](assets/5.1-3.png)

### Questions

- Oui, le load-balancing est effectif car chaque nouvelle connection TCP est envoyée à un Pod aléatoire. C'est *kube-proxy* qui gère ce mécanisme.
- L'IP du Service ne change pas car l'api-server n'attribue la ClusterIP qu'une fois à la création du Service.

## 5.2

![](assets/5.2-1.png)

![](assets/5.2-2.png)

L'IP correspond évidemment au service *kube-dns*.

### Questions

- api.tp2.svc.cluster.local
- Quand un nom contient moins de 5 points (ndots:5), le résolveur essaie de lui ajouter chaque suffixe de la ligne search, dans l'ordre. *api* devient donc d'abord *api.tp2.svc.cluster.local*, ce qui donne une réponse immédiate. Le nom court ne fonctionne que dans le même namespace. Depuis un autre namespace, il faut écrire au minimum api.tp2.
- La résolution échoue si le service DNS tombe, mais ça peut toujours marcher avec des enregistrements du même type via IP ([docs](https://kubernetes.io/docs/concepts/services-networking/dns-pod-service/#a-aaaa-records-1)).

## 5.3

1. ![](assets/5.3-1.png)
2. ![](assets/5.3-2.png)
3. ![](assets/5.3-3.png)

### Questions

- Le ping ne fonctionne pas car la ClusterIP est virtuelle donc aucune interface ne la porte réellement, donc aucune ne peut y répondre.
- iptables répartir le trafic en évaluant ses règles en cascade. Si on passe à 2 replicas, la chaîne sera réécrite par *kube-proxy*, logiquement il ne restera que 2 règles, une à 0,5 et une autre sans condition.
- C'est du DNAT.

## 5.4

![](assets/5.4-1.png)
![](assets/5.4-2.png)
![](assets/5.4-3.png)

### Questions

- La première chose à vérifier sont les endpoints du Service, si c'est vide, c'est qu'il y a un soucis de sélection et rien à exposer.

## 5.5

![](assets/5.5-1.png)

### Questions

- (Oui ça fonctionnera depuis tous les noeuds), c'est grâce à *kube-proxy* qui installe les mêmes règles NodePort sur tous les noeuds.
- C'est déconseillé en production car
  -   Les ports sont non standard (plage 30000–32767) et il en faut un par Service.
  -   Les clients doivent connaître les IP des nœuds, qui peuvent changer.
  -   Le port est ouvert sur tous les nœuds, ce qui augmente la surface d'attaque.
  -   Il n'y a ni TLS, ni routage HTTP par nom d'hôte ou par chemin.
  -   Le SNAT fait perdre l'IP source du client.

## 5.6

![](assets/5.6-1.png)

![](assets/5.6-2.png)

# Partie 6

## 6.1

![](assets/6.1.png)

### Questions

- On peut déployer deux objets du même noms car ces noms sont scopés au namespace.
- `metadata.namespace` dans le manifest aurait empêché ces déploiements.

## 6.2

![](assets/6.2.png)

C'est l'API de dev qui répond en premier.

### Questions

- `<service>.<namespace>.svc.cluster.local`, c'est-à-dire ici *api.prod.svc.cluster.local*. Grâce aux domaines de recherche, les formes courtes api.prod et api.prod.svc fonctionnent aussi. Dans une configuration, le FQDN complet est le choix le plus explicite.
- Par défaut, les namespaces n'isolent pas les réseaux, ils n'isolent que les noms, les droits et les quotas. Il faut des NetworkPolicy pour isoler le réseau.

## 6.3

![](assets/6.3.png)

### Questions

- Tout dans le namespace a été supprimé en cascade.

# Partie 7

## 7.1

![](assets/7.1.png)

### Questions

- Le fichier n'a pas survécu car la durée de vie d'un emptyDir est celle du Pod.

## 7.2

![](assets/7.2.png)

### Questions

- Cela n'est pas fiable car la donnée n'est pas au Pod mais au Node, donc replanifier signifie perdre les données.
- Cela pose des risques de sécurité car le Pod a accès au filesystem Hôte du noeud, et peut donc compromettre son intégrité.

## 7.3

![](assets/7.3.png)

### Questions

- La capacité réellement attribuée est de 1Gi car la liaison PV/PVC est exclusive, donc le PVC obtient le PV entier. Les 500Mi restants ne sont pas utilisables par un autre.
- Oui, la donnée a survécu mais seulement car le PV/PVC sert à la persister, cependant c'est seulement car le nouveau Pod a été redéployé sur le même noeud car c'est un PV hostPath.
- Pour les raisons évoquées précédemment, il vaut mieux utiliser des plugins de stockage partagé, hyperconvergence ou autre car le PV hostPath ne garantit pas que la donnée sera présente dans le prochain Pod.

# Partie 8

## 8.1

![](assets/8.1.png)

### Questions

- Le Pod que j'ai appelé *ghost* reste en Pending. Le Scheduler n'interviendra pas car *nodeName* est renseigné donc il considère que le Pod est déjà assigné.
- Il court-circuite le Scheduler et empêche tous les fonctionnements automatiques associés donc c'est déconseillé.

## 8.2

![](assets/8.2.png)

### Questions

- Le pod *nvme* reste en pending et contient le détail dans son `describe` : ![](assets/8.2-1.png)
- Une fois le label nécessaire disponible sur un deux noeuds, le Pod se crée tout seul sur le noeud correspondant : ![](assets/8.2-2.png)

## 8.3

![](assets/8.3.png)

### Questions

- Une règle obligatoire est un filtre, une règle satisfaite ou non tandis qu'une règle préférentielle est un score pondéré favorisant les noeuds qui satisfont la règle.
- nodeAffinity a de meilleurs opérateurs (In, NotIn, OU, etc.) tandis que nodeSelector est beaucoup moins souple.
- Un cas concret pourrait être une base de données nécessitant un type de disque plus rapide que le reste des applications.

# Questions de révision

- Au contraire du Deployment, aucun contrôleur ne surveille un Pod "nu".
- Le Deployment ajoute la gestion des versions et des déploiement au Replicaset qui ne gère que le maintien de N Pods en vie.
- Les labels permettent aux objets de retrouver leurs cibles car il n'y a aucune référence directe, seulement des paires clé/valeur sur les Pods et un sélecteur dans l'objet qui les cherche.
- PVC est le meilleur, hostPath moins bon car ciblé au noeud, emptyDir à la durée de vie du Pod est le pire.
- nodeName est le moins bon car il contourne le Scheduler, nodeSelector permet des sélecteurs simples et nodeAffinity est le meilleur car possédant une souplesse dans ses sélecteurs et ses capacités.
