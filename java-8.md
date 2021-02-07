
[Lamda-expression](#lamda-expression)

[Method-References](#Method-References)

### Lamda-expression
Functional interface’ler, lambda expression’ların kullanılabilmesi için tanımlanırlar.
Functional interface’ler tanımlanırken, @FunctionalInterface anotasyonu kullanması zorunlu değildir. Bu anotasyon sadece validasyon yapma amacıyla kullanılır. Eğer anotasyon eklenirse ve birden fazla abstract metot eklenmeye çalışılırsa, bu durumda compile error verecektir.

```java
package java8;

public class App {

	public static void main(String[] args) {

		System.out.println(process("Hello World!", new Proccessor() {
			@Override
			public String process(String str) {
				return str.toLowerCase();
			}
		}));
	}

	private static String process(String str, Proccessor proccessor) {
		return proccessor.process(str);
	}
}

@FunctionalInterface
interface Proccessor {
	String process(String str);
}
```
java8 de lambda expression çıkması ile birlikte Anonymous Classes lar yerine lamda expression kullanılmaya başlandı böylece tek satırda kod yazmaya başlandı.

```java
public class App {

	public static void main(String[] args) {

		System.out.println(process("Hello World!", (String str) -> {
			return str.toLowerCase();
		}));
	}

	private static String process(String str, Proccessor proccessor) {
		return proccessor.process(str);
	}
}

@FunctionalInterface
interface Proccessor {
	String process(String str);
}

```
Tek arguman olduğu için lamda expression daha da basitleştirilebilir

```java
public class App {

	public static void main(String[] args) {
		System.out.println(process("Hello World!", str -> str.toLowerCase()));
	}

	private static String process(String str, Proccessor proccessor) {
		return proccessor.process(str);
	}
}

@FunctionalInterface
interface Proccessor {
	String process(String str);
}
```

Function ile @FunctionalInterface aynı işlevi görmektedir Function içerisine lamda yazarak da lamda expression yazılabilir aşağıdaki örneklerini göreceksiniz. Ayrıca aşağıda aynı şekilde hem lamda hemde anonymous class ile yapılan örnekleri inceleyerek lamda farkını görebilirsiniz.

```java
package java8;

import java.util.function.Function;

public class App {

	public static void main(String[] args) {

		System.out.println(process("Hello World!", str -> str.toLowerCase()));
	}

	private static String process(String str, Function<String,String> proccessor) {
		return proccessor.apply(str);
	}
}

```

```java

package java8;

import java.util.function.Function;

@FunctionalInterface
interface Matematics {
	void operation(int a, int b);
}

public class LamdaExample {

    public static void main(String[] args) {

	Matematics multiply1 = (int a, int b) -> System.out.println("Multiply1: " + (a * b));
	multiply1.operation(10, 6);//60
				
	Matematics multiply2 = new Matematics() {
	     @Override
	     public void operation(int a, int b) {
		 System.out.println("Multiply2: " + (a * b));//60				
	     }
	};
	multiply2.operation(10, 6);	
	
		
        Function<Integer, Integer> functionExample = (x) -> (x*x); 
        System.out.println(functionExample.apply(10));//10
		
		
	Function<Integer, Function<Integer, Integer>> multiply3 = x -> (y -> x * y); 
        System.out.println(multiply3.apply(10).apply(6));//60
        

        Function<Integer, Integer> func1 = x -> x;

        Function<Integer, Integer> func2 = y -> y;
        Integer result = func1.andThen(func2).apply(10); //once birinci fonksiyon calisir son ikinci fonksiyon
         
        System.out.println(result);        
}  

```
Eğer birden fazla satır olacaksa süslü parantezler arasına alınır. Süslü parantezler arasında istediğimiz işlemleri yapabiliriz.

```java
        Matematics mutliLine = (a, b) -> {
        System.out.println("First line…");
        System.out.println("Result is: ");
        System.out.println(a + b);
        };
        
        mutliLine.operation(5,4);
	
```

***
### Method-References

Java 8 ile beraber method referans çıkmıştır aslında lamdan ile aynı göreve görmektedir, tek farkı daha kolay kısa olmasıdır.

Üç çeşit tipi vardır:

**1.** Reference to a static method.

**2.** Reference to an instance method.

**3.** Reference to a constructor.


**1.Reference to a static method.**
```java

package java8;

@FunctionalInterface
interface MyFunctionalInterface {
    boolean isEvenNumber(int i);
}
 
public class MethodReferenceDemo {
	
	  static boolean myImplementation(int i) {
	        return i%2 == 0;                 
	    }
 
    public static void main(String[] args) {
        //Lambda Example
        MyFunctionalInterface mi = i -> i%2 == 0;
        
        System.out.println(mi.isEvenNumber(15));//false
        System.out.println(mi.isEvenNumber(20));//true
        
        
        System.out.println("-------------------------------");
        
        MyFunctionalInterface mi2 = MethodReferenceDemo::myImplementation;
        
        System.out.println(mi2.isEvenNumber(15));//false
        System.out.println(mi2.isEvenNumber(20));//true
    }
}

```
**2. Reference to an instance method.**

```java
package java8;

@FunctionalInterface
interface MyFunctionalInterface {
 
    boolean isEvenNumber(int i);
}
 
public class MethodReferenceDemo {
    
    //instance method
    boolean myImplementation(int i) {
        
        return i%2 == 0;
    }
 
    public static void main(String[] args) {
        
        MethodReferenceDemo demo = new MethodReferenceDemo();
        MyFunctionalInterface mi = demo::myImplementation;
        
        System.out.println(mi.isEvenNumber(15));//false
        
        MyFunctionalInterface mi2 = new MethodReferenceDemo()::myImplementation;
        
        System.out.println(mi2.isEvenNumber(20));//true
    }
}

```
**3. Reference to a constructor.**

```java

package java8;

interface Messageable {
	Message getMessage(String msg);
}

class Message {
	Message(String msg) {
		System.out.print(msg);
	}
}

public class ConstructorReference {
	public static void main(String[] args) {
		Messageable hello = Message::new;
		hello.getMessage("Hello");
	}
}


```
**Lamda vs Method referances for String**

```java

1)   str -> str.toLowerCase()   ---     String::toLowerCase

2)   (str, i) -> str.substring(i)   ---   String::substring

3)   number -> String.valueOf(number)   ---   String::valueOf

4)   (originalString) -> new String(originalString)   ---   String::new

5)   (someOtherString) -> someString.concat(someOtherString)   ---   someString::concat

package java8;

public class App {

	public static void main(String[] args) {
		System.out.println(process("Hello World!", String::toUpperCase));
	}

	private static String process(String str, Proccessor proccessor) {
		return proccessor.process(str);
	}
}

@FunctionalInterface
interface Proccessor {
	String process(String str);
}

```
