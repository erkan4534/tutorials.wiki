
**kubectl create deployment web --image=nginx**

**kubectl get deployment** (**kubectl get deploy**)

**kubectl logs nginx-bf5d5cf98-fz57g**
 
**kubectl get pods**

**kubectl get pods -A**

<p><i>kubectl get pods</i>, Sadece içinde bulunduğunuz (varsayılan olarak default) namespace'deki Pod'ları getirir. -A Cluster içerisindeki her şeyi getirir.</p>

**kubectl get pods -o wide**

**kubectl get replicaset**

**kubectl describe deployment nginx**

**kubectl get nodes** --->node ları listeler

**kubectl get nodes -o wide** -->node ları listeler daha geniş bilgi verir.

**kubectl delete deployment web**

**kubectl delete pods nginx-bf5d5cf98-7kg94**

**kubectl scale --replicas=5 deployment web**

**kubectl edit deployment web**

**kubectl apply -f .\web.yaml**

**create deployment web --image=nginx --dry-run=client -oyaml**

**kubectl create deployment web --image=nginx --dry-run=client -oyaml > web.yaml**

**kubectl run app1 --image=nginx**

**kubectl get pod app1 -oyaml**


pod lar kubernates'in en küçük birimidir, içerisinde bir veya daha var container barındırır.Eğer container'lar durursa podlar crash olur.Pod durmuş bir container'ı sürekli restart eder.


**kubectl run busy --image=busybox --command sleep 3600** ---> ortamatik olarak pod oluşturur.

**kubectl exec -ti busy -- sh**  ->pod içerisine girer

**kubectl exec -ti web -c cache -- bash** --> pod içerisindeki cache container'ına girer.
 
Eğer bir pod da bir den fazlA coontainer varsa direk pod giremezsiniz container belirtmeniz gerekir.

**kubectl apply -f .\deployment.yaml**

**kubectl get rs**

**kubectl cluster-info**

**kubectl get componentstatuses**

**kubectl get nodes -o wide**

**kubectl describe nodes controlplane** --->controlplane nodu hakkında bilgi döndürür

**kubectl get pods -n kube-system**   --->kube system namespace'i altındaki pod'ları getirir.

**kubectl describe pod -n kube-system etcd-controlplane** 

**kubectl run test --image=nginx**  ---> pod oluşturma

**kubectl describe nodes node01** -->node01 hakkında bilgi döndürür

**ssh node01** -->node01 isimli pod'a ssh ile içerisine girilir.

**systemctl status kubelet.service** --> node01'e girdikten sonra kubelet servisini durumu gösterir.

**curl -s http://localhost:10248/healthz** --> node01'e girdikten sonra healthz  ile nodun durumu kontrol edilir bu komut sonunda ok çıktısı 
görünecektir.

**crictl ps** --> node01 içerisine girince bu komut ile çalışan container'lar listelenir.docker engine yerine crictl kullanılmış tüm container runtime 'ları komutları benzerdir.

Liveness Probe: Pod'un hala çalışıp çalışmadığını kontrol eder. Eğer başarısız olursa, Kubernetes pod'u yeniden başlatır.

Readiness Probe: Pod'un trafiği kabul etmeye hazır olup olmadığını kontrol eder. Eğer başarısız olursa, pod servisten çıkarılır ve trafik almaz.

**kubectl create deployment nginx-deployment --image=nginx --replicas=3**  -->3 replicali nginx-deployment isimli deployment oluşturç

**kubectl expose deployment nginx-deployment --type=ClusterIP --port=80**  --> nginx-deployment'ı 80 portu ile dışarıya açar aslında bir servis oluşturmuş olur.

**kubectl get endpoints nginx-deployment** -->nginx-deployment isimli deployment'ın 80 portuna yönlendirilidiğini gösteren komut.

**kubectl describe nodes node01**

**kubectl run nginx-pod --image=nginx**

**kubectl get pods**

**kubectl describe pod nginx-pod** ---> nginx-pod isimli pod hakkında bilgi döndürür.

yaml olarak pod oluşturmak için aşağıdaki adımlar uygulanır

pod.yaml adında dosya oluşturulur.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: nginx-robotdreams
spec:
  containers:
  - name: nginx
    image: nginx:1.14.2
    ports:
    - containerPort: 80
```
	
sonrasında bu komut çalıştırılır  kubectl create -f pod.yaml

gg=G komutu yaml daki indentation hatalarını düzenler


replicaset oluşturma adımları aşağıdaki gibidir.
Öncelikle aşağıdaki gibi replicaset.yaml dosyası isimnde bir dosya oluşturulur.Dosya içerisine aşağıdaki yaml kopyalanır.

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: frontend
  labels:
    app: guestbook
    tier: frontend
spec:
  # modify replicas according to your case
  replicas: 3
  selector:
    matchLabels:
      tier: frontend
  template:
    metadata:
      labels:
        tier: frontend
    spec:
      containers:
      - name: php-redis
        image: us-docker.pkg.dev/google-samples/containers/gke/gb-frontend:v5
```

Dağa sonra aşağıdaki komut çalıştırılarak replicaset oluşturulur.
**kubectl create -f replicaset.yaml**

**kubectl get replicasets.apps** ---> oluşturulan replicaset'leri listeler.

**kubectl describe replicasets.apps** --> replicasetler hakkında bilgi verir.

aşağıdaki komutdaki dry-run=client ile imperative bir komutu yaml formatına çevirir.
**controlplane $ kubectl create deployment robotdreams --image=nginx --port=80 --dry-run=client -o yaml > omer.yaml**

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  creationTimestamp: null
  labels:
    app: robotdreams
  name: robotdreams
spec:
  replicas: 1
  selector:
    matchLabels:
      app: robotdreams
  strategy: {}
  template:
    metadata:
      creationTimestamp: null
      labels:
        app: robotdreams
    spec:
      containers:
      - image: nginx
        name: nginx
        ports:
        - containerPort: 80
        resources: {}
status: {}
controlplane $ 
```


dry-run=client ile ayrıca işlem yapılan komutun doğru çalışıp çalışmadığı kontrol edilir.

**kubectl create deployment robotdreams --image=nginx --port=80 --dry-run=client**

deployment.apps/robotdreams created (dry run)


Not: aynı yaml oluşturma işlemi diğer yapılarla da yapılabilir, aşağıdaki örnekteki gibi serviceaccount yaml'ı oluşturulabilir.
kubectl create serviceaccount test --dry-run=client -o yaml

deployment yaml ile aşağıdaki adımlarla pod oluşturma:

1-)deployment.yaml isimnde bir yaml hazırlanır.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
  labels:
    app: nginx
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.14.2
        ports:
        - containerPort: 80
```

2-)**kubectl create -f deployment.yaml** -->sonra bu komut çalıştırılarak deployment tamamlanır.



**kubectl get deployment.apps  **  --->bu komut ile deploymentlar listelenir.
NAME               READY   UP-TO-DATE   AVAILABLE   AGE
nginx-deployment   3/3     3            3           2m53s

**kubectl create deployment testomer --image=nginx --replicas=3**  -->imperative olarak deployment oluşturma.

**kubectl scale deployment nginx-deployment --replicas=6 ** --> nginx-deployment ismindeki deployment'ın replic sayısını 6 yapar.deployment'ın sayısı anlı bu komutla arttırılabilir.

deployment ile image versiyonu direk aşağıdaki gibi güncellenebilir.
1️-)Mevcut Pod’lar ölmeden yeni Pod’lar oluşturulur.
2️-)Yeni Pod’lar tamamen hazır olunca eski Pod’lar silinir (Rolling Update).
3️-)Kesintisiz bir güncelleme sağlanır.

**kubectl set image deployment.v1.apps/nginx-deployment nginx=nginx:1.16.1 **--> image'in sürümünü günceller.Güncelleme işlemini deloyment yaml da değişklik yapılarak da yapılabilir.

Aşağıdaki komut ile deploymentlar listelenir.
kubectl get deployments.app

deployment'ın geçmiş sürümlerini listeler.
kubectl rollout history deployment nginx-deployment

Bu komut, nginx-deployment Deployment’ını bir önceki sürüme geri alır.
kubectl rollout undo deployment nginx-deployment

-------------------------------
kube proxy örneği

öncelikle 3 replicalı bir deployment yaptık.
kubectl create deployment nginx-deployment --image=nginx --replicas=3  

sonra nginx-deployment isiminde deployment'ı expose ederiz.
controlplane:~$ kubectl expose deployment nginx-deployment --type=ClusterIP --port=80

sonra podlara gönlendirilen expose porlarını aşağıdaki komutla görebilirsin
kubectl get endpoints nginx-deployment

sonra pod lara bağlanarak oluşturulan podlara index.html eklenir.
**kubectl exec -it $(kubectl get pod -l app=nginx-deployment -o jsonpath="{.items[0].metadata.name}") -- sh -c "echo 'pod1' > /usr/share/nginx/html/index.html"**
**kubectl exec -it $(kubectl get pod -l app=nginx-deployment -o jsonpath="{.items[1].metadata.name}") -- sh -c "echo 'pod2' > /usr/share/nginx/html/index.html"**
**kubectl exec -it $(kubectl get pod -l app=nginx-deployment -o jsonpath="{.items[2].metadata.name}") -- sh -c "echo 'pod3' > /usr/share/nginx/html/index.html"**

sonra aşağıdaki komut çalıştırılara pod oluşturulur ve bin/sh kabuğa girilir.
**kubectl run test-curl --image=radial/busyboxplus:curl -it --rm -- /bin/sh**

aşağıdaki komut çalıştırılarak kendisine gelen isteklerin kube proxy nin round robbing(sırayla) olarak nasıl yönlendirdiği görülür.
**while true; do curl -s nginx-deployment; sleep 1; done**

-------------------------------------

ServiceAccount Pod’ların Kubernetes API ile iletişim kurmasını sağlayan kimlik doğrulama bileşenidir.
her pod da default olarak atanır.


----------------------------------------
pod içinde veya bir nesne içerisinde bir şey araken grep komutu kullanılır.
**kubectl describe pod nginx-deployment-647677fc66-v8qpj | grep Image**



-------------------------------------
Nodeport servis oluşturma adımları

**kubectl run robotdreams --image=onuromertunc/rd-helloworld:671**

**kubectl expose pod robotcreams --type=NodePort --port=7000**

**kubectl describe svc robotdreams**

--------------------------
Aşağıdaki her iki komutla config dosyası görüntülenebilir config dosyası sayesini kubernates api'ye erişebiliyoruz.

**cat .kube/config**
**kubectl config view**

----------------------------------
RBAC

iki çeşit role verme çeşiti vardır

1-)roleBinding

öncelikle role.yaml isimli bir dosya oluşturarak aşağıdaki bilgileri kaydediyorum ve create komutu çalıştırarak yaml içerisindeki komutları çalıştırıyorum.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: Role
metadata:
  namespace: default
  name: pod-reader
rules:
- apiGroups: [""]
  resources: ["pods"]
  verbs: ["get", "list"]
```

**kubectl create -f role.yaml**
**kubectl get role** --> get role ile oluşturulan role'leri listeleriz.

Sonra rolebinding.yaml isimli bir dosya oluşturarak aşağıdaki bilgliler kaydediyorum sonra create komutu çalıştırarak yaml içerisindeki komutları çalıştırıyorum tanımadığım kullanıcıları oluşturuyorum.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: RoleBinding
metadata:
  name: read-pods
  namespace: default
subjects:
- kind: User
  name: robotdreams
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: Role
  name: pod-reader
  apiGroup: rbac.authorization.k8s.io
```
                                       
**kubectl create -f rolebinding.yaml **

**kubectl get rolebindings.rbac.authorization.k8s.io**   -->roleBinding'ler listelenir.

**kubectl auth can-i get pods --as robotdreams** -->komut ile role kontrolü yapılır yes çıkarsa robotdreans kullanıcısı pod ları listele no çıkarsa listeleyemez.

**kubectl can-i delete pods --as robotdreams **-->komut ile role kontrolü yapılır yes çıkarsa robotdreans kullanıcısı pod ları listele no çıkarsa listeleyemez.

**kubectl get role pod-reader**  -->pod-reader isimli rolü listeler.

2-)Cluster Role

 clusterrole.yaml dosyasında secret-reader isminde ClusterRole oluşturulur.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRole
metadata:
  name: secret-reader
rules:
- apiGroups: [""]
  resources: ["secrets"]
  verbs: ["get", "watch", "list"]
```

**kubectl create -f clusterrole.yaml **

**kubectl get clusterrole** --> yaratılan cluster role'ler bu komut ile listelenir.

Daha sonra  clusterrolebind.yaml isimdeki yapılla secret-reader rolu manager group'una bind edilir.

```yaml
apiVersion: rbac.authorization.k8s.io/v1
kind: ClusterRoleBinding
metadata:
  name: robot-dreams
subjects:
- kind: Group
  name: manager
  apiGroup: rbac.authorization.k8s.io
roleRef:
  kind: ClusterRole
  name: secret-reader
  apiGroup: rbac.authorization.k8s.io
```

**kubectl create -f clusterrolebind.yaml**

**kubectl get clusterrolebindings.rbac.authorization.k8s.io**  --> clusterrolebinding'ler bu komut ile listelenir.


ApiGroups, Kubernetes'te kaynakları (resources) organize etmek için kullanılan bir kavramdır. Kubernetes API'sindeki kaynaklar gruplar (API groups) halinde düzenlenmiştir.
ApiGroups, Kubernetes'te kaynakları (resources) organize etmek için kullanılan bir kavramdır. Kubernetes API'sindeki kaynaklar gruplar (API groups) halinde düzenlenmiştir.Kubernates deki tüm nesneler api olarak hizmet vermektedir.

**kubectl api-resources** -->kubernates deki api-resources'ları listeleyen komut.

--------------------------------------------



==networkpod.yaml

#Network Policy Test Ortami Hazirlar
---

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: frontend-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: frontend
  template:
    metadata:
      labels:
        app: frontend
    spec:
      containers:
      - name: frontend
        image: busybox
        command: ["/bin/sh", "-c", "httpd -f -p 80 && sleep 3600"]
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: frontend-service
spec:
  selector:
    app: frontend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: backend-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: backend
  template:
    metadata:
      labels:
        app: backend
    spec:
      containers:
      - name: backend
        image: busybox
        command: ["/bin/sh", "-c", "httpd -f -p 80 && sleep 3600"]
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: backend-service
spec:
  selector:
    app: backend
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
---
apiVersion: apps/v1
kind: Deployment
metadata:
  name: database-deployment
spec:
  replicas: 1
  selector:
    matchLabels:
      app: database
  template:
    metadata:
      labels:
        app: database
    spec:
      containers:
      - name: database
        image: busybox
        command: ["/bin/sh", "-c", "httpd -f -p 80 && sleep 3600"]
        ports:
        - containerPort: 80
---
apiVersion: v1
kind: Service
metadata:
  name: database-service
spec:
  selector:
    app: database
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: ClusterIP
```

