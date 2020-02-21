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

kustomization.yml is the 
