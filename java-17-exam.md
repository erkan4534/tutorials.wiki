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

```java
public class Animal {
}
```

Bu, henüz boş ama “Animal” (Hayvan) adında bir sınıf tanımıdır.

### 🔹 Fields (Alanlar) ve Methods (Metotlar)

Bir sınıf iki temel öğe içerir:

**Fields (Alanlar):** Verileri tutan değişkenlerdir.

**Methods (Metotlar):** Bu veriler üzerinde işlem yapan fonksiyonlardır.

**Örnek:**

```java
public class Animal {
    String name; // field

    public String getName() { // method
        return name;
    }

    public void setName(String newName) { // method
        name = newName;
    }
}
```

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

# Writing a main() Method

Her Java programı main() metodu ile başlar.
Bu metot, programın giriş noktasıdır (entry point).
Yani JVM (Java Virtual Machine) yeni bir programı çalıştırırken önce main() metodunu arar.

### 🧩 main() Metodu Nasıl Oluşturulur?

En basit haliyle bir main() metodu şöyle görünür:

```java
public class Zoo {
    public static void main(String[] args) {
        System.out.println("Hello World");
    }
}
```

Bu kod ne yapar?

Ekrana:

Hello World


yazdırır.

Çalıştırma adımları:

Dosyayı Zoo.java olarak kaydet.

**Komut satırında şu komutları sırayla çalıştır:**

* javac Zoo.java   # Derleme (bytecode üretir)
* java Zoo         # Çalıştırma


Her şey doğruysa “Hello World” çıktısını görürsün.

Eğer hata alırsan:

Java 17’nin kurulu olduğundan emin ol,

PATH ayarının doğru olduğunu kontrol et,

Dosya adını ve büyük/küçük harfleri doğru yazdığından emin ol.

### 📜 Derleme Kuralları

Bir Java dosyası derlenirken bazı kurallara dikkat etmek gerekir:

Her dosya en fazla bir public sınıf içerebilir.

Public sınıfın adı, dosya adıyla aynı olmalıdır.
(Yani public class Zoo varsa dosya adı Zoo.java olmalı.)

Dosya uzantısı her zaman .java olmalıdır.

JVM, derleme sonucunda bytecode içeren bir .class dosyası oluşturur.
Örneğin Zoo.java derlenince Zoo.class çıkar.

### ⚙️ main() Metodunun Yapısı

public static void main(String[] args)

Bunu adım adım açıklayalım:

**public** → JVM’in bu metoda erişebilmesi için görünür olmalı.

**static** → JVM’in bir nesne oluşturmadan metodu çağırabilmesi için gerekir.
(Yani Zoo.main() şeklinde çağrılabilir.)

**void** → Metodun bir değer döndürmediğini belirtir.

String[] args → Program çalıştırılırken dışarıdan girilen parametreleri alır (örnek: komut satırı argümanları).

### 🔠 Parametre Biçimleri

main() metodundaki parametre kısmı üç şekilde yazılabilir:

* String[] args
* String args[]
* String... args


Hepsi geçerlidir.
Sonuncusu (String... args) varargs (değişken sayıda argüman) anlamına gelir.

### 🧩 Opsiyonel Modifiers (isteğe bağlı ekleyiciler)

Bazı anahtar kelimeler zorunludur (public, static gibi),
ama bazıları isteğe bağlıdır (optional).

Örneğin:

```java
public final static void main(final String[] args) {}
```

Burada final anahtar kelimesi hem metot hem de parametre için eklenmiş,
ama olmadan da kod sorunsuz çalışır.

### 🎯 Parametre Gönderme (Passing Parameters)

Komut satırından Java programına veri gönderebilirsin.
Örneğin:

```java
public class Zoo {
    public static void main(String[] args) {
        System.out.println(args[0]);
        System.out.println(args[1]);
    }
}
```

Ve şu komutla çalıştır:

java Zoo lion tiger


**Ekrana:**

lion
tiger


yazdırır.
Yani args[0] = "lion" ve args[1] = "tiger" olur.


### 🧠 args Dizisi (Komut satırı argümanları)

```java
public class Zoo {
    public static void main(String[] args) {
        System.out.println(args[0]);
        System.out.println(args[1]);
    }
}
```

args[0] ilk, args[1] ikinci argümandır (Java’da diziler 0’dan başlar).

**Çalıştırma:**

* javac Zoo.java
* java Zoo Bronx Zoo

**Çıktı:**

Bronx

Zoo