kubectl create -f networkpod.yaml


=vi networkpol.yaml=
 
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: database-pol
  namespace: default
spec:
  podSelector:
    matchLabels:
      role: database
  policyTypes:
  - Ingress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          role: backend
    ports:
    - protocol: TCP
      port: 80

**kubectl create -f networkpol.yaml**

**kubectl get networkpolicies.networking.k8s.io** -->network policies leri listeler.

**kubectl exec frontend-deployment-69c57967cf-prlpq -it -- sh**

**nc -zv -w 3 database-service 80 (Netcat komutu)**

**kubectl delete networkpolicies.networking.k8s.io database-pol**

-----------------------------

configMap

configmap1.yaml

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: my-app-config
data:
  APP_ENV: "production"
  APP_PORT: "8080"
  LOG_LEVEL: "info"
```

**kubectl create -f configmap1.yaml**

**kubectl get configmaps** ---> oluşturulan configmap'leri listeler.

**kubectl get configmaps my-app-config -o yaml** -->config map'i yaml olarak listeler.

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: my-app
spec:
  containers:
    - name: my-app
      image: node:18
      command: ["sh", "-c", "echo Running in $APP_ENV mode on port $APP_PORT with log level $LOG_LEVEL && sleep 3600"]
      env:
        - name: APP_ENV
          valueFrom:
            configMapKeyRef:
              name: my-app-config
              key: APP_ENV
        - name: APP_PORT
          valueFrom:
            configMapKeyRef:
              name: my-app-config
              key: APP_PORT
        - name: LOG_LEVEL
          valueFrom:
            configMapKeyRef:
              name: my-app-config
              key: LOG_LEVEL
```

**kubectl logs my-app** -->my-app pod'nun logları görünür. (Running in production mode on port 8080 with log level info)
 
#ConfigMap volume olarak pod icinde kullanimi...

cm-yol.yaml

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: configmap-pod
spec:
  containers:
    - name: busybox
      image: busybox
      command: ["sleep", "3600"]
      volumeMounts:
        - name: config-volume
          mountPath: "/etc/config"
  volumes:
    - name: config-volume
      configMap:
        name: app-config
```
        
configmap-vol.yaml        

```yaml
apiVersion: v1
kind: ConfigMap
metadata:
  name: app-config
data:
  database_url: "postgres://user:password@db:5432/mydatabase"
  api_key: "12345-abcde-67890-fghij"
  log_level: "debug"
```

**kubectl exec -it configmap-pod -- sh**
**cd /etc/config**

lrwxrwxrwx    1 root     root            14 Mar  5 18:51 api_key -> ..data/api_key
lrwxrwxrwx    1 root     root            19 Mar  5 18:51 database_url -> ..data/database_url
lrwxrwxrwx    1 root     root            16 Mar  5 18:51 log_level -> ..data/log_level

------------------

## Minikube

minikube root kullanıcı ile çalışmıyor 

**minikube'ü start vermek için minikube start --driver=docker** komutu kullanılır.

**kubectl run firstdeploy --image=onuromertunc/rd-helloworld:671 --port=7000**

**kubectl expose pod firstdeploy --type=NodePort --port=7000**

**kubectl port-forward svc/firstdeploy 30157:7000 --address=0.0.0.0**

**sudo lsof -i :30157** --->30157 üzerinde çalışan forward'ı öldürür.

## Canary Deployment

<img width="679" alt="image" src="https://github.com/user-attachments/assets/9414295d-028b-4784-9c74-2da4977b2ac9" />


**nginx-stable.yaml** isimli dosyaya aşağıdaki yaml bilgileri copy paste yapılır.


```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-stable
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
      version: stable
  template:
    metadata:
      labels:
        app: nginx
        version: stable
    spec:
      containers:
        - name: nginx
          image: nginx:1.18
          ports:
            - containerPort: 80
```

Daha sonra  kubectl create komutu ile çalıştırlır. **kubectl create -f nginx-stable.yaml**

**nginx-canary.yaml** isimli dosyaya aşağıdaki yaml bilgileri copy paste yapılır.

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-canary
spec:
  replicas: 1
  selector:
    matchLabels:
      app: nginx
      version: canary
  template:
    metadata:
      labels:
        app: nginx
        version: canary
    spec:
      containers:
        - name: nginx
          image: nginx:1.19
          ports:
            - containerPort: 80
```

Daha sonra  kubectl create komutu ile çalıştırlır. **kubectl create -f nginx-canary.yaml**

**kubectl get pods** ile oluşan pod'lar aşağıdaki gibi bir bakış atıyorum.
<img width="553" alt="image" src="https://github.com/user-attachments/assets/d44000d9-08a2-4331-bd2a-36abda038cb5" />

**svc.yaml** isimli dosyaya aşağıdaki yaml bilgileri copy paste yapılır.Bu yaml oluşacak olan servisi belirtir.Hangi pod lara akışı gideceğini servis belirler.

```yaml
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
    - protocol: TCP
      port: 80
      targetPort: 80
  type: NodePort
```
Daha sonra  kubectl create komutu ile çalıştırlır. **kubectl create -f svc.yaml**

<img width="722" alt="image" src="https://github.com/user-attachments/assets/4737792d-8435-4141-a8f9-3ecfa489ccc1" />


Aşağıdaki komut satırı çalıştırılarak app=nginx ve version=stable olan pod'lara exec ile girer Stable Version tag'i ekler
```sh
for pod in $(kubectl get pod -l app=nginx,version=stable -o jsonpath="{.items[*].metadata.name}"); do
  kubectl exec -it $pod -- sh -c "echo '<h1>Stable Version</h1>' > /usr/share/nginx/html/index.html"
done
```

Aşağıdaki komut satırı çalıştırılarak app=nginx ve version=canary olan pod'lara exec ile girer Canary Version tag'i ekler
```sh
kubectl exec -it $(kubectl get pod -l app=nginx,version=canary -o jsonpath="{.items[0].metadata.name}") -- sh -c "echo '<h1>Canary Version</h1>' > /usr/share/nginx/html/index.html"
```
Daha sonra curlpod isimli bir pod oluşturularak test edilir.Bu pod içerisinde yarattağımız service çağrılar yapılır ve sonuçlar görülür.

**kubectl run curlpod --image=radial/busyboxplus:curl -i --tty**  ->curlpod isimli bir pod oluşturulur.

**kubectl exec curlpod -it -- sh**  -->curlpod içerisine girilir.

**while true; do curl-s http://nginx-service:80; echo ""; sleep 1; done** -->daha sonra curlpod içerisine girildikten sonra bu komut çalıştırılarak hangi pod'lara gidildiği gözlemlenir.

Pod'ların yönlenme durumları aşağıdaki gibi olacaktır.

<img width="149" alt="image" src="https://github.com/user-attachments/assets/9d538c92-7f11-4f04-9bc3-ccdb46df2a21" />

## Helm

<p>
Helm, Kubernetes için bir paket yöneticisidir.Kubernetes uygulamalarını kolayca dağıtmak, yönetmek ve sürüm kontrolünü sağlamak amacıyla geliştirilmiştir.Helm, uygulamaları Chart adı verilen paketler halinde organize eder ve bu paketler aracılığıyla uygulamaları Kubernetes üzerinde çalıştırmanızı sağlar.Helm, uygulamaları basitleştiren ve otomasyonu artıran bir araçtır.Özellikle karmaşık Kubernetes uygulamaları için hızlı ve güvenli bir şekilde dağıtım yapmayı sağlar.

Helm kurmak için kendi sistesinden bakarak kurabilirsiniz.

https://helm.sh/docs/intro/install/

</p>

### Eğer ubuntu makinası kullanıyorsanız aşağıdaki komutları çalıştırarak helm'i kurabilirsiniz.

```ubuntu

curl -fsSL -o get_helm.sh https://raw.githubusercontent.com/helm/helm/main/scripts/get-helm-3
chmod 700 get_helm.sh
./get_helm.sh

```
### En sık kullanılan helm komutları aşağıdaki gibidir:


| Komut | Açıklama |
|--------|---------|
| `helm create <name>` | Yeni bir Chart oluşturur. |
| `helm install <release> <chart>` | Bir Chart dağıtır. |
| `helm upgrade <release> <chart>` | Bir dağıtımı günceller. |
| `helm rollback <release> <rev>` | Eski bir sürüme geri döner. |
| `helm list` | Mevcut dağıtımları listeler. |
| `helm uninstall <release>` | Bir dağıtımı siler. |
| `helm repo add <name> <url>` | Yeni bir Chart deposu ekler. |
| `helm search repo <keyword>` | Depodaki Chart’ları arar. |

<b>Örnek:</b>

Aşağıdaki örnekte <b>superapp</b> isimli bir helm chart oluşturulur.

<b>helm create superapp</b>

<b>Not:</b> <b>rm -r -f *</b> komutu, bulunduğun dizindeki tüm dosya ve klasörleri zorla siler.

<b>1.</b> rm → Dosya/silme komutu

<b>2.</b> -r → Klasörleri ve içindekileri rekürsif (recursive) olarak siler

<b>3.</b> -f → Zorla (force) silme, uyarı sormaz

<b>4.</b>  * → Tüm dosya ve klasörleri hedefler

<b>Örnek:<b/> Bu örnekte customapp isminde bir heml chart oluşturacağız.

1.)<b>helm create customapp</b> komutu ile customapp isminde bir helm chart oluşturulur.

2.)Otomatik oluşan template klasörünü altındaki her şeyi <b>rm -r -f *</b> komutu ile siliyoruz.

<img width="654" alt="image" src="https://github.com/user-attachments/assets/0acdd401-66c8-406e-aadf-e54d6c191e4c" />

3.)template klasörü altında <b>vi</b> editör ile <b>deployment.yaml</b> isminde dosyaya oluşturularak aşağıdaki yaml copy paste ile yapıştırılır.

```yaml

apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx
  labels:
    app: nginx
spec:
  replicas: {{ .Values.replicaCount }}
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: "{{ .Values.image.repository }}:{{ .Values.image.tag }}" #onuromertunc/rd-helloworld:671
        ports:
          - name: http
            containerPort: {{ .Values.service.port }}
            protocol: TCP

---
apiVersion: v1
kind: Service
metadata:
  name: nginx-service
spec:
  selector:
    app: nginx
  ports:
  - protocol: TCP
    port: {{ .Values.service.port }}
    targetPort: 80
  type: {{ .Values.service.type }}

```
4.)customapp altındaki value.yaml dosyası <b>rm value.yaml</b> komutu ile silinir.

<img width="301" alt="image" src="https://github.com/user-attachments/assets/b3148714-42e6-4130-8800-dfd64cd53c41" />


5.)Daha sonra <b>vi value.yaml</b> komutu ile yeni value dosyası oluşturulur ve aşağıdaki yaml bilgileri copy paste yapılarak kaydedilir.


```yaml

replicaCount: 1

image:
  repository: onuromertunc/rd-helloworld

  pullPolicy: IfNotPresent

  tag: "671"


service:

  type: NodePort
  port: 80

```

6.)<b>helm lint ./customapp</b> komutu ile yaml dosyalarında söz dizimi hatası yapılmış mı kontrol edilir.

<img width="319" alt="image" src="https://github.com/user-attachments/assets/0845d097-b0dd-454f-b971-e3a0b8bc9d79" />

7.)<b>helm install customapp ./customapp/</b> komutu ile install edilir ve dağıtım tamamlanır.

<img width="356" alt="image" src="https://github.com/user-attachments/assets/d22ee3e0-d389-4409-92f4-d1e343116665" />

8.)<b>helm list</b> komutu ile listelenerek kontrol edilir.

<img width="822" alt="image" src="https://github.com/user-attachments/assets/702b9eb3-5e5a-4281-ab89-7ed67856da7d" />

9.)Daha sonra deployment.yaml dosyasındaki servisin port'u değiştirilerek aşağıdaki komut çalıştırılır.

<b>helm upgrade customapp ./customapp/ </b>

## K3S

<p>

K3s Nedir?
K3s, Rancher Labs tarafından geliştirilen, hafif, binary dosya halinde gelen, production seviyesinde bir Kubernetes dağıtımıdır. Standart Kubernetes’in (k8s) aksine, daha az kaynak tüketen ve daha hızlı kurulan bir yapıya sahiptir. CNCF tarafından sertifikalandırılmış bir Kubernetes dağıtımıdır ve tam uyumludur.Gömülü bir SQLite veritabanı içerir, ancak istenirse etcd veya PostgreSQL ile de kullanılabilir.

<a href="https://k3s.io/" target="_blank">K3s Resmi Sitesi</a>

</p>

### Kurulum

<img width="280" alt="image" src="https://github.com/user-attachments/assets/9b1bd4b9-9d54-4cc3-8bcf-e608e3f72555" />

Master ve worker node'lar vagrant tarafından kurulduktan sonra, master node makinası girilir sonra aşağıdaki komut satırı çalıştırılarak master ile ilgili dökümanlar ve belgeler https://get.k3s.io sitesinden indirilir ve ayrıca master ip bilgileri bind edilir.

```cmd
curl -sfL https://get.k3s.io | sh -s - server --node-ip=192.168.1.48 --bind-address=192.168.1.48 --advertise-address=192.168.1.48 
```
Daha sonra aşağıdaki ekran görüntüsündeki dizine gidilerek token alınır, bu token master'a worker node'u dahil etmek için kullanılır.

