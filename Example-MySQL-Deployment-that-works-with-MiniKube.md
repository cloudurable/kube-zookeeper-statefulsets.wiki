# Run a single stateful instance with MySQL using MiniKube 


This is from [Run a Single-Instance Stateful Application at Kubernetes site](https://kubernetes.io/docs/tasks/run-application/run-single-instance-stateful-application/).

> This page shows you how to run a single-instance stateful application in Kubernetes using a PersistentVolume and a Deployment. The application is MySQL.



#### mysql.yml 
```yaml 
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pv-claim
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 20Gi
---
apiVersion: v1
kind: Service
metadata:
  name: mysql
spec:
  ports:
  - port: 3306
  selector:
    app: mysql
  clusterIP: None
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: mysql
spec:
  selector:
    matchLabels:
      app: mysql
  strategy:
    type: Recreate
  template:
    metadata:
      labels:
        app: mysql
    spec:
      containers:
      - image: mysql:5.6
        name: mysql
        env:
          # Use secret in real usage
        - name: MYSQL_ROOT_PASSWORD
          value: password
        ports:
        - containerPort: 3306
          name: mysql
        volumeMounts:
        - name: mysql-persistent-storage
          mountPath: /var/lib/mysql
      volumes:
      - name: mysql-persistent-storage
        persistentVolumeClaim:
          claimName: mysql-pv-claim

```

#### Kubectl commands used

```yaml 
 $ history
 1011  kubectx minikube 
 1012  minikube start 
 1013  minikube version
 1014  minikube
 1015  kubectl version
 1017  kubectl apply -f mysql.yml
 1018  kubectl get pods
 1019  kubectl exec -it mysql-c85f7f79c-5ksr2 /bin/bash
 1020  kubectl get pods
 1021  kubectl describe pod mysql-c85f7f79c-5ksr2
 1022  kubectl delete -f mysql.yml
 1023  kubectl get pods
 1024  kubectl apply -f mysql.yml
 1025  kubectl get pods
 1026  kubectl get pods
 1027  kubectl describe pod mysql-c85f7f79c-xgmng
 1028  kubectl run -it --rm --image=mysql:5.6 --restart=Never mysql-client -- mysql -h mysql -ppassword
```
 
This is from [Run a Single-Instance Stateful Application at Kubernetes site](https://kubernetes.io/docs/tasks/run-application/run-single-instance-stateful-application/). 

#### openPort.sh - Open Port 
```sh
#!/bin/sh

kubectl port-forward --namespace default svc/mysql 3306:3306 &

```
#### openPort.sh - Open Port quiet 
```sh
#!/bin/sh
nohup kubectl port-forward --namespace default svc/mysql 3306:3306 > mysql.out 2> mysql.err &

```

#### closePort.sh - Close it 
```sh
#!/bin/sh
set -x
ps | grep "kubectl port-forward" | grep "svc/mysql"  |  awk '{print  $1}' | xargs kill
sleep 7
ps | grep "kubectl port-forward" | grep "svc/mysql"  |  awk '{print  $1}' | xargs kill -9
ps | grep "kubectl port-forward" | grep "svc/mysql"

```