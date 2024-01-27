
### shortcut
| Komut(command)   | Explain       
| -------------    |:-------------:|
| ctrl + PQ        | container dan bağlatıyı kesmek yani container içinden çıkmak için kullanılan komut|                                 
| exit             | container dan bağlatıyı kesmek yani container içinden çıkmak için kullanılan komut|
| ifconfig         | container veya linux makinanın ip adresi öğrenmek için kullanılan bir komuttur.|


![image](https://github.com/erkan4534/tutorials/assets/8522891/4a8cef74-f29b-4729-9038-2533a1810645)

Docker engine bir linux sanal makine üzerinde kurulmaktadır.


![image](https://github.com/erkan4534/tutorials/assets/8522891/12b378fc-156e-4dfc-bc58-0f0c63966d43)

<p>Docker image'i üç katmandan oluşur ve readonly şeklindedir.Bir container oluşturulunca bu üç katmanın üstüne bir tane daha katman oluşur,her container yaratılınca bir katman oluşur ve her contrainer aynı image'ı kullanır yani imageler kopyalanmaz bir container içerisinde dosya değiştirilince o dosyanın kopyasını kendi bünyesinde kopyalar ve onu kullanır.Örnek abc.txt gibi.Docker iamge'ı katmanlı bir yapısır en üstteki katman container çalışınca çalışacak uygulanmayı gösterir.Eğer başka bir image sisteme yüklenir ardından başka imagede sisteme yüklendiğini düşünelim ve bu imagalerin ortak layer'ı varsa her iki image de aynı layer kullanır yani ayrı ayrı layer'lar oluşmaz.</p>

### docker

### docker info

### docker version

### docker images
<p><b>docker image ls</b> ve <b>docker images</b> ile sistemdeki imageler listelenir.</p>

### docker ps

### docker ps -a

### docker ls

### docker ls -a

### docker container ps

### docker container ps -a

### docker run hello-world
<pre> <b>docker run hello-world  ==  docker contaniner run hello-world</b>  eğer localde hello-word isimli bir image yoksa gider onu docker hub dan alır sonrasında onda container oluşturur ardından çalıştırır. </pre>

### docker container inspect
<pre><b>docker container inspect</b> --> komutu container hakkında bilgi almamızı sağlar.Hangi container hakkında bilgi alınacaksa inspect den sonra container adı veya container id yazılır.</pre>

<pre><b>Örnek:</b>docker container inspect zipkin</pre>

<pre><b>Örnek:</b>docker container inspect 620ba13a7c6f</pre>

### docker top --help

### docker container start(docker start)
<pre>docker container start(docker start) -> name or id</pre>

### docker container stop (docker stop)
<pre>docker container stop (docker stop) -> name or id</pre>

### docker rm
<pre><b>docker rm</b> -->id ile container lar silinir.Eğer container ayakta direk silme yapılamaz.-f parametresi ile force'layarak container silinir.</pre>

### docker rmi
<pre><b>docker rmi</b> -->id image silinir.</pre>

### docker container prune
<pre><b>docker container prune</b>  -->durdurulmuş olan tüm containerları siler.</pre>

### docker image pull
<pre><b>docker image pull</b> --> komutu ile image name verilerek docker hub'dan image pull edilir.</pre>

### docker image inspect
<pre><b>docker image inspect</b> --> komutu image hakkında bilgi almamızı sağlar.Hangi image hakkında bilgi alınacaksa inspect den sonra image adı yazılır.</pre>

<pre><b>Örnek:</b>docker image inspect dpage/pgadmin4</pre>

### docker image prune -a
<pre><b>docker image prune -a</b>  --> kullanılmayan bütüm image'ları siler -a demeliyiz aksi takdir sadece bir amaca hizmet etmeyen image'leri(dangling) siler.</pre>

### docker build -t erkan
<pre><b>docker build -t erkan</b>--> erkan isminde bir image oluşturur.</pre>

### docker push
<pre><b>docker push</b>--> iamge ismi verilerek docker hub'a push'lama yapılır.</pre>

### ubuntu kurulumu
<pre>docker run -it ubuntu</pre>

### detach (-d)
<pre>docker container run -d -p 80:80 --> -d container'ın arkada planda çalışmasını sağlar log basmaz -p ise port vermemizi sağlar.</pre>

* docker ile container yaratılırken image'ın varsayılan programını çalıştırmak zorunda değiliniz image içersindeki başka bir programı container yaratırken çalıştırabiliriz. <pre>**örnek:** docker container run alpine ls   --> burada varsayılan komut değil ls isimli komut çalışarak klasörler listelenecektir.Örnekte görüldüğü gibi başka bir komut çalışması için image de sonra bir boşluk bırakılıp çalışacak komut yazılır.</pre>

### container exec -it containerName sh
docker container'a yukarıdaki komut ile bağlanabiliriz,yukarudaki komutun anlamı şudur,exec ile websunucu isimli container'a sh ile bağlan demektir.Eğer yazılan image ubuntu olsaydı bash olurdu veya windows olsaydı power shell olurdu.<pre>**örnek:** docker container exec -it websunucu sh</pre>

### Volume
<p>Volume bir docker objesidir.Container silince container üzerindeki  dataların volume'e kopyalanarak dataların kaybolmaması sağlanır.</p>
<pre>docker volume create ilkvolume  -->volume oluşturur</pre>

<pre>docker volume inspect ilkvolume -->yaratılan volume hakkında bilgi almamazı sağlar.</pre>
<p>Volume yaratılınca default olarak docker'ın kurulduğu yerde yaratılır istersek cloud da veya uzak bir sistemde de volume yaratılabilir.</p>

<pre>docker volume rm -->volume name yazılarak volume silme işlemi gerçekleştirilir.</pre>

<pre>docker volume prune -->sistemde kullanılmayan tüm volume'leri siler.</pre>

<pre>docker volume ls--> volume'leri listeler</pre>
 **volume adı:container içindeki klasör**
<pre>docker container run -it -v ilkvolume:/uygulama alpine sh ---> -v parametresine yaratılan volume belirtilir.</pre>
<p>Aynı volume birden çok container'da kullanılabilir.</p>

Aşağıdaki örnekte **:ro** parametresi ile readonly bir klasör oluşturulur.
<pre>docker container run -it -p 8090:8090 --name deneme -v ilkvolume:/uygulama3:ro alpine sh</pre>

<p> <b> 1. </b>  Eğer bir volume mount edildiği klasör mevcut değilse bu klasörü yaratır.Ve o anda volume içerisinde hangi dosyalar varsa bu klasörde de o dosyaları görürsünüz.Boşsa boş görürsünüz.</p>

<p> <b> 2. </b> Eğer bir volume imaj içerisinde bulunan mevcut bir klasöre mount edilirse:</p>

 * <p>  <b> A: </b>  Klasör boşsa o anda volume içersinde hangi dosyalar varsa bu klasörde de o dosyaları görürsünüz.</p>

 * <p>  <b> B: </b>  Klasörde dosya varsa ve volume boşsa bu sefer o klasördeki dosyalar volume'e kopyalanır.</p>

 * <p>  <b> C: </b> Klasörde dosya var ya da yok fakat volume'de dosyalar varsa yani volume boş değilse,bu sefer siz o klasörün içersinde volume'de ne dosya varsa onu görürsünüz.</p>

### Bind Mounts
Bind mounts ile bir web sunucusu içeren bir container düşünelim.Sunucuya servis ettiğimiz kodlarımızı değiştirme değiştirmek istersek terar image oluşturup tekrar container yaratmamız gerekir.Bind mount ile container içersindeki sunucnun kodlarının olduğu klasörü local bilgisayarımıza bind mount ederek direk değişiklik yaptımızda sistemin yani container'ın görmesini sağlamış oluruz.Böylelikle bir daha image oluşturup container yaratmamıza gerek kalmaz.

D:\docker_website  -->local bilgisayardaki kodların olduğu klasör.

/usr/share/nginx/html --> container içerisindeki nginx server'ının kodları gördüğü klasör.

<pre>docker container run -d -p 80:80 -v D:\docker_website:/usr/share/nginx/html --name ilkweb nginx</pre>

<pre>docker image prune -a ---> sistemde kullanılmayan tüm imageleri siler.</pre>

###  docker container logs ve docker logs

Her iki komut ile container loglarına bakılabilir.

<pre><b>docker container logs</b> ---> id veya container name yazılarak ilgili container'ın logları görünür.</pre>

<pre><b>docker logs</b> ---> id veya container name yazılarak ilgili container'ın logları görünür.</pre>

### -it interraktif terminal
<pre>docker container run --name birinci -it -v alistirma1:/test alpine---> -it ile container yaratıldıktan sonra contanier içerisinide olmamızı sağlar.</pre>

### network
Docker dünyasında network objesi yaratmak için beş tane driver kullanılmaktadır.

* Bridge
* Host
* Macvlan
* None
* Overlay

##### Bridge
* Varsayılan olan driverdır.Network objesi yaratılırken özellikle başka bir driver belirtilmezse bridge driver ile network yaratılır.
* Her Docker kurulu host üstünde bridge driver ile yartılmış <b>Bridge</b> adında bir network bulunur ve container yaratıldığında aksi belirtilmediği sürece varsayılan olarak buna bağlanır.

![image](https://github.com/erkan4534/tutorials/assets/8522891/f7a076a8-2945-4826-afbe-132575c82bde)

![image](https://github.com/erkan4534/tutorials/assets/8522891/e5be5f57-d934-48ea-a02d-867ff942e92a)

Bir docker engine kurulunca bridge,host ve none default kurulu gelir.Eğer bir container yaratılırken network belirtmezsek bridge network default olarak container üzerine kurulu gelir.docker engine bridge network'ü için docker0 adı altında bir interface kurar ve container bu interface üzerinden haberleşemeyi sağlar.Briden birden fazla ağdan tek bir birleşik bir ağa yaratmayı sağlıyor.

Aynı bridge network'une baglı containerlar birbirleri ile haberleşebilirler.

* Bridge network'ü ile container taratılınca bir network izolosyonu olacağını göreceksiniz.

* Aynı network de olan container'lar port publish etmeden haberleşebilirler.

<img width="716" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/c91d8acf-40f4-4a9f-8de4-0c66e009cdec">

##### Host
* Her sistemde host driver ile yaratılmış <b>Host</b> adında bir network bulunur.
* Bu network'e bağlı contanier'da network izolasyonu olmaz.Sanki o host üstünde çalışan bir process gibi host'un ağ kaynaklarını kullanır.

![image](https://github.com/erkan4534/tutorials/assets/8522891/b9d74aae-12c7-4561-a152-dc5323f455ea)

* Eğer container'ın bağlı olduğu makinanın host'una direk bağlanmak istersek kullanılan driver <b>host</b> dur.
* Eğer host network ile container yaratmak istiyorsak --net komutu ile host olduğunu belirtmek durumundayız eğer belirtmezsek default bridge network ile container oluşturulur.
<pre><b>Örnek:</b>docker container run -it --name deneme1 --net host ozgurozturknet/adanzyedocker sh</pre>

##### MacVlan
* Bu driver ile oluşturuluan network objerleri sayesinde contanierlar fiziksel ağlara kendi mac adreslerine sahip birer fiziksel ağ adaptörüne sahipmişçesine bağlanabilirler.Bu şekilde container'lar network de birer fiziksel cihaz gibi davranırlar.

![image](https://github.com/erkan4534/tutorials/assets/8522891/41912ec2-81ae-4103-8086-67ac9ab812ed)

##### None
* Contaner hiçbir şekilde ağ bağlantısına sahip olmaması istenirse none driver ile yaratılan network ile container yaratılır.

![image](https://github.com/erkan4534/tutorials/assets/8522891/3fe7feab-cf19-4295-a519-ccddd800ee3c)

* none network ile container yaratmak için container yaratılırken --net parametresi ile none network olacağı belirtilmelidir eğer belirtilmez ise default bridge network yaratılır. 

<pre><b>Örnek:</b> docker container run -it --name deneme3 --net none ozgurozturknet/adanzyedocker sh</pre>

* ifconfig komutu ile ip lerine bakacak olursak sadece Loopback adaptörü olacağını göreceksiniz.
<img width="797" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/70fd0b30-6aa4-4ef7-b7f5-6ad027a5ac22">


##### Overlay
* Ayrı hostlar üstündeki containerların aynı ağda çalışıyormuş gibi çalışması istendiği zaman <b>Overlay</b> networkler devreye girer.

![image](https://github.com/erkan4534/tutorials/assets/8522891/6e1fbb5b-1bf8-4e0c-9599-3f1a6f1406f5)

#### Network komutları
##### docker network ls
<pre><b>docker network ls</b> -->docker üzerindeki network driver'ları listeler.</pre>

##### docker network inspect 
<pre>
<b>docker network inspect</b> -->docker üzerindeki networkler hakkında bilgi verir.
inspect den sonra network adı yazılarak çalıştırılır.
</pre>

<pre><b>Örnek:</b>docker network inspect bridge</pre>
#### Network yaratma
<p>İstersek kendimizde default olarak gelen network'lerden hariç kendimiz de network yaratabiliriz.</p>

##### Kullanıcı Tanımlı Bridge
* Default olarak gelen bridge network de aynı network'de olan containerlar dns adı ile birbirlerine erişim sağlayamazlar ip ile  erişilebilir fakat kendi yarattığımız bridge network'ler de aynı network'de olan container'lar dns adı ile birbirlerine erişim sağlayabilirler.
<img width="686" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/e174d71e-3738-4430-a1c1-29542840dbd6">

* Default bridge network ile yaratılan bridge network'ün connection'nı kaparılamaz veya yeni bir network connection oluşturulamaz fakat kullanıcı tanımılı bridge network'lerde network connection koparılabilir veya yeni bir connection kurulabilir.

<pre>
<b>docker network create</b>  -->Yeni bir network yaratmak için kullanılan komut
<b>Örnek:</b>docker network create kopru1  --><b>kopru1</b> isimli yeni bir network yaratılır.Başka bir parmetre belirtmediğim için default bridge network yaratılır. 
</pre>

Yukarıdaki açıklamalara örnek olarak aşağıdaki örneğimizi inceleyeniz.

<b>Örnek:</b>
<pre>
   <b>docker network create kopru1</b>  -->kopru1 isimli bridge bir network yaratılır.

   <b>docker container run -dit --name websunucu --net kopru1 ozgurozturknet/adanzyedocker sh </b>  --> -dit parametresi ile hem detach hemde terminal 
   bağlantı sağlar,--net parametresi ile container'ın hangi network ile yaratılacağı belirtilir.

   <b>docker container run -dit --name database --net kopru1 ozgurozturknet/adanzyedocker sh </b>

   <b>docker attach websunucu<b> --> -dit veya -it parametresi ile bir container yaratılırsa eğer bağlanmak için <b>attach</b> komutu kullanılır.
</pre>

<p>Daha sonra aşağıdaki ekran görüntüsünde göründüğü gibi <b>docker attach websunucu </b> ile websunucu isimli container'a bağlanıp <b>ping database</b> komutu ile database isimli container'a dns adı ile erişilebildiğini görmekteyiz.</p>

<img width="553" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/ff7eb808-70f8-4de9-bd1d-6a19fb7901bb">

<p>Yukarıdaki örnekte görüldüğü gibi kullanıcı tanımlı bridge network ile yaratılan container'lar kendi içerisinde dns adı ile haberleşebilirler eğer default bridge network kullanılsaydı bu mümkü değildi sadece ip ile haberleşebilirlerdi.</p>

<pre>
 <b>--driver</b> parmetresi ile istersek başka networklerde yaratılabilir.Örneğin --driver=net şeklinde net tipinde networkde yaratılabilir.
 <b>--subnet,</b> parametresi ile subnet verilebilir.
 <b>--ip-range</b> parametresi ile ip range aralığı verilerek yaratılacak container'lara verilecek ip'ler belirlenebilir.Eğer ip aralığı 
 verilmeseydi subnet hem de ip aralığı olacaktı.
 <b>--gateway</b> parametresi ile gateway verilerek container'larında hangi gateway de olacağı belirlenir.

 docker network create --driver=bridge --subnet=10.10.0.0/16 --ip-range=10.10.10.0/24 --gateway=10.10.10.10 kopru2
</pre>

<p>Kullancı tanımlı bridge network'lerini bir diğer özelliği container'ların çalışıyorken bunlara bağlanabiliyor olabilmesidir.</p>

###### docker network connect
<pre>
  <b>docker network connect</b>--->connect den sonra network adı yazılır ardından da container adı veya id'si eklenerek çalışan bir container'a network eklenebilir.

  <b>Örnek:</b> docker network connect kopru2 database ---><b>kopru2</b> isimli network <b>database</b> isimli container'a bu kommut ile bağlanır. 
</pre>

######  docker network disconnect
<pre>
  <b>docker network disconnect</b> --->disconnect den sonra network adı yazılır ardından da container adı veya id'si eklenerek çalışan bir container'dan network bağlantısı kesilmiş olur.

  <b>Örnek:</b> docker network disconnect kopru2 database ---><b>kopru2</b> isimli network <b>database</b> isimli container'dan bu kommut ile bağlantı kesilir.
</pre>

###### docker network rm
<pre>
<b>docker network rm</b> -->rm sonra network adı yazılarak herhangi bir container'a bağlı olmayan network silinir eğer silinecek network bir container'a bağlıysa hata verir silme işlemi gerçekleşmez.Bir network'ü silmek istiyorsak o network'ü bir container'a bağlı olmaması lazım.

<b>Örnek:</b>docker network rm kopru2  --> Bu komut ile kopru2 isimli network silinir.
</pre>


### Publish(port)
<p>Container'lara -p veya --publish parametreleri ile port tahsis edilerek container'ların dış dünya açılması sağlanabilir.<p>

<pre><b>Örnek:</b>docker run -it -p 1453:80 nginx</pre>

<pre><b>Örnek:</b>docker run -it --publish 1453:80 nginx</pre>

<p>Tarayıcıdan <b>http://localhost:1453/</b> adresine gidilir.<p>

<p> İmajın kullandığı 80 portuna 1453 ile erişim sağlanır.<p>

<p>Container'larda bir dış bir de iç port şeklinde port tanımı yapılır.İç port, host portunu belirtir,dış port ise container'ın portunu belirtir.(<b>[HOST PORT]:[CONTAINER PORT]</b>).</p>

<p>Container yaratılırken tanımlanan port default tcp dir.Eğer portu tcp değilde udp olarak tanımlamak istersek <b>-p 8080:80/udp</b> veya <b>--puhlish 8080:80/udp</b> şeklinde belirtmek gerekir.

<p>Container yaratılırken birden çok port tanımlanabilir.<p>
<pre><b>Örnek:</b>docker run -it -p 1453:80 -p 1455:81 nginx</pre>

### Logging

<img width="875" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/e147d9f1-1bc9-4901-bb46-e0e32dd7be1f">

 