<img width="662" alt="image" src="https://github.com/user-attachments/assets/0b243465-d80b-4d25-a6bb-f0547c564d01" />

Yukarıdaki ekrandaki masterdan alınan token ile workernode makinasına gidip alınan token ile aşağıdaki komut çalıştırılır. Komut daki --node-ip flag'indeki ip workernode ip'sidir.

```cmd
curl -sfL https://get.k3s.io | K3S_URL=https://192.168.1.48:6443 K3S_TOKEN=K10f87fd16f9d4b21f0c9ee548e495d8c9663cfe8a4b0e748e20b6d711a9f4fc9ea::server:605a5af05fd8adcd9a588bffcd07576e sh  -s - agent --node-ip=192.168.1.49
```

<img width="782" alt="image" src="https://github.com/user-attachments/assets/dae0f714-d97f-4d9f-8c39-6867ce87b9b6" />

<br><br>
<b>Açıklamalar:</b>
* curl -sfL https://get.k3s.io | sh -s - agent → K3s agent kurulumunu başlatır.
* K3S_URL=https://192.168.1.48:6443 → Master node'un API sunucusunun adresini belirtir.
* K3S_TOKEN=... → Master node'dan alınan authentication token'ı kullanarak güvenli bağlantı sağlar.
* --node-ip=192.168.1.49 → Worker node'un IP adresini açıkça belirtir.

Bu komut çalıştırıldığında **192.168.1.49** IP'sine sahip makine **192.168.1.48** IP'li master node'a bir worker node olarak eklenecektir.

https://get.k3s.io adresinden K3s'in yükleme betiği (install script) indirilir. Bu betik, K3s'i otomatik olarak kurup başlatmak için kullanılır. curl -sfL https://get.k3s.io | sh - komutu çalıştırıldığında:

* Sunucu (server) veya ajan (agent) rolüne göre K3s binary'sini indirir.
* Gerekli sistem servislerini oluşturur.
* K3s'i başlatır ve çalıştırır.

Bu sayede hızlı ve kolay bir Kubernetes kurulumu sağlanır.

<p><b>systemctl status k3s-agent.service</b> komutu ile workernode'un durumu kontrol edilir.</p>
<img width="796" alt="image" src="https://github.com/user-attachments/assets/7096c828-fe7c-42f6-8936-b8d47295c718" />

<p>Daha sonra <b>kubectl get nodes</b> komutu master node üzerinde çalıştırılınca aşağıdaki gibi bir master bir de worker node oluğunu görülür.</p>
<img width="438" alt="image" src="https://github.com/user-attachments/assets/7d897dce-e72c-437b-b33b-63136d863c54" />

### Kubernates Otomatik Tamamlayıcı

Aşağıdaki görüntüdeki komutlar kubectl komut tamamlama (autocomplete) özelliğini etkinleştirmek için kullanılır.

<b><u>Komut Açıklamaları:</u></b>

<b>echo 'source <(kubectl completion bash)' >> ~/.bashrc</b>
→ kubectl otomatik tamamlama komutunu .bashrc dosyasına ekler (kalıcı hale getirir).

<b>source ~/.bashrc</b>
→ .bashrc dosyasındaki değişiklikleri geçerli shell oturumuna yükler.

Bu işlemlerden sonra kubectl komutlarını yazarken TAB tuşuna basarak otomatik tamamlama özelliğini kullanabilirsin.


![image](https://github.com/user-attachments/assets/5fbda731-8fa2-4e92-b0f8-1ac6fb9c32bc)

```cmd
echo 'source <(kubectl completion bash)' >> ~/.bashrc
source ~/.bashrc
```

### Kubeconfig dosya lokasyon

<p>Kubeconfig aşağıdaki lokasyondadır.Herhangi bir CI/CD tool ile veya başka bir sistemle entegre etmek istediğiniz zaman bu kubeconfig kullanılır.</p>

```cmd
cat /etc/rancher/k3s/k3s.yaml
```

<img width="787" alt="image" src="https://github.com/user-attachments/assets/d1897672-5192-4dea-84fe-6499eb14b918" />

### k3s uninstall

<p>Kubernates'i uninstall etmek isterseniz aşağıdaki lokasyona girmeniz gerekir.</p>

```cmd
cd /usr/local/bin
```

<img width="404" alt="image" src="https://github.com/user-attachments/assets/325f7325-51b8-450d-be5b-56f03f991dae" />

<p>Master node da İlgili lokasyona girdikten sonra aşağıdaki sıra ile dosyalar çalıştırılır.</p>

1-)k3s-killall.sh ile önce bütün servisler durdurulur.

2-)k3s-uninstall.sh

<p>Daha sonra workernode'da da aynı dizine gidilir.Yine aşağıdaki sıra ile dosyalar çalıştırılır.</p>

1-)k3s-killall.sh ile önce bütün servisler durdurulur.

2-)k3s-agent-uninstall.sh


## Rancher UI

<p>Rancher UI, Rancher'ın web tabanlı yönetim arayüzüdür ve Kubernetes kümelerini kolayca yönetmek için kullanılır. Rancher UI, Kubernetes kümelerinin kurulumu, yönetimi, güvenliği ve gözlemlenebilirliği gibi işlemleri görsel olarak yapmanıza olanak tanır.</p>

<p>Aşağıdaki link den docker komutu alınır ve docker olan bir makinadan kurumul gerçekleşitirilir.İstersen k3s kurulu olan makinaya kurulabilir.</p>

https://ranchermanager.docs.rancher.com/getting-started/installation-and-upgrade/other-installation-methods/rancher-on-a-single-node-with-docker

```cmd
docker run -d --restart=unless-stopped \
  -p 8080:80 -p 8443:443 \
  --privileged \
  rancher/rancher:latest
```
<p>k3s kurulu olan makinanın ipsi aşağıdaki gibidir.Rancher ui  8443 lü ipye kurulmuştu.Aşağıdaki linkden erişebilirsiniz.</p>

https://192.168.1.48:8443/dashboard/auth/login

<img width="665" alt="image" src="https://github.com/user-attachments/assets/3d2bfb40-049a-43df-a389-35d022303c92" />

<p>Yükleme yaptıktan sonra rancher ui url'ini girdiğiniz zaman açılan ekranda password'ü nasıl bulacağınız açıklanmış, açıklama ya göre password bulunabilir</p>

<img width="467" alt="image" src="https://github.com/user-attachments/assets/b53880f2-b32a-4159-adb3-955940512047" />

<p>Rancher'ın kurulan container'ın id'si aşağıdaki komuta girilerek password bulunur.</p>

```cmd
docker logs container-id 2>&1 | grep "Bootstrap Password:"
```
<p>Örnek ekran görüntüsü aşağıdaki gibidir.</p>

<img width="746" alt="image" src="https://github.com/user-attachments/assets/9d4338a6-0cba-40c8-afd6-b5c24e3564a2" />

### Rancher Ui da kubernates cluster oluşturma adımları aşağıdaki gibidir.

1-)Ana ekrandan Import Existing butona tıklanır

<img width="946" alt="image" src="https://github.com/user-attachments/assets/c1f187d9-6c06-4dfb-8ac6-2d9395c0d212" />

2-)Açıklan ekrandan <b>Import any Kubernetes cluster</b> paneline tıklanır.

<img width="947" alt="image" src="https://github.com/user-attachments/assets/adfed11d-28d7-4ea3-83af-4146fecbab1a" />

3-)Cluster Name yazan yere herhangi bir isim verilir.

<img width="948" alt="image" src="https://github.com/user-attachments/assets/e44506a8-ca4c-47eb-afc2-e699ee4b8776" />

4-) Açılan ekrandan kırmızı çerçevedeki komut alınarak master node'un kurulu olduğu makinada çalıştırılır.

<img width="923" alt="image" src="https://github.com/user-attachments/assets/8ac6dbad-5634-4b6c-af6e-5ce57d15be68" />

Bu komut çalışrılınca cluster'ınız rancher-ui'a eklenmiş olur

## Kubernetes Mimarisi ve Bileşenleri

<img width="538" height="366" alt="image" src="https://github.com/user-attachments/assets/48d1ee28-4a48-4de4-b2ea-bfbf5fd33b40" />


### 1. Control Plane (Yönetim Katmanı) - "Beyin"
Buradaki bileşenler birer yazılım sürecidir (process). Temel görevleri veriyi işlemek ve karar vermektir.

* API Server (kube-apiserver): Sistemin tek giriş kapısıdır. Teknik olarak bir REST API sunar. Siz bir komut verdiğinizde (kubectl ile), API Server bu isteği alır, kimlik doğrulaması yapar ve veritabanına(etcd) yazar.

* etcd: Kubernetes'in dağıtık veri tabanıdır. Tüm küme bilgisini (hangi pod nerede, hangi ayar geçerli) "Key-Value" (anahtar-değer) çifti olarak saklar. Çok kritiktir; etcd giderse küme "hafızasını" kaybeder.

* Scheduler (kube-scheduler): Bir algoritmadır. Yeni bir iş geldiğinde, makinelerin (Node) CPU ve RAM doluluk oranlarına bakar. En uygun makineyi matematiksel bir skorlama ile seçer.

* Controller Manager: Sistemin "bekçisidir". Sürekli bir döngüde çalışır: "Benim şu an kaç tane uygulamam çalışıyor?" ve "Aslında kaç tane çalışması gerekiyordu?" sorularını sorar. Eğer fark varsa, sistemi düzeltmek için emir yayınlar.

> Controller Manager, Kubelet'in tepesine dikilip "İşini yaptın mı?" diye sormaz. Bunun yerine API Server (ve dolayısıyla etcd) üzerinden bir karşılaştırma yapar.

> İşte o teknik akış:

> 1. Kubelet'in "Rapor" Verme İşi
> Kubelet, kendi üzerindeki konteynırların durumunu (çalışıyor mu, çöktü mü, RAM ne durumda?) sürekli izler. Bu bilgiyi düzenli aralıklarla API Server'a gönderir. API Server da bunu "Mevcut Durum" (Current State) olarak etcd'ye yazar.

> 2. Controller Manager'ın "Denetleme" İşi
> Controller Manager sürekli bir döngüdedir. API Server'a gidip iki listeyi karşılaştırır:

> *  İstenen Durum (Desired State): "Kullanıcı 3 tane uygulama çalışsın demişti."

> *  Mevcut Durum (Current State): "Kubelet'in raporuna göre şu an sadece 2 tane çalışıyor."

> 3. Aradaki Farkı Bildirme
> Eğer Controller Manager bir eksiklik (fark) görürse, durumu düzeltmek için API Server'a yeni bir talimat yazar: "Bir tane daha uygulama eksik, hemen bir tane daha oluşturulmalı!

### 2. Worker Node (İşçi Katmanı) - "Kas"

Burası uygulamanızın (kodunuzun) fiilen elektrik tükettiği, RAM harcadığı yerdir.

* Kubelet: Her Node içinde çalışan bir servis (agent). API Server'dan gelen "Senin üzerinde şu uygulama çalışmalı" talimatını alır. Sonra gider Docker veya Containerd gibi araçlara "Hadi bu uygulamayı ayağa kaldır" der. Uygulama çökerse, Kubelet onu tekrar başlatmaya çalışır.

> 1. Scheduler'ın Rolü (Karar Verici)
> Scheduler, API Server'ı izler. "Henüz bir yere atanmamış bir uygulama (Pod) var mı?" diye bakar. Bulduğunda, uygun Node'u seçer ve API Server'a der ki: "Ben kararımı verdim, bu uygulama Node-A'da çalışmalı." Scheduler'ın işi burada biter. Kubelet'i arayıp "Hadi çalıştır" demez.

> 1. Scheduler'ın Rolü (Karar Verici)
> Scheduler, API Server'ı izler. "Henüz bir yere atanmamış bir uygulama (Pod) var mı?" diye bakar. Bulduğunda, uygun Node'u seçer ve API Server'a der ki: "Ben kararımı verdim, bu uygulama Node-A'da çalışmalı." Scheduler'ın işi burada biter. Kubelet'i arayıp "Hadi çalıştır" demez.

> 2. API Server'ın Rolü (Haberci/Postacı)
> Scheduler'ın verdiği bu kararı alır ve veritabanına (etcd) yazar. Artık o uygulamanın künyesinde "Node-A'da çalışacak" bilgisi mühürlenmiştir.

> 3. Kubelet'in Rolü (İcracı)
> Her Node üzerindeki Kubelet, sürekli API Server'a sorar: "Benim üzerimde çalışması gereken yeni bir görev var mı?".
> Kubelet, API Server'da kendi adı (Node-A) ile eşleşen bir görev görünce o talimatı çeker (pull eder).
> Talimatı aldıktan sonra kendi üzerindeki konteynırları (Docker/Containerd) çalıştırır.

* Kube-proxy: Sistemin ağ (network) sorumlusudur. Her Node'un üzerinde sanal bir trafik polisi gibi durur. Gelen internet paketlerini doğru konteynıra yönlendirmek için bilgisayarın ağ kurallarını (iptables veya IPVS) anlık olarak günceller.

### Teknik İş Akışı (Örnek: Bir Web Sitesi Yayına Almak)
Süreci bir "istek" üzerinden teknik adımlarla takip edelim:

1. İstek: Siz terminalden "Bana bir Nginx web sunucusu kur" dersiniz.

2. Kayıt: API Server bu isteği alır ve etcd veri tabanına "Henüz çalışmayan bir Nginx isteği var" diye kaydeder.

3. Planlama: Scheduler veri tabanındaki bu değişikliği görür. "Node-2'nin kaynakları müsait, oraya kuralım" der ve bu kararı API Server'a bildirir.

4. Emir: API Server, Node-2'deki Kubelet'e "Senin sıran, Nginx'i çalıştır" der.

5. Uygulama: Kubelet, konteynır motoruna (Container Runtime) komut verir ve uygulama ayağa kalkar.

6. Erişim: Kube-proxy, dışarıdan gelen birinin bu Nginx'e ulaşabilmesi için ağ yollarını açar.

## kind

