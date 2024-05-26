

Data bütünlüğünü koda yapmak tasarım anlamında en kötü davranıştır.

Veri tabanında bir kolon ya nullable dır ya da nullable değildir. Bu yüzden müşteriler tüzel ve gerçek müşteri olarak iki atrı tabloda yapmalıyız çünkü tüzel müşterini ad ve soyad bilgileri null olacak fakat gerçek müşterin ad ve soyad vb. bilgileri not null olacak,  bu yüzde bu iki müşteri tipini
ayırmalıyız. Eğer tek müşteri tablosu olursa ad ve soyad bilgileri tarzında alanlar null olmak zorunda olacak çünkü tüzel müşterinin ad ve soyadı yoktur zamanla data bütünlüğünü
bozulacak bu alanlar kodda kontrol edilmeye çalışılacak ve kodda yapılan hatalar yüzünde
ilerleyen zamanla ad bilgisi ve soyada bilgisi boş olan gerçek müşteriler tabloya eklenecek veya tüzel müşteriler için ad ve soyadı dolu olan müşteriler tabloya eklenecek, sonuç olarak data bütünlüğü bozulacak.

Aynı sorun tcno ,vknno alanları içinde gererlidir. Tcno 11 karkterlidir ve her gerçek müşterinin tcno su vardır fakat 10 haneli vknno'su yoktur ancak her tüzel müşterinin vkno'su olmak zorundadır bu yüzde bu alanlarda ayrı tablolarda olmaktadır.

Tablo tasarımını kodda oluduğu gibi inheritance mantığı ile yapmak lazım ve ayrıca open close mantığına uyması gerekir. Bu özelliğe göre yani bir müşteri tablosu eklendiğinde var olan yapı etkilenmemeli.

Tablo isimleri çoğul olmalıdır ve tablo isimlerininin ilk harfi büyük olmalıdır.Her tablonun id'si olmalı ve id alanı primary key olmalıdır.Diğer alanlar primary key yapılmamalıdır örneği musterino alanı primary key yapılmamalıdır. Eğer müşterino primary key olunca söyle bir sorun çıkar bu alan diğer tablolarda foreign key olarak kullanılacak sonuç olarak yarın bir gün musterino bilgisi değiştirmek istenirse büyük sorunlara yol açacaktır çözüm olarak ilişkiler kaldırılacak ve data bütünlüğü bozulacaktır.

Primary key tabloda foreign key tablo ile alakalım bir alan tutulmaz.

Kolay sorgu yazayım diye veritabanı tasarımı yapılmaz veri kaçaklarını ne kadar engellersem iyi olur diye düşünerek tasarım yapılır.

Tablolar yapılırken single responsibility düşünmek lazım yani bir tablo sadece örneğin müşteri bilgisini yani ad, soyad vb. bilgi tutmalı onun dışında adres bilgisini tutmamalı, adres bilgisi adres tablosunda olmalı.

Primary key default clustered index olarak oluşur.

<img width="583" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/20fd3a25-414d-4b27-ba89-84e328a5c303">

<img width="737" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/039dfa85-2620-4739-a2ec-f8bfb7c4b57b">

### Normalizasyon kuralları

Normalizasyon aslında veri tekrarını azaltmaktır. Veri tekrarının azalması demek memoriyden tasarruf edilmesi demektir. Normalizasyon, ilişkisel modelin bulucusu Edgar F. Codd (1970) tarafından tanıtılmıştır ve artık bir standart haline gelmiştir.

Toplam 5 normal forma vardır. Her biri insert,update ve delete işlemlerimizi kolaylaştırmak için yapılmıştır.

**1N Kuralı**

Bir tablodaki atomik datalardan kaçınılmalıdır. Bu datalar ayrı ayrı kolonlara yazılmalıdır. Birden fazla bilgi tek sütunda(column) olmamalıdır.Örneğin ad soyad bilgisi ayrı ayrı kolonda olmalıdır

<img width="514" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/c449fac0-0aa9-40b7-a595-53a0e40517f0">

<img width="510" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/8f7d03cf-109a-496c-a16f-c000e2579aba">


**2N Kuralı**

Kavramsal olarak farklı olan datalar ayrı tablolarda tutulmalıdır.

<img width="530" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/469affba-1754-4fee-83ae-09d6880c5aa3">

**3N Kuralı**

Veri tekrarını azaltmak için tanım tabloları oluşturulur

<img width="516" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/7085c9ea-8569-48ad-9ae9-34e5e36f09ea">

**4N Kuralı**

Veri tekrarını azaltamak için many to many ilişki yapmak için tablolar oluşturulur.

<img width="509" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/d8f32fa2-0a03-4415-8496-6dfd47ba9b93">

<img width="529" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/d4ec0c4d-cf61-40eb-9465-9d0138e42ccc">

**5N Kuralı**

Null sorunun çözmek için ilişki tablolar yaratılma devam edilerek sorun çözülür.

<img width="560" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/f1104db8-f0f0-48fd-8df3-91faedfd5d28">

**OLTP ve OPLAP arasındaki farklar aşağıdaki gibidir.**

**OLTP** (online transactional processing) büyük miktarda kısa çevrimiçi (online) veri işlemleri için özelleştirilmiş sistemlerdir (INSERT, UPDATE, DELETE). OLTP. sistemleri ana noktası çoklu erişime sahip fiziksel ortamlarda veri bütünlüğünü koruyarak saniye başına çok sayıda işleme ve tanımlama gerçekleştirmeleridir. OLTP veritabanlarında detaylı ve anlık veriler tutulurlar, bu veriler genelde 3NF modeli normalleştirmeleriyle saklanırlar. (Database Normalization)

**OLAP** (online analytical processing) ise OLTP’ye göre düşük sayıda işlem sayısı söz konusudur. Sorgular (queries) karmaşıktır ve veriler toplanmış veya özetlenmiş yapıdadır. OLAP sistemlerinde verimlilik ölçütü sorgulara tepki verme süresidir. OLAP uygulamalarında veri madenciliği tekniklerinin hakimdir. OLAP veritabanlarında birleştirilmiş, özetlenmiş, toplanmış geçmişten biriktirilmiş (historical data) verilerin çok boyutlu (multi-dimensional) şemalarda ki bu çoğunlukla yıldız şeması (star schema) ve türevleriyle saklandığı ambarlarıdır.


