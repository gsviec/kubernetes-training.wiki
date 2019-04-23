Như bạn biết thì để auto scale pod hay node,thì thông số CPU và RAM rất là quan trọng nó quyết định là có nên tạo thêm node hay pod hay không, cái tham số RAM, CPU, Network, etc người ta gọi là metric mặc định kubernetes chưa có cài sẵn do đó bạn cần phải cài vào.

Trước tiên bạn cần truy cập https://github.com/kubernetes-incubator/metrics-server/ để cấu hình metric cho kubernetes.

```
git clone https://github.com/kubernetes-incubator/metrics-server.git
kubectl create -f deploy/1.8+/

```
Sau khi bạn cấu hình metric cho kube xong, thì bạn tạo một deployment hpa như sau:

```
kubectl apply -f https://raw.githubusercontent.com/gsviec/kubernetes-training/master/deployments/hpa-example.yaml
```