<p>Kind ile kubernatesi cluster'ı yaratılabilir.Aşağıdaki siteden kind'ın işletim sistemine kurulum komutları ve create cluster komutları bulunuyor.</p>

https://kind.sigs.k8s.io/

```yaml
kind: Cluster
apiVersion: kind.x-k8s.io/v1alpha4
# One control-plane node and three worker nodes
nodes:
- role: control-plane
- role: worker
- role: worker
- role: worker
```

<p><b>cluster.yaml</b> isimli dosya yukarıdaki yaml config kopyalanır ve aşağıdaki komut çalıştırılınca 1 master node ve 3 worker node create edilir.</p>

```command
kind create cluster --config=cluster.yaml --name=backendguru
```

## kube-system

<img width="331" height="109" alt="image" src="https://github.com/user-attachments/assets/1b694c83-2413-4351-bb01-4422bd347f81" />

<p><b>kube-system</b> içerisinde kubernates bileşenleri bulunmaktadır.</p>

<p><b>kubectl get pods -A -o wide</b> komutu ile tüm namespace'lerdeki pod'lar listelenir ve etcd pod'u bulunur ve aşağıdaki komut ile etcd logları listelenebilir, burada <b>-n kube-system</b> parametresi eklenmezse default namespace de arama yapar ve log listelenmez mutlaka <b>-n kube-system</b> parametresi eklenmesi gerekir.</p>

<b>kubectl logs -f etcd-backendguru-control-plane -n kube-system</b>

## kubectx

https://github.com/ahmetb/kubectx

Normalde farklı Kubernetes cluster'ları arasında geçiş yapmak için uzun bir komut yazmanız gerekir.

<b>kubectl config use-context <context-adı></b>

<b>kubectx</b> ile sadece kubectx yazarak mevcut cluster listesini görebilirsiniz.

<b>kubectx <context-adı></b> yazarak anında o cluster'a geçiş yapabilirsiniz.

<b>kubectx</b> - komutuyla bir önceki cluster'ınıza geri dönebilirsiniz (terminaldeki cd - gibi).

## K9s

https://github.com/derailed/k9s

<p>K9s, Kubernetes cluster'larını yönetmek ve izlemek için kullanılan, terminal tabanlı (TUI - Terminal User Interface) oldukça popüler ve güçlü bir açık kaynaklı araçtır.K9s size terminal içinde görsel bir "dashboard" sunar.</p>

## CoreDns

<img width="425" height="44" alt="image" src="https://github.com/user-attachments/assets/7c0fcfce-f96f-44a4-a2ff-88f3047865db" />

CoreDns kubernates'in internal dns'dir.Bunu şöyle düşünebilirsin İnternette bir web sitesine girmek için google.com yazarsın ve arkadaki DNS sunucusu bunu bir IP adresine çevirir. Kubernetes içinde de Pod'lar ve Servisler birbirine bağlanırken IP adreslerini ezberlemek yerine isimleri kullanır.


<b>Neden "Internal" (İç) DNS Deniyor?</b>

* Sadece Cluster İçinde Geçerlidir.my-api-service şeklindeki bir isim, senin bilgisayarındaki tarayıcıda çalışmaz. Sadece cluster içindeki bir Pod'un terminalinde çalışır.

* Sen yeni bir Service oluşturduğun an, CoreDNS bunu fark eder ve ona otomatik bir iç domain adı atar. Örneğin: servis-adi.namespace-adi.svc.cluster.local

* Kubernetes'te Pod'lar ölür ve yeni IP'lerle yeniden doğar. CoreDNS, bu IP değişimlerini anlık olarak takip eder. Sen hala aynı ismi (örneğin backend-db) kullanarak bağlanmaya devam edersin, CoreDNS seni yeni IP'ye yönlendirir.

<img width="569" height="51" alt="image" src="https://github.com/user-attachments/assets/08b62c74-6488-460b-b0c9-397d000248e5" />

<b>1. kube-dns İsmi</b>

<p>Burada kafa karıştırıcı bir durum olabilir: "Biz CoreDNS konuşuyorduk, neden kube-dns yazıyor?"
Kubernetes, CoreDNS'e geçmeden önce eski DNS sisteminin adı kube-dns idi. Geriye dönük uyumluluk bozulmasın diye (birçok uygulama bu ismi aradığı için), CoreDNS yüklü olsa bile servis ismi halen kube-dns olarak kalır.</p>

<b>2. PORT(S) Sütunu (Kritik Nokta)</b>

<p>Burada üç tane port görüyorsun:</p>
<p>53/UDP: Standart, hızlı DNS sorguları için.</p>
<p>53/TCP: Büyük verili DNS yanıtları için.</p>
<p>9153/TCP: Bu port Prometheus içindir. CoreDNS'in sağlık durumunu ve performans metriklerini (kaç sorgu geldi, kaçı hata verdi vb.) izlemek için kullanılır.</p>

<b>3. CLUSTER-IP: 10.96.0.10</b>

<p>Bu IP adresi çok özeldir. Cluster içindeki her Pod, /etc/resolv.conf dosyasında DNS sunucusu olarak bu IP'yi görür.</p>
<p>Bu IP bir "sanal IP"dir (ClusterIP).</p>
<p>Bu IP'ye gelen her istek, arkadaki CoreDNS podlarına (genelde 2 adet olur) dağıtılır.</p>
<p>Şu an cluster içindeki tüm trafik bu 10.96.0.10 adresine gidip "Bana veritabanının IP'sini ver" veya "https://www.google.com/search?q=google.com nerede?" diye soruyor. Servis de bu talebi 53 numaralı port üzerinden CoreDNS podlarına iletiyor.</p>
<p>Bu sistemin düzgün çalıştığını teyit etmek istersen, rastgele bir podun içine girip cat /etc/resolv.conf yazabilirsin. Orada nameserver 10.96.0.10 satırını görmen gerekir.</p>

## endpoints

```command
kubectl get endpoints -A
```

<img width="686" height="83" alt="image" src="https://github.com/user-attachments/assets/d8d50aa8-2f2f-4bb0-92bf-2901a7e98710" />


Endpoints, bir Service'in (kube-dns gibi) arkasında aslında hangi gerçek IP'lerin ve Pod'ların olduğunu gösteren listedir.

Görseldeki Verileri Çözelim:

<b>1. kube-dns Satırı</b>

<p>ENDPOINTS Sütunu: Burada birden fazla IP görüyorsun (10.244.0.2, 10.244.0.4 vb.).</p>

<p>Ne Anlama Geliyor? Bu, senin DNS servisin için arkada iki farklı CoreDNS Pod'unun çalıştığını kanıtlıyor. Kubernetes, yüksek erişilebilirlik (high availability) sağlamak için DNS'i genelde 2 kopya (replica) olarak çalıştırır. Biri çökerse diğeri talepleri karşılamaya devam eder.</p>

<p>Portlar: Her bir IP için hem 53 hem de 9153 portlarının açık olduğunu görüyorsun.</p>

<b>2. kubernetes Satırı (default Namespace)</b>

<p>Endpoint: 172.21.0.6:6443</p>

<p>Ne Anlama Geliyor? Bu senin API Server'ının (Kubernetes'in beyni) gerçek IP adresidir. Pod'lar Kubernetes API'siyle konuşmak istediklerinde aslında bu endpoint'e giderler.</p>

## Events

1. nginx isimli bir pod yaratılır.

```command
kubectl run nginx --image=nginx   
```
2. nginx isimli pod'un tanımlarına bakılır.Aşağıda events de kırmızı olan yerde events'in oluşma adımlarını görebilirsiniz.

```command
kubectl describe pod nginx   
```

<img width="956" height="565" alt="image" src="https://github.com/user-attachments/assets/e47641d4-2305-4578-aefe-2e8aaee197e3" />

3. Sonra expose komutu ile port verilerek dışarı açılır ve servis yaratılmış olur.

```command
kubectl expose pod nginx --port=32457
```

<img width="626" height="160" alt="image" src="https://github.com/user-attachments/assets/4d849e73-33e1-41b9-a256-f6d171a60b0a" />

4. wget veya curl ile ardık domain adı ile pod'a erişilebilir.

```command
wget -c http://nginx:32457
```

## Pod Sınırlamaları (Neden Raw Pod Kullanılmaz?)


<p>Yalın bir Pod (Raw Pod), Kubernetes tarafından yönetilmeyen, "kendi başına" bırakılmış en küçük birimdir. Bu şekilde kullanım şu sorunlara yol açar:</p>

* Manuel Yönetim: Her bir Pod'u tek tek oluşturmak ve takip etmek zahmetlidir.
* Dayanıksızlık (No Self-healing): Eğer bir Pod çökerse veya bulunduğu düğüm (node) kapanırsa, sistem yeni bir Pod'u otomatik olarak oluşturmaz.
* Ölçekleme Sorunu (No Scaling): Artan trafik karşısında yeni kopyalar oluşturmak manuel müdahale gerektirir.
* Güncelleme Zorluğu: Uygulamanın yeni versiyonuna geçerken kesintisiz bir geçiş (Rolling Update) yapmak imkansızdır.

<p>Pod'ları doğrudan değil, onları yöneten kontrolcüler aracılığıyla oluşturmalıyız:</p>

<b>Pod (Raw) ❌  →  ReplicaSet + Deployment ✅</b>

Neden Deployment?

* Self-healing: Pod çökerse Deployment onu hemen yeniden ayağa kaldırır.
* Auto-scaling: İhtiyaca göre Pod sayısını otomatik artırıp azaltabilir.
* Rolling Updates: Uygulamayı sıfır kesinti (zero-downtime) ile güncelleyebilir.
* Rollback: Bir hata durumunda eski versiyona kolayca geri dönebilir.

## ReplicaSet Nedir?

<p>ReplicaSet, belirtilen sayıda Pod'un her zaman çalışmasını garantiler.</p>

```yaml
apiVersion: apps/v1
kind: ReplicaSet
metadata:
  name: nginx-replicaset
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
```

### ReplicaSet Özellikler

<b>Self-Healing</b>

```bash
kubectl delete pod nginx-replicaset-abc123
# Yeni pod otomatik oluşur!
kubectl get pods
```

<b>Scaling</b>

```cmd
kubectl scale replicaset nginx-replicaset --replicas=5
kubectl get pods -w
```

<b>Label Selector</b>

<p>Kubernetes'te ReplicaSet, Pod'ları isimlerine göre değil, sahip oldukları Etiketlere (Labels) göre tanır ve yönetir.</p>

<p><b>1-)Takip Mekanizması:</b> ReplicaSet, <b>spec.selector</b> kısmında tanımlanan etiketleri tarar. Bu etiketlere sahip olan her Pod'u "kendi ekibinden" sayar.</p>

<p><b>2-)Kontrol Kaybı:</b> Eğer bir Pod'un etiketi çalışma anında değiştirilirse (örneğin app: nginx olan etiket app: test yapılırsa), ReplicaSet o Pod'u artık tanıyamaz.</p>

<p><b>3-)Sonuç:</b> Kontrolü kaybeden ReplicaSet, "eksik Pod var" diye düşünerek hemen yeni bir Pod oluşturur. Etiketi değişen eski Pod ise artık hiçbir yere bağlı olmayan, bağımsız bir Pod (Orphaned Pod) olarak kalmaya devam eder.</p>

<p>ReplicaSet'in çalışabilmesi için selector kısmındaki etiketin, template içindeki etiketle birebir aynı olması gerekir.</p>

## Deployment - Production Ready

<p>Deployment, ReplicaSet'lerin üstünde bir abstraction katmanıdır.</p>

```yaml
apiVersion: apps/v1
kind: Deployment
metadata:
  name: nginx-deployment
spec:
  replicas: 3
  selector:
    matchLabels:
      app: nginx
  template:
    metadata:
      labels:
        app: nginx
    spec:
      containers:
      - name: nginx
        image: nginx:1.21
        ports:
        - containerPort: 80
```

<p>Deployment, doğrudan Pod'ları yönetmez.Deployment, bir ReplicaSet oluşturur.ReplicaSet ise Pod'ları oluşturur ve yönetir.</p>

<p><b>Neden Deployment kullanıyoruz?</b></p>

<p>Çünkü görseldeki bu YAML dosyasında image: nginx:1.21 kısmını 1.22 yapıp güncellediğinde; Deployment yeni bir ReplicaSet oluşturur ve Pod'ları sırayla (hiç kesinti olmadan) yeni versiyona taşır. ReplicaSet bunu tek başına yapamazdı.</p>

### deployment,replicaset ve pod arasındaki ilişki

```bash
kubectl get deploy,replicaset,pod
```
<img width="472" height="193" alt="image" src="https://github.com/user-attachments/assets/8ecdc986-92dd-459b-a2c3-41992928fe88" />

<p>Deployment replicaset'i yönetiyor, replicaset de pod'u yönetiyor.</p>

### Rolling Update Strategy

<b>1-)Default Strategy: RollingUpdate</b>

```yaml
spec:
  strategy:
    type: RollingUpdate
    rollingUpdate:
      maxUnavailable: 25%  # En fazla %25 pod down
      maxSurge: 25%        # En fazla %25 extra pod
```

<b>Bu Ayarlar Ne İşe Yarar?</b>

<p>Bu iki parametre, Deployment güncellenirken (örneğin imaj versiyonu değiştiğinde) Kubernetes'in ne kadar "agresif" veya "güvenli" davranacağını belirler:</p>

<p><b>maxUnavailable: 25%:</b> Güncelleme sırasında toplam Pod sayısının en fazla ne kadarının hizmet dışı kalabileceğini söyler. Yani sistemin her zaman en az %75 kapasiteyle ayakta kalmasını garanti eder.</p>

<p><b>maxSurge: 25%:</b> Güncelleme sırasında hedeflenen Pod sayısının en fazla ne kadar üzerine çıkılabileceğini belirler. Yeni versiyon Pod'lar ayağa kalkarken geçici olarak %25 daha fazla kaynak (CPU/RAM) kullanılmasına izin verir.</p>

<b>Örnek:</b> Eğer 4 Pod'un varsa;

* maxSurge sayesinde 1 tane yeni (5. Pod) oluşturulur.
* maxUnavailable sayesinde 1 tane eski Pod silinebilir.

