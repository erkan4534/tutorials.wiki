# ☕ Java Ortamının Temel Bileşenleri

Java geliştirme ortamı, bir dizi teknoloji ve araçtan oluşur. Bunların temelinde JDK (Java Development Kit), JVM (Java Virtual Machine) ve bytecode kavramları vardır.

### 🧩 1. JDK (Java Development Kit)

JDK, Java programları geliştirmek ve çalıştırmak için gereken en temel yazılım paketidir.
İçerisinde şu komutlar bulunur:

javac → .java uzantılı kaynak dosyalarını bytecode içeren .class dosyalarına çevirir.

java → Derlenmiş .class dosyasını çalıştırır.

jar → Birden fazla dosyayı bir araya getirip .jar (Java Archive) dosyası haline getirir.

javadoc → Kodun içindeki yorumlardan otomatik olarak dokümantasyon üretir.

### ⚙️ 2. Java Programının Çalışma Süreci

1. Önce .java dosyası oluşturulur (kaynak kod).

2. javac komutu çalıştırıldığında, bu kaynak kod bytecode adı verilen özel bir biçime dönüştürülür ve .class dosyası oluşur.

3. Ardından java komutu çalıştırıldığında, JVM (Java Virtual Machine) devreye girer.

4. JVM, bu bytecode’u o anki işletim sistemi ve donanıma uygun şekilde yorumlayarak çalıştırır.

### 💡 3. JVM Nedir?

JVM (Java Virtual Machine), Java’nın “her yerde çalışabilme” özelliğini sağlayan en önemli bileşendir.
Bunu şöyle düşünebilirsin:

JVM, bilgisayarında çalışan sihirli bir kutudur.
Bu kutu, .class dosyasındaki bytecode’un nasıl çalıştırılacağını bilir.

Bu sayede Java’nın meşhur sloganı ortaya çıkar:

“Bir kere yaz, her yerde çalıştır.” (Write once, run anywhere)

İstersen bu süreci görselleştiren küçük bir şema veya diagram da hazırlayabilirim:
**.java → javac → .class → java → JVM → **işletim sistemi şeklinde.


### ☕ Java’da JRE Ne Oldu?
🔹 JRE (Java Runtime Environment) nedir?

Java 8 ve öncesinde, iki farklı indirme seçeneği vardı:

* JDK (Java Development Kit) → Java programlarını geliştirmek ve çalıştırmak için.

* JRE (Java Runtime Environment) → Sadece çalıştırmak için.

Yani JRE, JDK’nın bir alt kümesiydi:

Java programlarını derleyemezdi, sadece çalıştırabilirdi.

JDK içindeki derleyici (javac) ve bazı geliştirme araçlarını içermezdi.

### 🔹 Günümüzde JRE neden yok?

Java 9’dan itibaren JRE ayrı bir paket olarak kaldırıldı.
Artık sadece JDK dağıtımı var, çünkü JDK:

Hem geliştirme araçlarını,

Hem de çalışma zamanı (runtime) bileşenlerini içeriyor.

Yani günümüzde bir Java programını çalıştırmak için ayrıca JRE indirmenize gerek yok.
JDK zaten her şeyi içinde barındırıyor.

Ayrıca geliştiriciler isterlerse, kendi programlarına çalışması için gereken minimal Java bileşenlerini ekleyerek kendi küçük çalışma ortamlarını (custom runtime) oluşturabiliyorlar.
Bu, modüler sistem (Java 9’un module system) özelliğiyle mümkün hale geldi.

### 🧩 Java API’leri (Application Programming Interface)

Java, sıfırdan her şeyi yazmanı gerektirmesin diye hazır sınıflar ve metotlar içeren dev bir kütüphane (API seti) ile birlikte gelir.

**Örnekler:**

StringBuilder sınıfı → Büyük metinleri birleştirmek veya dinamik olarak oluşturmak için kullanılır.

Collections.sort() metodu → Bir listeyi kolayca sıralamak için kullanılır.

Bu sayede geliştiriciler, temel algoritmaları veya yapıları yeniden yazmak zorunda kalmadan hızlıca kod yazabilirler.


### Java Sürümünü Kontrol Etme

Kod yazmaya başlamadan önce, bilgisayarında doğru Java sürümünün kurulu olduğundan emin olmalısın.
Aşağıdaki komutlarla sürümü kontrol edebilirsin:

* javac -version
* java -version

Her iki komut da 17 sürüm numarasını göstermelidir (örneğin 17.0.x).

# 🧩 Sınıf Yapısını Anlamak (Understanding the Class Structure)

Java programlarında sınıflar (class), kodun temel yapı taşlarıdır.
Bir sınıf tanımladığında, o sınıfın sahip olacağı özellikleri (fields) ve davranışları (methods) tanımlarsın.

**Örneğin:**

public class Animal {
}


Bu, henüz boş ama “Animal” (Hayvan) adında bir sınıf tanımıdır.

### 🔹 Fields (Alanlar) ve Methods (Metotlar)

Bir sınıf iki temel öğe içerir:

**Fields (Alanlar):** Verileri tutan değişkenlerdir.

**Methods (Metotlar):** Bu veriler üzerinde işlem yapan fonksiyonlardır.

**Örnek:**

public class Animal {
    String name; // field

    public String getName() { // method
        return name;
    }

    public void setName(String newName) { // method
        name = newName;
    }
}

**Açıklama:**

String name → Bir field (özellik).

getName() → Bir method; name değerini döndürür.

setName() → Parametre alır (newName) ve bu değeri name değişkenine atar.

Metotların içinde parametreler olabilir. Örneğin:

public int numberVisitors(int month) {
    return 10;
}


Burada metot adı numberVisitors, parametresi month (int türünde) ve dönüş tipi int’tir.
➡️ Bu metot imzası (method signature): numberVisitors(int)

### 💬 Yorum Satırları (Comments)

🔹 1. Tek satırlık yorum (Single-line comment)

İki eğik çizgi (//) ile başlar.
Aynı satırda bundan sonra yazılan her şey derleyici tarafından yok sayılır.

```java
// Bu bir tek satırlık yorumdur
```

🔹 2. Çok satırlı yorum (Multiline comment)

/* ile başlar ve */ ile biter.
Bu iki sembol arasındaki her şey yorum olarak kabul edilir.

```java
/* 
   Bu birden fazla satırı kapsayan yorumdur.
   Derleyici bunları görmezden gelir.
*/
```

Genellikle her satır başına bir * konulur (okunabilirliği artırmak için), ama zorunlu değildir.

🔹 3. Javadoc yorumları

/** ile başlar ve */ ile biter.
Java’nın dokümantasyon aracı olan javadoc tarafından okunabilir özel bir biçimdir.

```java
/**
 * Bu bir Javadoc yorumudur.
 * @author Jeanne and Scott
 */
```

Bu tür yorumlar genelde sınıf, metot veya değişkenleri açıklamak için kullanılır.
Sınavlarda genelde görünmez, ama profesyonel Java kodlarında sıklıkla yer alır.

🧠 Pratik – Yorum Türlerini Ayırt Etme

Sayfada bazı örnekler verilmiş:

```java
/*
 * // anteater
 */
```

→ Bu bir çok satırlı yorum (multiline) örneğidir.

```java
// bear
// cat
```

→ Bunlar tek satırlık yorumlardır (single-line).

```java
/* dog */
```

→ Bu da tek satırda yazılmış çok satırlı yorum.

```java
/* elephant */
/*
 * /* ferret */
 */
```

→ “elephant” kısmı normal bir çok satırlı yorumdur,
ama “ferret” kısmında iç içe yorum olduğu için sözdizim hatası (syntax error) oluşur.
Java’da yorumlar iç içe olamaz.

### Sınıflar ve Kaynak Dosyaları (Classes and Source Files)

Java’da her sınıf (class) genellikle kendi .java dosyasında tanımlanır.
Bu tür sınıflara top-level class (üst seviye sınıf) denir.

**Örnek:**

```java
class Animal {
    String name;
}
```

Bu şekilde tanımlanan bir sınıfın public olmasına gerek yoktur.
Ama eğer sınıf public olarak tanımlanmışsa, dosya adıyla birebir aynı olmalıdır.

**Örnek:**

```java
public class Animal {
    private String name;
}

class Animal2 { }
```

Burada:

Animal sınıfı public olduğu için dosya adı Animal.java olmalıdır.

Animal2 public olmadığı için aynı dosyada bulunabilir.

<b>Kural:</b>

Bir .java dosyasında en fazla bir tane public sınıf bulunabilir.
