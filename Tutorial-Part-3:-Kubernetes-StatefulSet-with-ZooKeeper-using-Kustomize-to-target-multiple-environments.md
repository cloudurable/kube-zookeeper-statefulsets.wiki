# Kubernetes StatefulSet with ZooKeeper using Kustomize to target multiple environments

To target multiple environments we will use Kubernetes Kustomize. 

#### Directory structure  

```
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
│       ├── env.sh
│       ├── push.sh
│       └── run.sh
├── images
│   ├── dashboard-zookeeper-statefulset.png
│   ├── kubernetes-dashboard.png
│   └── open-shift-zookeeper-topology.png
└── overlays
    └── dev
        ├── kustomization.yml
        └── zookeeper-dev.yml
```