<p>Bu şekilde döngü, tüm Pod'lar güncellenene kadar devam eder.</p>

<b>2-)Recreate Strategy</b>

```yaml
spec:
  strategy:
    type: Recreate  # Önce tüm pod'ları sil, sonra yenilerini oluştur
```

<p>Bu strateji, RollingUpdate'in tam tersi şekilde çalışır. "Hep ya da hiç" mantığına sahiptir.</p>

<p><b>Nasıl Çalışır?:</b> Bir güncelleme başlattığında Kubernetes önce mevcut olan tüm eski Pod'ları aynı anda siler (Terminate eder). Sistemde hiç Pod kalmadığından emin olduktan sonra yeni versiyon Pod'ları ayağa kaldırır.</p>

<p><b>Kesinti (Downtime):</b> Eski Pod'lar silindiği ve yenileri henüz hazır olmadığı için bu işlem sırasında uygulaman bir süre erişilemez olur.</p>

<p><b>Neden Kullanılır?:</b></p>

<p>Uygulamanın aynı anda iki farklı versiyonunun (v1 ve v2) çalışmasına izin verilmeyen durumlar (örneğin veritabanı şeması değişiklikleri).</p>

<p>Eski versiyon tamamen kapanmadan yenisinin açılması kilitlenmelere (lock) sebep oluyorsa.</p>

<b>NOT:Production'da RollingUpdate kullanın!</b>

<p>Update Strategy, Deployment'ın en güçlü ve onu ReplicaSet'ten ayıran temel özelliklerinden biridir.ReplicaSet'in görevi sadece "sayı saymak" iken, Deployment "yönetim ve versiyonlama" katmanıdır. Bu stratejiler sayesinde uygulamanın yeni bir sürüme nasıl geçeceğine sen karar verirsin.</p>

### Rolling Update Demo

```bash
# Deployment oluştur
kubectl create deployment nginx --image=nginx:1.20
# Rolling update başlat
kubectl set image deployment/nginx nginx=nginx:1.21
# Update sürecini izle
kubectl rollout status deployment/nginx
# Rollout history
kubectl rollout history deployment/nginx
```

<b>Update Süreci:</b>
1. Yeni ReplicaSet oluştur.
2. Yeni Pod'ları kademeli olarak başlat.
3. Eski Pod'ları kademeli olarak sil.
4. Eski ReplicaSet'i scale down yap.

```bash
kubectl set image deployment/nginx nginx=nginx:1.21
```

<p><b><u>1. deployment/nginx Nedir?</u></b></p>

<p>Bu ifade, hangi kaynağı (resource) hedeflediğini belirtir.</p>

<p>deployment: Kubernetes'te uygulamanızın "nasıl" çalışacağını (kaç kopya olacağı, hangi imajın kullanılacağı gibi) yöneten nesne türüdür.</p>

<p>nginx: Senin bu deployment'a verdiğin özel isimdir.</p>

<p>Özetle: "Türü 'deployment' olan ve adı 'nginx' olan kaynağı seç" demiş oluyorsun.</p>

<p><b><u>2. nginx=nginx:1.21 Nedir?</u></b></p>

<p>Bu kısım, yapılacak değişikliğin içeriğidir:</p>

<p>Soldaki nginx: Deployment'ın içindeki konteynerın adıdır. Bir deployment içinde birden fazla konteyner olabilir, bu yüzden hangisini güncellediğini belirtmen gerekir.</p>

<p>Sağdaki nginx:1.21: Bu konteynerın kullanacağı yeni imaj ve versiyondur (Docker image tag).</p>

<p>Özetle: "Konteynerın imajını nginx'in 1.21 versiyonuyla değiştir" demiş oluyorsun.</p>

<p><b>Komutun Tam Mantığı</b></p>

<p>Bu komutu çalıştırdığında Kubernetes şunları yapar:</p>

<p>Mevcut nginx isimli deployment'ı bulur.</p>

<p>İçindeki konteynerın imaj sürümünü 1.21 olarak günceller.</p>

<p>Rolling Update (Kademeli Güncelleme) başlatır: Eski versiyonu kullanan pod'ları tek tek kapatıp, yeni versiyonu kullanan yeni pod'ları ayağa kaldırır. Böylece uygulaman hiç kesintiye uğramadan güncellenmiş olur.</p>

### Rollback İşlemleri

<b>Rollback Commands</b>

```bash
# Önceki versiyona dön
kubectl rollout undo deployment/nginx
# Belirli revision'a dön
kubectl rollout undo deployment/nginx --to-revision=1
# Revision geçmişi
kubectl rollout history deployment/nginx
# Belirli revision detayı
kubectl rollout history deployment/nginx --revision=2
```

<b>Rollback Senaryoları:</b>
1. Yeni image'da bug var
2. Performance degradation
3. Security vulnerability

### Health Checks ve Probes

<b>A-) Liveness Probe - Container yaşıyor mu?</b>

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
  initialDelaySeconds: 30
  periodSeconds: 10
```

<p>Bu ayar, Kubernetes'in kendi kendini iyileştirme (self-healing) özelliğinin kalbidir. Pod'un sadece "çalışıyor" (running) görünmesi yetmez; içerideki uygulamanın gerçekten sağlıklı olup olmadığını kontrol eder.</p>

<p><b>httpGet:</b> Kubernetes, belirtilen /health yoluna (path) ve 8080 portuna düzenli olarak HTTP istekleri gönderir. Eğer 200-399 arası bir kod dönerse her şey yolunda demektir.</p>

<p><b>initialDelaySeconds: 30:</b> Uygulamanın ayağa kalkması zaman alabilir. Kubernetes'e "Pod başladıktan sonra kontrol etmek için 30 saniye bekle, hemen hata verme" der.</p>

<p><b>periodSeconds: 10:</b> Kontrolün ne sıklıkla yapılacağını belirler. Bu örnekte her 10 saniyede bir kontrol yapılır.</p>

<b>Ne zaman devreye girer?</b>

<p>Eğer uygulama kilitlenirse (deadlock) veya /health adresi hata döndürmeye başlarsa, Kubernetes bu Pod'un "öldüğüne" karar verir ve onu otomatik olarak yeniden başlatır (restart).</p>

<p><b>Pod Ayaklandı Ama Uygulama Hata Veriyor Senaryosu</b></p>

1. Görünürde Sorun Yok: kubectl get pods yazdığında Pod'un durumunu Running olarak görürsün. Çünkü konteyner teknik olarak başlamıştır.
2. İçeride Felaket: Uygulama içeride kilitlenmiş (deadlock), veritabanına bağlanamadığı için hata veriyor veya sonsuz döngüye girmiş olabilir.
3. Liveness Probe Devreye Girer: Belirlediğin /health yoluna istek atar. Uygulama cevap veremediği veya hata kodu (örneğin 500) döndüğü an Kubernetes durumu anlar.
4. Müdahale: Kubernetes, "Bu Pod yaşıyor ama işe yaramıyor" der ve konteynerı kill edip yeniden başlatır (restart).

<b>B-) Readiness Probe - Traffic almaya hazır mı?</b>

```yaml
readinessProbe:
  httpGet:
    path: /ready
    port: 8080
  initialDelaySeconds: 5
  periodSeconds: 5
```

<p><b>Readiness Probe:</b> "Hazır mısın?" Kontrolü
Daha önce konuştuğumuz Liveness Probe uygulamanın "yaşayıp yaşamadığına" bakarken, bu Readiness Probe uygulamanın "trafik almaya hazır olup olmadığına" bakar.</p>

<p><b>Felsefesi:</b> Uygulama ayağa kalkmış olabilir (Running) ancak veritabanına bağlanması, büyük bir önbelleği (cache) yüklemesi veya konfigürasyonları okuması 10-20 saniye sürebilir.</p>

<p><b>Etkisi:</b> Eğer bu kontrol başarısız olursa, Kubernetes Pod'u öldürmez. Sadece o Pod'un bağlı olduğu Service üzerinden ona giden trafiği keser.</p>

### Kubernetes Probe Yöntemleri (Probe Types)

<p>Kubernetes bir konteynerın sağlıklı olup olmadığını anlamak için şu üç yoldan birini kullanabilir:</p>

1. HTTP Probe (httpGet)

<p>En yaygın yöntemdir. Kubernetes, konteyner içindeki bir web adresine (endpoint) istek atar.</p>

<p><b>Mantık:</b> Eğer dönen HTTP kodu 200-399 arasındaysa sonuç "Başarılı" sayılır.</p>

```yaml
livenessProbe:
  httpGet:
    path: /health
    port: 8080
    httpHeaders:
    - name: Custom-Header
      value: Awesome
```
Not: Görseldeki gibi özel bir httpHeaders ekleyerek isteği özelleştirebilirsin.

2. TCP Probe (tcpSocket)

<p>Uygulaman bir web sunucusu değilse (örneğin bir veritabanı veya cache servisi), sadece belirli bir portun açık olup olmadığını kontrol eder.</p>

<p><b>Mantık:</b> Belirtilen porta bir TCP bağlantısı kurabilirse sonuç "Başarılı" sayılır.</p>

```yaml
livenessProbe:
  tcpSocket:
    port: 8080
```

3. Command Probe (exec)

<p>Konteynerın içinde doğrudan bir komut çalıştırır.</p>

<p><b>Mantık:</b> Komut çalıştıktan sonra çıkış kodu (exit code) 0 ise sonuç "Başarılı" sayılır. 0 dışındaki her şey hata kabul edilir.</p>

```yaml
livenessProbe:
  exec:
    command:
    - cat
    - /tmp/healthy
```

<p><b>Hangisini Seçmelisin?</b></p>

* Uygulaman bir Web API ise: httpGet en iyisidir.
* Uygulaman Redis, MySQL gibi bir servis ise: tcpSocket tercih edilir.
* Çok özel bir kontrol (örneğin dosya kontrolü veya script çalıştırma) gerekiyorsa: exec kullanılır.

### yaml

<p>Deployment veya pod'ın yaml bilgisi aşağıdaki komutlar commandline da gösterilir.</p>

```bash
kubectl get deploy nginx -o yaml
```
<img width="400" height="608" alt="image" src="https://github.com/user-attachments/assets/32c43fc2-be49-49d8-b0e3-3cb4030e98a8" />


```bash
kubectl get pods nginx-657fc959f7-7pvbc -o yaml
```
<img width="503" height="452" alt="image" src="https://github.com/user-attachments/assets/39a092d6-72e4-43ad-aa24-0b722e699408" />

### kubect delete

<p>nginx isimli deployment aşağıdaki komut ile silinir.</p>

```bash
kubect delete deploy nginx
```

### kubectl apply -f

```bash
kubectl apply -f user-service-deployment.yaml
```

<p>
<b>kubectl apply</b> komutuyla birlikte kullanıldığında, belirttiğin YAML veya JSON dosyasındaki yapılandırmayı (konfigürasyonu) Kubernetes kümesine iletir.Eğer dosyadaki kaynak (deployment, service vb.) kümede yoksa oluşturulur.Eğer zaten varsa, dosyadaki güncel bilgilerle mevcut olan güncellenir.-f "file" dosyasının kısaltmasıdır.
</p>

### kubectl describe

```bash
kubectl describe pod order-service-b6965c78d-hckm8
```
<p><b>kubectl describe pod</b> komutu, Kubernetes'te bir Pod'un detaylı röntgenini çekmek gibidir. Bu komut, bir podun neden çalışmadığını, hangi aşamalardan geçtiğini veya o anki sağlık durumunu anlamak için kullanılan en temel sorun giderme aracıdır.</p>

### CrashLoopBackOff

<p>Podun sürekli çöküp yeniden başladığını gösteren bir durumdur.Kubernetes denemeyi bırakmaz; ancak sistemi yormamak için her deneme arasındaki süreyi (bekleme süresini) kademeli olarak artırır.Süre 5 dakikaya kadar çıkabilir ama döngü hep devam eder.</p>

# Kubernetes Networking Model

## Temel Prensipler:

1. Her Pod'un unique IP'si vardır
2. Pod'lar birbirleriyle doğrudan iletişim kurabilir
3. Node'lar Pod'larla NAT olmadan iletişim kurar
4. Pod içindeki container'lar localhost üzerinden iletişim kurar

<img width="383" height="163" alt="image" src="https://github.com/user-attachments/assets/2c81947a-2987-4c48-b770-ccf2b66c2fbf" />

## Pod IP'lerinin Problemleri

<b>Sorunlar:</b>

* Pod IP'leri değişken (restart'ta yeni IP)
* Pod discovery nasıl yapılacak?
* Load balancing manuel
* External erişim mümkün değil

<b>Çözüm: Service Abstraction</b>

<b>Pod'lar (Ephemeral) + Service (Stable)</b>

Service, Pod'lara <b>stable network identity</b> sağlar


<b><u>1. Temel Sorun: Podlar "Ölümlüdür" (Ephemeral)</b></u>

<p>Kubernetes'te Pod'lar geçicidir. Bir Pod çöktüğünde veya yeniden başlatıldığında IP adresi değişir. Eğer uygulamanızın diğer parçaları (örneğin bir frontend) doğrudan bu dinamik IP'lere bağlanmaya çalışırsa, her restart işleminde bağlantı kopar.</p>
<p>Problem: Sürekli değişen IP'leri takip etmek imkansızdır.</p>

<b><u>2. Service Abstraction (Servis Soyutlaması) Çözümü</b></u>

<p>Görseldeki formül her şeyi özetliyor: Pod (Geğişken) + Service (Sabit) = ✅</p>
<p>Kubernetes Service objesi, bir grup Pod'un önüne koyulan "sabit bir kapı" gibidir.</p>
<p>Stable Network Identity: Servis'in kendine ait, hiç değişmeyen sabit bir IP adresi ve DNS adı vardır.</p>
<p>Discovery: Uygulamalar artık Pod IP'lerini değil, sadece Servis ismini bilirler.</p>
<p>Load Balancing: Gelen istekleri arkadaki canlı Pod'lara otomatik olarak dağıtır.</p>

<b><u>Özetle Görselin Mesajı:</b></u>
<p>Pod'lar gelir geçer, ölür ve yeni IP ile doğar. Service ise o Pod'lara ulaşmak için kullanılan, asla değişmeyen, güvenilir ve sabit bir iletişim noktası (abstraction) sağlar. Bu sayede sistem içindeki trafik kesintiye uğramaz.</p>

## Service Nedir?

<p>Service, Pod'ların önünde duran ve onlara stable network endpoint sağlayan bir abstraction'dır.</p>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service
spec:
  selector:
    app: user-service
  ports:
    - protocol: TCP
      port: 80         # Service port
      targetPort: 8080 # Pod port
  type: ClusterIP
```

