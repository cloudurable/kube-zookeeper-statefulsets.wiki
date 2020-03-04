
## Setting up minikube on ubunutu
```sh
minikube delete 
minikube start --kubernetes-version v1.16.0 \
              --vm-driver=kvm2 \
              --cpus=4 \
              --disk-size='200000mb' \
              --memory='10000mb'

```

```sh
+ minikube delete
🔥  Deleting "minikube" in kvm2 ...
💀  Removed all traces of the "minikube" cluster.
+ minikube start --kubernetes-version v1.16.0 --vm-driver=kvm2 --cpus=4 --disk-size=200000mb --memory=10000mb
😄  minikube v1.7.3 on Linuxmint 18.3
✨  Using the kvm2 driver based on user configuration
🔥  Creating kvm2 VM (CPUs=4, Memory=10000MB, Disk=200000MB) ...
🐳  Preparing Kubernetes v1.16.0 on Docker 19.03.6 ...
💾  Downloading kubeadm v1.16.0
💾  Downloading kubelet v1.16.0
💾  Downloading kubectl v1.16.0
🚀  Launching Kubernetes ... 
🌟  Enabling addons: default-storageclass, storage-provisioner
⌛  Waiting for cluster to come online ...
🏄  Done! kubectl is now configured to use "minikube"

```