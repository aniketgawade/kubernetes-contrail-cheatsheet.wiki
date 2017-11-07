Welcome to the kubernetes-contrail-cheatsheet wiki!

To get all contrail pod status:

```shell
for pod_name in `kubectl get pods -n kube-system -o wide | grep contrail | awk '{print $1}'`; do kubectl exec -it  $pod_name -n kube-system -- contrail-status ; done
```

Save kube docker id:

```shell
kubeid=$(docker ps | egrep kube-manager | egrep -v pause | awk '{print $1}')
```