<b>Service → Label Selector → Pod'lar</b>


<b>Bu YAML Dosyasındaki Kritik Alanlar:</b>
* <b>selector (app: user-service):</b> Bu servis, etiketinde (label) <b>app: user-service</b> yazan tüm Pod'ları bulur ve trafiği onlara yönlendirir.

* <b>port (80):</b> Servisin kendi portudur. Küme içindeki diğer uygulamalar bu servise 80 portundan ulaşır.

* <b>targetPort (8080):</b> Trafiğin Pod'un içindeki konteynere hangi porttan teslim edileceğini belirler. Uygulamanız muhtemelen 8080 portunda dinleme yapıyordur.

* <b>type: ClusterIP:</b> Bu servisin sadece küme içerisinden (internal) erişilebilir olduğunu, dış dünyaya kapalı olduğunu belirtir.

## Service Types

1. ClusterIP (Default)
* <b>Internal cluster</b> erişimi
* <b>Port:</b> Cluster içi IP
* <b>Kullanım:</b> Microservices arası iletişim
2. NodePort
* <b>External</b> erişim
* <b>Port:</b> 30000-32767 arası
* <b>Kullanım:</b> Development/testing
3. LoadBalancer
* <b>Cloud provider</b> load balancer
* <b>Kullanım:</b> Production external erişim
4. ExternalName
* <b>DNS CNAME</b> mapping
* <b>Kullanım:</b> External service'leri cluster'a dahil etme

### ClusterIP Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service-clusterip
spec:
  type: ClusterIP  # Belirtilmezse varsayılan olarak budur
  selector:
    app: user-service
  ports:
    - port: 80         # Diğer servislerin ulaştığı port
      targetPort: 8080 # Pod içindeki uygulamanın dinlediği port
      protocol: TCP
```

<b>Özellikler:</b>

* Sadece cluster içi erişim
* Default service type
* Service discovery için kullanılır
* DNS name: service-name.namespace.svc.cluster.local

<b>Temel Özellikler</b>
* <b>Sadece Cluster İçi Erişim:</b> Bu servis tipine dış dünyadan (internet üzerinden) doğrudan ulaşılamaz. Sadece küme (cluster) içindeki podlar birbirine ulaşabilir.

* <b>Varsayılan Tür (Default):</b> Bir servis oluştururken type belirtmezseniz Kubernetes bunu otomatik olarak ClusterIP yapar.

* <b>Service Discovery:</b> Mikroservislerin birbirini bulmasını sağlar. Frontend podu, backend podunun IP'sini bilmek zorunda değildir; servisin ismini bilmesi yeterlidir.

* <b>DNS Yapısı:</b> Kubernetes içerisinde her servise bir DNS adı atanır. Tam formatı şöyledir: <b>service-name.namespace.svc.cluster.local</b>

<b>Neden Kullanılır?</b>
<p>Güvenlik nedeniyle internete açılması gerekmeyen veritabanları, yetkilendirme servisleri (auth) veya backend API'lar için idealdir. Sadece aynı kümedeki uygulamalar (örneğin senin frontend podun) bu servisi kullanarak veriye ulaşabilir.</p>

### NodePort Service

<p>NodePort, ClusterIP'nin üzerine inşa edilen bir servis tipidir. Sadece küme içinden değil, kümenin dışından (internet veya yerel ağ) servislerinize ulaşmanızı sağlar.</p>

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service-nodeport
spec:
  type: NodePort
  selector:
    app: user-service
  ports:
    - port: 80         # Servis portu (Cluster içi)
      targetPort: 8080 # Pod içindeki uygulamanın portu
      nodePort: 30080  # Dış dünyadan erişim portu (30000-32767 arası)
```

<b>Temel Özellikler</b>
* <b>Cluster Dışından Erişim:</b> Kümenizin herhangi bir düğümünün (Node) IP adresini ve belirlediğiniz nodePort'u kullanarak servise ulaşabilirsiniz.
* <b>Port Aralığı:</b> Varsayılan olarak sadece 30000-32767 arasındaki portları kullanmanıza izin verir.
* <b>Çalışma Mantığı:</b> Bir istek <Node-IP>:30080 adresine geldiğinde, Kubernetes bu isteği otomatik olarak ilgili Pod'un targetPort'una yönlendirir.
* <b>Erişim Komutu:</b> 
```yaml
# Cluster dışından erişim
curl http://<node-ip>:30080  
```
<b>Dikkat Edilmesi Gerekenler</b>
* <b>Production'da Önerilmez:</b> Güvenlik açıklarına yol açabileceği, port yönetimi zor olduğu ve Node IP'leri değişebileceği için canlı ortamlarda (Production) genellikle tercih edilmez.
* <b>Alternatif:</b> Canlı sistemlerde bunun yerine genellikle LoadBalancer tipi servisler veya Ingress kullanılır.
* <b>Sınırlama:</b> Her port sadece bir servis tarafından kullanılabilir (çakışma riski).

<b>Kubernetes NodePort & Kube-Proxy Özeti</b>

* <b>Erişim: type:</b> NodePort servisi açıldığında, belirlenen port (örn: 30001) cluster'daki tüm Node'larda rezerve edilir.
* <b>IP Mantığı:</b> Herhangi bir Node'un fiziksel IP'si ve bu port ile (10.0.0.1:30001) servise ulaşılabilir.
* <b>Kube-Proxy Rolü:</b> Trafik polisi gibi çalışır.
  * İsteği karşılar ve arka planda uygun bir Pod'a yönlendirir.
* <b>IP Forwarding:</b> Eğer istek attığın Node'da o Pod yoksa, kube-proxy isteği ağ üzerinden (IP forwarding/NAT kullanarak) Pod'un yaşadığı diğer Node'a yönlendirir.

<p>30001 port'u rezerve edilmişse ve sen tüm node'ların ip'sini biliyorsan ve 30001 portu ile hangi makinaya gidersen git seni uygun node yönledirecektir.Yönlendirme işlemini kube-poxy deki ip forwarding yardımı ile yapılmaktadır.<p>

### LoadBalancer Service

```yaml
apiVersion: v1
kind: Service
metadata:
  name: user-service-lb
spec:
  type: LoadBalancer
  selector:
    app: user-service
  ports:
    - port: 80         # Dış dünyadan gelen isteklerin portu
      targetPort: 8080 # Pod içindeki uygulamanın portu
```

<p>Kubernetes'te uygulamaları dış dünyaya açmanın en profesyonel ve standart yolu olan LoadBalancer Service tipidir. Bulut sağlayıcıları (AWS, GCP, Azure) ile tam entegre çalışır.</p>

<b>LoadBalancer Service Nedir?</b>
<p>NodePort'un bir adım ötesidir. Kubernetes, bu servis tipini kullandığınızda bulut sağlayıcınızdan otomatik olarak gerçek bir dış IP (External IP) ve bir yük dengeleyici (Load Balancer) talep eder.</p>

<b>Temel Özellikler</b>

* <b>Cloud Provider Integration:</b> Bulut platformlarıyla doğrudan konuşur.
  * <b>AWS:</b> Network/Application Load Balancer oluşturur.
  * <b>GCP:</b> Google Cloud Load Balancer oluşturur.
  * <b>Azure:</b> Azure Load Balancer oluşturur.
* <b>Tek Bir Dış IP:</b> NodePort gibi her node'un IP'sini bilmenize gerek kalmaz; size tek bir sabit dış IP sağlar.
* <b>Otomatik Yük Dengeleme:</b> Gelen trafik, bulut sağlayıcısının altyapısı üzerinden podlarınıza sağlıklı bir şekilde dağıtılır.

<p>Kubernetes'te bir servis yaratınca bulut sağlayıcılar (AWS gibi), fiziksel olarak bir Load Balancer makinesi/servisi ayarlar ve Kubernetes pod'larını birer 'listener' olarak bu Load Balancer'a bağlar.</p>

<b>Hangi Durumda Kullanılır?</b>
<p>Gerçek dünya projelerinde (Production), kullanıcıların web sitenize veya API'nıza ulaşması için kullanılan ana yöntemdir.</p>

<p>Kubernetes'te bir Service bileşeni yaratıldığında, otomatik olarak bir DNS adı (hostname) oluşturulur ve Kubernetes'in iç DNS yapısına (CoreDNS) kaydedilir. Böylece Pod'lar birbirlerine IP adresleri yerine bu DNS adları üzerinden erişebilirler.Bu işleme <b>service descovery</b> denir.</p>
<p>Pod'un ip si değişince service yeni pod bind oluyor.</p>

### Ingress - Advanced Routing

<p>Ingress, HTTP/HTTPS routing'i yönetir ve cluster'a gelen external traffic'i yönlendirir.</p>

```yaml
apiVersion: networking.k8s.io/v1
kind: Ingress
metadata:
  name: ecommerce-ingress
spec:
  rules:
  - host: api.ecommerce.com
    http:
      paths:
      - path: /users
        pathType: Prefix
        backend:
          service:
            name: user-service
            port:
              number: 80
      - path: /products
        pathType: Prefix
        backend:
          service:
            name: product-service
            port:
              number: 80
```

<p>Kubernetes dünyasında dış trafiği yönetmenin en zeki yolu olan <b>Ingress</b> kavramını açıklıyor. Önceki adımlarda gördüğümüz Servis tipleri (NodePort, LoadBalancer) port bazlı çalışırken, Ingress <b>URL ve yol (path)</b> bazlı yönlendirme yapar.</p>

<b>Ingress: Gelişmiş Yönlendirme (Routing)</b>

<p>Ingress, kümenin kapısında duran bir "trafik polisi" veya "resepsiyonist" gibidir. Gelen isteğin hangi alan adına (host) veya hangi klasöre (path) gitmek istediğine bakar ve onu içerideki doğru Servis'e iletir.</p>


