## Giriş

<p><b>Concurrency (Eşzamanlılık):</b> Bir uygulamanın birden fazla işi aynı zaman dilimi içerisinde yönetebilme yeteneğidir. Bu, işlerin illa aynı anda (saniyenin aynı anında) çalışması demek değildir; işler arasında geçiş yapılarak (sırayla) da çalışabilirler.</p>

<p><b>Thread (İş Parçacığı):</b> Concurrency'i gerçekleştirmek için kullanılan temel birimdir. İşletim sisteminde bir işlem (process) içindeki en küçük yürütme birimidir.</p>

<p>Thread bir araç, Concurrency ise bu araçları kullanarak elde edilen bir yetenektir. Birden fazla thread kullanmak (multithreading), eşzamanlı (concurrent) çalışma sağlamanın bir yoludur.</p>

## Concurrency vs Parallelism

![alt](https://miro.medium.com/v2/resize:fit:1400/format:webp/1*FICc3oPLwLwvkF251UYXig.png)

<p><b>Concurrency (Eşzamanlılık)</b> ve <b>Parallelism (Paralellik)</b> , aynı anda birden fazla işin yönetilmesiyle ilgili olsa da, teknik olarak farklı kavramlardır. Temel fark, işlerin <b>aynı anda</b> (true simultaneous) mı yoksa <b>sırayla ve çok hızlı geçişlerle</b> (interleaving) mi yapıldığıdır.</p>

<b>Concurrency (Eşzamanlılık)</b>

<p>Bilgisayarında tek bir CPU çekirdeği varsa, bu thread'ler sırayla, çok hızlı bir şekilde yer değiştirerek (context switching) çalışır. Kullanıcıya sanki aynı anda çalışıyorlarmış gibi hissettirir. İşte bu tam olarak Concurrency (aynı anda birden fazla işi idare etme sanatı) durumudur.</p>

* <b>Tanım:</b> Birden fazla görevin, belirli bir zaman diliminde aynı işlemci (CPU) üzerinde, aralarında çok hızlı geçişler (context switching) yaparak ilerlemesi durumudur.
* <b>Özellik:</b> Görevler aynı anda değil, çakışan zaman aralıklarında çalışır.
* <b>Amaç:</b> Sistem yanıt verebilirliğini (responsiveness) artırmak.
* <b>Örnek:</b> Tek çekirdekli bir bilgisayarda aynı anda müzik dinlerken yazı yazmak. CPU, yazı yazma ve müzik çalma komutları arasında o kadar hızlı geçiş yapar ki, her ikisi de aynı anda çalışıyormuş gibi görünür.
* <b>Java'da:</b> Thread, Runnable, ExecutorService kullanılarak I/O bekleyen (I/O-bound) işlerde verimlilik sağlanır.

```java
// Birden fazla görev tek bir havuzda yönetilir, sırayla işlenir.
ExecutorService executor = Executors.newFixedThreadPool(2);
executor.submit(() -> System.out.println("Görev 1"));
executor.submit(() -> System.out.println("Görev 2"));
```

<b>Parallelism (Paralellik)</b>

<p>Çoklu CPU çekirdeğin (Multi-core) varsa, bu thread'ler farklı çekirdeklere dağılarak gerçek anlamda aynı anda (Parallelism) çalışabilirler.</p>

* <b>Tanım:</b> Birden fazla görevin veya bir görevin parçalarının, birden fazla işlemci çekirdeği üzerinde gerçekten aynı anda (simultaneously) çalıştırılmasıdır.
* <b>Özellik:</b> Görevler fiziksel olarak aynı zaman diliminde farklı kaynakları kullanır.
* <b>Amaç:</b> İşlem gücünü (throughput) ve hızı artırmak.
* <b>Örnek:</b> Çok çekirdekli (quad-core) bir işlemcide, büyük bir veri setinin 4 farklı parçaya bölünerek her birinin ayrı bir çekirdekte aynı anda işlenmesi.
* <b>Java'da:</b> Parallel Streams (.parallelStream()), Fork/Join Framework, ExecutorService ile çok çekirdekli yapıların kullanılması. 

```java
// Liste parçalara bölünür ve CPU çekirdekleri üzerinde aynı anda çalışır.
List<Integer> list = Arrays.asList(1, 2, 3, 4, 5, 6, 7, 8);
list.parallelStream().forEach(i -> 
    System.out.println(Thread.currentThread().getName() + " - " + i)
);
```
<p><b>Sonuç:</b> Concurrency, işlerin nasıl <b>düzenlendiğiyle</b> (yapı) ilgilenirken, Parallelism işlerin nasıl <b>yürütüldüğüyle</b> (fiziksel hız) ilgilenir. Her paralel kod concurrency içerir, ancak her concurrent kod paralel değildir.</p>

## Java Memory Model

<img width="634" height="302" alt="image" src="https://github.com/user-attachments/assets/bf284495-b3e4-47ae-86cf-f0347caf78fa" />

<b>1. JVM Bellek Yapısı (Mantıksal Katman)</b>

<b>Thread Stack (Yığın):</b>

* Her thread'e özeldir (private). Thread'ler birbirinin stack'ine erişemez.
* İçinde ne tutulur?: Metot çağrı sırası (execution path), metot içindeki ilkel yerel değişkenler (int, boolean vb. hem tipi hem değeri) ve nesnelerin adresleri (referansları).
* Metot çalışması bittiğinde ilgili alan (Stack Frame) bellekten anında silinir.

<b>Heap (Ortak Yığın):</b>

* Uygulamadaki tüm thread'ler için ortaktır (shared).
* İçinde ne tutulur?: new anahtar kelimesiyle oluşturulan tüm nesneler (buna new Thread() nesnesinin kendisi de dahil) ve nesnelere ait sınıf değişkenleri (instance variables).
* Yönetimi Garbage Collector (Çöp Toplayıcı) tarafından yapılır.

<b>2. Donanım Mimarisi (Fiziksel Katman)</b>

* İşlem hızı sırasıyla: CPU Registers (En hızlı) > CPU Cache (L1, L2, L3 Önbellek) > RAM (Ana Bellek - En yavaş) şeklindedir.
* Donanım seviyesinde "Stack" veya "Heap" ayrımı yoktur. JVM'deki veriler duruma göre RAM'de, CPU Cache'de veya Register'da bulunabilir.

<b>3. Eşzamanlılık (Concurrency) ve Temel Problemler</b>
* Görünürlük Sorunu (Visibility): İki farklı CPU'da çalışan thread'ler, Heap'teki ortak bir nesneyi kendi CPU Cache'lerine kopyalayabilir. Birinin yaptığı değişiklik RAM'e yazılana kadar diğeri bunu göremez (Veri tutarsızlığı).

<b>Çözümler:</b>

* <b>volatile:</b> Değişkenin CPU Cache'e yazılmasını engeller, okuma ve yazmayı doğrudan RAM üzerinden zorunlu kılar (Görünürlüğü sağlar).

* <b>synchronized / Lock:</b> Aynı anda sadece tek bir thread'in ilgili kod bloğuna veya nesneye erişmesini sağlayarak yarış durumlarını (Race Condition) engeller.


<p>JVM’deki bir verinin RAM’de mi, CPU Cache’de mi yoksa Register’da mı duracağına JVM tek başına karar vermez. Bu durum, JVM (ve onun JIT Derleyicisi) ile İşletim Sistemi ve Fiziksel CPU’nun ortaklaşa yürüttüğü, tamamen "performans optimizasyonu" odaklı bir süreçtir.</p>

Süreç temel olarak şu 3 mekanizmayla işler:

<b>1. JIT Derleyicisi (Just-In-Time) ve Register Tahsisi</b>

<p>Java kodun çalışırken, JVM içindeki JIT derleyicisi kodu sürekli analiz eder.</p>

* Eğer bir metot içinde bir yerel değişkene (örneğin bir döngü sayacına: for(int i=0;...)) çok sık erişildiğini fark ederse, bu değişkeni RAM'e hiç yazmaz.
* Doğrudan işlemcinin en hızlı noktası olan CPU Register alanına yerleştirir. Buna bilgisayar biliminde Register Allocation (Yazmaç Tahsisi) denir.

<b>2. Donanımın Önbellek Stratejisi (CPU Cache Policy)</b>

<p>Bir veri RAM’den okunduğu zaman, CPU "Bu program bu veriyi az sonra tekrar okur" (Zamansal Yakınlık) veya "Bu verinin hemen yanındaki verilere de ihtiyacı olur" (Mekansal Yakınlık) mantığıyla hareket eder.</p>

* Sen Heap'teki bir nesneye eriştiğinde, CPU o nesneyi ve etrafındaki bir grup veriyi RAM'den çekip CPU Cache (L1, L2 veya L3) üzerine kopyalar.
* JVM kodun çalıştığı sürece CPU bu cacheleme işlemini tamamen otomatik ve donanımsal olarak yönetir.

<b>3. Java Kodunun Donanıma Müdahalesi (volatile ve synchronized)</b>

<p>İşte zurnanın zırt dediği yer burası: CPU ve JIT kafasına göre verileri Cache'e veya Register'a taşıdığında, thread'ler arasında veri senkronizasyonu bozulabiliyor (görseldeki görünürlük sorunu).</p>

<p>Java geliştiricisi olarak sen yazdığın kodla bu alt katmana şu mesajları gönderirsin:</p>

* volatile kullandığında: JVM donanıma der ki: "Bu değişkeni sakın CPU Cache'inde veya Register'da tutma/bırakma! Her yazma işleminde doğrudan RAM'e (Main Memory) bas, her okuma işleminde de doğrudan RAM'den çek."

* synchronized kullandığında: Thread ilgili bloğa girdiğinde CPU Cache'indeki veriler sıfırlanır ve RAM'deki güncel veriler çekilir. Thread bloktan çıkarken de güncellenen tüm veriler zorunlu olarak RAM'e geri yazılır (Flush edilir).

## Java Bellek Modeli (Heap vs. Stack)

<img width="776" height="409" alt="image" src="https://github.com/user-attachments/assets/b4b26832-4b57-46e4-aa8e-bb354070c8d6" />

<b><u>Java Bellek Modeli (Heap vs. Stack)</u></b>

<b>1. Heap Alanı (Heap Memory)</b>

* Tüm Nesneler (Objects) Buradadır: Uygulamada oluşturulan (instantiated) tüm nesneler, nerede veya nasıl oluşturulduğuna bakılmaksızın (yerel değişken ya da üye değişken fark etmeksizin) Heap alanında depolanır.

* Nesne İçeriği: Bir nesnenin içindeki ilkel (primitive) değişkenler ve diğer nesnelere olan referanslar da nesneyle birlikte heap alanında tutulur.

* Static Değişkenler: static olarak tanımlanan değişkenler, sınıf tanımı (class definition) ile birlikte heap alanında konumlanır.

<b>2. Stack Alanı (Thread Stack)</b>

* <b>Thread'e Özeldir:</b> Her iş parçacığının (thread) kendi stack alanı vardır. Görseldeki şemada iki ayrı Thread Stack ve içlerinde çağrılan metotlar (methodOne(), methodTwo()) bunu göstermektedir.

* <b>Yerel Değişkenler (Local Variables):</b> Metotlar içindeki yerel değişkenler stack'te depolanır.

* <b>Referans Mantığı:</b> Eğer yerel bir değişken bir nesneye işaret ediyorsa; değişkenin kendisi (yani nesnenin bellekteki adresi/referansı) stack alanında, referans verdiği asıl nesne ise heap alanında yer alır.

<b>Özetle:</b> Referanslar ve yerel değişkenler Stack'te; nesnelerin kendileri, nesne içi değişkenler ve static unsurlar Heap'te tutulur.

<b>1. Metotların İçindeki Değişkenler Neden Stack'tedir?</b>

methodOne() metodunu sınıfın içine yazarsın, doğru. Ancak bu metot, program çalışırken sadece çağrıldığı an (çalıştırıldığı an) geçici olarak bir bellek alanına ihtiyaç duyar.

* methodOne() çağrıldığı an, o thread'in Stack alanında bu metoda özel geçici bir kutu (buna Stack Frame denir) açılır.

* int x = 10; değişkeni işte bu geçici kutunun içinde yaratılır.

* Metodun çalışması bittiği anda (yani metottan çıkıldığında) Stack'teki o kutu tamamen silinir ve x yok olur.

* Yani x, nesnenin kalıcı bir parçası değildir; sadece o metodun çalışması esnasında var olan geçici (yerel) bir değişkendir.

<b>2. Sınıf Seviyesindeki Değişkenler (Üye Değişkenler) Neden Heap'tedir?</b>

Bir de doğrudan sınıfın içine, ama hiçbir metodun içine almadan yazdığın değişkenler vardır (Instance Variables):

```java
public class Hesaplayici {
    int kaliciSayi = 50; // Bu doğrudan sınıfın/nesnenin üyesidir (Heap'tedir)

    public void methodOne() {
        int geciciSayi = 10; // Bu metodun içindedir (Stack'tedir)
    }
}
```

Eğer birisi <b>new Hesaplayici()</b> diyerek bellekten bir yer ayırırsa:

* Belleğin Heap alanında kocaman bir Hesaplayici nesnesi yaratılır.

* Bu nesne kalıcıdır (sen silene ya da Garbage Collector temizleyene kadar bellekte kalır).

* Nesne kalıcı olduğu için, onun içindeki kaliciSayi = 50 değeri de o nesneyle birlikte Heap alanında yaşamak zorundadır.

<b>Özetle:</b>

* <b>Metot içi (geciciSayi):</b> Metot bittiğinde öleceği için Stack'te geçici olarak tutulur.

* <b>Sınıf seviyesi (kaliciSayi):</b> Nesne var olduğu sürece yaşayacağı için Heap'te, nesnenin gövdesinde tutulur.

<img width="1165" height="484" alt="image" src="https://github.com/user-attachments/assets/58918b34-0428-430e-bee2-0ae016abf0dd" />

<b>1. Heap Alanı Ortaktır (Paylaşılan Bellek)</b>

* <b>Herkes Erişebilir:</b> Heap üzerindeki bir nesneye, o nesnenin referansına (adresine) sahip olan tüm iş parçacıkları (thread'ler) erişebilir.

* <b>Üye Değişken Tehlikesi:</b> Bir thread bir nesneye eriştiğinde, o nesnenin içindeki tüm üye değişkenleri de (instance variables) okuyabilir veya değiştirebilir. Eğer birden fazla thread aynı anda bu değişkeni değiştirmeye çalışırsa Race Condition (Yarış Durumu) dediğimiz veri tutarsızlıkları oluşur.

<b>2. Stack Alanı İzoledir (Thread-Safe / Güvenli)</b>

* <b>Kişiye Özel Kopyalar:</b> İki farklı thread aynı anda, aynı nesne üzerindeki aynı metodu çağırsa bile, her thread'in kendi Stack alanı (Thread Stack) tamamen bağımsızdır.

* <b>Yerel Değişkenlerin Bağımsızlığı:</b> Metodun içindeki yerel değişkenler (local variables) her thread'in kendi stack frame'inde ayrı birer kopya olarak oluşturulur. Bir thread'in yerel değişkeni, diğer thread tarafından asla görülemez ve değiştirilemez.

<b>Kod Üzerinde Görelim (Mülakat Örneği)</b>

```java
public class Sayac {
    // 1. ÜYE DEĞİŞKEN (HEAP) -> Thread-Safe DEĞİLDİR!
    // Birden fazla thread bu nesneye erişirse 'ortakSayac'ı birbirlerinin üzerine yazabilirler.
    int ortakSayac = 0; 

    public void say() {
        // 2. YEREL DEĞİŞKEN (STACK) -> Thread-Safe'dir (GÜVENLİ)!
        // Her thread'in kendi stack'inde bağımsız bir 'yerelSayac' kopyası oluşur.
        int yerelSayac = 0; 
        
        ortakSayac++; // Tehlikeli bölge (Shared state)
        yerelSayac++; // Güvenli bölge (Local state)
    }
}
```


<b>Altın Kural (Özetin Özeti)</b>

<p>Yerel değişkenler (Stack) doğası gereği her thread'e özel (Thread-Safe) olduğundan thread'ler arası yarışa sebep olmaz. Ancak Nesneler ve Üye Değişkenler (Heap) ortak erişime açık olduğundan, çoklu iş parçacığı kullanılan projelerde eşzamanlılık (Concurrency) kontrolleri (örneğin synchronized, Lock mekanizmaları veya Atomic sınıflar) gerektirir.</p>

<img width="1183" height="492" alt="image" src="https://github.com/user-attachments/assets/bea941a9-fcf1-41ad-903d-0afa5fcff9db" />

<b>Bellek Görünürlüğü Sorunu (Memory Visibility)</b>

<p>Java'da yazdığımız kodlar doğrudan ana bellekte (RAM) çalışmaz; donanım seviyesinde CPU önbellekleri (L1, L2, L3 Cache) ve CPU kaydedicileri (Registers) işin içine girer. Bu durum, çoklu iş parçacığı (multithreading) ortamlarında ciddi bir senkronizasyon problemine yol açar.</p>

<b>Temel Sorun Nedir? (Görünürlük Problemi)</b>

<p>Birden fazla CPU çekirdeğinde çalışan iş parçacıkları (thread'ler) ortak bir nesneyi paylaştığında, yapılan güncellemeler doğru mekanizmalar kullanılmazsa diğer thread'ler tarafından anında görülmeyebilir.</p>

<b>Donanım Seviyesinde Adım Adım Nasıl Gerçekleşir? (Slayt Senaryosu)</b>

1. <b>Ana Bellek (RAM) Durumu:</b> Paylaşılan bir nesne ve bunun içinde bir değişken olsun: obj.count = 1. Bu veri başlangıçta ana bellekte (RAM) durur.

2. <b>CPU Önbelleğine Okuma (Cache):</b> CPU 1 ve CPU 2 üzerinde çalışan iki farklı thread, bu nesneyle işlem yapmak için veriyi kendi yerel CPU Cache (Önbellek) alanlarına kopyalar.

3. <b>Önbellekte Güncelleme:</b> CPU 1 üzerindeki thread, değeri 2 olarak günceller (obj.count = 2). Ancak bu değişiklik sadece o CPU'nun kendi önbelleğinde gerçekleşir.

4. <b>Tutarsızlık (Görünmezlik):</b> CPU 1'deki önbellek veriyi ana belleğe (RAM) geri yazmadığı (flush etmediği) sürece, CPU 2'de çalışan diğer thread bu değişiklikten haberdar olamaz. CPU 2 hâlâ kendi önbelleğindeki eski veriyi veya RAM'deki eski 1 değerini görmeye devam eder.

<b>Sonuç:</b> Her iş parçacığı, paylaşılan nesnenin farklı bir CPU önbelleğinde bulunan kendi yerel kopyasıyla çalışır ve veri tutarsızlığı (stale data) oluşur.

<b>Java'da Bu Sorun Nasıl Çözülür? (Çözüm Yolları)</b>

Java bu donanımsal görünürlük sorununu çözmek için bize iki temel anahtar kelime sunar:

<b>volatile Anahtar Kelimesi:</b> Bir değişkeni volatile olarak tanımlarsanız, o değişkenin okunması ve yazılması doğrudan ana bellek (RAM) üzerinden yapılır. CPU önbelleklemesi devre dışı bırakılır. Böylece bir thread'in yaptığı değişiklik, diğer thread'ler tarafından anında görünür olur.

<b>synchronized Blokları / Lock Yapıları:</b> Sadece görünürlüğü (visibility) sağlamakla kalmaz, aynı zamanda atomikliği (atomicity) de sağlar. Bir thread synchronized bloğuna girdiğinde güncel veriyi RAM'den okur, çıkarken de değiştirdiği tüm veriyi RAM'e geri yazar.

<b>Altın Kural (Özetin Özeti)</b>

<p>Bir nesnenin Heap'te (ortak bellekte) olması, onun her thread tarafından her an en güncel haliyle okunabileceği anlamına gelmez. Donanımdaki CPU Önbellekleri yüzünden thread'ler verinin eski kopyalarında takılı kalabilir. Bu soruna Visibility (Görünürlük) Sorunu denir ve çözümü volatile veya synchronized kullanmaktır.Tam olarak concurrency de sorun bu dur işte onun için dikkatli olmak gerekir ve ona göre kodu yazmak gerekir.</p>

<img width="1166" height="539" alt="image" src="https://github.com/user-attachments/assets/b20582aa-7a37-43f1-81bb-b057f9009d88" />

## Threadlerin Yaşam Döngüsü

<img width="1047" height="571" alt="image" src="https://github.com/user-attachments/assets/17fd4cea-08ce-4657-bfc1-82df81e22b90" />

<p>Java'da bir thread (Thread sınıfı veya Runnable arayüzü ile oluşturulan iş parçacığı), doğuşundan ölümüne kadar 6 farklı durumda (state) bulunabilir.</p>

<b>1. NEW (Yeni)</b>

* <b>Açıklama:</b> Thread t = new Thread(); şeklinde thread nesnesinin bellekte ilk oluşturulduğu andır.
* <b>Durum:</b> Nesne vardır ancak henüz işe koyulmamıştır, çalıştırılmamıştır.

<b>2. RUNNABLE (Çalıştırılabilir / Çalışıyor)</b>

* <b>Geçiş:</b> NEW durumundaki thread üzerinde .start() metodu çağrıldığında bu aşamaya geçilir.
* <b>Durum:</b> Thread şu anda ya aktif olarak CPU üzerinde çalışıyordur ya da işlemci sırası bekliyordur (çalıştırılabilir durumdadır). Java, işletim sistemi seviyesindeki "çalışıyor" ve "hazır" durumlarını tek bir RUNNABLE çatısı altında toplar.

<b>3. BLOCKED (Engellenmiş / Bloklanmış)</b>

* <b>Tetikleyici:</b> Senkronize edilmiş bir kod bloğuna (synchronized metod veya blok) girmek istediğinde, eğer o blok başka bir thread tarafından kilitlenmişse (lock) thread buraya düşer.
* <b>Durum:</b> İhtiyaç duyduğu kaynak/kilit serbest kalana kadar bekler (Resource requested). Kilit açılıp kaynak sağlandığında (Resource granted) tekrar RUNNABLE durumuna geri döner.

<b>4. WAITING (Bekleme)</b>

* <b>Tetikleyici:</b> RUNNABLE durumundayken kod içinden koşulsuz bir şekilde .wait() veya .join() gibi metotlar çağrıldığında tetiklenir.
* <b>Durum:</b> Thread süresiz olarak askıya alınır. Kendisine başka bir thread tarafından bildirim gelinceye kadar (notify() veya notifyAll()) hiçbir şey yapmadan süresiz bekler. Bildirim gelince tekrar RUNNABLE olur.

<b>5. TIMED_WAITING (Süreli Bekleme)</b>

* <b>Tetikleyici:</b> Thread'in belirli bir süre boyunca bekletilmesi istendiğinde tetiklenir. En yaygın tetikleyicisi .sleep(mil saniye) metodudur. (Ayrıca süreli wait(timeout) veya join(timeout) ile de tetiklenir).
* <b>Durum:</b> Belirli bir zaman dilimi bitene kadar (time elapsed) askıda kalır. Süre dolduğunda otomatik olarak tekrar RUNNABLE durumuna geri döner.

<b>6. TERMINATED (Sonlanmış / Ölü)</b>

* <b>Geçiş:</b> Thread'in içindeki görev (run() metodunun içi) başarıyla tamamlandığında (run() -> completed) veya metot içinde ölümcül bir hata/exception fırlatıldığında bu son aşamaya gelinir.
* <b>Durum:</b> Yürütülen görev sonlanmıştır. Bir thread TERMINATED durumuna geldikten sonra asla yeniden başlatılamaz (.start() tekrar çağrılırsa IllegalThreadStateException fırlatır).

### Durum Geçişleri Özet Tablosu

| Başlangıç Durumu | Çağrılan Metot / Olay | Hedef Durum |
| :--- | :--- | :--- |
| **NEW** | `start()` | **RUNNABLE** |
| **RUNNABLE** | `synchronized` bloğuna takılma | **BLOCKED** |
| **RUNNABLE** | `wait()` / `join()` | **WAITING** |
| **RUNNABLE** | `sleep(ms)` / `wait(ms)` | **TIMED_WAITING** |
| **BLOCKED / WAITING** | Kilit açılması / `notify()` | **RUNNABLE** |
| **TIMED_WAITING** | Sürenin dolması | **RUNNABLE** |
| **RUNNABLE** | `run()` metodunun bitmesi | **TERMINATED** |

## Interrupting a Thread

<p>Thread in işini bitirmesi için bekliyoruz, bekleme süremiz 1 saniye olsun fakat thread işini 0.5 saniye de bitiriyor diyelim, böyle bir durumda yapmış olduğumuz bekleme işlemi bize pahalıya patlayacaktır. Neyse ki bunun çözümü var. İlgili thread in bekleme işlemini kesmek ve kodun devam etmesini sağlamak.</p>

```java
public class Runner_LifeCycle_Interrupting {
    private static int counter = 0;
    public static void main(String[] a) {
        final var mainThread :Thread = Thread.currentThread();
        new Thread(() ->
        {
            for (int i = 0; i < 1_000_000; i++) counter++;
            mainThread.interrupt();
        }).start();
        while (counter < 1_000_000) {
            System.out.println("Not reached yet");
            try {
                Thread.sleep(1_000); // 1 SECOND
            } catch (InterruptedException e) {
                System.out.println("Interrupted!");
            }
        }
        System.out.println("Reached: " + counter);
    }
}
```

<b>Konsol / Terminal Çıktısı</b>

```plaintext
.Runner_LifeCycle_Interrupting
Not reached yet
Interrupted!
Reached: 1000000

Process finished with exit code 0
```
## Single Executor

<p>Bir ya da daha çok Thread farketmez bu işlemleri yönetmek ve kodlamak karmaşık olabilir, yaptığınız işe bağlı olarak ta karmaşıklık sizi çileden çıkartabilir. Bu nedenle, iş parçacığı havuzun yönetimi ve zamanlaması gibi işlemleri sizin adınıza yönetmek ve elinizi güçlendirmek adına Concurrency Api yi kullanmak uygun olacaktır.</p>

<p>ExecutorService size bu yönetimi sunun araçlardan biridir.</p>

<b>DİKKAT!!!!!!</b>

<p>Burada, shutdown() methodunu çağırmak önemlidir. Çünkü Executor iş parçacıklarını yürütürken işlerini bitirdikçe diğer iş parçacıklarına izin verir. Eğer bir sonlandırıcı çağırılmaz ise arkaplanda uygulamanız açık kalır ve diğer işlere isTerminated false döndüğü için <b>RejectedExecutionException</b> hatasını fırlatır.</p>


```java
public class Runner_ExecutorService {

    public static void main(String[] args) {
        Runnable gorev = () -> System.out.println("Görev çalıştı");

        Runnable gorev2 = () -> {
            for (int i = 0; i < 3; i++) {
                System.out.println("Görev 2 çalıştı");
            }
        };

        ExecutorService executorService = Executors.newSingleThreadExecutor();
        try {
            System.out.println("Başladı");
            executorService.execute(gorev);
            executorService.execute(gorev2);
            executorService.execute(gorev);
            executorService.execute(gorev);
            System.out.println("Bitti");
        } finally {
            executorService.shutdown();
        }
    }
}
```
<p>Burada ExecutorService'e üç tane görev verilmiştir. Bu görevlerden herhangi biri bittiği anda ExecutorService kapatılır (shutdown olur) ve diğer görevler sonlandırılır.</p>

<img width="731" height="167" alt="image" src="https://github.com/user-attachments/assets/e7ac5a8c-dca6-480c-9d32-4f59284dcf01" />

## Waiting For Results

<p>Buraya kadar yaptığımız işlemlerde threadler kendi başına işini yürütür ve biter şeklinde idi. Ancak, biz bu görevlerin ne yaptığı hakkında bilgi sahibi değildik, aslında execute() metodu void olduğu için bir bilgimiz yoktu. Bu kısmın eksikliğini gidermek için java geliştiricileri submit() işlevini eklediler. Bu method bize Future nesnesi döndürmektedir.</p>

<p>future çalışmakta olan thread için bir bekleme zamanı belirler ve bu zaman diliminde cevap alamaz görev tamamlanamaz ise, concurrent TimeoutException fırlatır.</p>

```java
public class Runner_Send {
    public static long whatisloop = 0;
    public static void main(String[] args) {
        ExecutorService executorService = Executors.newSingleThreadExecutor();
        try{
            Future<?> future = executorService.submit(()->{
                for(long i=0;i<20_000_000_000L;i++){
                    whatisloop++;
                }
                System.out.println("whatisloop = " + whatisloop);
            });
            future.get(1, TimeUnit.SECONDS);
            System.out.println("Reached!");
        }catch (Exception e) {
            System.out.println("Not reached in time");
        }finally{
            executorService.shutdown();
        }
    }
}
```

<b>Konsol Çıktısı</b>

```plaintext
Not reached in time
whatisloop = 2000000000

Process finished with exit code 0
```

```java
public class Runner_Send {
    public static long whatisloop = 0;
    public static void main(String[] args) {
        ExecutorService executorService = Executors.newSingleThreadExecutor();
        try{
            Future<?> future = executorService.submit(()->{
                for(long i=0;i<2_000_000_000L;i++){
                    whatisloop++;
                }
                System.out.println("whatisloop = " + whatisloop);
            });
            future.get(10, TimeUnit.SECONDS);
            System.out.println("Reached!");
        }catch (Exception e) {
            System.out.println("Not reached in time");
        }finally{
            executorService.shutdown();
        }
    }
}
```

<b>Konsol Çıktısı</b>

```plaintext
whatisloop = 2000000000
Reached!

Process finished with exit code 0
```

## Introducing Callable

```java
public static void main(String[] args) throws ExecutionException, InterruptedException {
    var service : ExecutorService = Executors.newSingleThreadExecutor();
    try {
        Future<String> result = service.submit(() -> "Merhaba Dünyalı, Ben Java gezegeninden geliyorum.");
        System.out.println(result.get());
    } finally {
        service.shutdown();
    }
}
```

```java
Type parameters: <V> - the result type of method call

@FunctionalInterface
public interface Callable<V> {
    /**
     * Computes a result, or throws an exception if unable to do so.
     * * Returns: computed result
     * Throws: Exception - if unable to compute a result
     */
    V call() throws Exception;
}
```

<p>Functional bir interface olan callable sınıfı runnable sınıfına benzer, birkaç küçük farklılığı vardır. Yukarıda yapısını görebiliriz. Callable interface'i tamamlandıktan sonra Runabble sınıfına göre daha fazla detay döndüğü için genellikle öncelikli tercih edilir.</p>

<p>Yazımı ve anlaşılması daha temiz olduğu için; kesmeler, thread(ip) ler kullanılarak yazılabilecek kodların yerine kullanılırlar.</p>

## Scheduling Tasks

```java
public class Runner_Scheduling {
    public static void main(String[] args) {
        ScheduledExecutorService service = Executors.newSingleThreadScheduledExecutor();
        Runnable task1 = () ->      System.out.println("Hello Zoo");
        Callable<String> task2 = () -> "Monkey";
        ScheduledFuture<?> r1 = service.schedule(task1, 8, TimeUnit.SECONDS);
        ScheduledFuture<?> r2 = service.schedule(task2, 4, TimeUnit.SECONDS);
        /**
         * DİKKAT!!!
         * Gerçek ortamda planlanan tasklar görev almaya bilir böyle bir durumda
         * iş parçacığı kuyrukta bekler.
         * Ayrıca, ExecutorService zamanından önce kapatılırsa, tüm görevler
         * iptal olur.
         */
    }
}
```

* Özellikle benim şuan üzerinde çalıştığım uygulamada gün sonunda yapılması gereken o kadar çok görev var ki, hepsini elle yapmak kendime işkence etmek gibi bir şey. Mesela, uygulamada ödül kazananlara bildirim atmak, geçersiz hesaplarla kendine puan verenleri ayıklamak, günlük istatistiklerin ortaklara mail atılması v.s.

* Kısaca zamanlanmış, planlanmış işiniz varsa bu tam size göre.

* <b>service.scheduleWithFixedDelay(task1, 0, 2, TimeUnit.MINUTES);</b> çok kullanışlı olabilir. Zira ne zamana tamamlanacağı belli olmayan fakat biri bittiğinde diğeri belli bir zaman diliminde başlaması gereken görevlerde işe yarayacaktır.

## Increasing Concurrency with Pools

```java
public class Runner_ThredSafety {
    private int The_number_of_participants = 0;
    
    private void incrementAndReport() {
        System.out.print((++The_number_of_participants)+" ");
    }
    
    public static void main(String[] args) {
        ExecutorService service = Executors.newFixedThreadPool(20);
        try {
            Runner_ThredSafety manager = new Runner_ThredSafety();
            for(int i = 0; i < 10; i++) {
                service.submit(() -> 
                    manager.incrementAndReport());
            }
        } finally {
            service.shutdown();
        }
    }
}
```

<p>Çok parçacıklı iş sisteminde, görevleri havuzda bulunan iş parçacığı yürütücüler ile eş zamanlı olarak işleten sistemdir. Daha öncesinde gördüğümüz tüm nesneleri geri döndüren metodlara sahiptir. Burada havuzdan kasıt bir iş parçacığı kümesinin olması ve bu kümenin aynı zamanda bir den fazla işi yürütebiliyor olmasıdır.</p>

<p>İşler burada ilginç bir hal almaya başlamaktadır. Çünkü farklı iş blokları aynı bellek alanını tükettikleri için beklenmedik durumlar yaşamamak olanaksızdır. Verilerin tutarlılığı kaybolabilir.</p>

<p>Yanda gördüğünüz şey aynı bellek alanına ulaşan yapının döndüğü cevaptır. Burada aynı rakamı iki defa görebiliriz.</p>
<p>Kodun eş zamanlı (concurrent) çalışması sırasında oluşan yarış durumundan (race condition) kaynaklı iki farklı çıktı örneği yer almaktadır:</p>

<img width="367" height="77" alt="image" src="https://github.com/user-attachments/assets/9d84905d-f8a3-454e-91e1-222013e37d5a" />

### Volatile 

<p>Verilerin güvenliğini sağlamak için, volatile anahtar kelimesini kullanırız. Çünkü geçersiz erişim nedeniyle beklenmeyen bir değer döner. Volatile özelliği, aynı anda sadece bir iş parçacığının bir değişkeni değiştirmesini ve birden çok iş parçacığı arasında okunan verilerin tutarlı olmasını sağlar.</p>


```java
public class Runner_ThredSafety {
    private volatile int The_number_of_participants = 0;
    
    private void incrementAndReport() {
        System.out.print((++The_number_of_participants)+" ");
    }
    
    public static void main(String[] args) {
        ExecutorService service = Executors.newFixedThreadPool(20);
        try {
            Runner_ThredSafety manager = new Runner_ThredSafety();
            for(int i = 0; i < 10; i++) {
                service.submit(() -> 
                    manager.incrementAndReport());
            }
        } finally {
            service.shutdown();
        }
    }
}
```

<p><b>volatile</b> kullanımı sonrası (değerlerin tekrarlanmadığı fakat sıranın değişken olabildiği) çıktı.</p>

<img width="348" height="51" alt="image" src="https://github.com/user-attachments/assets/cabc8fa8-c62d-423d-907b-304bad6b9ba1" />

## Atomic Class

```java
public class Runner_ThredSafety {
    AtomicInteger The_number_of_participants = new AtomicInteger(0);
    //The_number_of_participants.incrementAndGet(); ++value
    //The_number_of_participants.decrementAndGet(); --value
    //The_number_of_participants.get();
    //The_number_of_participants.set(0);
    //The_number_of_participants.getAndIncrement(); value++
    //The_number_of_participants.getAndDecrement(); value--
    
    private void incrementAndReport() {
        System.out.print((The_number_of_participants.incrementAndGet())+" ");
    }
    
    public static void main(String[] args) {
        ExecutorService service = Executors.newFixedThreadPool(20);
        try {
            Runner_ThredSafety manager = new Runner_ThredSafety();
            for(int i = 0; i < 10; i++) {
                service.submit(() -> 
                    manager.incrementAndReport());
            }
        } finally {
            service.shutdown();
        }
    }
}
```

<p>Atomik, başka bir iş parçacığından herhangi bir müdahale olmaksızın tek bir yürütme birimi olarak gerçekleştirilecek bir işlemin özelliğidir.</p>

## Synchronized Blocks

<p>Atom sınıfları tek bir değişkeni korumada harika olsa da, bir dizi komutu yürütmeniz veya bir yöntemi çağırmanız gerektiğinde özellikle yararlı değildirler. Örneğin, aynı anda iki atomik değişkeni güncellemek için bunları kullanamayız.</p>

<p>En yaygın teknik, erişimi senkronize etmektir. Kilit olarak da adlandırılır.</p>

<p>Senkron yapılar, aynı belleğe erişimi olan görevlerin aynı anda erişimini kesmek için işe yararlar. Eğer erişim sağlanan nesne kilitli değil ise ona erişim sağlar ve bloklar, diğer görevler kilitli nesneye erişim sağlamazlar. İlgili görev sonlanınca kilidi kaldırır ve diğer görevler sırayla işlemeye devam eder.</p>

```java
public class Runner_Synchronized {
    private int count = 0;
    private void increment() {
        synchronized (this) {
            System.out.print((++count)+" ");
        }
    }
    
    public static void main(String[] args) {
        ExecutorService service = Executors.newFixedThreadPool(20);
        try{
            var manager = new Runner_Synchronized();
            for (int i = 0; i < 10; i++) {
                service.submit(manager::increment);
            }
        }finally {
            service.shutdown();
        }
    }
}
```

## Using Concurrent Collections

<p>Concurrent API ile Collention ları rahatlıkla kullanabiliriz. Burada dikkat etmemiz gereken ilk şey, bellek tutarlılık hatalarını ortadan kaldırmaktır.</p>

<p>İki iş parçacığının aynı verinin ne olması gerektiğine dair tutarsızlık yaşadığında sorun oluşur. Burada asıl amacımız bir iş parçacığı yazma işlemi gerçekleştiriyorken diğerinin bu yazma işleminden haberdar olmasını sağlamaktır.</p>

<p>Concurrent API, bünyesinde barındırdığı eş zamanlı sınıflar ile bir den çok iş parçacığının aynı koleksiyona nesne ekleyip çıkardığı anda oluşan yaygın hatalardan kurtulmamızı sağlar.</p>

<p>Ayrıca, Herhangi bir durumda tüm iş parçacıkları koleksiyonun yapısının aynı tutarlı görünüme sahip olmasını sağlar.</p>

<p>Yazdığınız koda güveniyor olsanız da, çok iş parçacıklı işlemlerde istisna fırlatması kaçınılmaz olabilir, ayrıca daha kötüsü datalarınızı farkına varmadan bozabilirsiniz.</p>

<p>Concurrent Koleksiyonları kullanırken, tavsiye edilen tanımlama yöntemi, interface kullanarak tanımlama şeklindedir.</p>

<p>Tabiki çoklu işlemlerden bahsediyoruz, kolesiyonlar içinse senkronize bileşenler olmazsa olmazımızdır.</p>

* synchronizedCollection(Collection<T> c)
* synchronizedList(List<T> list) gibi.

```java
import java.util.List;
import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;
import java.util.concurrent.CopyOnWriteArrayList;

public class Runner_CuncurrentCollections {
    public static void main(String[] args) {
        Map<Integer, String> map = new ConcurrentHashMap<>();
        List<String> listem = new CopyOnWriteArrayList<>(List.of("Bugün", "Yarın"));
        
        map.put(1, "Bugün");
    }
}
```

## Lambda Thread Using

```java
package com.sample;

public class LambdaThreadUsing {
    public static void main(String[] args) {
        System.out.println("Program Started");

        /**
         * Using 1. Lambda Expression
         * */
        new Thread(()-> System.out.println("Hello I am a thread")).start();

        /**
         * Using 2
         * */

        new Thread(()->{
            System.out.println("2. working code");
            for (int i = 0; i < 5; i++) {
                System.out.println("sayac....."+i);
            }
        }).start();

         /**
         * Using 3
         * */
         Runnable runnable1 = ()-> System.out.println("3. working code");
         Runnable runnable2 = ()-> {
             System.out.println("4. working code");
             for (int i = 0; i < 14; i++) {
                 System.out.println("sayac....."+i++);
             }
         };

         new Thread(runnable1).start();
         new Thread(runnable2).start();
         System.out.println("Program Ended");
    }
}

```

## Thread Sleep

```java
package com.sample;

public class RunnerSleep {
    private static long counter=0;
    public static void main(String[] args) throws InterruptedException {
        new Thread(()->{
            for (int i = 0; i < 5; i++) {
                try {
                    Thread.sleep(1000L);
                } catch (InterruptedException e) {
                    throw new RuntimeException(e);
                }
                counter++;
            }
        }).start();
        Thread.sleep(3000L);
        while(counter<5){
            Thread.sleep(1000L);
            System.out.println("Loop is not yet finished");
            //counter++;
        }
    }
}

/**
 * Bu kodun CPU önbelleklerine takılmadan, her ortamda kesin ve kararlı çalışması isteniyorsa,
 * counter değişkeninin tanımı volatile yapılmalıdır:
 * */

```
### Thread Sample Project

https://github.com/erkan4534/ThreadSample