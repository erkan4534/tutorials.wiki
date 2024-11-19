### Kubernetes nedir?

Kubernetes, konteynerleşmiş uygulamaları otomatik olarak yönetmek, ölçeklendirmek ve dağıtmak için kullanılan açık kaynaklı bir platformdur.

### Docker genel şeması

![image](https://github.com/user-attachments/assets/f27f02a5-9c8b-4084-8543-e0b729f3edd4)

### Docker'a alternatif diğer docker teknolojiler

![image](https://github.com/user-attachments/assets/45b1b8b1-ab0f-4988-a32f-3826b6f00e44)

### Konterner orkestrasyonu'nun temel özellikleri.

1. Planlama ve Yerleştirme
2. Dağıtım ve Ölçeklenebilirlik
3. Yük Dengeleme
4. Sağlık Kontrolleri
5. Otomatik Yeniden Başlatma
6. Güncellemeler ve Rollback

### 10 popüler orkestrasyon tool'ları aşağıdaki gibidir.

![image](https://github.com/user-attachments/assets/9ef048cc-f360-40d6-98d6-da8eef3ce1af)

### Kubernetes Node, Cluster ve Master Node Kavramları

#### Cluster (Küme):
Kubernetes'in temel yapı taşıdır. Bir Kubernetes kümesi (cluster), iş yüklerini çalıştıran ve yönetim görevlerini koordine eden bir grup düğümden (node) oluşur.Bir kümede genellikle master node (kontrol düzlemi) ve birden fazla worker node (çalışan düğüm) bulunur.

#### Node (Düğüm):
Kubernetes kümesindeki her bir fiziksel veya sanal makineye verilen addır. Node'lar, Kubernetes tarafından yönetilen uygulama iş yüklerini çalıştırır. Her node, pod'ları çalıştırmak için gerekli olan bir **kubelet**, bir container runtime ve bir **kube-proxy** içerir.

##### Node Bileşenleri
###### 1. Kublet

Kubelet, Kubernetes'in her bir node'unda çalışan ve node üzerindeki container'ların yaşam döngüsünü yöneten bir ajandır.

<ins>**Kısaca İşlevi:**</ins>
API Server’dan Talimat Alır,API Server üzerinden aldığı pod tanımlarını (manifest) okur ve bu pod’ları çalıştırmak için gerekli adımları atar.
Container’ları Çalıştırır,Pod içerisindeki container'ları çalıştırmak için bir container runtime (örn. Docker, containerd) kullanır.Çalışan pod'ların ve container'ların durumunu düzenli olarak kontrol eder.Bu bilgileri API Server'a gönderir, böylece Kubernetes cluster'ı node’un durumu hakkında bilgi sahibi olur.Node’un sağlığı ve kaynak kullanımı (CPU, bellek vb.) gibi bilgileri izler ve Kubernetes'e raporlar.Kendi node’unda çalıştırılması gereken pod'ların doğru bir şekilde başlatıldığından, çalıştığından ve gerekirse durdurulduğundan emin olur.Kubelet, pod'ların node üzerindeki yaşam döngüsünü otomatik olarak yönetir ve yeniden başlatma, sağlık kontrolü ve kaynak yönetimi gibi işlemleri gerçekleştirir. Ancak, cluster çapındaki yönetim ve yeniden planlama gibi daha büyük görevler Kubernetes'in diğer bileşenleri tarafından yapılır.

**a. Pod Yaşam Döngüsü Yönetimi:** Pod'ların node üzerinde çalışmasını sağlama, izleme ve gerektiğinde yeniden başlatma.

**b. Container Yeniden Başlatma:** Container'ları pod'un restart policy değerine göre yeniden başlatır.

**c. Sağlık Kontrolleri:**

&nbsp;&nbsp;&nbsp;&nbsp;**Liveness Probe:** Pod'un çalışır durumda olup olmadığını kontrol eder.

&nbsp;&nbsp;&nbsp;&nbsp;**Readiness Probe:** Pod'un trafiğe hazır olup olmadığını kontrol eder.

**d. Kaynak İzleme ve Yönetimi:** Node'un CPU, bellek ve disk kaynaklarını izler; tükenme durumunda API Server’a bildirir.

**e. Pod Durumu ve Log İzleme:** Pod'ların durumunu ve loglarını sürekli izler ve raporlar.

**f. Static Pods Yönetimi:** Node'da API Server'dan bağımsız çalışan statik pod'ları destekler.

**g. Eviction (Pod Tahliye):** Kaynak yetersizliği durumunda düşük öncelikli pod'ları otomatik olarak durdurur.

**h. Node Sağlığı İzleme:** Node'un sağlığını izler ve sorun durumunda API Server’a rapor verir.

###### 2. Kube-Proxy

Kube-proxy, Kubernetes'te servislerin ağ trafiğini pod'lara yönlendirmesini sağlayan bir bileşendir. Kubernetes servisleri, pod'lar için sabit bir erişim noktası sunar, ve kube-proxy, bu servislerin trafiği doğru pod'lara iletmesini sağlar.

<ins>**Kube-proxy'nin Görevleri:**</ins>

&nbsp;&nbsp;&nbsp;&nbsp;**Servis Trafiğini Yönlendirme:**

Bir servis üzerinden gelen trafiği, ilgili pod'lara doğru bir şekilde yönlendirir.
Örneğin, bir kullanıcı bir NodePort servisi üzerinden cluster'a eriştiğinde, kube-proxy bu isteği doğru pod'a taşır.

&nbsp;&nbsp;&nbsp;&nbsp;**Yük Dengeleme (Load Balancing):**

Eğer bir servis birden fazla pod'u destekliyorsa, kube-proxy gelen trafiği bu pod'lar arasında dengeler.

&nbsp;&nbsp;&nbsp;&nbsp;**Ağ Kuralları Uygulama:**

Servislerin IP'lerini ve portlarını yönetir.
Trafiği yönlendirmek için iptables veya IPVS gibi ağ kurallarını kullanır.

&nbsp;&nbsp;&nbsp;&nbsp;**İç ve Dış Trafik Yönetimi:**

Cluster içindeki pod'ların birbirleriyle iletişim kurmasını sağlar.
Cluster dışından gelen trafiğin (örneğin LoadBalancer veya NodePort üzerinden) doğru pod'lara ulaşmasını sağlar.

**Örnek:**

* Bir servis app-service adında 3 pod'u temsil ediyor:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pod 1: 10.1.1.1

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pod 2: 10.1.1.2

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp; Pod 3: 10.1.1.3

* Kullanıcı app-service'e bir istek gönderdiğinde:

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Kube-proxy, gelen trafiği alır.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Bu trafiği uygun bir pod'a (örneğin Pod 1) yönlendirir.

&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;&nbsp;* Pod'un çalışmadığı bir durumda, başka bir pod'u seçer.

**Örnek:**

Bir web uygulamanız var ve bu uygulamayı çalıştıran 3 pod bulunuyor.Servis, bu pod'ları temsil eder ve uygulamanıza sabit bir IP verir. Böylece, kullanıcılar pod'ların değişen IP adresleriyle uğraşmadan sabit bir noktaya erişir.

**Özet:**

Kube-proxy, servislerin pod'lara bağlanmasını sağlayan bir ağ yönlendirme bileşenidir.Cluster içi ve dışı trafiği yönetir.Yük dengeleme ve ağ kuralları uygulama görevlerini yerine getirir.

***

#### Pod:
pod'lar Kubernetes'in en küçük dağıtım birimidir ve içinde bir veya birden fazla container (konteyner) barındırabilir.

#### Master Node:
Cluster yönetiminden sorumlu merkezi bileşendir.
Temel işlevi, iş yüklerini planlamak, cluster durumunu yönetmek ve diğer düğümlerle iletişim kurmaktır.

<ins>**Master Node İçerisindeki bileşenler aşağıdaki gibidir:**</ins>

* **API Server:** Cluster ile iletişim noktasıdır. Kullanıcıların ve diğer bileşenlerin komutlarını alır.

API Server, Kubernetes'te bir yönlendirme merkezi gibidir.Kendi başına işleri yapmaz.Gelen istekleri alır, gerekli bilgileri **etcd**'ye yazar ve bu işleri diğer bileşenlere yaptırır.Örneğin, bir pod oluşturma isteği geldiğinde, bu isteği alır, **etcd**'ye kaydeder ve pod'u çalıştırması için Scheduler ve kubelet gibi bileşenlere haber verir.Yani, işleri düzenler ve kontrol eder, ama doğrudan kendisi yapmaz.

![image](https://github.com/user-attachments/assets/f5d35041-c571-41e1-9474-105795027ae1)

Yukarıdaki görsel, Kubernetes API Server'ın işleyişini ve veri akışını basitçe anlatıyor:

**1.HTTP Client (kubectl):**

Kullanıcıların Kubernetes'e komut gönderdiği araç (örneğin, pod oluşturma).

**2.Authentication (Kimlik Doğrulama):**

İsteği gönderen kişinin veya servisin kimliği kontrol edilir (şifre, token, sertifika ile).

**3.Authorization (Yetkilendirme):**

Kullanıcının veya servisin ilgili işlemi yapmaya yetkisi var mı, buna bakılır.

**4.Admission Control**:

İsteğin Kubernetes politikalarına uygun olup olmadığı kontrol edilir. Örneğin, kaynak sınırları veya erişim politikaları.

**5.Etcd:**

Kabul edilen istek, cluster'ın durum bilgisini saklayan etcd'ye yazılır. Örneğin, "pod oluştur" isteği burada kayıt altına alınır.
Bu süreç, Kubernetes'teki tüm isteklerin doğruluk, güvenlik ve politikalara uygunluk açısından kontrol edilmesini sağlar. API Server, bu işlerin merkezinde yer alır ve hiçbir işlemi doğrudan yapmaz, diğer bileşenlere yaptırır.

***

* **Scheduler:** Pod'ları uygun düğümlere yerleştirir.


<img width="981" alt="image" src="https://github.com/user-attachments/assets/dea76ef5-c8dd-429d-b226-feca37247962">

Scheduler, yeni bir pod'un hangi node'da çalıştırılacağını belirlemek için birden fazla adım ve kontrol mekanizması kullanır.Yukarıdaki görsel bunu açıklamaktadır.

**1. PreEnqueue (Ön Kuyruk):**
Yeni oluşturulan pod'lar, bir kuyrukta sıralanmadan önce PreEnqueue Pluginleri tarafından kontrol edilir.Bu adımda pod'ların bazı kriterleri karşılayıp karşılamadığı kontrol edilir ve uygun olanlar zamanlama kuyruğuna alınır.

**2. Scheduling Queue (Zamanlama Kuyruğu):**
Uygun pod'lar bu sırada zamanlama kuyruğuna alınır ve burada önceliklendirilir (sort işlemi).
Scheduler, sırayla bu kuyruğa alınan pod'lar için bir node seçme işlemine başlar.

**3. Scheduling Cycle (Zamanlama Döngüsü):**
Scheduler, pod'u hangi node'a yerleştireceğine karar verirken aşağıdaki adımları takip eder:
**PreFilter:** Pod'un temel gereksinimlerinin kontrolü yapılır (örneğin, kaynak talepleri).

**Filter:** Node'lar arasından pod'un çalıştırılabileceği uygun node'lar filtrelenir.

**PreScore:** Filtrelenmiş node'lar arasında bir sıralama için hazırlık yapılır.

**Score:** Uygun node'lar puanlanır (örn. kaynak uygunluğu, pod affinity/anti-affinity).

**Normalize Score:** Node'lar arasında puanlar normalize edilir (örneğin, 0-100 arasında).

**Reserve:** Pod için seçilen node, geçici olarak pod'a rezerve edilir.

**Permit:** Eğer bu adıma özel bir izin gerekiyorsa, pod bu adımdan geçer. 

Bu döngünün sonunda Scheduler, pod'u belirli bir node'a bağlamak için hazır hale getirir

**4. Binding Cycle (Bağlama Döngüsü):**

Scheduler, seçilen node ile pod'u bağlamak için aşağıdaki adımları takip eder:

**PreBind:** Son kontroller yapılır.

**Bind:** Pod, seçilen node'a bağlanır.

**PostBind**: Bağlama işlemi sonrası temizleme veya son adımlar gerçekleştirilir.

<ins>Genel Akış:</ins>
Pod önce zamanlama kuyruğuna alınır.Scheduler, uygun bir node bulmak için bir dizi filtreleme ve puanlama adımını gerçekleştirir.Uygun node bulunduğunda, pod o node'a bağlanır.

***

* **Controller Manager:** Cluster durumunu izler ve istenen durumu korur.

Controller Manager, Kubernetes'te cluster'ın istenen durumu ile mevcut durumu arasında uyumu sağlayan bileşendir.

<ins>Kısaca İşlevi:</ins>
Kubernetes'in Controller adı verilen süreçlerini çalıştırır. Her controller, belirli bir kaynağın (ör. Pod, ReplicaSet, Service) doğru şekilde çalışmasını sağlar.

<ins>Örneğin:</ins>
Bir pod ölürse, Replication Controller yeni bir pod oluşturur.
Node Controller, node'ların durumunu izler ve arızalı node'ları işaretler.

<ins>Örnek Görevler:</ins>
Yeni pod’ların başlatılması.
Node’ların sağlığını izleme.
Replikasyon veya ölçeklendirme işlemleri.
Controller Manager, sürekli olarak Kubernetes cluster'ını izler ve gerektiğinde aksiyon alarak otonom yönetim sağlar.
Controller Manager, bu controller'ların hepsini bir arada çalıştırır ve koordine eder.

***

* **etcd:** Cluster'ın durum bilgisini saklayan dağıtılmış anahtar-değer deposudur.

Kubernetes’te etcd, cluster’ın "beyni" olarak adlandırılır çünkü cluster durumunu saklar, kubernetes’teki tüm kaynakların (podlar, servisler, config map'ler, vs.) durum bilgisi etcd içinde tutulur. Cluster'ın çalışmasını sürdürebilmesi için gerekli tüm veriler burada saklanır.Kubernetes, etcd'de kayıtlı olan "istenilen durumu" okur ve cluster'ı bu duruma getirmek için çalışır.Planlama, yeniden başlatma, ölçeklendirme ve hata durumlarında kullanılmak üzere gerekli olan tüm veriler etcd'de yer alır. Bu veri olmadan Kubernetes cluster düzgün çalışamaz.Kısacası, etcd, Kubernetes'in tüm beyin işlevlerini yürütebilmesi için temel olan veriyi saklayan merkezi bileşendir.


Etcd, genellikle Kubernetes cluster'ında dağıtık bir yapı olarak çalışır. Bu yapı, yüksek erişilebilirlik ve güvenilirlik sağlamak için tasarlanmıştır.

<ins>**etcd'nin Dağıtık Cluster Yapısı(Dağıtık Mimari)**</ins>

Etcd, birden fazla node'a yayılarak çalışır. Bu node'lar birlikte bir etcd cluster oluşturur.Veriler, bu cluster üzerindeki tüm node'larda çoğaltılır (replication), böylece bir node'un çökmesi durumunda veriler kaybolmaz.

<ins>**Raft Konsensus Algoritması:**</ins>

Etcd, verilerin tutarlılığını sağlamak için Raft konsensus algoritmasını kullanır.Bu algoritma, cluster içinde lider seçimini ve veri çoğaltmayı yönetir.
Lider ve Follower Node'lar:

**Lider:** Tüm yazma işlemleri lider node üzerinden gerçekleştirilir. Lider, işlemi diğer follower node'lara çoğaltır.
**Follower:** Sadece okuma işlemlerini destekler ve liderden veri senkronize eder.

**Yüksek Erişilebilirlik:**

**Quorum Mekanizması:** etcd, veri tutarlılığı sağlamak için bir quorum mekanizması kullanır. Örneğin, 3 node'lu bir etcd cluster'da, en az 2 node'un aktif olması gerekir.

**Yedeklilik ve Hata Toleransı:**

Veriler birden fazla node'da saklandığı için herhangi bir etcd node'u çökerse cluster çalışmaya devam eder.Ancak quorum (çoğunluk) kaybolursa cluster yönetimi durur. Quorum, birden fazla lider seçilmesini veya iki farklı veri kümesinin oluşmasını engeller.(**Split-Brain**)

4 node'lu bir cluster kurmak teknik olarak mümkün olsa da, quorum mekanizması açısından verimsizdir.Eğer quorum kaybolursa, etcd cluster'ı lider seçemez ve veri yazma işlemleri durur.En iyi uygulama olarak 3 veya 5 node'lu bir etcd cluster tercih edilir.

<ins>**Worker Node (Çalışan Düğüm):**</ins>

Uygulamaların çalıştırıldığı düğümlerdir.

<ins>**Her worker node üzerinde aşağıdaki yapılar bulunur:**</ins>

**Kubelet:** Master node ile iletişim kurar, pod'ların çalışmasını kontrol eder.

**Container Runtime:** Pod'ları oluşturan konteynerleri çalıştırır (ör. Docker, containerd).

**Kube Proxy:** Ağ iletişimini yönetir ve yük dengeleme sağlar.

Kısaca, master node yönetim işlerini yaparken, worker node'lar uygulamaları çalıştırır. Bir cluster, bu düğümlerin bir araya gelmesiyle oluşur.

**Kuberate içerisindeki bir cluster yapısı aşağıdaki gibidir.**

![image](https://github.com/user-attachments/assets/89858f2d-5318-4cfa-aab0-e9ade21e4434)

![image](https://github.com/user-attachments/assets/19e31a69-ddb4-4179-9186-c744e5c91bdd)

