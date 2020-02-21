# Kubernetes StatefulSet with ZooKeeper using Kustomize to target multiple environments

To target multiple environments we will use Kubernetes Kustomize. 

Kustomize is a template-free way to customize Kubernetes object files by using overlays and [directives](https://kubectl.docs.kubernetes.io/pages/reference/kustomize.html. ) called transformers, meta sources, and generators. 

In this tutorial we will use:
* bases
* commonLabels
* patchesStrategicMerge


The `bases` is path list which consists of: directories, URL or git referring to kustomization.yamls.
You can think of `bases` similar to a base image in a Dockerfile (using FROM). From this `bases` you can transform and add additional details. This allows you to layer config and override config declared in the base. 
In our example, we will extend the base first for `dev` then later for `dev-3` and `prod`. Let's look a the directory structure. 

#### Directory structure with base and overlay. 

```sh 

├── README.md
├── base
│   ├── kustomization.yml
│   └── zookeeper.yml
├── container
│   ├── Dockerfile
│   ├── README.md
│   ├── build.sh
│   ├── scripts
│   │   ├── metrics.sh
│   │   ├── ready_live.sh
│   │   └── start.sh
│   └── util
│       ├── debug.sh
│       ├── ...
└── overlays
    ├── dev
    │   ├── kustomization.yml
    │   └── zookeeper-dev.yml
    ├── dev-3
    │   ├── kustomization.yml
    │   └── zookeeper-dev3.yml
    └── prod
        ├── kustomization.yml
        └── zookeeper-prod.yml
```

Notice we have an `overlays` directory and a `base` directory. 
The base directory will look a lot like our `zookeeper.yml` manifest file from the last two tutorials. 
Then you can split the data specific to production (`prod`) or lightweight `dev` or our `dev-3` (dev but running three zookeeper instances in the ensemble). 


## Base Directory 

This is a simple example so we just have two files in our `base` directory.

```
├── base
    ├── kustomization.yml
    └── zookeeper.yml
``` 

#### base/kustomization.yml
```yaml 

resources:
- zookeeper.yml

commonLabels:
  app: zookeeper

```

The `kustomization.yml` file is the manifest file for ***kustomize***.  The directive `resources: - zookeeper.yml` is specifying the yaml file, which looks a lot like the last one from the last tutorial. The `commonLabels: app: zookeeper` is specifying common labels and selectors so you don't have to repeat the same labels over and over. 
The `commonLabels` sets labels on all kube objects. The `commonLabels` are applied both to label selector fields and label fields.

The `zookeeper.yaml` file is just like before except there is nothing specific to prod or dev and there are no labels because we supplied them with `commonLabels` already. 

#### base/zookeeper.yml
```yaml 
apiVersion: v1
kind: Service
metadata:
  name: zookeeper-headless
spec:
  ports:
  - port: 2888
    name: server
  - port: 3888
    name: leader-election
  clusterIP: None
---
apiVersion: v1
kind: Service
metadata:
  name: zookeeper-service
spec:
  ports:
  - port: 2181
    name: client
---
apiVersion: policy/v1beta1
kind: PodDisruptionBudget
metadata:
  name: zookeeper-pdb
spec:
  maxUnavailable: 1
---
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: zookeeper
spec:
  serviceName: zookeeper-headless
  replicas: 1
  updateStrategy:
    type: RollingUpdate
  podManagementPolicy: OrderedReady
  template:
    spec:
      containers:
      - name: kubernetes-zookeeper
        imagePullPolicy: Always
        image: "cloudurable/kube-zookeeper:0.0.4"
        resources:
          requests:
            memory: "500Mi"
            cpu: "0.25"
        ports:
        - containerPort: 2181
          name: client
        - containerPort: 2888
          name: server
        - containerPort: 3888
          name: leader-election
        command:
        - sh
        - -c
        - "start.sh --servers=3 "
        readinessProbe:
          exec:
            command:
            - sh
            - -c
            - "ready_live.sh 2181"
          initialDelaySeconds: 10
          timeoutSeconds: 5
        livenessProbe:
          exec:
            command:
            - sh
            - -c
            - "ready_live.sh 2181"
          initialDelaySeconds: 10
          timeoutSeconds: 5
        volumeMounts:
        - name: datadir
          mountPath: /var/lib/zookeeper
      securityContext:
        runAsUser: 1000
        runAsGroup: 1000
        fsGroup: 1000
      initContainers:
        - name: init-zoo
          command: 
            - chown 
            - -R 
            - 1000:1000
            - /var/lib/zookeeper 
          image: ubuntu:18.04
          imagePullPolicy: Always 
          resources: {} 
          securityContext: 
            runAsUser: 0 
          terminationMessagePath: /dev/termination-log 
          terminationMessagePolicy: File 
          volumeMounts: 
          - name: datadir
            mountPath: /var/lib/zookeeper

  volumeClaimTemplates:
  - metadata:
      name: datadir
    spec:
      accessModes: [ "ReadWriteOnce" ]
      resources:
        requests:
          storage: 10Gi

```

Now we want to base another config based on this base. It is like we inherit all of the settings and just override the ones that we want. Let's first do this with dev. 

## Dev Directory 

```sh
└── overlays
    └─── dev
        ├── kustomization.yml
        └── zookeeper-dev.yml
```

You want to override the replicas and set it to 1 so we save memory when we run this on our laptop. 
You want to use the pod affinity `preferredDuringSchedulingIgnoredDuringExecution` so that we can run this
on a local dev Kubernetes cluster that only has one node. You also want to change the command that starts up zookeeper to specify the number of servers in the ensemble, e.g., `command: ... start.sh --servers=1`. Lastly, 
you want to run with less memory and less CPU so it fits nicely on our laptop. 

To do this we will specify a yaml file with just the things we want to override and then specify that in the `kustomization.yml` manifest file by using `patchesStrategicMerge:` and `bases:`.

#### dev/kustomization.yml
```yaml
bases:
- ../../base/

patchesStrategicMerge:
- zookeeper-dev.yml

commonLabels:
  deployment-env: dev

```

Notice that `bases` specifies the base yaml file from before. Then `patchesStrategicMerge` is a yaml file with the parts that you want to override. 


The `patchesStrategicMerge` applies patches to the matching Kube object (it matches by Group/Version/Kind + Name/Namespace). The patch file you specify is `zookeeper-dev.yml` and it contains just the config definitions that you want to override. 

Let's look at the bits that we override. 

#### dev/zookeeper-dev.yml
```yaml
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: zookeeper
spec:
  replicas: 1
  template:
    spec:
      affinity:
        podAntiAffinity:
          preferredDuringSchedulingIgnoredDuringExecution:
            - weight: 100
              podAffinityTerm:
                labelSelector:
                  matchExpressions:
                    - key: "app"
                      operator: In
                      values:
                      - zookeeper
                topologyKey: "kubernetes.io/hostname"
      containers:
      - name: kubernetes-zookeeper
        command:
          - sh
          - -c
          - "start.sh --servers=1 "
        resources:
          requests:
            memory: "250Mi"
            cpu: "0.12"

```

We also added dev labels to everything, just in case we want to deploy another version at the same time in the same namespace.

Let's say we ran into an issue that we can reproduce and we think it is because we use three zookeeper instances in the integration environment but the only one we are testing locally so you decide to create an overlay that has three images that run locally on your laptop cluster.  


#### Dev 3 for testing with ZooKeeper for three node ensemble 

```sh
    ├── dev-3
    │   ├── kustomization.yml
    │   └── zookeeper-dev3.yml
```

#### dev-3/kustomization.yaml
```yaml
bases:
- ../dev/

patchesStrategicMerge:
- zookeeper-dev3.yml

```

#### dev-3/zookeeper-dev3.yml
```yaml 
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: zookeeper
spec:
  replicas: 3
  template:
    spec:
      containers:
      - name: kubernetes-zookeeper
        command:
          - sh
          - -c
          - "start.sh --servers=3"

```


## Prod directory

```sh

    └── prod
        ├── kustomization.yml
        └── zookeeper-prod.yml
``` 

#### prod/kustomization.yaml
```sh
bases:
- ../../base/

patchesStrategicMerge:
- zookeeper-prod.yml

commonLabels:
  deployment-env: production 

```


#### prod/zookeeper-prod.yaml
```yaml 
apiVersion: apps/v1
kind: StatefulSet
metadata:
  name: zookeeper
spec:
  replicas: 3
  template:
    spec:
      affinity:
        podAntiAffinity:
          requiredDuringSchedulingIgnoredDuringExecution:
            - labelSelector:
                matchExpressions:
                  - key: "app"
                    operator: In
                    values:
                    - zookeeper
              topologyKey: "kubernetes.io/hostname"
      containers:
      - name: kubernetes-zookeeper
        resources:
          requests:
            memory: "500Mi"
            cpu: "0.5"

```


```
+---------------+                     +---------------------+      +-------------------+
|               |                     |                     |      |                   |
|  base         +-------------------->+    overlay/dev      +------> overlay/dev_3     |
|               |                     |                     |      |                   |
+--------+------+                     +---------------------+      +-------------------+
         |
         |
         |
         |                           +----------------------+
         |                           |                      |
         +-------------------------->+    overlay/prod      |
                                     |                      |
                                     +----------------------+

```

