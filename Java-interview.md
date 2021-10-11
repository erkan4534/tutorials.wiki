[Data Type](#Data-Type)

[Autoboxing and unboxing nedir örnekler ile açıklayınız.](#Autoboxing-and-unboxing)

[Java da karakter ve saytı kaç byte ve kaç bit kullanır.](#Java-character)

[Heap ve stack arasındaki farklar.](#Heap-Stack)

[Java by pass referance mı yoksa by pass  value mu?](#By-pass-value)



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

###### Java-character
### <b>`Java da karakter ve saytı kaç byte ve kaç bit kullanır.`</b>
<p>ASCII 0-127 karakter aralığındadır.Unicode 0-2^21 aralığındadır.Unicode ASCII’nin superSet’i dir.Unicode’da bir karakter 8bit olamayabilir.Unicode da karakterler U+rt434 şeklide temsil edilir.
Unicode da her karakter için 2^32 lik yani 4 byt’lik yer ayrılmaktaydır bu her karakter için ayrıldığı için gereksiz bir alan kaybına sebebiyet olmaktaydı bu yüzden UTF-8 ortaya çıkmıştır,UTF-8 de bir karakter  1 byte’ı geçtiği zaman 2,4,6 byte’a kadar gidebiliyor.
UFT-16 da her karakter 2 byte’a karşılık geliyor ve tüm karakterleri karşılıyabiliyor bu yüzden UTF16 çok kullanılıyor.Java UTF-16 dır.UTF-16 da her karakter 2byte dır.UTF 8 den UTF 16 ya geçme sebebi UTF 16 nın daha anlaşılır olmasıdır.</p>

###### Heap-Stack
### <b>`Heap ve stack arasındaki farklar`</b>
<p>Memory iki kısma ayrılır biri heap biri stack dir.Heap de objeler tutulur ,stack de ise metodlar,thread lerin izleri tutulur.</p>



<input type="hidden">###### By-pass-value</input>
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


