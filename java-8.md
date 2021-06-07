
[Lamda-expression](#lamda-expression)

[Method-References](#Method-References)

[Stream for List,filter,findAny,findFirst,map](#Stream)

[Optinal](#Optinal)

[HashMap](#HashMap)

[Iterator](#Iterator)

[equals-and-hashcode](#equals-and-hashcode)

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
**example**

```java

package refactoring;

import java.util.Arrays;
import java.util.List;
import java.util.function.BinaryOperator;

public class Duplication {
	public static void main(String[] args) {
		List<Integer> numbers = Arrays.asList(1, 2, 3, 4, 5);
		Integer product = Math.sum(numbers);
		System.out.println(product);
	}
}

class Math {

	public static Integer reduce(List<Integer> numbers, Integer unit, BinaryOperator<Integer> operator) {
		Integer result = unit;
		for (Integer n : numbers) {
			result = operator.apply(result, n);
		}
		return result;
	}

	public static Integer sum(List<Integer> numbers) {
		return reduce(numbers, 0, (x, y) -> x + y);
	}

	public static Integer multiply(List<Integer> numbers) {
		return reduce(numbers, 1, (x, y) -> x * y);
	}
}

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

***

### Stream

Yığınsal verileri kolay işlemek açısından Stream API yeniliği getirilmiştir. Aşağıda bazı stream api methodlarının kullanım şekil ve örnekleri verilmiştir.

**map() :** Array'in tipini değiştirir.

**filter() :** Data yı filtrelemek için kullanılır. findAny ve findFirst metotları filter ile kullanılır.

**findAny() :** Herhangi bir datayı çeken bir methoddur. FindAny ile birlikte orElse() kullanılması gerekir, orElse ilede bir data bulunmazsa geriye null veya başka bir obje dönülebilir.

**findFirst() :** findAny ile kullanımı aynı tek fark istenen kritere uygun ilk datayı çeker.

```java

import java.math.BigDecimal;
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

class Employee {

	private String name;
	private int age;
	private BigDecimal salary;

	public Employee(String name, int age, BigDecimal salary) {
		this.name = name;
		this.age = age;
		this.salary = salary;
	}

	public String getName() {
		return name;
	}

	public int getAge() {
		return age;
	}

	public BigDecimal getSalary() {
		return salary;
	}

	@Override
	public String toString() {
		return "Employee [name=" + name + ", age=" + age + ", salary=" + salary + "]";
	}

}


public class App {

	public static void main(String[] args) {

		List<Employee> employeeList = Arrays.asList(new Employee("ali", 30, new BigDecimal(10000)),
				new Employee("kemal", 60, new BigDecimal(100000)), new Employee("kemal", 27, new BigDecimal(20000)),
				new Employee("mahmut", 33, new BigDecimal(30000)), new Employee("kemal", 40, new BigDecimal(50000)));

		List<String> nameList1 = employeeList.stream().map(x -> x.getName()).collect(Collectors.toList());
		System.out.println(nameList1); // [ali, kemal, mahmut]

		List<String> nameList2 = employeeList.stream().map(x -> x.getName()).map(String::toUpperCase)
				.collect(Collectors.toList());
		System.out.println(nameList2); // [ALİ, KEMAL, MAHMUT]

		List<String> nameList3 = employeeList.stream().filter(x -> x.getName() != "ali").map(x -> x.getName())
				.collect(Collectors.toList());
		System.out.println(nameList3);// [kemal, mahmut]

		Employee employee1 = employeeList.stream().filter(x -> x.getName().equals("kemal")).findAny().orElse(null);
		System.out.println(employee1);// Employee [name=kemal, age=27, salary=20000]

		Employee employee2 = employeeList.stream().filter(x -> x.getName().equals("kemal")).findFirst().orElse(null);
		System.out.println(employee2);// Employee [name=kemal, age=27, salary=20000]

		List<Employee> employeeList1 = employeeList.stream()
				.filter(x -> x.getName().equals("kemal") && x.getSalary().equals(new BigDecimal(50000)))
				.collect(Collectors.toList());
		System.out.println(employeeList1);// [Employee [name=kemal, age=40, salary=50000]]

		List<Employee> employeeList2 = employeeList.stream().filter(x -> {

			if (x.getName().equals("kemal") && x.getSalary().equals(new BigDecimal(50000))) {
				return true;
			} else {
				return false;
			}
		}).collect(Collectors.toList());
		
		System.out.println(employeeList2);//[Employee [name=kemal, age=40, salary=50000]]
		
		employeeList.stream().forEach(x->System.out.println(x.getName()));
		/*
		ali
		kemal
		kemal
		mahmut
		kemal
		*/
		
		employeeList.stream().map(x->x.getName()).forEach(System.out::println);
		
		/*
		ali
		kemal
		kemal
		mahmut
		kemal
		*/
		
		
	}
}

```
### HashMap

```java
package java8;

import java.util.HashMap;
import java.util.Map;
import java.util.Map.Entry;
import java.util.stream.Collectors;

public class HashMapUsing {

	public static void main(String[] args) {
		Map<Integer, String> map = new HashMap<Integer, String>();
		map.put(11, "Apple");
		map.put(22, "Orange");
		map.put(33, "Kiwi");
		map.put(44, "Banana");

		for (Entry<Integer, String> entrySet : map.entrySet()) {
			if (entrySet.getKey().intValue() == 11 && entrySet.getValue().equals("Apple")) {
				System.out.println(entrySet);
			}
		}
		//11=Apple
	
		Map<Integer, String> entrySetStream = map.entrySet().stream()
				.filter(m -> m.getKey().intValue() == 11 && m.getValue().equals("Apple"))
				.collect(Collectors.toMap(m -> m.getKey(), m -> m.getValue()));

		System.out.println("Result: " + entrySetStream); 
		//Result: {11=Apple}
		
		map.entrySet().stream().forEach(x->System.out.println(x));
		/*
		33=Kiwi
		22=Orange
		11=Apple
		44=Banana
		*/

		for (String resultValue : map.values()) {
			System.out.println("Result: " + resultValue);
		}
		/*
		Result: Kiwi
		Result: Orange
		Result: Apple
		Result: Banana
		*/
		
	    map.values().forEach(x -> System.out.println("Result: " + x));
		
		/*
		Result: Kiwi
		Result: Orange
		Result: Apple
		Result: Banana
		*/
		
		for (Integer resultKeySet : map.keySet()) {
			System.out.println("Result: " + resultKeySet);
		}
		
		/*
		Result: 33
		Result: 22
		Result: 11
		Result: 44
		*/
		
		map.keySet().forEach(x -> System.out.println(x));
		/*
		Result: 33
		Result: 22
		Result: 11
		Result: 44
		*/
		      
	}

}
```
### Iterator

For da loop yaparken herhangi bir elementi remove ederseniz eğer _ConcurrentModificationException _hatası alırsınız, remove işlemini external iterator ile yapmalısınız

```java
package java8;

import java.util.ArrayList;
import java.util.Arrays;
import java.util.Iterator;
import java.util.List;

public class IteratorUsing {

    public static void main(String[] args) {

	List<String> words1 = new ArrayList<>(Arrays.asList("pen", "pencil","sky", "blue", "dog"));

        for (String word: words1) {

            if ("sky".equals(word)) {

            	words1.remove(word); **ConcurrentModificationException**
            }
        }

        List<String> words2 = new ArrayList<>(Arrays.asList("pen", "pencil","sky", "blue", "dog"));
        
        Iterator<String> iter = words2.iterator();

        while (iter.hasNext()) {
            String s = iter.next();

            if ("sky".equals(s)) {
                iter.remove();
            }
        }
        
        System.out.println(words2); /*[pen, pencil, blue, dog]*/
        
	}
}

```

### equals-and-hashcode

Java da her sınıf object sınıfın miras almıştır.equals ve hashcode metotları object sınıfından gelmektedir böylelikle default olarak here sınıfta bulunmaktadır.Java da == işareti iki objenin referansını kontrol eder eğer equals ezilmemişse o da default olarak referans kontrol eder.Eğer sınıf içersinde quals ezilmişse mantıksal kontrol yapar eğer attributelerindeki değerler eşitse true olur değilse false olur.

Java da bir sınıfın equal metodu ezilmişse hashcode da ezilmelidir,java bunu kendi doc'unda altını çizerek belirtimştir çünkü değerleri eşit olan iki sınıfın equals metodu ezilmiş ama hashcode'u ezilmemişse set ve map tarzındaki collectionlar da iki ayrı nesne görünür ezilmişse tek nesne görülür.

Collectionlar hashCode'u index aramasında performans sağlamak için kullanmaktasır.Collection önce bucket'a bakar sonra equals'a bakar.Tüm neslerin eğer hashcode'e eşilenirse tüm objeler tek bucket da olur böyle performans düşer ama eğer farklı hashcode olursa farklı bucketlara nesneler gider ve nesler farklı farklı bucketlar olur buda performans artışına neden olur.


```java
package hashCode;

import java.util.HashSet;
import java.util.Set;

class Account {

	private int accountNumber;
	private String holderName;

	public Account(int accountNumber, String holderName) {
		this.accountNumber = accountNumber;
		this.holderName = holderName;
	}

	public String getHolderName() {
		return holderName;
	}

	public void setHolderName(String holderName) {
		this.holderName = holderName;
	}

	public int getAccountNumber() {
		return accountNumber;
	}

	@Override
	public int hashCode() {
		final int prime = 31;
		int result = 1;
		result = prime * result + accountNumber;
		result = prime * result + ((holderName == null) ? 0 : holderName.hashCode());
		return result;
	}

	@Override
	public boolean equals(Object obj) {
		if (this == obj)
			return true;
		if (obj == null)
			return false;
		if (getClass() != obj.getClass())
			return false;
		Account other = (Account) obj;
		if (accountNumber != other.accountNumber)
			return false;
		if (holderName == null) {
			if (other.holderName != null)
				return false;
		} else if (!holderName.equals(other.holderName))
			return false;
		return true;
	}

}

public class Test {

	public static void main(String[] args) {

		Account account1 = new Account(12, "isbankasi");

		Account account2 = new Account(12, "isbankasi");

		System.out.println(account1.equals(account2));// true anlamsal olarak
														// esit

		System.out.println(account1 == account2);// false çünkü referansları farklı

		Set<Account> accountSet = new HashSet<Account>();

		accountSet.add(account1);
		accountSet.add(account2);

		System.out.println(accountSet); tek nesen görünür çünkü hashcode ezilmiştir eğer ezilmeseydi iki nesne görünürdü.

		String d1 = new String("12");
		String d2 = new String("12");

		System.out.println(d1.equals(d2));// true cunku equal metodu ezilmis durumda

		System.out.println(d1 == d2);// false cunuku farkli referans gosterir

		String d3 = "12";
		String d4 = "12";

		System.out.println(d3.equals(d4)); // true
		System.out.println(d3 == d4); // true   string literal nesne alınmakta dolayısıyla aynı string aynı nesneyi gösterir

		Set<String> stringSet1 = new HashSet<String>(); //tek nesne görünür çünkü equals ve hashcode ezilmiştir.
		stringSet1.add(d3);
		stringSet1.add(d4);

		System.out.println(stringSet1);

		Set<String> stringSet2 = new HashSet<String>();//tek nesne görünür çünkü equals ve hashcode ezilmiştir.
		stringSet2.add(d1);
		stringSet2.add(d2);

		System.out.println(stringSet2);//tek nesne görünür

	}

}
```

### Optinal

Optinal özelliğinin üç çeşiti vardır:

**empty** : Boş bir optinal oluşturur.

**of** : Bir nesneyi Optinal ile Wraplar. Parametre olarak null değer kabul etmez.

**ofNullable** : Bir nesneyi Optinal ile Wraplar. Parametre olarak null değer kabul eder.

Option java 8 de null check kontrollü için kullanılmaktadır.Stream yapılarıda Option ile wraplanmıştır dolayısıyla streamlerde de Option özelliği kullanılmaktadır.

ifPresent,orElseThrow,orElse,orElseGet kullanıları aşağdaki gibidir,açıklamalar ve console basılan değerler açıklamaların yanında yazmaktadır.

```java
String text = null;
Optional<String> checkNull = Optional.ofNullable(text);
checkNull.ifPresent(x -> System.out.print(x));         //dolu ise if present çalışır

Optional.ofNullable(text).orElseThrow(RuntimeException::new); //text alanı boşsa hata fırlatır.   
Optional.ofNullable(text).orElseThrow(()->new RuntimeException("hata"));  //text alanı boşsa hata fırlatır.

Optional<String> gender = Optional.ofNullable(text);
System.out.println(gender.orElse("male"));    //test alanı bos olduğunda dolayı consola male yazar eğer text boş değilse text değerini yazar
System.out.println(gender.orElseGet(() -> "male")); //test alanı bos olduğunda dolayı consola male yazar eğer text boş değilse text değerini yazar
value.ifPresent(System.out::println);

Optional<String> emptyGender = Optional.empty();
System.out.println(emptyGender.orElse("male"));  //option boş olduğunda dolayı consola male yazar
System.out.println(emptyGender.orElseGet(() -> "male"));//option boş olduğunda dolayı consola male yazar


String text = "100";

Optional<String> gender = Optional.ofNullable(text);
System.out.println(gender.orElse("male"));  //text boş olmadığında consola 100 yazar
System.out.println(gender.orElseGet(() -> "male")); //text boş olmadığında consola 100 yazar
gender.ifPresent(System.out::println); //text boş olmadığında consola 100 yazar

```

Optional daki get() metodu ile değer alınabilir

```java
String[] str = new String[10];
str[5] = "JAVA OPTIONAL CLASS EXAMPLE";
Optional<String> checkNull = Optional.ofNullable(str[5]);

if (checkNull.isPresent()) {
	System.out.print(checkNull.get());
} else {
	System.out.println("String value is not present");
}
```

**Example**

```java
public class CustomerWebService {

    String country;

    public CustomerWebService(String country) {
        this.country = country;
    }

    public CustomerWebService() {

    }


    public CustomerWebService customerService(String str){

        if(str.equalsIgnoreCase("tr")){
            return new CustomerWebService("turkey");

        }else if(str.equalsIgnoreCase("fr")){
            return new CustomerWebService("france");
        }

        return null;

    }



    public static void main(String[] args) {

        CustomerWebService customerWebService = new CustomerWebService();

        Optional<CustomerWebService> checkNull = Optional.ofNullable(customerWebService.customerService("tgr"));

        if(checkNull.isPresent()){
            System.out.println(checkNull.get().country);
        }



    }
}
```
**example**

```java
String[] str = new String[10];
str[5] = "JAVA OPTIONAL CLASS EXAMPLE";

Optional<String> value = Optional.of(str[5]);

System.out.println("Filtered value: " + value.filter((s) -> s.equals("Abc")).orElse("bulunamadi")); //Filtered value: bulunamadi

System.out.println("Filtered value: " + value.filter((s) -> s.equals("JAVA OPTIONAL CLASS EXAMPLE")).orElse("bulunamadi")); //Filtered value: JAVA OPTIONAL CLASS EXAMPLE
```