* <b>Host (https://www.google.com/url?sa=E&source=gmail&q=api.ecommerce.com):</b> Ingress, gelen isteğin hangi domain üzerinden geldiğine bakar. Aynı IP üzerinde onlarca farklı web sitesini bu sayede barındırabilirsiniz.

* <b>Path Routing (Yol Bazlı Yönlendirme):</b> 
  * <b>api.ecommerce.com/users</b> adresine gelenleri <b>user-service</b>'e gönderir.
  * <b>api.ecommerce.com/products</b> adresine gelenleri <b>product-service</b>'e gönderir.
* <b>Tek Bir Giriş Noktası:</b> Her mikroservis için ayrı bir LoadBalancer (ve ayrı bir ücret/IP) kullanmak yerine, tek bir IP üzerinden tüm trafiği yönetmenizi sağlar.

<img width="470" height="380" alt="image" src="https://github.com/user-attachments/assets/da3ca080-30f2-46a5-be4f-54b1b69755e7" />

<b>Not:</b>
<p><b>Ingress Controller Gerekir:</b> Sadece bu YAML dosyasını apply etmek yetmez. Kümenizde bu kuralları okuyup uygulayacak bir "Ingress Controller" (Nginx, Traefik veya Istio gibi) kurulu olmalıdır.</p>
<p><b>Lokal Ortam (kind):</b> kind üzerinde Ingress kullanabilmek için kümeyi oluştururken özel bir konfigürasyon (port mapping) yapmalı ve Nginx Ingress Controller'ı ayrıca yüklemelisin.</p>

### Ingress Features

#### 1. SSL/TLS Termination (Sertifika Sonlandırma)

<p>Ingress kaynağında güvenli bağlantı (HTTPS) sağlamak için kullanılan YAML yapılandırmasıdır.</p>

```yaml
spec:
  tls:
  - hosts:
    - api.ecommerce.com
    secretName: ecommerce-tls
```

<p><b>Açıklama:</b> Bu bölüm, trafiğin <b>api.ecommerce.com</b> üzerinden gelmesi durumunda trafiğin şifresini çözmek için <b>ecommerce-tls</b> isimli Kubernetes "Secret" objesinin kullanılacağını belirtir. Böylece trafik Ingress seviyesinde çözülür ve arka uçtaki servislerle normal HTTP üzerinden haberleşebilir.</p>

#### 2. Path-based Routing (Yol Tabanlı Yönlendirme)

<p>Bu yöntem, aynı ana alan adı (domain) altındaki farklı URL uzantılarını (path) farklı servislere yönlendirir.</p>

* api.ecommerce.com/users → user-service
* api.ecommerce.com/products → product-service
* api.ecommerce.com/orders → order-service 

<b>Neden kullanılır?</b>

<p>Tek bir IP adresi ve alan adı üzerinden mikro servis mimarisini yönetmek için idealdir. Kullanıcılar sadece tek bir domain bilir, ancak arka planda her istek ilgili servise gider.</p>

<p>Bu yöntem, gelen isteğin başlığındaki (HTTP header) "Host" değerine bakarak trafiği yönlendirir. Her servis için farklı bir alt alan adı (subdomain) kullanılır.</p>

* users.ecommerce.com → user-service
* products.ecommerce.com → product-service
* orders.ecommerce.com → order-service

#### 3. Host-based Routing

<b>Neden kullanılır?</b>
<p>Farklı departmanların veya servislerin tamamen bağımsız adreslere sahip olması istendiğinde tercih edilir.</p>

### Network Policies

<p>Network Policy, Pod'lar arası network traffic'i kontrol eden güvenlik kurallarıdır.</p>
<b>Network Policy Nedir?</b>
<p>Görseldeki tanımda da belirtildiği gibi; Network Policy, Pod'lar arasındaki ağ trafiğinin (kimin kiminle konuşabileceği) hangi kurallara göre gerçekleşeceğini belirleyen bir güvenlik katmanıdır. Varsayılan olarak Kubernetes'te tüm Pod'lar birbirine ulaşabilir; bu politika ile bu erişimi kısıtlayarak "sıfır güven" <b>(zero-trust)</b> yaklaşımı uygulanır.</p>

```yaml
apiVersion: networking.k8s.io/v1
kind: NetworkPolicy
metadata:
  name: user-service-netpol
spec:
  podSelector:
    matchLabels:
      app: user-service
  policyTypes:
  - Ingress
  - Egress
  ingress:
  - from:
    - podSelector:
        matchLabels:
          app: frontend
    ports:
    - protocol: TCP
      port: 8080
```

<b>Açıklama</b>
* <p><b>podSelector:</b> Bu politikanın hangi Pod'lara uygulanacağını seçer. Burada <b>app: user-service</b> etiketine (label) sahip olan tüm Pod'lar bu kurala tabi tutulur. Yani bu kural "user-service" Pod'unu korumaya alır.</p>

* <p><b>policyTypes:</b> Politikanın yönünü belirler.</p>

  * <b>Ingress:</b> Gelen trafik.

  * <b>Egress:</b> Giden trafik. (Burada her ikisi de tanımlanmış, ancak alt kısımda sadece Ingress detayı verilmiş. Bu durumda giden trafik için ek kural yoksa genellikle her şey engellenir).

* <p><b>ingress (Gelen Trafik Kuralı):</b></p>

  * <b>from:</b> Sadece <b>app: frontend</b> etiketine sahip Pod'lardan gelen isteklere izin verilir. Diğer tüm Pod'lardan gelen trafik reddedilir.

  * <b>ports:</b> Bu trafiğin sadece <b>TCP</b> protokolü üzerinden ve <b>8080</b> portuna gelmesine izin verilir.

<b>Özetle Bu Politika Ne Yapar?</b>
<p>Sadece <b>frontend</b> uygulaması bana <b>8080</b> portundan ulaşabilsin, bunun dışındaki hiçbir Pod veya dış kaynak bana erişemesin diyerek <b>user-service</b> Pod'unu izole eder.</p>

### Network Policy Senaryoları

#### Database Isolation

```yaml
# Sadece backend service'ler DB'ye erişebilsin
ingress:
- from:
  - podSelector:
      matchLabels:
        tier: backend
```

#### Namespace Isolation

```yaml
# Sadece aynı namespace'ten erişim
ingress:
- from:
  - namespaceSelector:
      matchLabels:
        name: production
```

#### Default Deny All

```yaml
# Tüm traffic'i reddet (whitelist yaklaşımı)
spec:
  podSelector: {}  # Tüm pod'lar
  policyTypes:
  - Ingress
```

### systemctl list-units --type=service

```bash
systemctl list-units --type=service
```

<p><b>systemctl list-units --type=service</b> komutu, Linux işletim sistemlerinde (özellikle systemd kullanan dağıtımlarda) arka planda çalışan servisleri listelemek için kullanılır.</p>

<p>İşte bu komutun ne işe yaradığı ve çıktısını nasıl okuman gerektiğine dair kısa bir rehber.</p>

<b><u>Komutun Amacı</u></b>

<p>Bu komut, sistemindeki tüm aktif servislerin durumunu bir tablo halinde dökmenizi sağlar. Eğer bir servisin çalışıp çalışmadığını, hata verip vermediğini veya adını tam olarak öğrenmek istiyorsan bu komutu kullanırsın.</p>

<b><u>Küçük Bir İpucu</u></b>
<p>Liste çok uzunsa, içinde arama yapmak için komutu grep ile birleştirebilirsin:</p>

```bash
systemctl list-units --type=service | grep nginx
```

<p><b>systemctl list-units --type=service | grep nginx</b> (Bu sadece içinde "nginx" geçen servisleri gösterir.)</p>

```bash
journalctl -u k3s-agent -f
```

<p><b>journalctl -u k3s-agent -f</b> komutu agent servisinin sistem günlüklerini (loglarını) canlı olarak izlemek için kullanılır. Özellikle bir sorun olduğunda hatayı anlık olarak yakalamak için başvurulan temel "troubleshooting" (sorun giderme) komutudur.</p>

<b>Komutu parçalarına ayırırsak:</b>

* <b>journalctl:</b> Linux'ta systemd tarafından yönetilen servislerin loglarını tutan "Journal" sistemine erişim sağlayan ana komuttur.
* <b>-u k3s-agent:</b> "Unit" (birim) filtresidir. Sadece adı <b>k3s-agent</b> olan servise ait logları gösterir.
* <b>-f:</b> "Follow" (takip et) anlamına gelir. Komut bittikten sonra seni terminale geri atmaz, yeni bir log satırı düştüğünde anında ekrana yazdırır (Linux'taki <b>tail -f</b> komutu gibi).

```bash
systemctl --failed
```

<p><b>systemctl --failed</b> komutu, Linux sisteminde çalışması beklenen ancak bir hata nedeniyle başlatılamamış veya çökmüş tüm birimleri (units) listelemek için kullanılır.</p>
<p>Sistemde ters giden bir şeyler olduğunda, yüzlerce servis arasından sadece sorunlu olanları hızlıca ayıklamak için en pratik yöntem budur.</p>

```bash
systemctl status k3s-agent
```
<p><b>systemctl status k3s-agent komutu</b>, K3s worker node'unun (ajanının) o anki sağlık durumunu ve çalışma detaylarını görmek için kullanılır.</p>


## CNI (Container Network Interface)

<p><b>CNI (Container Network Interface)</b>, Kubernetes dünyasında "podlar birbirleriyle nasıl konuşacak?" sorusunun cevabını veren standart bir arayüzdür.</p>

<p>Kubernetes kendi içinde bir ağ çözümüyle gelmez; bunun yerine ağ kurma işini CNI standartlarına uyan harici yazılımlara (Flannel, Calico, Cilium vb.) bırakır.</p>

<b>Kubernetes'te CNI'ın Temel Görevleri</b>
* Bir Pod oluşturulduğunda, CNI eklentisi otomatik olarak devreye girer ve şunları yapar:
* IP Adresi Atama: Her Pod'a cluster içinde benzersiz bir IP adresi verir (IPAM - IP Address Management).
* Ağ Arayüzü Oluşturma: Pod'un içine sanal bir ağ kartı (veth pair) yerleştirir.
* Namespace Bağlantısı: Pod'u, ana makinenin (Node) ağ köprüsüne bağlayarak trafiğin dışarı çıkmasını sağlar.
* Temizlik: Pod silindiğinde, ona atanan IP'yi geri alır ve ağ arayüzlerini temizler.

## Storage

### Kubernetes Volume Tipleri Genel Bakış
<p><b>emptyDir (Geçici Alan):</b> Pod ile birlikte oluşturulur, Pod silindiğinde içindeki veriler de silinir. Geçici dosyalar ve önbellekleme (cache) için idealdir.</p>

<p><b>hostPath (Node Erişimi):</b> Pod'un üzerinde çalıştığı fiziksel makinenin (Node) dosya sistemini kullanır. Genellikle sistem seviyesindeki araçlar için tercih edilir.Örneğin loglama araçları.</p>

<p><b>persistentVolume (Kalıcı Depolama):</b> Cluster seviyesinde tanımlanan ve Pod'un ömründen bağımsız olan gerçek kalıcı depolama alanıdır. Veritabanları için kullanılır.</p>

<p><b>configMap (Yapılandırma):</b> Uygulama ayarlarını ve konfigürasyon dosyalarını bir dosya gibi mount etmek için kullanılır.</p>

<p><b>secret (Hassas Veri):</b> Şifre, API anahtarı ve sertifika gibi gizli tutulması gereken verileri güvenli bir şekilde saklar.</p>

<p><b>nfs (Ağ Dosya Sistemi):</b> Ağ üzerinden erişilen ortak bir alandır. Aynı veriye birden fazla Pod'un aynı anda erişmesi gereken durumlarda (Shared Storage) kullanılır.</p>

<b>Aşağıdaki tobloda volume type'ların genel bakışını görebilirsiniz:</b>

<img width="601" height="302" alt="image" src="https://github.com/user-attachments/assets/3f59da2d-c6c8-462b-9aaa-0d6da53147db" />

#### emptyDir Volume

```yaml
apiVersion: v1
kind: Pod
metadata:
  name: test-pod
spec:
  containers:
  - name: app
    image: nginx
    volumeMounts:
    - mountPath: /cache
      name: cache-volume
  volumes:
  - name: cache-volume
    emptyDir: {}  # Pod restart'ta silinir
```

#### hostPath Volume

```yaml
volumes:
- name: host-volume
  hostPath:
    path: /data/app  # Node'un path'i
    type: DirectoryOrCreate
```

<b>Kubernetes Volume: En Basit Anlatım</b>
<p><b>1. Temel Mantık:</b> "Hortum ve Depo"</p>
<p>Konteynerin içini bir oda gibi düşün. Uygulama bu odanın içinde çalışır. Normalde bu oda silindiğinde içindeki her şey yok olur. Veriyi kurtarmak için odanın duvarına bir delik açıp dışarıdaki bir depoya hortum bağlarız.</p>

<p><b>2. YAML'daki İki Adım (Eşleşme)</b></p>

<p><b>volumes (Dışarıdaki Depo):</b> "Binanın dışında bir depo alanı ayır." (Örn: emptyDir, hostPath). Bu depoya bir isim veriyoruz (Örn: isim: verikutusu).</p>

<p><b>volumeMounts (Odadaki Delik):</b> "Odanın duvarında bir delik aç ve adını /cache koy."</p>

<p><b>İsim Köprüsü:</b> volumeMounts kısmına da isim: verikutusu yazıyoruz ki; Kubernetes hangi hortumu hangi depoya bağlayacağını bilsin.</p>

<p><b>3. Önemli Terimlerin Sözlüğü</b></p>

<p><b>mountPath:</b> Odanın içindeki deliğin (klasörün) adıdır. Uygulama sadece burayı görür.</p>

<p><b>name:</b> Hortumun iki ucundaki etikettir. İki tarafta da aynı olmak zorundadır.</p>

<p><b>emptyDir:</b> "Geçici depo". Oda (Pod) yıkılırsa bu depo da yıkılır.</p>

<p><b>hostPath:</b> "Binanın kendi kileri". Doğrudan üzerinde durulan bilgisayarın dosyalarına erişir (Genelde log toplama araçları kullanır).</p>

<p><b>Özetle:</b> volumes ile depoyu tanımlarsın, volumeMounts ile o depoyu konteynerin içine bir klasör olarak bağlarsın. İsimler aynıysa köprü kurulmuş demektir.</p>


<u><b>a. emptyDir (Geçici Oda)</b></u>
* Kubernetes, sunucunun diskinde boş ve geçici bir klasör oluşturur.
* Yer açma mantığı: Sen emptyDir: {} dediğinde, Kubernetes sunucunun diskinde o anlık bir alan rezerve eder.
* Ne zaman silinir? Pod silindiği anda Kubernetes o klasörü ve içindeki verileri diskten tamamen temizler. Yani diskte kalıcı bir yer kaplamaz.

<u><b>b. hostPath (Var Olan Odaya Giriş)</b></u>
* Bu yöntem genellikle diskte yeni bir yer açmaz; zaten var olan bir klasöre "hortum" bağlar.
* <b>Yer açma mantığı:</b> Eğer belirttiğin yol <b>(path: /data/logs)</b>  sunucuda zaten varsa, orayı kullanır. Eğer yoksa ve sen <b>DirectoryOrCreate</b> dediysen, sunucunun diskinde kalıcı bir klasör açar.
* Ne zaman silinir? Pod silinse bile hostPath ile açılan veya kullanılan klasör diskte kalmaya devam eder. Kubernetes buna dokunmaz.

<u><b>En Basit Özet Notun:</b></u>
* <b>emptyDir:</b> Sunucu diskinde geçici bir yer ayırır. İş bitince (Pod silinince) o yeri boşaltır.
* <b>hostPath:</b> Sunucu diskinde kalıcı bir yeri kullanır. İş bitse de o veriler diskte yer kaplamaya devam eder.


<b><u>hostPath'in genel yapısı</u></b>

<img width="235" height="202" alt="image" src="https://github.com/user-attachments/assets/e686d628-c6b2-4246-9e59-34595f8b998d" />

<p>Bir pod'a hostpath volume bağlanmışsa o pod yok olsa bile aynı node da yine oluşur çünkü orada volume'ü vardır.</p>

***

#### persistentVolume

<img width="494" height="267" alt="image" src="https://github.com/user-attachments/assets/ae6ed51e-1858-40fe-9e4a-b888477f4430" />

<p><b>Kubernetes PV ve PVC Mantığı</b></p>
<p>Bu sistemde roller ikiye ayrılır:</p>

<p><b>1. PV (Persistent Volume) - "Gerçek Disk"</b></p>

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: mysql-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteOnce    # Single node R/W
  persistentVolumeReclaimPolicy: Retain
  storageClassName: manual
  hostPath:
    path: /mnt/data/mysql
```
<p><b>Nedir:</b> Sistemin elinde bulunan gerçek, fiziksel depolama alanıdır. (Örn: Bir sunucudaki 100GB'lık SSD veya buluttaki bir disk).</p>
<p><b>Kim hazırlar:</b> Sistem yöneticisi (Admin) hazırlar.</p>
<p>Benzetme: Bir emlakçının elindeki boş kiralık daireler gibidir. Daire (disk) orada hazır bekler.</p>

<p><b>2. PVC (Persistent Volume Claim) - "İstek Belgesi"</b></p>

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: mysql-pvc
spec:
  accessModes:
    - ReadWriteOnce
  resources:
    requests:
      storage: 5Gi     # PV'den 5Gi claim et
  storageClassName: manual
```

<b>Hayat Döngüsü (Lifecycle)</b>
1. <b>Pending:</b> Uygun PV aranıyor.
2. <b>Bound:</b> Pod uygun PV ile bağlandı.
3. <b>Released:</b> PVC silindi,PVC clean up bekliyor.

<p>Released PVC silinmesi demek artık pod'ın diske ihtiyacı yok demektir.Bu durumda PVC clean up olur.Cleanup, PVC silindiğinde "Diski komple çöpe mi atalım, yoksa içindekileri silip birine mi devredelim?" sorusunun cevabıdır. iki tane durumu vardır:</p>

* Retain: Veri ve PV silinmez, yönetici manuel temizler.
* Delete: Fiziksel disk ve veri otomatik olarak yok edilir.

<p>Hem Retain hem de Delete PV'nin yaml'ı üzerindeki <b>persistentVolumeReclaimPolicy</b> (Geri Kazanım Politikası) alanında belirtilir.</p>

<p><b>Nedir:</b> Yazılımcının (senin) Kubernetes'ten disk istemek için doldurduğu talep formudur. * İçeriği: "Bana 10GB alan lazım ve bu alan okuma/yazma yapılabilir olsun" dersin.</p>
<p><b>Benzetme:</b> Emlakçıya gidip "Bana 2+1, merkezi ısıtmalı bir daire lazım" dediğin istek listen gibidir.</p>

<p><b>Süreç Nasıl İşler? (Binding)</b></p>
<p>Sen bir PVC (istek) oluşturduğunda, Kubernetes gidip eldeki PV'lere (gerçek diskler) bakar. Senin isteğine (boyut ve özellik) en uygun olan diski bulur ve ikisini birbirine bağlar (Binding). Artık o disk sadece senin Pod'un içindir.</p>

<p><b>Neden Bu Yapıyı Kullanıyoruz? (En Önemli Kısım)</b></p>
<p><b>Pod'dan Bağımsızdır:</b> Pod hata verip kapansa bile disk (PV) dışarıda kalmaya devam eder. Yeni bir Pod geldiğinde aynı PVC'yi kullanarak kaldığı yerden devam eder. Veri asla kaybolmaz.</p>

<p><b>Özgürlük:</b> Sen yazılımcı olarak arkada hangi marka disk var, NFS mi kullanılıyor, AWS mi bilmezsin. Sen sadece "bana şu kadar yer lazım" dersin (PVC), gerisini Kubernetes halleder.</p>

* PV: Gerçek fiziksel disk (Daire).
* PVC: Diski kullanmak için yazılan talep formu (Kiralama isteği).
* Binding: İsteğin diskle eşleşmesi.
* Pod ölse de veri PV içinde güvendedir ve başka bir Node'a taşınsa bile diski yanına gelir.

<p><b><u>PV Erişim Modları (Access Modes)</u></b></p>
<p>Bu modlar, gerçek diskin (PV) aynı anda kaç kişi tarafından ve ne şekilde kullanılabileceğini belirler.</p>

* <b>ReadWriteOnce (RWO):</b> "Sadece Tek Bir Kişi." Diski aynı anda sadece tek bir Node (makine) kullanabilir. Hem okur hem yazar. En yaygın ve en güvenli moddur.
* <b>ReadOnlyMany (ROX):</b> "Herkes Okuyabilir." Birçok Node aynı anda bağlanıp içindeki veriyi görebilir ama kimse yeni bir şey yazamaz. (Örn: Ortak kütüphane).
* <b>ReadWriteMany (RWX):</b> "Herkes Okur ve Yazar." Birçok Node aynı anda bağlanıp hem okuma hem yazma yapabilir. (Örn: Ortak çalışma klasörü).


<b>Depolama (CSI & PVC)</b>
* <b>PVC (İstek):</b> Kullanıcının "Bana şu kadar disk lazım" dediği dilekçedir.
* <b>CSI Driver (Aracı):</b> Kubernetes içinde çalışan, bulut sağlayıcının API'siyle konuşan bir "tercüman" yazılımdır.
* <b>PV (Gerçek Disk):</b> CSI'ın bulutta oluşturduğu fiziksel disktir. Bu disk Pod'a mount edilir (bağlanır), böylece Pod silinse de veri silinmez.


<b>CSI Driver Nerededir?</b>
<p>CSI (Container Storage Interface) Driver aslında iki parçalı bir yazılımdır ve genellikle bir Deployment veya DaemonSet olarak senin Kubernetes cluster'ının içinde çalışır.</p>

* <b>Kubernetes Tarafı (İçeride):</b> Bir pod (konteyner) olarak cluster içinde yaşar.
   * Kubernetes'ten gelen "Bana disk lazım" (PVC) emirlerini dinler.
   * Bu parça, Kubernetes API'si ile konuşur.
* <b>Cloud Provider Tarafı (Dışarıda):</b> CSI Driver'ın içinde, o bulut sağlayıcının (AWS, Hetzner, Google Cloud vb.) API anahtarları (credentials) yüklüdür.
   * Kubernetes'ten emri alınca, dışarıdaki bulut sağlayıcının API'sine bağlanır ve "Git şu bölgede 10GB disk oluştur" komutunu verir.


<b>PV eklenmiş bir sistemin örnek görüntüsü aşağıdaki gibidir.</b>

<img width="512" height="242" alt="image" src="https://github.com/user-attachments/assets/349ae35f-b712-402f-9da6-aae8cba1ca77" />

<b><u>ReadWriteMany pv örneği</u></b>

```yaml
apiVersion: v1
kind: PersistentVolume
metadata:
  name: nfs-pv
spec:
  capacity:
    storage: 10Gi
  accessModes:
    - ReadWriteMany  # Artık birçok Node aynı anda yazabilir
  persistentVolumeReclaimPolicy: Retain
  storageClassName: nfs # Manuel olarak belirlediğimiz isim
  nfs:
    path: /mnt/nfs_share/data  # NFS sunucusundaki klasör yolu
    server: 192.168.1.100      # NFS sunucunun IP adresi
```

<p>ReadWriteMany  için bir pvc örneğin aşağıdaki gibidir.</p>

```yaml
apiVersion: v1
kind: PersistentVolumeClaim
metadata:
  name: nfs-pvc
spec:
  storageClassName: nfs
  accessModes:
    - ReadWriteMany
  resources:
    requests:
      storage: 10Gi
```

<p>Standart Diskler (ReadWriteOnce): Bir diski fiziksel olarak aynı anda iki farklı bilgisayara takamazsın. Bu yüzden sadece tek bir Node'a bağlanabilirler.</p>
<p>NFS (ReadWriteMany): Dosyalar bir sunucuda durur ve diğer tüm Node'lar bu sunucuya ağ üzerinden bağlanır. Böylece 10 farklı Pod, 10 farklı makinede olsa bile aynı klasöre aynı anda yazabilir.</p>
<p>ReadWriteMany bir yapı kurmak istiyorsan ya bir NFS Server kurup cluster'a bağlamalısın.Ya da bulut sağlayıcının sunduğu "File Storage" hizmetini (AWS EFS, Azure Files vb.) kullanmalısın.</p>

***
#### Storage Classes - Dynamic Provisioning

```yaml
apiVersion: storage.k8s.io/v1
kind: StorageClass
metadata:
  name: fast-ssd
provisioner: kubernetes.io/aws-ebs
parameters:
  type: gp3
  replication-type: none
  zones: us-west-2a
allowVolumeExpansion: true
reclaimPolicy: Delete
```

<b>StorageClass: "Otomatik Disk Fabrikası"</b>
<b>1. Nedir?</b>
<p>StorageClass, Kubernetes'e "Eğer biri disk isterse, şu bulut sağlayıcısına git ve ona şu özelliklerde bir disk satın al/oluştur" dediğimiz talimat listesidir.</p>

<b>2. Görseldeki YAML Detayı:</b>

<b>provisioner:kubernetes.io/aws-ebs:</b>  Bu disk fabrikasının AWS (Amazon) üzerinde çalışacağını söylüyor.

<b>type: gp3:</b> Diskin tipinin hızlı bir SSD (gp3) olacağını belirtiyor.

<b>allowVolumeExpansion: true:</b>  "Eğer ileride disk yetmezse, içindeki veriyi silmeden kapasiteyi büyütebilirsin" izni veriyor.

<b>reclaimPolicy: Delete</b> PVC'yi Sildin İşte o zaman "kıyamet" kopar. <b>reclaimPolicy: Delete</b> olduğu için Kubernetes şunu der: "Kullanıcı artık bu alanı rezerve etmekten vazgeçti, o zaman ben de arkadaki PV'yi ve Cloud Provider'daki (AWS/Hetzner) gerçek diski siliyorum."

<b>Dinamik Tedarikin (Dynamic Provisioning) Avantajları</b>
<p>Görseldeki maddeleri şöyle açıklayabiliriz:</p>

* <b>Otomatik PV Oluşturma:</b> Sen sadece bir "İstek Belgesi" (PVC) yazarsın. Kubernetes bu PVC'yi görünce, manuel bir PV var mı diye bakmaz. Hemen ilgili bulut sağlayıcıya (Provisioner) gider, gerçek diski oluşturur ve bu diski temsil eden PV'yi kendi kendine yaratır.
* <b>Cloud Provider Integration:</b> Bulut sağlayıcılarıyla (AWS, Google, Azure) tam entegre çalışır. Sen Kubernetes'ten istersin, o gider bulut panelinden diski kiralar.
* <b>Scalable Storage Management:</b> Yüzlerce disk ihtiyacı olduğunda hepsini tek tek elle yönetmek imkansızdır. Bu sistem, binlerce diski saniyeler içinde otomatik yönetmeni sağlar.

<b>Dynamic Provisioning Benefits:</b>
* Otomatik PV oluşturma
* Scalable storage management
* Cloud provider integration
* Per-application storage requirements

## StatefulSets vs Deployments

<p>StatefulSet'ler her bir Pod için otomatik olarak PVC (PersistentVolumeClaim) oluşturur.Bunu sağlayan mekanizmaya volumeClaimTemplates denir.</p>

<b>StatefulSet ve Otomatik PVC Süreci</b>

<p>Deployment'larda genellikle tüm Pod'lar aynı veriyi paylaştığı için tek bir PVC kullanılır. Ancak StatefulSet'lerde her Pod'un "kendine ait" bir verisi olması gerekir (örneğin bir veritabanının farklı node'ları gibi).</p>

1. volumeClaimTemplates: StatefulSet YAML dosyasının içine bu bölümü eklersiniz.
2. Otomatik Oluşturma: StatefulSet'i ayağa kaldırdığınızda, Kubernetes her bir Pod için (örneğin app-0, app-1) otomatik olarak benzersiz bir PVC oluşturur.
3. Kalıcılık: Pod silinip tekrar oluşsa bile, aynı isimle (app-0) geri geldiği için Kubernetes onu eski PVC'si ile otomatik olarak tekrar eşleştirir. Veri kaybı yaşanmaz.

### Kubernetes: Deployment vs. StatefulSet Karşılaştırması

| Özellik | Deployment (Stateless) | StatefulSet (Stateful) |
| :--- | :--- | :--- |
| **Pod Kimliği** | `web-ax24j` gibi rastgele isimler. | `db-0`, `db-1` gibi sıralı ve kalıcı isimler. |
| **PVC Davranışı** | Genellikle manuel oluşturulan tek bir PVC'yi tüm Pod'lar ortak kullanır. | **`volumeClaimTemplates`** ile her Pod'a özel PVC otomatik oluşturulur. |
| **Ölçekleme** | Pod'lar aynı anda (**paralel**) başlar veya kapanır. | Pod'lar **sırayla** (0'dan başlayarak) açılır; kapanırken tersten (N'den 0'a) kapanır. |
| **Kullanım Alanı** | Web sunucuları, API'lar. | Veritabanları (PostgreSQL, MongoDB), Kafka, Elasticsearch. |

<p>StatefulSet bir Pod'u sildiğinizde, Kubernetes veri güvenliği için PVC'yi otomatik olarak silmez. Eğer veriyi tamamen temizlemek isterseniz, PVC'leri manuel olarak kubectl delete pvc ... komutuyla silmeniz gerekir.</p>
<p>Kendi kümeni kurduğunda veritabanı gibi yapılar için StatefulSet, web arayüzleri için Deployment kullanman en sağlıklı yol olacaktır.</p>

<b>StatefulSet Kullanım Alanları:</b>
* Databases (MySQL, PostgreSQL, MongoDB)
* Message queues (Kafka, RabbitMQ)
* Distributed systems (Elasticsearch, Cassandra)

### Helm

<p>Windows'ta Chocolatey, Linux'ta apt veya yum varsa; Kubernetes için de uygulamaları tek tek YAML dosyalarıyla uğraşmadan kurmanı sağlayan araç Helm'dir.</p>

<b>Neden Kullanılır?</b>
 * Karmaşıklığı Azaltır: Bir uygulamayı kurmak için gereken Deployment, Service, Ingress gibi onlarca YAML dosyasını tek bir paket (Chart) haline getirir.

 * Değişken Desteği: Aynı YAML dosyasını farklı ortamlar (Dev, Test, Prod) için özelleştirebilirsin.

 * Versiyon Kontrolü: Uygulamayı güncellediğinde sorun çıkarsa tek bir komutla (helm rollback) eski sürüme geri dönebilirsin.

 * Paylaşılabilirlik: Başkalarının hazırladığı hazır paketleri (örneğin bir komutla Nginx Ingress Controller veya MongoDB kurmak gibi) saniyeler içinde kümelene ekleyebilirsin

<p>Özetle Helm, Kubernetes üzerindeki uygulamalarını "kur, güncelle ve yönet" sürecini otomatize eden bir yardımcıdır.</p>

##### CRD

<p>Genellikle Helm ile bir şeyler kurduğunda (örneğin Prometheus), o paket hem CRD'yi (yeni form türünü) hem de o formdan üretilmiş örnekleri beraber kurar. Bu yüzden kullanıcıya "hazır paket" gibi gelir.</p>

<p>Özetle: * CRD = "Yeni bir nesne türünün" kurallarını belirleyen ana kalıptır.</p>

<p>Hazır Şablon = Genellikle Helm Chart'tır; yani CRD'yi ve diğer her şeyi senin için otomatik kuran pakettir.</p>

```bash
kubectl get crds
```

```bash
helm ls
```

https://artifacthub.io/

https://hub.docker.com/u/bitnami

<b>Neovim (nvim)</b>

https://neovim.io/doc/install/