Argümanlar boşlukla ayrılır. Bir argümanın içinde boşluk istiyorsan tırnak kullan:

java Zoo "San Diego" Zoo


**Çıktı:**

San Diego
Zoo


Yetersiz argüman verirsen:

Exception in thread "main" **java.lang.ArrayIndexOutOfBoundsException:** Index 1 out of bounds for length 1


Yani önce args.length kontrol etmelisin:

```java
if (args.length < 2) {
    System.out.println("En az iki argüman gerekli");
    return;
}
```

**☕ Kısa hatırlatma**

JDK derleyiciyi içerir (javac).

JVM, derlenmiş .class dosyasını her işletim sisteminde çalıştırır.

### 🗂️ Single-File Source-Code (Tek dosyayla çalıştırma)

Her seferinde javac + java yazmak yerine şunu yapabilirsin:

```java
java Zoo.java Bronx Zoo
```

Burada .java uzantısını yazarsın ve ayrı derleme adımı yoktur (JVM arkada derleyip çalıştırır).

Küçük örnekler ve hızlı denemeler için idealdir.

**Not:** Klasik yöntemde java çağrısında uzantı yazılmaz (java Zoo), tek dosyalı çalıştırmada yazılır (java Zoo.java).


# Understanding Package Declarations and Imports

Java da java.lang paketler otomatik import edilir.Ekstradan import etmeye gerek yok. System.out.println java.lang.System paketinden gelir.

```java
import java.lang.System;
import java.lang.*;
```
Aşadağıdaki * wildcard ifadesi file klasörü altındaki class'ların tamamını import eder ama sub pakage'ları altındaki class'ları import etmez.

```java
import java.nio.file.*;
```

**Örnek:**

```java
public class InputImports {
    public void read(Files files) {
        Paths.get("name");
    }
}
```

Bu kodda iki sınıf kullanılıyor:

* Files
* Paths

Her ikisi de **java.nio.file** paketine ait.

**✅ Doğru Import Seçenekleri**
1. Wildcard (joker karakter) ile:

```java
import java.nio.file.*;
```

Bu ifade, java.nio.file paketindeki tüm sınıfları içe aktarır.
Yani hem Files hem Paths otomatik olarak erişilebilir hale gelir.

**✅ Bu, kısa ve temiz bir yöntemdir.**

2. Ayrı ayrı import etmek:

```java
import java.nio.file.Files;
import java.nio.file.Paths;
```

Bu da tamamen geçerlidir ve aynı sonucu verir.
Genelde bu yöntem, hangi sınıfların kullanıldığının açıkça belirtilmesi isteniyorsa tercih edilir.

**❌ Geçersiz Import Örnekleri**

**🔹 1. import java.nio.*;**

```java
import java.nio.*;
```

Hatalı, çünkü wildcard (*) sadece sınıf isimlerini kapsar,
alt paketleri (örneğin java.nio.file) kapsamaz.

Yani java.nio.* ifadesi, java.nio.file.Files sınıfını içe aktarmaz.

**🔹 2. import java.nio.*.*;**

```java
import java.nio.*.*;
```

Hatalı, çünkü Java’da yalnızca bir tane wildcard kullanılabilir
ve o da ifadenin sonunda olmalıdır.
Yani bu sözdizimi (syntax) tamamen yanlıştır.

**🔹 3. import java.nio.file.Paths.*;**

```java
import java.nio.file.Paths.*;
```

Hatalı, çünkü Paths bir sınıf, paket değil.
Wildcard (*) sadece paketlerin sonunda kullanılabilir.
Sınıfın içindeki metotlar veya alanlar import edilemez.


### 🧩 Naming Conflicts (İsim Çakışmaları)

Java’da farklı paketlerde aynı isimde sınıflar olabilir.

**Örneğin:**

```java
java.util.Date
java.sql.Date
```

Her ikisinin de ismi Date, ama paketleri farklıdır.

📌 Senaryodaki Kod:

```java
public class Conflicts {
    Date date;
}
```

Bu satır hangi Date sınıfını kullanacak?
Java’nın bunu bilmesi gerekir → işte bu yüzden import önemlidir.

**✅ Doğru Çözüm**

Aşağıdaki iki seçenekten biri kullanılabilir:

1️⃣ Bir wildcard ile tüm java.util paketini almak:

```java
import java.util.*;
```

Bu şekilde Date, java.util.Date olarak alınır.

2️⃣ Sınıfı açıkça import etmek:

```java
import java.util.Date;
```

