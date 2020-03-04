
## Setting up minikube on ubunutu
```sh
minikube delete 
minikube start --kubernetes-version v1.16.0 \
              --vm-driver=kvm2 \
              --cpus=4 \
              --disk-size='200000mb' \
              --memory='10000mb'

```