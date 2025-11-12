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
