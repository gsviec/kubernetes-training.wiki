Trong phần này chúng tôi sẽ chia sẽ các bạn khái niệm namespace, như bạn biết khi chúng ta muốn chia sẽ cluster cho team deploy lên môi trường dev, staging, testing, production, vvv. Thì sau khi deploy xong thì sẽ rất khó quản lý cũng như gây ra sự nhầm lẫn. Chính vì lý do đó nên Kubernetes cung cấp cho ta khái niệm namespace để quản lý cho hiệu quả.

Nếu bạn nào làm lập trình thì có lẽ khái niệm namespace không xa lạ gì. Mặc định khi bạn cài thì Kubernetes đã tạo sẵng cho bạn một namespace là `default` và `kube-public`, `kube-system`, bạn có thể xác nhận nó thông qua lệnh sau

```
$ kubectl get namespaces
NAME           STATUS    AGE
default        Active    61d
kube-public    Active    61d
kube-system    Active    61d
tiller-world   Active    51d
```