Bu da aynı sonucu verir.

**❌ YANLIŞ OLAN SENARYOLAR**

❌ 1. İki paketi birlikte wildcard ile import etmek

```java
import java.util.*;
import java.sql.*;
```

Bu durumda Date sınıfı hem java.util hem java.sql içinde bulunduğu için Java kararsız kalır:

“Hangi Date sınıfını kullanmamı istiyorsun?”

Bu yüzden compile hatası oluşur.

⚙️ Wildcard + Explicit import çatışması

Aşağıdaki örneğe bakalım:

```java
import java.util.Date;
import java.sql.*;
```

Bu durumda Java şunu düşünür:

“Programcı özellikle java.util.Date sınıfını import etmiş.
O halde Date = java.util.Date”

Yani explicit (tam sınıf adı) → wildcard'tan önce gelir.
Bu örnek geçerlidir ve çalışır.

❌ Peki iki explicit import olursa?

```java
import java.util.Date;
import java.sql.Date;
```

Bu durumda iki farklı Date sınıfı aynı anda import edildiğinden Java yine hata verir:

Çakışma var. Hangi Date'i kullanmak istediğini söylemelisin.

**🛠️ Çözüm:** Fully Qualified Class Name Kullanmak

Aynı sınıf adını iki kere kullanman gerekiyorsa (örneğin her iki Date'i de):

Import'ları iptal et
ve sınıfı tam paket adıyla kullan:

```java
public class Conflicts {
    java.util.Date utilDate;
    java.sql.Date sqlDate;
}
```

Bu kullanım Java’da tamamen geçerlidir ve çakışmaları ortadan kaldırır.

### Creating a New Package (Yeni Bir Package Oluşturma)


Kitabın şu ana kadar gösterdiği örneklerde default package (varsayılan paket) kullanılıyordu.
Default package, paket adı yazılmayan özel bir pakettir:

```java
public class Test {}
```

Ama gerçek hayatta default package kullanmak kötü bir uygulamadır, çünkü:

Kodun yeniden kullanılmasını zorlaştırır

Paket isim çakışmalarını önleyemez

Düzen sağlanamaz

Bu yüzden her zaman paket oluşturmak gerekir.

**📁 Paket Dizini Nasıl Oluşturulur?**

Java’da paket adı dosya dizin yapısıyla birebir eşleşir.

**Örnek:**

Aşağıdaki kodun en üstünde:

package packagea;


yazıyorsa, dosyanın konumu şöyle olmalıdır:

C:\temp\packagea\ClassA.java

**🧩 Örnek:** İki Paket Oluşturmak

Sayfadaki örnek iki sınıf içeriyor:

👉 ClassA.java
package packagea;

public class ClassA {}

👉 ClassB.java
package packageb;
import packagea.ClassA;

public class ClassB {
    public static void main(String[] args) {
        ClassA a;
        System.out.println("Got it");
    }
}


Burada:

ClassA, packagea içinde

ClassB, packageb içinde

ClassB içinde ClassA kullanılacağı için şu import gerekir:

import packagea.ClassA;

**🏃 Program Çalıştırıldığında Java Dosyaları Nasıl Bulur?**

Java, çalıştırırken paket isimlerine göre dizinleri arar.

Eğer şöyle bir klasör yapısı varsa:

C:\temp
│
├── packagea
│     └── ClassA.java
└── packageb
      └── ClassB.java


Komut satırında C:\temp klasöründeyken:

**1️⃣ Derleme:**

javac packagea/ClassA.java packageb/ClassB.java


**2️⃣ Çalıştırma:**

java packageb.ClassB


Java, packageb.ClassB içinde ClassA kullanıldığını görünce
packagea klasörüne bakar → ClassA.class dosyasını bulur → çalıştırır.

**📌 Özet**

* Paket adı → dizin yapısını belirler.
* package satırı kodun en üstünde olmalıdır.
* Farklı paketlerdeki sınıfları kullanmak için import gerekir.
* Default package kullanma, sadece testlik kodlarda uygundur.


# Compiling

Varsayılan olarak, javac komutu derlenmiş sınıf dosyalarını kaynak kodla aynı dizine koyar. Ayrıca, sınıf dosyalarını farklı bir dizine yerleştirmek için bir seçenek de sağlar. -d seçeneği, bu hedef dizini belirtir.

Java seçenekleri büyük-küçük harfe duyarlıdır. Bu, -d yerine -D kullanamayacağınız anlamına gelir.
