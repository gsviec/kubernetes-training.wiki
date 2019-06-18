```
kubectl apply -f https://raw.githubusercontent.com/kubernetes/kops/master/addons/kubernetes-dashboard/v1.10.1.yaml

```

Tạo một file dashboard.yaml

```
apiVersion: rbac.authorization.k8s.io/v1beta1
kind: ClusterRoleBinding
metadata:
  name: kubernetes-dashboard
  labels:
    k8s-app: kubernetes-dashboard
roleRef:
  apiGroup: rbac.authorization.k8s.io
  kind: ClusterRole
  name: cluster-admin
subjects:
- kind: ServiceAccount
  name: kubernetes-dashboard
  namespace: kube-system
```
```
kubectl apply -f dashboard.yaml 
```
```
kubectl edit  deployment kubernetes-dashboard -n kube-system
```
Thây đổi 

```
enable-skip-login=true
```
https://github.com/kubernetes/dashboard/wiki/Dashboard-arguments

Mở port

```
kubectl -n kube-system edit service kubernetes-dashboard
```
