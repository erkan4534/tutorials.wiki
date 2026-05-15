### Giriş

<p><b>Concurrency (Eşzamanlılık):</b> Bir uygulamanın birden fazla işi aynı zaman dilimi içerisinde yönetebilme yeteneğidir. Bu, işlerin illa aynı anda (saniyenin aynı anında) çalışması demek değildir; işler arasında geçiş yapılarak (sırayla) da çalışabilirler.</p>

<p><b>Thread (İş Parçacığı):</b> Concurrency'i gerçekleştirmek için kullanılan temel birimdir. İşletim sisteminde bir işlem (process) içindeki en küçük yürütme birimidir.</p>

<p>Thread bir araç, Concurrency ise bu araçları kullanarak elde edilen bir yetenektir. Birden fazla thread kullanmak (multithreading), eşzamanlı (concurrent) çalışma sağlamanın bir yoludur.</p>

### Concurrency vs Parallelism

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



