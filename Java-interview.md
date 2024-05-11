[Data Type](#Data-Type)

[Autoboxing and unboxing nedir örnekler ile açıklayınız.](#Autoboxing-and-unboxing)

[Java da karakter ve saytı kaç byte ve kaç bit kullanır.](#Java-character)

[Heap ve stack arasındaki farklar.](#Heap-Stack)

[Java by pass referance mı yoksa by pass  value mu?](#By-pass-value)

[Classloader nedir](#Classloader)

[Wrap](#Wrap)

[String](#String)

[Hashcode ve equals arasındaki fark](#Hashcode-equals)

[Clone](#Clone)

[Marker interface](#Marker-interface)

[final ,finally ve finalize](#final-finall-finalize)

[Polymorphism](#Polymorphism)

[Coupling](#Coupling)

[Cohesion](#Cohesion)

[String-equal](#String-equal)

[Tree-Algorithm](#Tree-Algorithm) , [Builder-Pattern](#Builder-Pattern) , [Singleton-Pattern](#Singleton-Pattern) , [Strategy-Pattern](#Strategy-Pattern) , [Factory-Pattern](#Factory-Pattern) , [Abstract-Factory-Pattern](#Abstract-Factory-Pattern)

[Public,Private,Protected ve default keyword’ler arasındaki farklar nelerdir?](#public-private-protected-default)

[Marshal-Unmarshal](#Marshal-Unmarshal)

[Database Partition nedir?](#Database-Partition)

[Solid prensiplerini açıklaynız?](#Solid-Presin)


#### Data-Type
Primitive Data Types larının büyüklükleri nedir?

* A byte is an 8-bit signed integer.
* A short is a 16-bit signed integer.
* An int is a 32-bit signed integer.
* A long is a 64-bit signed integer.
* A float is a 32-bit signed integer.
* A double is a 64-bit signed integer.
* A short is a 16-bit signed integer.

**boolean**
* The boolean data type has only two possible values: true and false.
* byte<short<int<long

**byte**
* Byte data type is an 8-bit signed two's complement integer
* Minimum value is -128 (-2^7)
* Maximum value is 127 (inclusive)(2^7 -1)
* Default value is 0
* Byte data type is used to save space in large arrays, mainly in place of integers, since a byte is four times smaller than an integer.

**short**
* Short data type is a 16-bit signed two's complement integer
* Minimum value is -32,768 (-2^15)
* Maximum value is 32,767 (inclusive) (2^15 -1)
* Short data type can also be used to save memory as byte data type. A short is 2 times smaller than an integer
* Default value is 0.

**int**
* Int data type is a 32-bit signed two's complement integer.
* Minimum value is - 2,147,483,648 (-2^31)
* Maximum value is 2,147,483,647(inclusive) (2^31 -1)
* Integer is generally used as the default data type for integral values unless there is a concern about memory.
* The default value is 0

**long**
* Long data type is a 64-bit signed two's complement integer
* Minimum value is -9,223,372,036,854,775,808(-2^63)
* Maximum value is 9,223,372,036,854,775,807 (inclusive)(2^63 -1)
* This type is used when a wider range than int is needed
* Default value is 0L

**float**
*  Float data type is a single-precision 32-bit IEEE 754 floating point
*  Float is mainly used to save memory in large arrays of floating point numbers
*  Default value is 0.0f
*  Float data type is never used for precise values such as currency

**double**
* double data type is a double-precision 64-bit IEEE 754 floating point
* This data type is generally used as the default data type for decimal values, generally the default choice
* Double data type should never be used for precise values such as currency
* Default value is 0.0d

**boolean**
* boolean data type represents one bit of information
* There are only two possible values: true and false
* This data type is used for simple flags that track true/false conditions
* Default value is false

**char**
* char data type is a single 16-bit Unicode character
* Minimum value is '\u0000' (or 0)
* Maximum value is '\uffff' (or 65,535 inclusive)
* Char data type is used to store any character

***
###### Autoboxing-and-unboxing 
### <b>`Autoboxing and unboxing nedir örnekler ile açıklayınız`</b>

```java

//Küçük long veya int gibi primitive tipler büyük tiplere atanıyorsa Autoboxing dir.
Integer inum = 3; //Assigning int -> Integer: Autoboxing
Long lnum = 32L; //Assigning long -> Long: Autoboxing

//Büyük Long gibi nesne tipler int gibi primitive tipler atanırsa buna unboxing denir.
Integer inum = new Integer(5);
int num = inum;  //unboxing object to primitive conversion

```
***
###### Java-character
### <b>`Java da karakter ve saytı kaç byte ve kaç bit kullanır.`</b>
<p>ASCII 0-127 karakter aralığındadır.Unicode 0-2^21 aralığındadır.Unicode ASCII’nin superSet’i dir.Unicode’da bir karakter 8bit olamayabilir.Unicode da karakterler U+rt434 şeklide temsil edilir.
Unicode da her karakter için 2^32 lik yani 4 byt’lik yer ayrılmaktaydır bu her karakter için ayrıldığı için gereksiz bir alan kaybına sebebiyet olmaktaydı bu yüzden UTF-8 ortaya çıkmıştır,UTF-8 de bir karakter  1 byte’ı geçtiği zaman 2,4,6 byte’a kadar gidebiliyor.
UFT-16 da her karakter 2 byte’a karşılık geliyor ve tüm karakterleri karşılıyabiliyor bu yüzden UTF16 çok kullanılıyor.Java UTF-16 dır.UTF-16 da her karakter 2byte dır.UTF 8 den UTF 16 ya geçme sebebi UTF 16 nın daha anlaşılır olmasıdır.</p>

***
###### Heap-Stack
### <b>`Heap ve stack arasındaki farklar`</b>
<p>Memory iki kısma ayrılır biri heap biri stack dir.Heap de objeler tutulur ,stack de ise metodlar,thread lerin izleri tutulur.</p>

***
###### By-pass-value
### <b>`Java by pass referance mı yoksa by pass  value mu?`</b>

<p>
Java by pass value dur.Methodlara geçirilen parametreler stack’e push edilir ve burada kopyalanır. Method da bir referans geçirildiğinde sınıfın referansının kopyası methoda da yaratılır.Hem method içersindeki referance hemde method dışındaki referance aynı nesneyi işaret etmektedir.
</p>

```java
public class Test {

	public static void main(String[] args) {

		Balloon red = new Balloon("Red"); // memory reference 50
		Balloon blue = new Balloon("Blue"); // memory reference 100

		swap(red, blue);
		System.out.println("red color=" + red.getColor()); //Red
		System.out.println("blue color=" + blue.getColor()); //Blue

		foo(blue);
		System.out.println("blue color=" + blue.getColor());//Red

	}
	private static void foo(Balloon balloon) { // baloon=100
		balloon.setColor("Red"); // baloon=100
		balloon = new Balloon("Green"); // baloon=200
		balloon.setColor("Blue"); // baloon = 200
	}
	// Generic swap method
	public static void swap(Object o1, Object o2) {
		Object temp = o1;
		o1 = o2;
		o2 = temp;
	}
}

```
***
###### Classloader 
### <b>`Classloader nedir`</b>
ClassLoader Jvm contenti içersindeki classların bulmasına yarar. Sistem çalışırken java class’ını jvm’e yükler.Ayrı bunlar jvm’nin bir parçasıdır.Classloader’lar JVM’e paralel yükleme yapar.
Üç tane class loader vardır:
1-)System Class Loader = Kendi yazdığımız class’ları bulmak için kullanılar classLoader’dır.Kendi yazdığımız class’ları application class loader jvm’e atar.
2-)Extension Class Loader =Dışarıdan yeni kütüphaneler eklendiyse  eğer bu classlar extension  classloader’a yüklenir.
3-)Bootstrap Class Loader =Jdk class’lar bu classloader’a eklenir.Bootstrap diğer class loader’ların parent’ıdır.Boostrap ‘ın yüklendiği class’ları native olarak yükler ve developer bu class’ların içeriğini göremez.

***
### Wrap

Integer.valueof(‘45’);   --- > büyük integer’a döndürür.Önce inçerde küçük int’a pars yapıyor sonra büyük integer’a sarıyor ve geriye yeni bir nesne veriyor.
Ineger.parsInt(‘1’)  küçük integer’a dönüştürür yani primitiv’e döner.
Caracter.Digit(‘C’)=-1 döner.
Caracter.Digit(‘2’)=0 döner  yani sayi olduğunu belirtir.
Implicit casting = küçük tipi büyük tipe otomatik cast edilmesi.Derleyici bu işlemi otomatik yapar.

İnt value = 100;
long value2 = value;

Explicit casting = Büyük tipin küçük tipe cast edilmesi yalnız bu işlem otomatik değildir cast işlemini belirtmek gerekir.
long value = 100;
int  value2 = (int)value;

***
###### String
### <b>`String Literal`</b>
   Javada bir string değişkenine değer atılınca heap deki string pool dan bir string alınır ,bu değişkene tekrardan bir değer setlenirse  pool dan başka bir string alınmış olur bu işleme string literal denir.Eğer aynı string string literal de varsa yeni bir string heap de yaratılmaz
Eğer string new’lenirse heap de string pool’un dışında yeni bir alan açılır.



***
###### Hashcode-equals
### <b>`Hashcode ve equals arasındaki fark`</b>
Hashcode ve equals , obje class’nın birer metodu ve java da yazdığımız bütün sınıflar bu obje class’ından türer ve otomatik olarak bu metotları implemente eder.Equals’un anlamı obje referanslarını karşılaştırır = = ile aynı şeydir fakat wrapper class’lar da equals metodu ezilmiştir,karşılaitırılan iki objenin value’ları kontrol edilip ona göre value’lar eşitse true döner değilse false döner.İki obje equals metoduna göre eşitse hashcode’uda ayın interger’ı verir.
Aynı class’ın farklı objeleri için farklı hashcode döner.
Hashcode metodu native keyword’una sahipdir.Code’ları görünmez.

***
### Clone

Clone ile bir objenin içeriği kopyalanarak yeni bir instance yaratılır.Clone metodunu kullanabilmek için class’ı Cloneable interface’ine implemente edilmelidir eğer  implement edilmezse clone not supportted exception fırlatır.Bu kopyalama işlemine shallow copy denir.Clone metodu objenin içindedir. 

***
### Marker-interface

İçersinde hiç bir metod ve field olmayan interface’lere  denir.Örnek Serializable, Cloneable,Remote.Bunları implement eden sınıfların jvm’in anlaması için işaretler.
https://www.geeksforgeeks.org/marker-interface-java/

***
###### final-finall-finalize
### <b>`final ,finally ve finalize`</b>

Final, üç şekilde tanımlanır:
1-)Değişkene tanımlanır değişkenin değeri değiştirilemez.
2-)Süper class daki bir metoda tanımlanırsa eğer subclass da ezilemez.
3-)Eğer class final yapılırsa class’ın içersinde metodların hepsi final olur ama değişkenler final olmaz ve ayrıca final class extend edilemez.

Finally,try catch bloklarındaki  kodda hata alsada almasa çalışan metotdur.Try cath 

Finalize,JVM tarafından çağrılan gc(garbec collector)’lerin heap de olan referanssız objeleri silmeden önce çağırdığı metotdur. İstersek bu metot ezilebilir ve normal bir metot gibi çağırılabilir fakat gc gibi silme işlemi yapmaz.

***
### Polymorphism
<p>Türkçe anlamı çok biçimliliktir.Aynı interface veya abstract’dan türemiş sınıfların runtime da , o tipe bağlı olarak farklı davranış sergilemesi, o tipe bağlı olan metot çağrılıyor.Compile time da karar veremez.Yani compile time da interface veya abstract sınıfların metotları görünür fakat runtime da implementted class’ların metotları bağlanır.</p>

***
### Coupling 
Coupling iki sınıf arasındaki bağımlılık derecesini ifade eder.Bu bağılılık eğer yüksekse buna tight coupling olarak ifade edilir eğer düşükse buna low coupling denir.Ana amaç sistemde low coupling ‘e yaklaşmaktır.Bağlılıktan kastedilen bir sınıfın öğelerinin direkt olarak diğer sınıfta kullanılmasıdır.Low coupling’i sağlamak için iki yaklaşım vardır:
1-)Sınıf öğlerinin encapsule edilmesi yani direk olarak diğer sınıflar tarafından kullanılmasını engellemektir.
2-)Low coupling’e ulaşmak için depency injection yani bağımlılığı interface’e taşımaktır.Bir sınıf için de diğer sınıfa ulaşmak istendiğinde bir arayüz(interface) yardımıyla metotlarını kullanmak.Böylece ulaşılmak istenen sınıfta yapılan herhangi bir değişiklik diğer tarafları etkilemez.

***
### Cohesion
Cohesion da anahtar kelime single resposibility dir.Yan kısacası tek sınıf tek sorumuluktur bu yaklaşım maintanence’ı sağlar ve bu şekilde reuseablity artar bu işleme high cohesion denir.
Eğer bir bu işlemi tersi yapılırsa yani tek sorumluluk yerine birden çok sorumluluk verilirse buna low cohesion denir bu da maintanence’ı zorlar ve reuseablity’i düşürür.


***
### String-equal
```java
	
String d1 =new String("12");
	
String d2 =new String("12");

if(d1==d2) {
	System.out.println("Esit");
}else{
	System.out.println("Esit degil");
}

//Rresult=Esit degil

if(d1.equals(d2) ){
	System.out.println("Esit");
}else{
	System.out.println("Esit degil");
}

//Result= Esit

String d3="12";

String d4 ="12";

if(d3==d4) {
	System.out.println("Esit");
}else{
	System.out.println("Esit degil");
}

//Result=Esit

if(d3.equals(d4)) {
	System.out.println("Esit");
}else{
	System.out.println("Esit degil");
}
                 
//Result=Esit

```

***
### Tree-Algorithm

<p align="center">
  
<img width="362" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/9192d8eb-95b3-4e94-8b07-b317fa5b68f1">

</p>

```java
 public static class Node{  
        int data;  
        Node left;  
        Node right;  
  
        public Node(int data){  
            //Assign data to the new node, set left and right children to null  
            this.data = data;  
            this.left = null;  
            this.right = null;  
        }  
      }  
  
      //Represent the root of binary tree  
      public Node root;  
  
      public SmallestNode(){  
          root = null;  
      }  
  
      //smallestElement() will find out the smallest node in the binary tree  
      public int smallestElement(Node temp){  
          //Check whether tree is empty  
          if(root == null) {  
              System.out.println("Tree is empty");  
              return 0;  
          }  
          else {  
                int leftMin, rightMin;  
                //Min will store temp's data  
                int min = temp.data;  
  
                //It will find smallest element in left subtree  
                if(temp.left != null){  
                  leftMin = smallestElement(temp.left);  
                  //If min is greater than leftMin then store the value of leftMin into min  
                  min = Math.min(min, leftMin);  
                }  
  
                //It will find smallest element in right subtree  
                if(temp.right != null){  
                  rightMin = smallestElement(temp.right);  
                  //If min is greater than rightMin then store the value of rightMin into min  
                  min = Math.min(min, rightMin);  
                }  
                return min;  
          }  
      }  
  
      public static void main(String[] args) {  
  
        SmallestNode bt = new SmallestNode();  
        //Add nodes to the binary tree  
        bt.root = new Node(4);  
        bt.root.left = new Node(2);  
        bt.root.right = new Node(3);  
        bt.root.left.left = new Node(1);  
        bt.root.right.left = new Node(5);  
        bt.root.right.right = new Node(6);  
  
        //Display smallest node in the binary tree  
        System.out.println("Smallest element in the binary tree: " + bt.smallestElement(bt.root));  //result 1
      }  

```
***
### Builder-Pattern

```java


public final class BesinDegeri {

    private final int kalori;
    private final int kolesterol;
    private final int protein;
    private final int yag;
    private final int karbonhidrat;
    private final int demir;

    public static class Builder {

        // Zorunlu parametreler, yapıcı metota geçilmeleri lazım
        private final int kalori;
        private final int kolesterol;

        // Opsiyonel parametreler, varsayılan değerler atıyoruz
        private int protein = 0;
        private int yag = 0;
        private int karbonhidrat = 0;
        private int demir = 0;

        public Builder(int kalori, int kolesterol) {
            this.kalori = kalori;
            this.kolesterol = kolesterol;
        }

        public Builder protein(int deger) {
            protein = deger;
            return this;
        }

        public Builder yag(int deger) {
            yag = deger;
            return this;
        }

        public Builder karbonhidrat(int deger) {
            karbonhidrat = deger;
            return this;
        }

        public Builder demir(int deger) {
            demir = deger;
            return this;
        }

        public BesinDegeri build() {
            return new BesinDegeri(this);
        }
    }

    private BesinDegeri(Builder builder) {
        kalori = builder.kalori;
        kolesterol = builder.kolesterol;
        protein = builder.protein;
        yag = builder.yag;
        karbonhidrat = builder.karbonhidrat;
        demir = builder.demir;
    }


    @Override
    public String toString() {
        return "BesinDegeri{" +
                "kalori=" + kalori +
                ", kolesterol=" + kolesterol +
                ", protein=" + protein +
                ", yag=" + yag +
                ", karbonhidrat=" + karbonhidrat +
                ", demir=" + demir +
                '}';
    }

    public static void main(String[] args) {

        BesinDegeri besin = new BesinDegeri.Builder(120,8).
                 yag(12)
                .karbonhidrat(26)
                .demir(3)
                .build();

        System.out.println(besin);  //BesinDegeri{kalori=120, kolesterol=8, protein=0, yag=12, karbonhidrat=26, demir=3}
    }
}
 

```
***
### Singleton-Pattern

```java

public class SingletonObject implements Cloneable,Serializable {

	private static final long serialVersionUID = 2691390638526390297L;
	
	private static SingletonObject instance = null;

	private SingletonObject() {
		
		// protect against instantiation via reflection
        if(instance != null) {
            throw new IllegalStateException("Singleton already initialized");
        }

	}

	public synchronized static SingletonObject getInstance() {

		if (instance == null) {
			instance = new SingletonObject();
		}

		return instance;
	}
	
	@Override
	protected Object clone() throws CloneNotSupportedException {

		throw new RuntimeException("hata");
	}

}

```
<p>
Bir sınıftan birtane nesne oluşturmak için singleton pattern’nı kullanırız.
Singleton oluşturma adımları:

*  Constructor’ı private yapılır.

*  Singleton sınıfı tipinde bir değişken oluşturulur ve static yapılır.

*  Daha sonra getInstance isminde bir sınıf yaratılır ardından method içersinde kontrol yapılır eğer nesne new’lenmişse static atandaki nesne döndürülür eğer newlenmemişse yaratılır böylece tek nesne yaratılımış olur.Bu işleme lazy initialized denir.

*  Clone layarak nesnenin yaratılması engellemek için clone sınıfı ezilir metod içersinde exception throw edilir böyle yeni bir nesne yaratılmamış olur.

*  Reflection ile nesne yaratılmasını engellemek için constructor içersinde instance null değilse exception fırlatılır. Böylece reflection ile nesne yaratılması engellenmiş olur.

</p>

***
### Strategy-Pattern

<p align="center">
  <img src="https://user-images.githubusercontent.com/8522891/192159021-bc460fa4-2819-43ac-8ee3-c31a1d36f32f.png" width=50% height=50%>
</p>

```java

interface Strategy {
	public int doOperation(int num1, int num2);
}

/***/
class OperationAdd implements Strategy {
	@Override
	public int doOperation(int num1, int num2) {
		return num1 + num2;
	}
}

class OperationSubstract implements Strategy {
	@Override
	public int doOperation(int num1, int num2) {
		return num1 - num2;
	}
}

/***/
class OperationMultiply implements Strategy {
	@Override
	public int doOperation(int num1, int num2) {
		return num1 * num2;
	}
}

/***/
class Context {
	private Strategy strategy;

	public Context(Strategy strategy) {
		this.strategy = strategy;
	}

	public int executeStrategy(int num1, int num2) {
		return strategy.doOperation(num1, num2);
	}
}

/***/
public class StrategyPatternDemo {
	public static void main(String[] args) {
		Context context = new Context(new OperationAdd());
		System.out.println("10 + 5 = " + context.executeStrategy(10, 5));

		context = new Context(new OperationSubstract());
		System.out.println("10 - 5 = " + context.executeStrategy(10, 5));

		context = new Context(new OperationMultiply());
		System.out.println("10 * 5 = " + context.executeStrategy(10, 5));
	}
}

/*
10 + 5 = 15
10 - 5 = 5
10 * 5 = 50
*/

```
***
### Factory-Pattern

Factory pattern da tek bir factory yaratılır sonrasında if else veya swich case ile hangi nesne yaratılacağına karar verilir. Client tarafında hangi nesnenin yaratılacağı belirtilerek nesnenin nasıl yaratılacağı ile ilgilenmeden soyutlama yapılarak somut factory sınıfı üzerinden nesne yaratılmış olur.

```java

interface Document {
	 public String getDocumentType();
}

class Pdf implements Document{
	
	@Override
	public String getDocumentType() {
		return "Pdf";
	}
}

class Word implements Document{

	@Override
	public String getDocumentType() {
		return "Word";
	}	
}


class DocumentFactory {
	 
    public static Document createDocument(String type){
 
        if("PDF".equals(type)){
            return new Pdf();
        } else if("WORD".equals(type)){
            return new Word();
        } else {
            throw new RuntimeException("Doküman tipi belli değil!");
        }
    }
}


public class FactoryTest {

	public static void main(String[] args) {
        Document document = DocumentFactory.createDocument("PDF");
        System.out.println(document.getDocumentType());
 
        document = DocumentFactory.createDocument("WORD");
        System.out.println(document.getDocumentType());
    }
	
}

```
***
### Abstract-Factory-Pattern

Abstract factory ile yaratılacak her bir nesne içinde ayrı birer factory sınıfı tanımlanır ve her bir factory sınıfı abstract factor sınıfını implemente eder.Daha sonra ana factory sınıfı yaratılır ve içersinde abstract factory tipinde nesne dönen nesnelerin yaratılacağı bir metot tanımlanır.

```java

interface Document {
	 public String getDocumentType();
}

class Pdf implements Document{
	
	@Override
	public String getDocumentType() {
		return "Pdf";
	}
}

class Word implements Document{

	@Override
	public String getDocumentType() {
		return "Word";
	}	
}



interface DocumentAbstractFactory {
	public Document createDocument();
}


class PdfFactory implements DocumentAbstractFactory {

   @Override
   public Document createDocument() {
       return new Pdf();
   }
}

class WordFactory implements DocumentAbstractFactory {

   @Override
   public Document createDocument() {
       return new Word();
   }
}

class DocumentFactory {

   public static Document createDocument(DocumentAbstractFactory documentAbstractFactory){
       return documentAbstractFactory.createDocument();
   }
}


public class AbstractFactoryTest {
	
	public static void main(String[] args) {
		
        Document document = DocumentFactory.createDocument(new PdfFactory());
        System.out.println(document.getDocumentType());
 
        document = DocumentFactory.createDocument(new WordFactory());
        System.out.println(document.getDocumentType());
		
	}
 
}   


```
***
### public-private-protected-default
<b>
Public,Private,Protected ve default keyword’ler arasındaki farklar nelerdir?
</b>

<p>Java da Public her yerden herkes erişebilir anlamındadır. Private sadece o sınıf içersin de erişilebilir. Protected aynı package içersin de bu tarz keyword içeren method,değişken vb. yapılara erişebilirsiniz, protected yapılar içeren class’ı extend eden class lar protected yapılara erişebilir bu işlem farklı package içersin de yapılırsa da erişilebilir.Default ise aynı package içersin de erişilebilir.</p> 



***
### Marshal-Unmarshal 
<p>Marshal object'i xml çevirir,unmarshal xml'i object'i çevirir</p>

***
### Solid-Presin
<b>Solid prensiplerini açıklaynız</b>

5 SOLID prensibi:

*  Single-responsibility principle
   Bu prensibe göre bir sınıfın yalnızca tek bir sorumluluğu olmalıdır.
*  Open-closed principle
   Yeni bir özellik eklendiğinde mevcut yapıda bir değişiklik olmamalıdır
*  Liskov substitution principle
   Her yeni eklenen alt sınıf üst sınıfı korumalıdır yani üst sırınfta bir değişiklik olmamalıdır.
*  Interface segregation principle
   Her interface'e tek bir sorumluluk verilmelidir
*  Dependency inversion principle

***
### Database-Partition
<b>Database Partition nedir?</b>

Partition, kabaca tabloların ve indexlerin parçalara bölünmesi işlemidir. Örneğin 1 TB boyuta sahip bir tablonuz var. Ve bu tabloda datetime tipinde bir kolonunuz var. Tablonuzu bu datetime kolonuna göre günlük, aylık ya da yıllık olarak bölümlere ayırabilirsiniz. Daha önce gördüğüm bir örnekte bir uygulamacı tablonun çok büyümemesi için her ay için farklı bir tablo oluşturmuştu. Bu şekilde veritabanında aynı iş için yüzlerce tablo oluşuyor. SQL Server partition yöntemi ile bu özelliği sağlayabiliyor. Fark olarak, sorgularınız için yüzlerce tablo yerine tek tablo kullanmış oluyorsunuz. SQL Server arka planda bu tablodaki değerleri bölümlere ayırıyor.
Tabloyu ay ay partition yaptığımızı düşünelim. Üçüncü aydaki bir veriye ulaşmaya çalıştığımızda sadece üçüncü aydaki partition’a erişeceğimiz için veriye daha hızlı erişebileceğiz.

### Collection
<img width="881" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/969bab2b-de08-450d-a8cf-4b1cc77cf1c4">

#### ArrayList
<p>ArrayList arka tarafta objelerin referanslarını tutar bu yüzden primitive değer tutmaz primitive değerlerin wrap halleri veya kendi bellirttiğimiz objerin referanslarını tutar.Bir arraylist yaratılınca arka tarafta size'ı 10 olan yani initial capacity'si 10 olan object array (Object[]) yarattılır.Daha sonra bu kapasite aşılırsa yeni bir array daha yaratılır ve bir önceki array deki değerler yeni array'e aktarılır bu şekilde size'ı iki katına çıkarılmış olur.ArrayList normal array'e göre daha yavaştır ayrıca elementleri adresleri sıralı olarak tutulmaktadır.Array'in çalışma şekli bu şekildedir.</p>

#### LinkList
<p>LinkList, arrayList gibi arka tarafta bir object array tutmaz.Node yapısı vardır her node element'in referans adresini ,bir önceki ve bir sonraki elementin adresini tutar.Böylece bir önceki bir sonraki elementenlerin değeri öğrenilebilir.</p>

<img width="491" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/0b504a63-afcc-43e5-b202-1043b24d48ab">

```java
 LinkedList<String> linkedList = new LinkedList<String>();
 //<prev element next>----->  <------[prev element next]
```
<p>LinkList, arraylist gibi elemanları sıralı tutmadığından dolayı eğer bir elemana erişmek istiyorsak elimizde head var onun üzerinden sıralı olarak bir sonraki node'a geçerek istenilen elemente ulaşana kadar next next diyerek erişim sağlanır.</p>

```java
 public static void main(String[] args) {
  LinkedList <String> l_list = new LinkedList <String> ();
  // use add() method to add values in the linked list
  l_list.add("Red");
  l_list.add("Green");
  l_list.add("Black");
  l_list.add("Pink");
  l_list.add("orange");

  // print the list
  System.out.println("The Original linked list: " + l_list);

  // Remove the element in third position from the said linked list
  l_list.remove(2);
  System.out.println("The New linked list: " + l_list);
 }
```
<img width="334" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/0fe2ff63-9fb7-4522-9632-170dddf6ba2c">

#### Vector

<p>Vector thread safe'dir.add,remove gibi operasyon metotları synchronized'dır.Multi thread uygulamalarında istekleri sıraya koyar.ArrayList'e göre metotları synchronized olduğundan dolayı daha yavaştır.<p>

```java
 List<String> days = new Vector<>();
 days.add("mondays");
 days.add(null);
```
#### synchronizedList

<p>ArrayList ve LinkedList thread safe değildir.Bu collectionları thread safe yapabilmek için <b>Collections</b> içerisindeki <b>synchronizedList</b> metodu kullabılır.</p>

```java
 public static void main(String[] args) {
  // Normal LinkedList and ArrayList are not thread safe.
  ArrayList<String> waiters = new ArrayList<>();

  List<String> actors=Collections.synchronizedList(new ArrayList<>());
  // The  same principle applies to LinkedList.
  List<String> singers=Collections.synchronizedList(new LinkedList<>());

 actors.add("Tom Welling");
 actors.add("Male Gibson");
 actors.add("Brad Pitt");
}
```

