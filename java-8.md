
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
**Example**

```java
String[] str = new String[10];
str[5] = "JAVA OPTIONAL CLASS EXAMPLE";

Optional<String> value = Optional.of(str[5]);

System.out.println("Filtered value: " + value.filter((s) -> s.equals("Abc")).orElse("bulunamadi")); //Filtered value: bulunamadi

System.out.println("Filtered value: " + value.filter((s) -> s.equals("JAVA OPTIONAL CLASS EXAMPLE")).orElse("bulunamadi")); //Filtered value: JAVA OPTIONAL CLASS EXAMPLE
```

Utilss


package com.avivasa.maf.util;

import com.avivasa.exception.BusinessException;
import com.avivasa.exception.MafAkbankRuntimeException;
import com.avivasa.exception.MafSystemException;
import com.avivasa.exception.RTBusinessException;
import com.avivasa.exception.ValidationException;
import com.avivasa.exception.error.ErrorInfo;
import com.avivasa.logging.Logger;
import com.avivasa.logging.LoggerFactory;
import com.google.common.collect.ImmutableMap;
import lombok.AllArgsConstructor;
import lombok.Data;
import lombok.NoArgsConstructor;
import org.apache.commons.collections.CollectionUtils;
import org.apache.commons.lang3.BooleanUtils;
import org.apache.commons.lang3.ObjectUtils;
import org.apache.commons.lang3.StringUtils;
import org.apache.commons.lang3.math.NumberUtils;
import org.apache.commons.validator.routines.EmailValidator;
import org.apache.commons.validator.routines.InetAddressValidator;
import org.apache.commons.validator.routines.RegexValidator;
import org.modelmapper.ModelMapper;
import org.springframework.core.env.Environment;
import org.w3c.dom.Element;

import javax.xml.bind.JAXB;
import javax.xml.bind.JAXBContext;
import javax.xml.bind.JAXBElement;
import javax.xml.bind.Marshaller;
import javax.xml.namespace.QName;
import javax.xml.transform.OutputKeys;
import javax.xml.transform.Transformer;
import javax.xml.transform.TransformerConfigurationException;
import javax.xml.transform.TransformerException;
import javax.xml.transform.TransformerFactory;
import javax.xml.transform.dom.DOMSource;
import javax.xml.transform.stream.StreamResult;
import java.io.StringWriter;
import java.io.UnsupportedEncodingException;
import java.lang.management.ManagementFactory;
import java.lang.reflect.Field;
import java.math.BigDecimal;
import java.math.BigInteger;
import java.net.InetAddress;
import java.net.UnknownHostException;
import java.security.SecureRandom;
import java.text.DateFormat;
import java.text.DecimalFormat;
import java.text.DecimalFormatSymbols;
import java.text.NumberFormat;
import java.text.ParseException;
import java.text.SimpleDateFormat;
import java.time.DayOfWeek;
import java.time.Instant;
import java.time.LocalDate;
import java.time.LocalDateTime;
import java.time.LocalTime;
import java.time.Period;
import java.time.ZoneId;
import java.time.format.DateTimeFormatter;
import java.time.format.DateTimeParseException;
import java.time.temporal.ChronoUnit;
import java.time.temporal.TemporalAdjusters;
import java.util.ArrayList;
import java.util.Arrays;
import java.util.Base64;
import java.util.Calendar;
import java.util.Collection;
import java.util.Collections;
import java.util.Date;
import java.util.GregorianCalendar;
import java.util.HashMap;
import java.util.HashSet;
import java.util.List;
import java.util.Locale;
import java.util.Map;
import java.util.Optional;
import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;
import java.util.function.Consumer;
import java.util.function.Function;
import java.util.function.Predicate;
import java.util.stream.Collectors;

import static java.time.temporal.ChronoUnit.DAYS;

public final class MafUtils {

    private static final Logger logger = LoggerFactory.getLogger(MafUtils.class);
    private static final int BENEFIT_EXCHANGE_OTHER = 1;
    private static final int BENIFIT_EXCHANGE_TRY = 0;
    private static final int EXCHANGE_TYPE_TRY = 1;
    private static final int EXCHANGE_TYPE_USD = 2;
    private static final int EXCHANGE_TYPE_EURO = 3;
    private static final Integer VALID_TAX_LENGTH = 10;
    public static final Integer VALID_TURKEY_IDENTITY_LENGTH = 11;
    public static final Integer VALID_BLUE_CARD_LENGTH = 12;
    private static final String CURRENCY_TYPE_TRY = "TRY";
    private static final String CURRENCY_TYPE_USD = "USD";
    private static final String CURRENCY_TYPE_EURO = "EUR";
    private static final String TRANSACTION_COULD_NOT_BE_PROCESSED = "transaction could not be processed";
    private static final String TRANSACTION_COULD_NOT_BE_PROCESSED_TURKISH = "İşleminiz geçekleştirilemedi.";
    private static final String AT_LEAST_ONE_CRITERIA_SHOULD_ADD = "En az bir filtre kriteri seçiniz.";
    public static final ImmutableMap<Integer, String> POLICY_EXCHANGE_TYPES = new ImmutableMap.Builder<Integer, String>()
            .put(1, "TL").put(2, "USD").put(3,"EURO").build();
    private static final String REGEX_EMAIL_FOR_SPECIAL_CHARACTERS = "^(([a-zA-Z0-9])+([a-zA-Z0-9_\\.\\-]))+\\@(([a-zA-Z0-9\\-])+\\.)+([a-zA-Z0-9]{2,4})+$";
    private static final NumberFormat NUMBER_FORMAT = NumberFormat.getNumberInstance(new Locale("tr","TR"));
    public static final String YEAR = "year";
    public static final String MONTH = "month";
    public static final String DAY = "day";
    private static final String NINETY = "90";
    private static final String PLUS = "+";
    private static final String REGEX_INVALID_CHARACTER_FOR_STRING_INPUT = "[!'^+%&()=?_|½$#£<>{}\\]\\[\\-\\\"*]";
    private static final String ARRAY_IS_NULL = "Array is null";
    private static final String ARRAY_CONTAINS_NULL_OBJECT = "Array contains a null object";
    private static final String BES_AUTHORIZED_PAGE_SIZE_MAX_LIMIT = "avivasa.besAuthorizedPageSizeMaxLimit";
    private static Environment env;
    //as400-Emk015 table's time and date formats
    public static final String Q_DATE_FORMAT = "MMddyy";
    public static final String Q_TIME_FORMAT = "HHmmss";
	private static final ThreadLocal<Calendar> threadLocalCalendar = new ThreadLocal<Calendar>() {
	    @Override
	    protected Calendar initialValue() {
	        return Calendar.getInstance();
	    }

	    @Override
	    public Calendar get() {
	    	Calendar cal=super.get();
	    	cal.setTimeInMillis(System.currentTimeMillis()); //reset instance
	    	return cal;
	    }
	};

	private MafUtils() {
		// to prevent creating instance of this object
	}

    private static final String UTF_8 = "UTF-8";
    private static final String COUNTRY_CODE_TR = "TR";
    private static final int PAYMENT_IBAN_ACCOUNT_LENGTH = 26;
    private static final String MMYYYY = "MMyyyy";
    public static final String YYYY_MM_DD = "yyyyMMdd";
    public static final String DD_MM_YYYY = "ddMMyyyy";
	private static final String DOUBLE_ZERO = "00";
	private static final String CURLY_BRACES_START = "{";
	private static final String CURLY_BRACES_END = "}";
	private static final int PHONE_NUMBER_VALID_LENGTH = 10;
	private static final String ALL_ZERO = "000000000000";
	private static final int PHONE_NUMBER_LENGTH_TWELVE = 12;

    public static boolean isEmpty(String value) {
        return StringUtils.isEmpty(value);
    }

    public static boolean contains(String value1, String value2){
        return StringUtils.contains(value1, value2);
    }

    public static boolean isEmpty(BigDecimal bd) {
        return bd == null || bd.compareTo(BigDecimal.ZERO) == 0;
    }

    public static boolean isEmpty(Long lg) {
        return lg == null || lg.compareTo(0L) == 0;
    }

    public static boolean isEmpty(Integer intg) {
        return intg == null || intg.compareTo(0) == 0;
    }

    public static boolean isEmpty(BigInteger bigInteger) {
        return bigInteger == null || bigInteger.equals(BigInteger.ZERO);
    }

    public static boolean isAlphanumeric(String value) {
        return StringUtils.isAlphanumeric(value);
    }

    public static boolean isAlphaSpace(String value) {
        return StringUtils.isAlphaSpace(value);
    }

    public static boolean isAlpha(String value) {
        return StringUtils.isAlpha(value);
    }

    public static boolean isNumeric(String value) {
        return StringUtils.isNumeric(value);
    }

    public static boolean isBlank(String value) {
        return StringUtils.isBlank(value);
    }

    public static boolean isNumber(String value) {
        return NumberUtils.isNumber(value);
    }

    public static boolean isEmpty(Collection collection) {
        return CollectionUtils.isEmpty(collection);
    }

    public static boolean isEmpty(Enum enumeration) {
        return enumeration == null;
    }


    public static boolean isZeroEmpty(String value) {
        return StringUtils.isEmpty(value) || value.equals("0");
    }

    private static final String TIMESTAMP_PATTERN
            = "dd.MM.yyyy";

    public static final DateTimeFormatter DATE_TIME_FORMATTER
            = DateTimeFormatter.ofPattern(TIMESTAMP_PATTERN);

    public static boolean checkIfEMailIsValid(String email) {
        EmailValidator e = EmailValidator.getInstance();
        return e.isValid(email);
    }

    /**
     * checkIfEMailIsValid methodunda Turkce'deki ozel karakterlere gore
     * kontrol olmadigi icin bu method eklendi.
     * 06.08.2019 - hakan.erdogan@avivasa.com.tr
     * @param email
     * @return boolean
     */
    public static boolean checkIfEmailIsNotIncludeSpecialChars(String email) {
        if(!MafUtils.isEmpty(email)) {
            RegexValidator regVal = new RegexValidator(REGEX_EMAIL_FOR_SPECIAL_CHARACTERS);
            return (regVal.isValid(email) && checkIfEMailIsValid(email));
        } else {
            return true;
        }
    }

    /**
     * Telefon numarasının numeric olmasını en az 10 karakter olmasını ve tüm karakterlerinin aynı olmamasını kontrol eder.
     * @param phoneNumber
     * @return {@link boolean}
     */
    public static boolean isValidPhoneNumber(String phoneNumber) {
        if (MafUtils.isEmpty(phoneNumber)) {
            return false;
        }
        if (phoneNumber.startsWith(PLUS)) {
            phoneNumber = phoneNumber.replace(PLUS, StringUtils.EMPTY);
        }
        if (phoneNumber.length() < PHONE_NUMBER_VALID_LENGTH || allCharactersSame(phoneNumber) || !isNumeric(phoneNumber)) {
            return false;
        }
        return true;
    }

    /**
     * Parametre geçilen numaranının son 10 hanesini alarak başına 90 ekler.
     * @param phoneNumber
     * @return {@link String}
     */
    public static String formatMobileNumberForSms(String phoneNumber) {
        try {
            phoneNumber = NINETY + phoneNumber.substring(phoneNumber.length() - PHONE_NUMBER_VALID_LENGTH, phoneNumber.length());
        } catch (Exception e) {
            logger.error(e.getMessage(), e);
        }
        return phoneNumber;
    }

    /**
     * Parametre geçilen numaradan 90 ya da +90 kaldırır.
     * @param phoneNumber
     * @return {@link String}
     */
    public static String reFormatMobileNumber(String phoneNumber) {
        try {
            if (!MafUtils.isEmpty(phoneNumber) && phoneNumber.length() == 12 && phoneNumber.substring(0, 2).equals(NINETY)) {
                phoneNumber = phoneNumber.substring(2);
            }

            if (!MafUtils.isEmpty(phoneNumber) && phoneNumber.length() == 13 && phoneNumber.substring(0, 3).equals(PLUS + NINETY)) {
                phoneNumber = phoneNumber.substring(3);
            }

        } catch (Exception e) {
            logger.error(e.getMessage(), e);
        }
        return phoneNumber;
    }

    public static int safeParseInt(String value, int defaultVal) {
        if (!(isBlank(value))) {
            Integer result = NumberUtils.toInt(value);
            return result != null ? result : defaultVal;
        }
        return defaultVal;
    }

    public static long safeParseLong(String value, long defaultVal) {
        if (!(isBlank(value))) {
            Long result = NumberUtils.toLong(value.trim());
            return result != null ? result : defaultVal;
        } else {
            return defaultVal;
        }
    }

    public static double safeParseDouble(String value, int defaultVal) {
        if (!(isBlank(value))) {
            Double result = NumberUtils.toDouble(value);
            return result != null ? result : defaultVal;
        }
        return defaultVal;
    }

    public static <T> T checkNull(T value, T defaultVal) {
        return value == null ? defaultVal : value;
    }

    public static boolean safeParseBoolean(String value, boolean defaultVal) {
        Boolean result = BooleanUtils.toBoolean(value);
        return result != null ? result : defaultVal;
    }

    public static boolean safeParseBoolean(Integer value, boolean defaultVal) {
        Boolean result = BooleanUtils.toBoolean(value.intValue());
        return result != null ? result : defaultVal;
    }

    public static String format(String format, Object... args) {
        return String.format(format, args);
    }

    public static BigDecimal safeParseBigDecimal(String value, BigDecimal defaultVal) {
        BigDecimal result = null;
        if (!(isBlank(value))) {
            result = NumberUtils.createBigDecimal(value);
        }
        return result != null ? result : defaultVal;
    }

    public static <T> String safeString(T value) {
        if (value == null) {
            return "";
        }
        return value.toString();
    }

    public static <T> String safeStringOrNull(T value) {
        if (value == null) {
            return null;
        }
        return value.toString();
    }

    public static Integer bigDecimalToInteger(BigDecimal value) {
        if(value == null) {
            return null;
        }
        return value.intValue();
    }

    public static Long bigDecimalToLong(BigDecimal value) {
        if(value == null) {
            return null;
        }
        return value.longValue();
    }

    public static String checkNullString(String str){
        if(str != null && !str.equals("")){
            return str.trim();
        }else{
            return "";
        }
    }

    public static LocalDate safeParseLocalDate (String str, String format){
        if(str != null && !str.equals("") && str.length() > 0){
            return formatDateString(str,format);
        }else{
            return LocalDate.now();
        }
    }

    public static Date toDate(String date,String format) {
    	try {
			return new SimpleDateFormat(format).parse(date);
		} catch (Exception e) {
			return null;
		}
    }

    /**
     *
     * @param date
     * @param calendarField Calendar 'ın sunduğu Calendar.HOUR_OF_DAY gibi alanları getirir
     * @return alan değeri
     */
    public static int getTimeField(Date date, int calendarField) {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);

        return calendar.get(calendarField);
    }

    public static boolean isDayOfWeekInWeekend(int dayOfWeek) {
        return Arrays.asList(Calendar.SATURDAY, Calendar.SUNDAY).contains(dayOfWeek);
    }

    public static boolean isDayOfWeekInWeekdays(int dayOfWeek) {
        return Arrays.asList(Calendar.MONDAY, Calendar.TUESDAY, Calendar.WEDNESDAY, Calendar.THURSDAY, Calendar.FRIDAY).contains(dayOfWeek);
    }

    public static String safeConcat(String delimiter, String... values) {
        StringBuilder sb = new StringBuilder();

        for (int i = 0; i < values.length; i++) {
            sb.append(values[i]);
            if (!isEmpty(delimiter) && i != values.length - 1) { // don't
                // concat.
                // delimiter
                // after the
                // last item
                sb.append(delimiter);
            }
        }

        return sb.toString();
    }

    public static String safeSubstring(String str, int start, int end) {
        return StringUtils.substring(str, start, end);
    }

    public static String formatDate(Date date, String format) {
        if(date == null )return null;
        return new SimpleDateFormat(format).format(date);
    }
    public static String formatDateHour(String date,String format){
        String hbcDate = null;
        if(date != null && date.length() == 8)
            hbcDate = date.substring(6,8) +"/"+date.substring(4,6)+"/"+date.substring(0,4) + " " +"00:00:00";
        else
            hbcDate = MafUtils.formatDate(new Date(),format);
        return hbcDate;
    }

    public static String formatDate(int year, int month, int day) {
        return formatDate(year, month, day, "dd/MM/yyyy");
    }

    public static String formatDate(int year, int month, int day, String format) {
        return new SimpleDateFormat(format).format(convertToDate(year, month, day));
    }

    public static String safeFormatDate(int year, int month, int day, String format) {
        return (year == 0 || month == 0 || day == 0) ? StringUtils.EMPTY : formatDate(year, month, day, format);
    }

    public static Date convertToDate(int year, int month, int day) {
        return Date.from(LocalDate.of(year, month, day).atStartOfDay(ZoneId.systemDefault()).toInstant());
    }

    public static Date convertToDate(BigDecimal year, BigDecimal month, BigDecimal day) {
        return Date.from(LocalDate.of(year.intValue(), month.intValue(), day.intValue()).atStartOfDay(ZoneId.systemDefault()).toInstant());
    }

    public static Date safeConvertToDate(int year, int month, int day) {
        return (year != 0 && month != 0 && day != 0) ? MafUtils.convertToDate(year, month, day) : null;
    }

    public static String changeDateFormat(String outputFormat, String inputFormat, String inputDateStr) {
		try {
			SimpleDateFormat outF = new SimpleDateFormat(outputFormat);
			SimpleDateFormat inF = new SimpleDateFormat(inputFormat);

			Date date = inF.parse(inputDateStr);
			String newDate = outF.format(date);
			return newDate;
		} catch (Exception e) {
			return "";
		}
	}

	public static java.sql.Date getSqlTypeExpireDate(int month) {
		Calendar cal = Calendar.getInstance();
		cal.add(Calendar.MONTH, month);
		java.sql.Date expireDate = new java.sql.Date(cal.getTimeInMillis());
		return expireDate;
	}

	public static String getAS400Date(String inputFormat, String outputFormat, BigDecimal dateBigDecimal) {
		if (dateBigDecimal == null) {
			return null;
		}
		String dateStr = dateBigDecimal.toString();
		if (dateStr.length() == 7) {
			dateStr = "0" + dateStr;
		}
		return changeDateFormat(outputFormat, inputFormat, dateStr);
	}

    public static Calendar convertToCalShort(int year, int month, int day) {
        Calendar cal = threadLocalCalendar.get();
        cal.set(year, month - 1, day, 0, 0, 0);
        cal.set(Calendar.MILLISECOND, 0);
        return cal;
    }

    public static Date resetHourMinuteSecondMillisecond(Date date) {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        calendar.set(Calendar.HOUR_OF_DAY, 0);
        calendar.set(Calendar.MINUTE, 0);
        calendar.set(Calendar.SECOND, 0);
        calendar.set(Calendar.MILLISECOND, 0);
        return calendar.getTime();
    }

    public static Calendar resetHourMinuteSecondMillisecondCal(Date date) {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        calendar.set(Calendar.HOUR_OF_DAY, 0);
        calendar.set(Calendar.MINUTE, 0);
        calendar.set(Calendar.SECOND, 0);
        calendar.set(Calendar.MILLISECOND, 0);
        return calendar;
    }

    public static Calendar endDayHourMinuteSecondMillisecondCal(Date date) {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        calendar.set(Calendar.HOUR_OF_DAY, 23);
        calendar.set(Calendar.MINUTE, 59);
        calendar.set(Calendar.SECOND, 59);
        calendar.set(Calendar.MILLISECOND, 0);
        return calendar;
    }

    public static String trimString(String inputStr) {
        String outputStr = "";
        if (inputStr != null) {
            outputStr = inputStr.trim();
        }
        return outputStr;
    }

    public static boolean validateInputLength(Long number, int length) {

        return !MafUtils.isEmpty(number) && number.toString().length() == length;
    }

    public static boolean validateInputLength(String input, int length) {

        return !MafUtils.isEmpty(input) && input.length() == length;
    }

    public static boolean validateMaxInputLength(Long number, int length) {

        return !MafUtils.isEmpty(number) && number.toString().length()<= length;
    }

    public static boolean validateMaxInputLength(String input, int length) {

        return !MafUtils.isEmpty(input) && input.length()<= length;
    }

    public static boolean validateMinInputLength(Long number, int length) {

        return !MafUtils.isEmpty(number) && number.toString().length()>= length;
    }


    public static boolean validatePhoneNumberPrefix(Long number) {

        return !MafUtils.isEmpty(number) && number.toString().startsWith("90");
    }

    public static boolean validatePhoneNumberPrefix(String number) {

        return !MafUtils.isEmpty(number) && number.startsWith("90");
    }

    /**
     * Checks an input String if it is a valid Turkish tax number or not.
     *
     * @param taxNumber
     *            candidate tax number to validate
     * @return true if the given string is a valid tax number, false otherwise
     */
    public static boolean validateTaxNumber(String taxNumber) {
        return (isNumeric(taxNumber) && taxNumber != null && taxNumber.length() <= 11 && taxNumber.length() >= 1);
    }

    /**
     * Formats the given number to fully comply with Turkish tax number standart.
     *
     * @param taxNumber
     *            tax Number to format
     * @return the image at the specified URL
     */
    public static String formatTaxNumber(String taxNumber) {
        return String.format("%010d", Long.parseLong(taxNumber));
    }

    /**
     * @return current calendar
     */
    public static Calendar getTodayLong() {
        return threadLocalCalendar.get();
    }

    /**
     * @return current calendar with time 00:00:00.000
     */
    public static Calendar getTodayShort() {
        Calendar cal=threadLocalCalendar.get();
        cal.set(Calendar.HOUR_OF_DAY, 0);
        cal.set(Calendar.MINUTE, 0);
        cal.set(Calendar.SECOND, 0);
        cal.set(Calendar.MILLISECOND, 0);
        return cal;
    }

    /**
     * @return cal2 - cal1 in miliseconds
     */
    public static long diffInMilis(Calendar cal1, Calendar cal2) {
        return cal2.getTimeInMillis() - cal1.getTimeInMillis();
    }

    /**
     * @return cal plus numOfDays days
     */
    public static Calendar addWeekdays(Calendar cal, int numOfDays) {
        Calendar result = (Calendar) cal.clone();
        int weekdaysCounter = 0;
        while (weekdaysCounter < numOfDays) { // TODO daha guzel yapilabilir,
            // mod alarak haftanin gunlerini
            // goz onune alarak
            if (!MafUtils.in(result.get(Calendar.DAY_OF_WEEK), Calendar.SATURDAY, Calendar.SUNDAY)) { // haftasonu
                // degil
                // ise
                weekdaysCounter++;
            }
            result.add(Calendar.DAY_OF_MONTH, 1);
        }
        return result;
    }

    public static <T> boolean in(T searchItem, T... list) {
        for (T t : list) {
            if (t.equals(searchItem)) {
                return true;
            }
        }
        return false;
    }

    public static String encodeBase64(String input) throws UnsupportedEncodingException {
        return new String(encodeBase64(input.getBytes(UTF_8)), UTF_8);
    }

    public static byte[] encodeBase64(byte[] input){
        return Base64.getEncoder().encode(input);
    }

    public static String decodeBase64(String input) throws UnsupportedEncodingException {
        return new String(decodeBase64(input.getBytes(UTF_8)), UTF_8);
    }

    public static byte[] decodeBase64(byte[] input){
        return Base64.getDecoder().decode(input);
    }

    public static <T, K> void mapTo(T source, K destination) {
        new ModelMapper().map(source, destination);
    }
    public static <T> boolean isEmptyOrNull(List<T> list) {return list==null || list.isEmpty();}
    public static String getPidAndHostName() throws UnknownHostException {
        return ManagementFactory.getRuntimeMXBean().getName();
    }
    public static String getHostName() throws UnknownHostException {
        return InetAddress.getLocalHost().getHostName();
    }

    public static String formatDateString(String inputStr){
        String outputStr = "";
        if (inputStr!=null){
            if(inputStr.length()==6)
                outputStr = "0"+inputStr.substring(0, 1)+"/0"+inputStr.substring(1, 2)+"/"+inputStr.substring(2);
            else if(inputStr.length()==7)
                outputStr = "0"+inputStr.substring(0, 1)+"/"+inputStr.substring(1, 3)+"/"+inputStr.substring(3);
            else if(inputStr.length()==8)
                outputStr = inputStr.substring(0, 2)+"/"+inputStr.substring(2, 4)+"/"+inputStr.substring(4);
        }
        return outputStr;
    }

    public static String formatDateString(String inputDay,String inputMonth,String inputYear){
        String outputStr = "";
        if (inputDay!=null){
            if(inputDay.length()==1) outputStr = "0"+inputDay;
            else if(inputDay.length()==2) outputStr = inputDay;
            else return "";
        }
        if (inputMonth!=null){
            if(inputMonth.length()==1) outputStr += "/0"+inputMonth;
            else if(inputMonth.length()==2) outputStr +="/"+ inputMonth;
            else return "";
        }
        if (inputYear!=null) outputStr +="/"+ inputYear;
        else return "";
        return outputStr;
    }

    public static String formatString(String value, String format) {
        if(!MafUtils.isEmpty(value)){
           return  String.format(format,Integer.parseInt(value));
        }else{
            return StringUtils.EMPTY;
        }

    }

    public static class MoneyToTurkishWordConverter {

        static final String[] birler = { "bir", "iki", "üç", "dört", "beş", "altı", "yedi", "sekiz", "dokuz"};
        static final String[] onlar = {"on", "yirmi", "otuz", "kırk", "elli", "altmış", "yetmiş", "seksen", "doksan" };
        static final String[] katlar = { "", "bin", "milyon", "milyar", "trilyon"};

        // DP-17771 yirmibirbin'deki bir'i yazamama için eklendi.
        static boolean oneThousandFlag = false;

        private static String numberToWord(long number) {
            StringBuilder result = new StringBuilder();
            // Go through the number one group at a time.
            for (int i = katlar.length - 1; i >= 0; i--) {
                // Is the number as big as this group?
                long cutoff = (long) Math.pow((double) 10, (double) (i * 3));
                if (number >= cutoff) {
                    int thisPart = (int) (number / cutoff);
                    thisPart = birler(result, thisPart);
                    thisPart = onlar(result, thisPart);
                    if(thisPart == 0) {
                        oneThousandFlag = false;
                    }
                    if (oneThousandFlag || (thisPart >= 1 && !(cutoff == 1000 && thisPart == 1))) {
                        result.append(birler[thisPart - 1]);
                    }
                    result.append(katlar[i]);
                    number = number % cutoff;
                }
            }
            return result.toString();
        }

        private static int onlar(StringBuilder result, int thisPart) {
            if (thisPart >= 10) {
                result.append(onlar[(thisPart / 10) - 1]);
                thisPart = thisPart % 10;
                oneThousandFlag = true;
            }
            return thisPart;
        }

        private static int birler(StringBuilder result, int thisPart) {
            if (thisPart >= 100) {
                if (thisPart / 100 > 1) {
                    result.append(birler[thisPart / 100 -1]);
                }
                result.append("yüz");
                thisPart = thisPart % 100;
            }
            return thisPart;
        }

        private static String[] numberToWordForMoney(BigDecimal money) {
            String[] result = new String[]{"", ""};
            if (money.equals(BigDecimal.ZERO)) return result;
            //Set scale to 2 decimals
            String strMoney = money.setScale(2, 4).toString();
            int dotIndex = strMoney.indexOf('.');
            long decimal = Long.parseLong(String.valueOf(strMoney).substring(dotIndex+1));
            result[0] =  numberToWord(money.longValue());
            if (decimal > 0) {
                result[1] = numberToWord(decimal);
            }
            return result;
        }

        public static String numberToMoneyFormatted(BigDecimal money) {
            StringBuilder result = new StringBuilder();
            String[] resultList = numberToWordForMoney(money);
            if (!resultList[0].isEmpty()) {
                result.append(resultList[0]);
                result.append(" Türk Lirası");
                if (!resultList[1].isEmpty()) {
                    result.append(" ");
                    result.append(resultList[1]);
                    result.append(" Kr");
                } else {
                    result.append(" ");
                    result.append("sıfır");
                    result.append(" Kr");
                }
            }
            return result.toString();
        }
        public static String numberToKurusFormatted(BigDecimal money) {
            StringBuilder result = new StringBuilder();
            String[] resultList = numberToWordForMoney(money);
            if (!resultList[1].isEmpty()) {
                result.append(resultList[1]);
            } else {
                result.append("sıfır");
            }
            return result.toString();
        }
    }

    public static LocalDate formatDateString(String date, String formatter) {
        return LocalDate.parse(date, DateTimeFormatter.ofPattern(formatter));

    }

    public static String convertByteArrayToPlainString(byte[] s) {
        StringBuilder sb = new StringBuilder();
        for (byte value : s) {
            sb.append((char) value);
        }
        return sb.toString();
    }

    public static Date strToUtilCreditCardEndDate(String dateStr) {

        Date dateUtil = null;
        if (dateStr != null && dateStr.trim().length() == 4) {
            dateStr = dateStr.substring(0,2) + "20" + dateStr.substring(2,4);
            try {
                final SimpleDateFormat sdformat = new SimpleDateFormat(MMYYYY);
                dateUtil = sdformat.parse(dateStr);
            } catch (final Exception e) {
                e.printStackTrace();
                return null;
            }
        }
        return dateUtil;
    }

    /**
     * 2 Hane olarak dönen son kullanma tarihi yılını tam tarih yapar, 20xx gibi
     *
     * @param expireYear
     * @return
     */
    public static String enrichAS400CreditCardExpireYear(String expireYear) {
        int year = Integer.parseInt(expireYear != null ? expireYear : "0");
        if (year != 0 && year < 2000) {
            return "20" + expireYear;
        }

        return expireYear;
    }

    //IBAN detail info
    //TRXX XXXX XXXX XXXX XXXX XXXX XX
    //(0,2) country code
    //(2,4) control char
    //(4,9) bank code
    //(9,10) reserve char
    //(10,14) branch code
    //(14,22) customer number
    //(22,26) additional account number
    public static Map<String,Integer> getAccountInfoByIban(String iban) throws BusinessException {
        final int PAYMENT_IBAN_ACCOUNT_LENGTH = 26;
        Map<String,Integer>  bankCodeAndBranchCode = new HashMap<>();

        if (iban != null && iban.trim().length() == PAYMENT_IBAN_ACCOUNT_LENGTH) {
            Integer bankCode = Integer.parseInt(iban.trim().substring(4, 9));
            Integer branchCode = Integer.parseInt(iban.trim().substring(10, 14));


            bankCodeAndBranchCode.put("bankCode",bankCode);
            bankCodeAndBranchCode.put("branchCode",branchCode);
        }else{
            throw new BusinessException("Iban format hatası");
        }

        return bankCodeAndBranchCode;
    }

    public static Boolean checkIBANFormatForTR(String iban) {

        if (iban != null && iban.trim().length() == PAYMENT_IBAN_ACCOUNT_LENGTH) {
            String countryCode = iban.trim().substring(0, 2);
            if (isAlpha(countryCode) && countryCode.equals(COUNTRY_CODE_TR)) {
                String numericPartIBAN = iban.trim().substring(2, 26);
                if (isNumeric(numericPartIBAN)) {
                    return true;
                }
            }

        }

        return false;
    }

    public static long calculateAge(String birthDate, String formatPatern) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(formatPatern);
        LocalDate birthDay = LocalDate.parse(birthDate, formatter);
        return birthDay.until(LocalDate.now(), ChronoUnit.YEARS);
    }

    public static int calculateAge(Date birthDate) {
        if (birthDate == null){
            return -1;
        }
        LocalDate birthday = Instant.ofEpochMilli(birthDate.getTime()).atZone(ZoneId.systemDefault()).toLocalDate();
        LocalDate currentTime = LocalDate.now();
        return Period.between(birthday, currentTime).getYears();
    }

    public static long calculateAgeAtGivenDate(String birthDate, String givenDate,String formatPatern) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(formatPatern);
        LocalDate birthDay = LocalDate.parse(birthDate, formatter);
        LocalDate localGivenDate = LocalDate.parse(givenDate, formatter);
        return birthDay.until(localGivenDate, ChronoUnit.YEARS);

    }

    public static Long dayDifference(Date prev, Date next) {
        return ChronoUnit.DAYS.between(getLocalDateFromDate(prev), getLocalDateFromDate(next));
    }

    public static Long dayDifference(LocalDate prev, LocalDate next) {
        return ChronoUnit.DAYS.between(prev, next);
    }

    public static Long monthDifference(Date start,Date end){
        return ChronoUnit.MONTHS.between(getLocalDateFromDate(start),getLocalDateFromDate(end));
    }

    public static BigDecimal dayDifference(String startDate, String endDate, String formatPatern) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(formatPatern);
        LocalDate start = LocalDate.parse(startDate, formatter);
        LocalDate end = LocalDate.parse(endDate, formatter);
        long daysBetween = DAYS.between(end, start);
        return BigDecimal.valueOf(daysBetween);
    }

    public static BigDecimal findDaysBetweenTheAddedYear(String startDate, Integer addedYear, String formatPatern){
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(formatPatern);
        LocalDate start = LocalDate.parse(startDate, formatter);
        LocalDate end =  start.plusYears(addedYear);
        long daysBetween = DAYS.between(end, start);
        return BigDecimal.valueOf(daysBetween);
    }

    public static BigDecimal monthDifference(String startDate, String endDate, String formatPatern) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(formatPatern);
        LocalDate start = LocalDate.parse(startDate, formatter);
        LocalDate end = LocalDate.parse(endDate, formatter);
        long monthsDelta = start.withDayOfMonth(1).until(end.withDayOfMonth(1), ChronoUnit.MONTHS);
        return BigDecimal.valueOf(monthsDelta);
    }

    public static Date getMonthFirstDay(Date date, int param){
        Date month = addMonths(date,param);
        return  getDateFromLocalDate(Instant.ofEpochMilli(month.getTime()).atZone(ZoneId.systemDefault()).toLocalDate().withDayOfMonth(1));
    }

    public static Date getMonthLastDay(Date date, int param){

        if(date == null ){
            return null;
        }

        Date month = addMonths(date,param);
        LocalDate convertedDate = formatDateString(formatDate(month,YYYY_MM_DD),YYYY_MM_DD);

        return getDateFromLocalDate(convertedDate.withDayOfMonth(convertedDate.getMonth().length(convertedDate.isLeapYear())));

    }

    public static String formatBigDecimalForDocument(BigDecimal currency) {
        NumberFormat bigdecimalFormat = NumberFormat.getInstance(Locale.GERMAN);
        bigdecimalFormat.setMaximumFractionDigits(2);
        bigdecimalFormat.setMinimumFractionDigits(2);
        if (currency == null || currency.compareTo(BigDecimal.ZERO) == 0) {
            return " - ";
        } else {
            return bigdecimalFormat.format(currency.doubleValue());
        }
    }

    public static String formatBigDecimalForDocumentWithZeroWithoutGrouping(BigDecimal currency) {
        NumberFormat bigdecimalFormat = NumberFormat.getInstance(Locale.GERMAN);
        bigdecimalFormat.setMaximumFractionDigits(2);
        bigdecimalFormat.setMinimumFractionDigits(2);
        bigdecimalFormat.setGroupingUsed(false);
        if (currency == null || currency.compareTo(BigDecimal.ZERO) == 0) {
            return "0.00";
        } else {
            return bigdecimalFormat.format(currency.doubleValue());
        }
    }

    public static String parseDateString(String dateString, String parameter) {
        if (StringUtils.isNotBlank(dateString)) {
            if (parameter.equals(DAY)) {
                dateString = dateString.substring(0, 2);
            } else if (parameter.equals(MONTH)) {
                dateString = dateString.substring(3, 5);
            } else if (parameter.equals(YEAR)) {
                dateString = dateString.substring(6, 10);
            }
        } else {
            return dateString;
        }
        return dateString;
    }

    public static String parseStringFromLocalDate(LocalDate date, String format) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(format);
        return formatter.format(date);
    }


    public static String parseStringFromDate(Date date, String format) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(format);
        return formatter.format(getLocalDateFromDate(date));
    }

    public static Date getDateFromLocalDate(LocalDate date) {
        return Date.from(date.atStartOfDay(ZoneId.systemDefault()).toInstant());
    }

    public static Map<String, String> seperateParametersWith(String paramDelimiter, String keyValueDelimiter, String paramStr) {

        if(StringUtils.isEmpty(paramStr)) {
            return Collections.emptyMap();
        }

        return Arrays.stream(paramStr.split(paramDelimiter))
                .collect(Collectors.toMap(a -> a.split(keyValueDelimiter)[0], b -> b.split(keyValueDelimiter)[1]));
    }

    public static String joinParametersWith(String paramDelimiter, String keyValueDelimiter, Map<String, String> params) {

        if(null == params || params.isEmpty()) {
            return "";
        }

        return params.keySet().stream().map(key -> key + keyValueDelimiter + params.get(key))
                .collect(Collectors.joining(paramDelimiter));
    }

    public static String applyParametersToContent(String content, Map<String, String> params) {

        if(null == params || params.isEmpty()) {
            return content;
        }

        return params.keySet().stream().reduce(content,
                (a, b) -> a.replace(String.format("{%s}", b), params.get(b)));
    }

    public static String generateBarcodeNo() {
        SecureRandom random = new SecureRandom();
        return new BigInteger(50, random).toString(32).toUpperCase().replaceAll("0", "1").replaceAll("O", "P");
    }

    public static String joinAndTrim(String... args) {
        StringBuilder returner = new StringBuilder();
        for (String arg : args) {
            if (!isEmpty(arg)) {
                returner.append(arg);
            }
        }
        return trimString(returner.toString());
    }

    public static String convertCurrencyTypetoString(String dov) {
        String currency = "";
        if (dov != null) {
            if (dov.equalsIgnoreCase("EUR")) {
                currency = "EURO";
            } else {
                currency = dov;
            }
        }
        return currency;
    }

    public static boolean isEmptyOrNull(String value) {
        return (value != null && !value.isEmpty()) ? false : true;
    }

    public static boolean isEmptyOrNullTrim(String value) {
        return (value != null && !value.trim().isEmpty()) ? false : true;
    }

    public static StringBuilder getExceptionTraceLog(Exception exception, String uniqueMessage){
        StringBuilder msg = new StringBuilder();
        msg.append(uniqueMessage);
        msg.append("Type : ");
        msg.append(exception.getClass().getName());
        msg.append(", Message : ");
        msg.append(exception.getMessage());
        msg.append("\n");
        msg.append(Arrays.toString(exception.getStackTrace())).append("\n");

        Throwable cause = exception.getCause();
        while( cause != null){
            msg.append(" , Cause Message: ").append(cause).append("\n");
            msg.append(" , Cause Stack Trace: ").append(Arrays.toString(cause.getStackTrace())).append("\n");
            cause = cause.getCause();
        }

        return msg;
    }

    public static boolean checkCreditCardExpireDate(String expireDate) throws ParseException {
        GregorianCalendar calendarToday = new GregorianCalendar();
        calendarToday.setTime(new Date());
        GregorianCalendar calendarCreditCardExpDate = new GregorianCalendar();
        SimpleDateFormat sdf = new SimpleDateFormat(MMYYYY);
        calendarCreditCardExpDate.setTime(sdf.parse(expireDate));

        if ((calendarCreditCardExpDate.get(Calendar.YEAR) < calendarToday.get(Calendar.YEAR))
                || (calendarCreditCardExpDate.get(Calendar.YEAR) == calendarToday.get(Calendar.YEAR)
                && (calendarCreditCardExpDate.get(Calendar.MONTH) + 1) < (calendarToday.get(Calendar.MONTH) + 1))) {
            return true;
        }
        return false;
    }



    public static LocalDate getLocalDateFromDate(Date date) {
        return date.toInstant().atZone(ZoneId.systemDefault()).toLocalDate();
    }

    /**
     * checks if the given date is in the last 24 hours.
     *
     * @param date {@link Date}
     * @return {@code true} if the given Date max. 24 hours earlier than present date. {@code false} otherwise.
     */
    public static boolean isDateInLastDay(Date date) {
        if(date == null) {
            return false;
        }
        final long DAY = 24 * 60 * 60 * 1000;
        return date.getTime() > System.currentTimeMillis() - DAY;
    }

    public static <T extends Comparable<T>> boolean validateInputRangeLimits(T value, T minValue, T maxValue) {
        return !(value == null || value.compareTo(minValue) < 0 || value.compareTo(maxValue) > 0);
    }

    public static boolean isValidMobilePhoneNumber(String phoneNumber) {
        return phoneNumber.matches("(905)\\d{9}");
    }

    // AS400 may have free-text fields for phone numbers, so we need to
    // isolate and decide between the gsm and the international number
    public static String choosePhoneNumber(String gsmNumber, String internationalNumber) {
        if (gsmNumber != null && gsmNumber.trim().length() >= 10) {
            return processGsmNumber(gsmNumber);
        }

        return processInternationalNumber(internationalNumber);
    }

    public static String choosePhoneNumberForValidateTck(String gsmNumber, String internationalNumber, String gsmNo) {

            if (!gsmNumber.equals("0") && gsmNo.equals(gsmNumber.trim().substring(gsmNumber.trim().length() - 4, gsmNumber.trim().length()))) {
                return processGsmNumber(gsmNumber);
            }

            if (!internationalNumber.equals("0") && gsmNo.equals(internationalNumber.trim().substring(internationalNumber.trim().length() - 4, internationalNumber.trim().length()))) {
                return processInternationalNumber(internationalNumber);
            }

        return "No registered user found for this phone number";
    }

    @Data
    @AllArgsConstructor
    @NoArgsConstructor
    public static class InternationalPhoneNumberInfo {
        String phoneNumber;
        boolean abroad;
    }

    public static InternationalPhoneNumberInfo internationalPhoneNumberInfo(String gsmNumber, String internationalNumber) {
        if (gsmNumber != null && gsmNumber.trim().length() >= 10) {
            return new InternationalPhoneNumberInfo(processGsmNumber(gsmNumber), false);
        }

        return new InternationalPhoneNumberInfo(processInternationalNumber(internationalNumber), true);
    }

    private static String processGsmNumber(String gsmNumber) {
        String tempGsmNumber = gsmNumber;
        if(!tempGsmNumber.startsWith("90")){
            if (tempGsmNumber.startsWith("0")) {
                tempGsmNumber = "9" + tempGsmNumber;
            } else {
                tempGsmNumber = "90" + tempGsmNumber;
            }
        }

        return tempGsmNumber;
    }

    private static String processInternationalNumber(String internationalNumber) {
        String tempInternationalNumber = internationalNumber;
        if (tempInternationalNumber != null) {
            tempInternationalNumber = tempInternationalNumber.trim();
            if (!isEmpty(tempInternationalNumber)) {
                StringBuffer numbers = new StringBuffer();
                for (char c : tempInternationalNumber.toCharArray()) {
                    if (Character.isDigit(c)) {
                        numbers.append(c);
                    }
                }
                tempInternationalNumber = numbers.toString();

                if (tempInternationalNumber.length() < 2) {
                    tempInternationalNumber = null;
                }
            }
        }

        return tempInternationalNumber;
    }

    public static String removeDoubleZeroForAbroad(String mobilePhone) {

        String mobilePhoneWithoutDoubleZero = mobilePhone;

        if (mobilePhone.startsWith("00")) {
            mobilePhoneWithoutDoubleZero = mobilePhone.substring(2);
        }

        return mobilePhoneWithoutDoubleZero;
    }

    public static Date parseDate(String value, String format, Date defaultValue) {
        try {
            return new SimpleDateFormat(format).parse(value);
        } catch (Exception e) {
            logger.error("parseDate", e);
            return defaultValue;
        }
    }

    public static Date safeParseDate(String value, String format) {
        if(value != null && !value.equals("") && value.length() > 0){
            try {
                return new SimpleDateFormat(format).parse(value);
            } catch (ParseException e) {
                logger.error("safeParseDate", e);
            }
        }
        return new Date();
    }

    public static Date parseDateMissingChar(String value, String format, Date defaultValue) {
        try {
            String date = "";

            if (value.length() == 7) {
                date = "0" + value;
            } else {
                date = value;
            }
            return new SimpleDateFormat(format).parse(date);
        } catch (Exception e) {
            logger.error("parseDateMissingChar", e);
            return defaultValue;
        }
    }

    public static java.sql.Date parseStringToSqlDate(String value, String format) {
        try {
            Date date = new SimpleDateFormat(format).parse(value);
            return new java.sql.Date(date.getTime());
        } catch (Exception e) {
            logger.error("parseDate", e);
            return null;
        }
    }

    public static Calendar parseCalendar(String value, String format, Calendar defaultValue) {
        Calendar cal = Calendar.getInstance();
        try{
            Date defaultDate = null;
            if(null != defaultValue){
                defaultDate = defaultValue.getTime();
            }
            cal.setTime(parseDate(value, format, defaultDate));
            return cal;
        } catch (Exception e) {
            logger.error("parseCalendar", e);
            return defaultValue;
        }
    }

    public static java.sql.Date getCreditCardEndDate(String MMyyyy) throws ParseException  {
        SimpleDateFormat sdf = new SimpleDateFormat(MMYYYY);
        Date dt = sdf.parse(MMyyyy);
        return new java.sql.Date(dt.getTime());
    }

    public static String getCreditCardEndDateString(java.sql.Date date) throws ParseException  {
        if(date == null ){
            return null;
        }
        SimpleDateFormat sdf = new SimpleDateFormat("MMyyyy");
        return sdf.format(date);
    }

    public static boolean luhnValidate(String creditCardNumber) {
        char[] charArray = creditCardNumber.toCharArray();
        int[] number = new int[charArray.length];
        int total = 0;

        for (int i = 0; i < charArray.length; i++) {
            number[i] = Character.getNumericValue(charArray[i]);
        }

        for (int i = number.length - 2; i > -1; i -= 2) {
            number[i] *= 2;

            if (number[i] > 9)
                number[i] -= 9;
        }

        for (int aNumber : number) total += aNumber;

        return total % 10 == 0;
    }

    public static boolean creditCardTypeCheck(String creditCardNumber, String creditCardType) {
        if(MafUtils.isEmpty(creditCardNumber)) {
            return false;
        }
        char digit = creditCardNumber.charAt(0);
        return detectCardType(creditCardType, digit);
    }

    public static boolean creditCardTypeCheckFromToken(Long token, String creditCardType) {
        if(MafUtils.isEmpty(token)) {
            return false;
        }
        char digit = token.toString().charAt(6);
        return detectCardType(creditCardType, digit);
    }

    private static boolean detectCardType(String creditCardType, char digit) {
        switch (creditCardType) {
            case "Visa":
                return digit == '4' || digit == '1';
            case "MasterCard":
                return digit == '5';
            case "Amex":
                return digit == '3';
            default:
                return true;
        }
    }

    /**
     *
     * @param dt: date
     * @param addingType: Calendar.YEAR, Calendar.MONTH...
     * @return
     */
    public static java.sql.Date addTimeToDate(java.sql.Date dt, Integer addingType, int amount ) {
        Calendar c = Calendar.getInstance();
        c.setTime(dt);
        c.add(addingType, amount);
        return new java.sql.Date(c.getTime().getTime());
    }

    /**
     * Custom filter to find distinct elements in list by given key
     *
     * @param keyExtractor
     * @return
     */
    public static <T> Predicate<T> distinctByKey(Function<? super T, Object> keyExtractor) {
        Map<Object, Boolean> seen = new ConcurrentHashMap<>();
        return t -> seen.putIfAbsent(keyExtractor.apply(t), Boolean.TRUE) == null;
    }

    public static String maskInput(String value, int startIndex, int endIndex) {
        if (MafUtils.isBlank(value)) {
            return value;
        }
        String maskedValue = "";
        if(startIndex < value.length()){
            for (int i = 0; i < value.length(); i++) {
                if (i >= startIndex && i <= endIndex) {
                    maskedValue += "*";
                } else {
                    maskedValue += value.charAt(i);
                }
            }
        }else{
            for (int i = 0; i < value.length(); i++) {
                if(i >= 1){
                    maskedValue += "*";
                }else {
                    maskedValue += value.charAt(i);
                }
            }
        }
        return maskedValue;
    }

    public static String maskCreditCardTokenIdInput(String tokenId) {
        if (MafUtils.isBlank(tokenId)) {
            return tokenId;
        }
        var first6Digit = tokenId.substring(6,12);
        var last4Digit = tokenId.substring(12,16);
        return first6Digit + "******" +  last4Digit;
    }

    public static Date formattedDateByDaysAgo(Integer days) {
        Date date = new Date();
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        calendar.add(Calendar.DAY_OF_MONTH, days);
        date = calendar.getTime();
        return date;
    }

    public static ValidationException createValidationException(String validationMessage) {
        ValidationException ve = new ValidationException();
        ve.getErrorInfos().add(ErrorInfo.builder().type(null).message(validationMessage).build());
        return ve;
    }
    public static String formatSqlDate(java.sql.Date date, String format) {
        if(date == null )return null;
        return new SimpleDateFormat(format).format(date);
    }

    public static String formatAS400Date(BigDecimal date) {
        String dateString = String.valueOf(date).trim();
        String result = "";
        if (dateString.length() > 7) {
            String year = dateString.substring(0,4);
            String month = dateString.substring(4,6);
            String day = dateString.substring(6);
            result = (day + "/" + month + "/" +year);
        }
        return result;
    }

    public static  String parseAS400Date(String dateStr, String format) {

        String dateString = dateStr.trim();
        String result = "";
        try {
            if (dateString.length() == 5) {
                String year = "20" + dateString.substring(3);
                String month = "0" + dateString.substring(0, 1);
                String day = dateString.substring(1, 3);
                result = (day + "-" + month + "-" + year);
            } else if (dateString.length() == 6) {
                String year = "20" + dateString.substring(4);
                String month = dateString.substring(0, 2);
                String day = dateString.substring(2, 4);
                result = (day + "-" + month + "-" + year);
            } else {
                return "";
            }
            SimpleDateFormat formatter = new SimpleDateFormat(format);
            Date date = formatter.parse(result);
            result = formatter.format(date);
        } catch (Exception e) {
            result = "";
        }
        return result;
    }

    public static Map getYearMonthDayAsMapFromStringDate(String date) {
        Map <String,String> map = new HashMap<>();
        map.put(YEAR, date.substring(0,4));
        map.put(MONTH, date.substring(4,6));
        if (date.length() == 8 ) {
            map.put(DAY, date.substring(6));
        }
        return map;
    }

	public static Map<String, Integer> getYearMonthDayAsMapFromStringDate(Date date) {
		Calendar calendar = Calendar.getInstance();
		calendar.setTime(date);
		Map<String, Integer> map = new HashMap<>();
		map.put(YEAR, calendar.get(Calendar.YEAR));
		map.put(MONTH, calendar.get(Calendar.MONTH) + 1);
		map.put(DAY, calendar.get(Calendar.DAY_OF_MONTH));
		return map;
	}

    public static String formatAS400Hour(BigDecimal decimalHour) {
        String hourString = String.valueOf(decimalHour).trim();
        String result = "";
        if (hourString.length() > 5) {
            String hour = hourString.substring(0,2);
            String minute = hourString.substring(2,4);
            String second = hourString.substring(4);
            result = (hour + ":" + minute + ":" +second);
        }
        return result;
    }

    public static String safeValueToMonthTr(Integer value){
        String month ="";
        switch(ObjectUtils.firstNonNull(value, 0)){
            case 1:
                month = "Ocak";
                break;
            case 2:
                month = "Şubat";
                break;
            case 3:
                month = "Mart";
                break;
            case 4:
                month = "Nisan";
                break;
            case 5:
                month = "Mayıs";
                break;
            case 6:
                month = "Haziran";
                break;
            case 7:
                month = "Temmuz";
                break;
            case 8:
                month = "Ağustos";
                break;
            case 9:
                month = "Eylül";
                break;
            case 10:
                month = "Ekim";
                break;
            case 11:
                month = "Kasım";
                break;
            case 12:
                month = "Aralık";
                break;
        }
        return month;
    }


    public static String formatBigDecimalForDocumentWithZero(BigDecimal currency) {
        NumberFormat bigdecimalFormat = NumberFormat.getInstance(Locale.GERMAN);
        bigdecimalFormat.setMaximumFractionDigits(2);
        bigdecimalFormat.setMinimumFractionDigits(2);
        if (currency == null || currency.compareTo(BigDecimal.ZERO) == 0) {
            return "0.00";
        } else {
            return bigdecimalFormat.format(currency.doubleValue());
        }
    }

    /**
     * Input olarak verilen string ifadenin format olarak verilen dateFormat'a uygunluğu kontrol edilir
     * @param dateFormat
     * @param value
     * @return
     */
    public static boolean isGivenStringValidWithDateFormat(String dateFormat, String value) {
        LocalDateTime ldt = null;
        DateTimeFormatter fomatter = DateTimeFormatter.ofPattern(dateFormat, Locale.ENGLISH);

        try {
            ldt = LocalDateTime.parse(value, fomatter);
            String result = ldt.format(fomatter);
            return result.equals(value);
        } catch (DateTimeParseException e) {
            try {
                LocalDate ld = LocalDate.parse(value, fomatter);
                String result = ld.format(fomatter);
                return result.equals(value);
            } catch (DateTimeParseException exp) {
                try {
                    LocalTime lt = LocalTime.parse(value, fomatter);
                    String result = lt.format(fomatter);
                    return result.equals(value);
                } catch (DateTimeParseException e2) {
                    // Debugging purposes
                    //e2.printStackTrace();
                }
            }
        }

        return false;
    }

    /**
     * Map exchange type for P_URUN_HYT_TEMINAT
     *
     * @param exchangeType
     * @return
     */
    public static Integer mapExchangeType(Integer exchangeType) {
        if (exchangeType == EXCHANGE_TYPE_TRY) {
            return BENIFIT_EXCHANGE_TRY;
        } else {
            return BENEFIT_EXCHANGE_OTHER;
        }
    }

    public static Integer mapExchangeTypeToInteger(String exchangeType) {
        if (exchangeType.equals(POLICY_EXCHANGE_TYPES.get(1))) {
            return EXCHANGE_TYPE_TRY;
        } else if (exchangeType.equals(POLICY_EXCHANGE_TYPES.get(2))) {
            return EXCHANGE_TYPE_USD;
        } else if (exchangeType.equals(POLICY_EXCHANGE_TYPES.get(3))) {
            return EXCHANGE_TYPE_EURO;
        } else{
            throw new MafAkbankRuntimeException("Döviz alanı için beklenmeyen bir değer geldi.");
        }
    }

    public static <T> boolean containsUnique(List<T> list){
        Set<T> set = new HashSet<>();

        for (T t: list){
            if (!set.add(t))
                return false;
        }

        return true;
    }

    public static boolean isCharEmpty(char ch) {
        if (ch == ' ' || ch == '\t' || ch == '\r' || ch == '\n' || Character.isWhitespace(ch)) {
            return true;
        }else {
            return false;
        }
    }

    public static String getDateSeperately(String startDate, String endDate) throws ParseException{

        DateTimeFormatter formatter = DateTimeFormatter.ofPattern("dd/MM/yyyy");
        LocalDate startDateLocal = LocalDate.parse(startDate, formatter);
        LocalDate endDateLocal = LocalDate.parse(endDate, formatter);
        Period diff = Period.between(startDateLocal, endDateLocal);

        String policyPeriod = (diff.getYears() == 0 ? "" : diff.getYears() + " YIL ")
                + (diff.getMonths() == 0 ? "" : diff.getMonths() + " AY ")
                + (diff.getDays() == 0 ? "" : diff.getDays() + " GÜN ");
        return policyPeriod;
    }

    public static String getStringFromDate(Date date) {
        if(date != null) {
            return MafUtils.formatDate(date, "yyyyMMdd");
        } else {
            return "";
        }
    }

    public static String getStringFromDate(Date date,String format) {
        if(date != null) {
            return MafUtils.formatDate(date, format);
        } else {
            return "";
        }
    }

    public static Integer formatAS400Date(LocalDate date) {
        String parseStringFromLocalDate = parseStringFromLocalDate(date,YYYY_MM_DD);
        return Integer.valueOf(parseStringFromLocalDate);
    }


    public static Date getStartOfDay(Date date) {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        int year = calendar.get(Calendar.YEAR);
        int month = calendar.get(Calendar.MONTH);
        int day = calendar.get(Calendar.DATE);
        calendar.set(year, month, day, 0, 0, 0);
        return calendar.getTime();
    }

    public static Date getEndOfDay(Date date) {
        Calendar calendar = Calendar.getInstance();
        calendar.setTime(date);
        int year = calendar.get(Calendar.YEAR);
        int month = calendar.get(Calendar.MONTH);
        int day = calendar.get(Calendar.DATE);
        calendar.set(year, month, day, 23, 59, 59);
        return calendar.getTime();
    }

    public static Date getLastWeekFirstDay(Date date) {

        /* Pazartesi gunu olarak gelindiginde Gecen haftanın ilk gununu doner*/
        Calendar cal = Calendar.getInstance();
        cal.setTime(date);
        cal.set(Calendar.DAY_OF_WEEK,Calendar.MONDAY);
        cal.add(Calendar.DAY_OF_WEEK,-7);

        cal.set(Calendar.HOUR_OF_DAY,0);
        cal.set(Calendar.MINUTE,0);
        cal.set(Calendar.SECOND,0);
        cal.set(Calendar.MILLISECOND,0);

        return cal.getTime();
    }


    public static Date getLastWeekLastDay(Date date) {

        /* Pazartesi gunu olarak gelindiginde Gecen haftanın son gununu doner*/

        Calendar cal = Calendar.getInstance();
        cal.setTime(date);
        cal.add(Calendar.DAY_OF_WEEK,-1);

        cal.set(Calendar.HOUR_OF_DAY,23);
        cal.set(Calendar.MINUTE,59);
        cal.set(Calendar.SECOND,59);
        cal.set(Calendar.MILLISECOND,0);

        return cal.getTime();
    }

    public static boolean isMonday(Date date) {

        Calendar cal = Calendar.getInstance();
        cal.setTime(date);

        return cal.get(Calendar.DAY_OF_WEEK) == Calendar.MONDAY;
    }

    public static Date getYesterday() {
		return addDaysToToday(-1);
	}

    public static Date addMonthsToToday(int addedMonth) {
        Calendar c = Calendar.getInstance();
        c.add(Calendar.MONTH, addedMonth);
        return c.getTime();
    }

    public static Date addDaysToToday(int addedDay) {
        Calendar c = Calendar.getInstance();
        c.add(Calendar.DAY_OF_MONTH, addedDay);
        return c.getTime();
    }

    public static Object getKeyFromValue(Map hm, Object value) {
        for (Object o : hm.keySet()) {
            if (hm.get(o).equals(value)) {
                return o;
            }
        }
        return null;
    }

    public static LocalDate getPreviousRequiredDayForGivenDate(LocalDate date,DayOfWeek dayOfWeek){
        return date.with( TemporalAdjusters.previous( dayOfWeek ) ) ;
    }

    public static String getFormattedDateStr(LocalDate date, DateTimeFormatter formatter) {
        return date.format(formatter);
    }

    public static boolean isStringNumberEmpty(String value) {
        return value == null || value.length() == 0 || value.equals("0");
    }

    public static LocalDate getLocalDateFromFormattedStr(String date, DateTimeFormatter formatter) {
        return LocalDate.parse(date, formatter);

    }

    public static LocalDate addYear(LocalDate startDate, Integer year) {
        return startDate.plusYears(year);
    }

    public static Integer yearDifference(LocalDate dateStart, LocalDate dateEnd) {
        return (int)dateStart.until(dateEnd, ChronoUnit.YEARS);
    }

    public static Long yearDifference(Date prev, Date next) {
        return ChronoUnit.YEARS.between(getLocalDateFromDate(prev), getLocalDateFromDate(next));
    }

    public static int yearDifference(String startDate, String endDate, String formatPatern ) {
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(formatPatern);
        LocalDate start = LocalDate.parse(startDate, formatter);
        LocalDate end = LocalDate.parse(endDate, formatter);
        long yearsDelta = start.withDayOfYear(1).until(end.withDayOfYear(1), ChronoUnit.YEARS);
        return (int) yearsDelta ;
    }

    public static String mapCurrencyTypeToString(Integer currencyType) {
        if (currencyType.equals(EXCHANGE_TYPE_TRY)) {
            return CURRENCY_TYPE_TRY;
        } else if (currencyType.equals(EXCHANGE_TYPE_USD)) {
            return CURRENCY_TYPE_USD;
        } else if (currencyType.equals(EXCHANGE_TYPE_EURO)) {
            return CURRENCY_TYPE_EURO;
        } else{
            throw new RTBusinessException("Döviz alanı için beklenmeyen bir değer geldi.");
        }
    }

    public static BigDecimal getCreditCardTypeNumber(String creditCardType) {
        switch (creditCardType) {
            case "Visa":
                return BigDecimal.valueOf(1);
            case "MasterCard":
                return BigDecimal.valueOf(2);
            case "Eurocard":
                return BigDecimal.valueOf(4);
            default:
                return BigDecimal.ZERO;
        }
    }

    public static void unAuthorizedPageSizeValidation(int pageSize) {
        if(env.getProperty(BES_AUTHORIZED_PAGE_SIZE_MAX_LIMIT)!=null && pageSize>=Integer.valueOf(env.getProperty(BES_AUTHORIZED_PAGE_SIZE_MAX_LIMIT))){
            throw new RTBusinessException(TRANSACTION_COULD_NOT_BE_PROCESSED);
        }
    }

    public static  void checkSearchCriteriaValidation(Object object) {
        boolean empty=Boolean.TRUE;
        for (Field f : object.getClass().getDeclaredFields()) {
            f.setAccessible(true);
            try {
                if (f.get(object) != null && !"".equals(String.valueOf(f.get(object)))&& !" ".equals(String.valueOf(f.get(object))))
                {
                    empty=Boolean.FALSE;
                    break;
                }
            } catch (Exception e) {
                logger.error(e.getMessage(), e);
            }
        }
        if(empty){
            throw new RTBusinessException(AT_LEAST_ONE_CRITERIA_SHOULD_ADD);
        }
    }
    public static void setEnvironment(Environment env) {
        MafUtils.env = env;
    }

    public static  void checkRowCountAndThrowNotAddException(int rowCount,String enviromentVariable) {
        if(enviromentVariable!=null && env.getProperty(enviromentVariable)!=null && rowCount>=Integer.valueOf(env.getProperty(enviromentVariable))  ){
            throw new RTBusinessException(TRANSACTION_COULD_NOT_BE_PROCESSED_TURKISH);
        }
    }

    public static boolean isIdentityNumberLengthValid(String identityNumber) {
        return !isEmptyOrNullTrim(identityNumber) && Arrays.asList(VALID_TAX_LENGTH, VALID_TURKEY_IDENTITY_LENGTH, VALID_BLUE_CARD_LENGTH).contains(identityNumber.length());
    }

	public static boolean isValidIdentity(String identityNumber) {
		try {
			int totalOdd = 0;
			int totalEven = 0;

			for (int i = 0; i < 9; i++) {
				int val = Integer.valueOf(identityNumber.substring(i, i + 1));

				if (i % 2 == 0) {
					totalOdd += val;
				} else {
					totalEven += val;
				}
			}

			int total = totalOdd + totalEven + Integer.valueOf(identityNumber.substring(9, 10));
			int lastDigit = total % 10;

			if (identityNumber.substring(10).equals(String.valueOf(lastDigit))) {
				int check = (totalOdd * 7 - totalEven) % 10;

				if (identityNumber.substring(9, 10).equals(String.valueOf(check))) {
					return true;
				}
			}
		} catch (Exception e) {
			return false;
		}

		return false;
	}

	public static String getStringFromElement(Element e) {

        TransformerFactory transFactory = TransformerFactory.newInstance();
        Transformer transformer = null;
        try {
            transformer = transFactory.newTransformer();
            StringWriter buffer = new StringWriter();
            transformer.setOutputProperty(OutputKeys.OMIT_XML_DECLARATION, "yes");
            transformer.transform(new DOMSource(e),
                    new StreamResult(buffer));
            String str = buffer.toString();
            return str;

        } catch (TransformerConfigurationException e1) {
            e1.printStackTrace();
        } catch (TransformerException e1) {
            e1.printStackTrace();
        }
        return null;
    }

    public static boolean isIpAddressValid(String clientIpAddress) {
        return InetAddressValidator.getInstance().isValid(clientIpAddress);
    }

    public static boolean isValidPhoneNumber(Long number) {
        return !MafUtils.isEmpty(number) && number.toString().length() > 9;
    }

	public static String formatPhoneNumberLeadingZeros(String phoneNumber) {
		if (!isEmpty(phoneNumber) && phoneNumber.length() == PHONE_NUMBER_LENGTH_TWELVE && phoneNumber.startsWith(DOUBLE_ZERO)) {
			return phoneNumber.replaceFirst(DOUBLE_ZERO, NINETY);
		}
		return phoneNumber;
	}

	/**
	 * Gönderilen textte süslü parantez içindeki dinamik string'i istenilen text ile replace eder.
	 * @param dynamicText
	 * @param params
	 * @return {@link String}
	 */
	public static String replaceCurlyBraces(String dynamicText, String... params) {
		for (int i = 0; i < params.length; i++) {
			String replace = null;
			try {
				replace = dynamicText.substring(dynamicText.indexOf(CURLY_BRACES_START), dynamicText.indexOf(CURLY_BRACES_END) + 1);
			} catch (Exception e) {
				continue;
			}
			dynamicText = dynamicText.replace(replace, params[i]);
		}
		return dynamicText;
	}

    /**
     * XML objesini, String'e dönüştürmek amacıyla olusturulmustur.
     *
     * @param xmlObj
     * @param c
     * @return
     */
    public static String parseStringFromXml(Object xmlObj, Class c) {
        try (StringWriter out = new StringWriter();) {
            if (xmlObj == null) {
                return "";
            }
            JAXBContext context = JAXBContext.newInstance(c);
            Marshaller marshaller = context.createMarshaller();
            marshaller.setProperty(Marshaller.JAXB_FORMATTED_OUTPUT, true);
            QName qName = new QName(xmlObj.getClass().getName());
            JAXBElement<Object> root = new JAXBElement<>(qName, c, xmlObj);
            marshaller.marshal(root, out);
            return out.toString();

        } catch (Exception e) {
            e.printStackTrace();
            logger.error("Error occured about parseStringFromXml. JAXBException: {}", e.getMessage());
        }
        return "";
    }

    public static BigDecimal getHourMinuteSecondFromLocalDateTime(LocalDateTime localDateTime,DateTimeFormatter formatter){
        return new BigDecimal(localDateTime.format(formatter));
    }

    public static String replaceTextContent(String dynamicText,HashMap<String,String> params){
        for (Map.Entry<String,String> entry:params.entrySet()){
            dynamicText=dynamicText.replace(entry.getKey(),entry.getValue());
        }
        return dynamicText;
    }

    public static String replaceTextContentWithParenthesis(String dynamicText,HashMap<String,String> params){
        for (Map.Entry<String,String> entry:params.entrySet()){
            String key = entry.getKey();
            if (!entry.getKey().contains("{") && !entry.getKey().contains("}")){
                key = String.format("{%s}", entry.getKey());
            }
            dynamicText=dynamicText.replace(key,entry.getValue());
        }
        return dynamicText;
    }

    public static String replaceTurkishCharacters(String parameter) {
        parameter = parameter.replaceAll("ü", "u");
        parameter = parameter.replaceAll("ç", "c");
        parameter = parameter.replaceAll("ğ", "g");
        parameter = parameter.replaceAll("ş", "s");
        parameter = parameter.replaceAll("ı", "i");
        parameter = parameter.replaceAll("ö", "o");
        parameter = parameter.replaceAll("Ü", "U");
        parameter = parameter.replaceAll("Ç", "C");
        parameter = parameter.replaceAll("Ğ", "G");
        parameter = parameter.replaceAll("Ş", "S");
        parameter = parameter.replaceAll("İ", "I");
        parameter = parameter.replaceAll("Ö", "O");
        parameter = parameter.replaceAll(" ", "");
        return parameter;
    }
    public static java.sql.Time getSystemTime(Date date) {
        java.sql.Time nt =	new java.sql.Time(date.getHours(),date.getMinutes(),date.getSeconds());
        return nt;
    }

    /**
     * MAF MESSAGE tablosu için birden fazla alan setlenebilir.
     * Message contenti tabloya "{value} test {value} test {value}." örneği gibi
     * sıralı bir şekilde aynı değer set edilmesi yeterlidir.
     * @param mafMessage
     * @param args
     * @return
     */
    public static String loadMafMessage(String mafMessage, String regexValue, String... args) {
        String regex = "\\{" + regexValue + "}";
        final String[] message = {mafMessage};
        Arrays.asList(args).forEach(e -> {
            try {
                message[0] = message[0].replaceFirst(regex, e);
            } catch (Exception ex) {
                logger.warn("loadMafMessage " + ex.getMessage());
            }
        });

        return message[0];
    }

    public static String replaceMafMessage(String mafMessage, String regex, String arg) throws MafSystemException {
        return replaceMafMessage(mafMessage, Collections.singletonList(regex), Collections.singletonList(arg));
    }

    /**
     * Mesaj içeriğini parametrik alan ismine göre değiştirilmesini sağlar
     * Mesaj içeriği  "{value1} test {value2} test {value3}." örneği gibi
     *
     * @param mafMessage
     * @param regexList
     * @param argList
     * @throws MafSystemException
     * if list sizes are different
     * @return The resulting {@code String}
     */
    public static String replaceMafMessage(String mafMessage, List<String> regexList, List<String> argList) throws MafSystemException {
        if(regexList.size() != argList.size())
        {
            throw new MafSystemException("replaceMafMessage regex ve arg listelerin size'ları farklı olamaz");
        }
        String regex;
        String resultText = mafMessage;
        for(int i=0; i<regexList.size(); i++)
        {
            try {
                regex = "\\{" + regexList.get(i) + "}";
                resultText = resultText.replaceFirst(regex,argList.get(i));
            } catch (Exception e) {
                logger.warn("replaceMafMessage " + e);
            }
        }
        return resultText;
    }

    public static String replaceTextParameter(String text, String regex, String param) throws MafSystemException {
        return replaceMafMessage(text, Collections.singletonList(regex), Collections.singletonList(param));
    }

    /**
     * Formats big decimal value with respect to provided pattern.
     * ex:
     * value= 257657.174  pattern= "###,###.###" decimalSeparator '.'  and  groupingSeperator ',' will result  257,657.174
     * value= 257657.174  pattern= "###,###.###" decimalSeparator ','  and  groupingSeperator '.' will result  257.657,174
     * value= 257657.1742 pattern= "###,###.##"  decimalSeparator ','  and  groupingSeperator '.' will result  257.657,17
     * value= 257657.1766 pattern= "###,###.##"  decimalSeparator ','  and  groupingSeperator '.' will result  257.657,18
     *
     * @param value
     * @param pattern
     * @param decimalSeparator set '.' or ',' for output format
     * @param groupingSeperator '.' or ',' for output format
     * @return formatted String
     */
    public static String BigDecimalFormatter(BigDecimal value, String pattern, Character decimalSeparator, Character groupingSeperator)
    {
        DecimalFormatSymbols decimalFormatSymbols =  new DecimalFormatSymbols(Locale.getDefault());
        decimalFormatSymbols.setDecimalSeparator(decimalSeparator);
        decimalFormatSymbols.setGroupingSeparator(groupingSeperator);
        DecimalFormat myFormatter = new DecimalFormat(pattern,decimalFormatSymbols);
        return myFormatter.format(value);
    }

    public static <T extends Number> boolean validateLength(T input, int length) {
        return input != null && input.toString().length() < length;
    }

    public static <T,R> R checkNullAndApplyFunction(T input, Function<T,R> output){
        return input == null ? null : output.apply(input);
    }

    public static <T,R> R checkNullAndApplyFunction(Optional<T> input, Function<T,R> output){
        return !input.isPresent() ? null : output.apply(input.get());
    }

    public static int getBooleanValue(Boolean value){
        return value != null && value ? 1 : 0;
    }

    public static Integer convertBigDecimalToPercent(BigDecimal value) {
        return value.multiply(BigDecimal.valueOf(100)).intValue();
    }

    public static BigDecimal bigDecimalAdder(BigDecimal... values) {
        return Arrays.asList(values).stream().reduce(BigDecimal.ZERO, BigDecimal::add);
    }

    public static String bigDecimalNumberFormater(BigDecimal number,Integer minDigits,Integer maxDigitis ){
        NUMBER_FORMAT.setMaximumFractionDigits(maxDigitis);
        NUMBER_FORMAT.setMinimumFractionDigits(minDigits);
        return NUMBER_FORMAT.format(number);
    }

    public static String textCapitalizeFully(String input){
        Locale locale = new Locale("tr","TR");
        input=input.toLowerCase(locale);
        String[] inputArray = input.split(" ");
        String output = new String();
        for (String s:inputArray) {
            output+=s.substring(0,1).toUpperCase(locale)+s.substring(1)+" ";
        }
        return output;
    }

    /**
     * As400'ten saat dakika saniye değerinin uzunluğu 6'dan küçükse 6'ya ulaşınca kadar başına 0 eklenir.
     * @param time
     * @return {@link String}
     */
	public static String completeAs400Time(BigDecimal time) {
		if (time != null) {
			String timeString = String.valueOf(time);
			if (timeString.length() < 6) {
				while (timeString.length() != 6) {
					timeString = "0" + timeString;
				}
			}
			return timeString.substring(0, 2) + ":" + timeString.substring(2, 4) + ":" + timeString.substring(4, 6);
		}
		return null;
	}

    public static LocalDate convertLocalDate(Date date){
        return date.toInstant().atZone(ZoneId.systemDefault()).toLocalDate();
    }

    public static Date convertDate(LocalDate localDate) {
        return Date.from(localDate.atStartOfDay(ZoneId.systemDefault()).toInstant());
    }

    public static boolean allCharactersSame(String s)
    {
        int n = s.length();
        for (int i = 1; i < n; i++)
            if (s.charAt(i) != s.charAt(0))
                return false;

        return true;
    }

	public static Date addDays(Date date, int day)
	{
	    Calendar cal = Calendar.getInstance();
	    cal.setTime(date);
	    cal.add(Calendar.DATE, day);
	    return cal.getTime();
	}

	public static Date addMonths(Date date, int month)
	{
	    Calendar cal = Calendar.getInstance();
	    cal.setTime(date);
	    cal.add(Calendar.MONTH, month);
	    return cal.getTime();
	}

	public static Date addSeconds(Date date, int second) {
	    Calendar cal = Calendar.getInstance();
	    cal.setTime(date);
	    cal.add(Calendar.SECOND, second);
	    return cal.getTime();
	}

	public static Date setTimeToBegining(Date date) {
	    Calendar cal = Calendar.getInstance();
	    cal.setTime(date);
	    cal.set(Calendar.HOUR, 0);
		cal.set(Calendar.MINUTE, 0);
		cal.set(Calendar.SECOND, 0);
	    return cal.getTime();
	}

    /**
     * [gün,ay,yıl] olarak iki tarih arasındaki farkı getirir
     * @param date
     * @param anotherDate
     * @return
     */
	public static int[] calculateDateDifference(Date date, Date anotherDate) {
        LocalDate localDate = getLocalDateFromDate(date);
        LocalDate localAnotherDate = getLocalDateFromDate(anotherDate);
        Period between = Period.between(localDate, localAnotherDate);

        return new int[]{between.getDays(), between.getMonths(), between.getYears()};
    }

    /**
     * Seçili tarih için saat bilgisini 24 saat formatı ile getirir.
     * @param date
     * @return
     */
    public static int getHourOfDate(Date date) {
        return date.toInstant().atZone(ZoneId.systemDefault()).getHour();
    }

    public static String getStringFromClass(Object object)
    {
        StringWriter stringWriter = new StringWriter();
        JAXB.marshal(object, stringWriter);
        return stringWriter.toString();
    }

	public static String removeInvalidCharacter(String inputValue) {
        return !isEmpty(inputValue) ? inputValue.replaceAll(REGEX_INVALID_CHARACTER_FOR_STRING_INPUT, "") : StringUtils.EMPTY;
    }

    /**
     * Check nullable of any element in list
     *
     * @param values List elements one by one
     * @param <T>
     * @return If there is null object in list return Optional.empty() else return Optional<List<T>>
     */
    public static <T> Optional<List<T>> getOptionalNullableList(T... values) {
        for (T value: values) {
            if(!Optional.ofNullable(value).isPresent()) {
                return Optional.empty();
            }
        }
        return Optional.of(Arrays.asList(values));
    }

    /**
     * Parse the date due to format
     *
     * @param dateAsString The date as String
     * @param format Format as String
     * @return Parsed date
     */
    public static Date mapStringToDate(String dateAsString, String format) {
        DateFormat formatter = new SimpleDateFormat(format);
        Date date = null;
        try {
            date = formatter.parse(dateAsString);
            logger.debug("date: {}", date);
        } catch (Exception e) {
            logger.warn("Exception: [{}]", e);
        }
        return date;
    }

    /**
     * Get non empty optional list
     *
     * @param values String values
     * @return Optional<List<String>>
     */
    public static Optional<List<String>> getNonEmptyOptionalList(String... values) {
        for (String value: values) {
            if(StringUtils.isEmpty(value)) {
                return Optional.empty();
            }
        }
        return Optional.of(Arrays.asList(values));
    }

    /**
     * Checks value parameter against null. If it is present ifPresent will be consumed with object itself.
     * If value is null, ifNotPresent will be consumed with logMessage for logging purpose.
     * Also returns value itself if it is present, otherwise null.
     *
     * @param value A value which will be checked against null
     * @param ifPresent A consumer which will be consumed if value is present
     * @param ifNotPresent A consumer which will be consumed if value is not present
     * @param logMessage A message for logging purpose when ifNotPresent is consumed
     * @param <T> Type of array values
     * @return value if it is present, otherwise null.
     */
    public static <T> T ifNullable(T value, Consumer<T> ifPresent, Consumer<String> ifNotPresent, String logMessage) {
        if (value == null) {
            StringBuilder logMessageBuilder = new StringBuilder(logMessage).append(" - ").append("value is null");
            ifNotPresent.accept(logMessageBuilder.toString());
            return null;
        }
        ifPresent.accept(value);
        return value;
    }

    /***
     * Checks list against null and empty. If it is present, ifNotEmpty will be consumed with list itself.
     * If list is null or empty, ifNullOrEmpty will be consumed with logMessage for logging purpose.
     * Also returns list itself if it is not empty, otherwise new empty list
     *
     * @param list A list which will be checked against null and empty
     * @param ifNotEmpty A consumer which will be consumed if list is not empty
     * @param ifNullOrEmpty A consumer which will be consumed if null or empty
     * @param logMessage A message for logging purpose when ifNullOrEmpty is consumed
     * @param <T> type of list
     * @return list if it is present, otherwise new empty list
     */
    public static <T> List<T> ifEmptyList(List<T> list, Consumer<List<T>> ifNotEmpty, Consumer<String> ifNullOrEmpty, String logMessage) {
        if (list == null) {
            StringBuilder logMessageBuilder = new StringBuilder(logMessage).append(" - ").append("list is null");
            ifNullOrEmpty.accept(logMessageBuilder.toString());
            return new ArrayList<>();
        }
        if (list.isEmpty()) {
            StringBuilder logMessageBuilder = new StringBuilder(logMessage).append(" - ").append("list is empty");
            ifNullOrEmpty.accept(logMessageBuilder.toString());
            return list;
        }
        ifNotEmpty.accept(list);
        return list;
    }

    /***
     * Checks value against null and empty. If it is not empty ifNotEmpty will be consumed with value itself.
     * If it is null or empty, ifEmpty will be consumed with logMessage for logging purpose.
     * Also returns value itself
     * @param value A String value which will be checked against null and empty
     * @param ifNotEmpty A consumer which will be consumed if value is not empty
     * @param ifEmpty A consumer which will be consumed if value is empty
     * @param logMessage A message for logging purpose when ifEmpty is consumed
     * @return value itself
     */
    public static String ifNotEmpty(String value, Consumer<String> ifNotEmpty, Consumer<String> ifEmpty, String logMessage) {
        if (value == null) {
            StringBuilder logMessageBuilder = new StringBuilder(logMessage).append(" - ").append("value is null");
            ifEmpty.accept(logMessageBuilder.toString());
            return null;
        } else if (value.length() == 0) {
            StringBuilder logMessageBuilder = new StringBuilder(logMessage).append(" - ").append("value is empty");
            ifEmpty.accept(logMessageBuilder.toString());
            return value;
        }
        ifNotEmpty.accept(value);
        return value;
    }

    public static boolean isValidIdentityOrTaxNumber(String number) {
        return !isEmpty(number) && (isValidIdentity(number) || number.length() == BigDecimal.TEN.intValue());
    }

    public static boolean isValidLengthIdentityNumberAndBlueCard(String identityNumber){
        boolean result = false;
        if(identityNumber.length() >= 10 &&  identityNumber.length() <= 12){
            result = true;
        }
        return result;
    }

    public static String joinPolicyNumbersWithComma(List<String> policyList) {
        if (policyList.isEmpty()) {
            return StringUtils.EMPTY;
        } else if (policyList.size() > 1) {
            return String.join(", ", policyList);
        }

        return policyList.get(0);
    }

    /**
     * Compares two number and returns whether they are equal or not.
     *
     * @param number1 any number as string
     * @param number2 any number as string
     * @return boolean
     * @see BigDecimal#compareTo(BigDecimal)
     */
    public static boolean isNumberEquals(String number1, String number2) {
        return new BigDecimal(number1).compareTo(new BigDecimal(number2)) == 0;
    }

    public static List<Date> convertDateFromBigDecimal(List<BigDecimal> dates) {
        List<Date> datesList = new ArrayList<>();
        for(BigDecimal date : dates){

            int []dateArr = new int[3];
            if (date.compareTo(BigDecimal.ZERO) != 0) {
                String dateStr = date.toString();
                if (dateStr.length() >= 8) {
                    dateArr[0] = Integer.parseInt(dateStr.substring(4, 8));
                    dateArr[1] = Integer.parseInt(dateStr.substring(2, 4));
                    dateArr[2] = Integer.parseInt(dateStr.substring(0, 2));
                }
                else if (dateStr.length() == 7){
                    dateArr[0] = Integer.parseInt(dateStr.substring(3, 7));
                    dateArr[1] = Integer.parseInt(dateStr.substring(1, 3));
                    dateArr[2] = Integer.parseInt(dateStr.substring(0, 1));
                }
            }
            else if(date.compareTo(BigDecimal.ZERO) == 0 && dates.get(0).intValue() == 0){
                datesList.add(0, null);
                return datesList;
            }
            if(dateArr[0] != 0){
                datesList.add(convertToDate(dateArr[0],dateArr[1],dateArr[2]));
            }
            else{
                return datesList;
            }
        }
        return datesList;
    }

    /**
     * Triggers the consumer when values not found in keyValues
     * @param values values collection
     * @param keyFunction key function/method reference for collection value type
     * @param keyValues key values
     * @param notFoundKeyConsumer triggers consumer when values not found in keyValues
     * @param <K> type of index key
     * @param <V> type of collection values
     */
    public static <K, V> void uniqueIndexNotFound(Collection<V> values, Function<? super V, K> keyFunction, Collection<K> keyValues, Consumer<K> notFoundKeyConsumer) {
        for (K keyValue : keyValues) {
            if (values.stream().noneMatch(a -> keyValue.equals(keyFunction.apply(a)))) {
                notFoundKeyConsumer.accept(keyValue);
            }
        }
    }

    public static List<Date> getDatesBetween(Date startDate, Date endDate) {
        List<Date> datesInRange = new ArrayList<>();
        Calendar calendar = getCalendarWithoutTime(startDate);
        Calendar endCalendar = getCalendarWithoutTime(endDate);

        while (calendar.before(endCalendar)) {
            Date result = calendar.getTime();
            datesInRange.add(result);
            calendar.add(Calendar.DATE, 1);
        }

        return datesInRange;
    }

    public static Calendar getCalendarWithoutTime(Date date) {
        Calendar calendar = new GregorianCalendar();
        calendar.setTime(date);
        calendar.set(Calendar.HOUR, 0);
        calendar.set(Calendar.HOUR_OF_DAY, 0);
        calendar.set(Calendar.MINUTE, 0);
        calendar.set(Calendar.SECOND, 0);
        calendar.set(Calendar.MILLISECOND, 0);
        return calendar;
    }

    public static String getName(String fullName){
        return fullName.split(" (?!.* )")[0];
    }

    public static String getSurname(String fullName){
        return fullName.split(" (?!.* )")[1];
    }

    public static String padLeftZeros(String inputString, int length) {

        if (inputString.length() >= length) {
            return inputString;
        }
        StringBuilder sb = new StringBuilder();
        while (sb.length() < length - inputString.length()) {
            sb.append('0');
        }
        sb.append(inputString);

        return sb.toString();
    }

    public static String maskCreditCard(String cardNumber) {
        if (cardNumber == null || cardNumber.length() != 16) {
            return cardNumber;
        }
        String firstSixDigit = cardNumber.substring(6, 12);
        String firstFourDigit = firstSixDigit.substring(0,4);
        String secondTwoDigit = firstSixDigit.substring(4,6);
        String lastFourDigit = cardNumber.substring(12, 16);
        return (firstFourDigit + " " + secondTwoDigit + "** **** " + lastFourDigit);
    }
    public static String parseStringFromLocalDateTime(LocalDateTime dateTime, String format){
        DateTimeFormatter formatter = DateTimeFormatter.ofPattern(format);
        return dateTime.format(formatter);
    }
}

-------------------------------------------------------

 List<LifePaymentInfo> hay151LifePaymentInfoList = hay151Repository.getLifePaymentInfoList(
                    requestDto.getPrefix(), BigDecimal.valueOf(requestDto.getPolicyNo()),
                    requestDto.getStartDate(), requestDto.getEndDate());

            List<LifePaymentInfo> hay153LifePaymentInfoList = hay153Repository.getLifePaymentInfoList(
                    requestDto.getPrefix(), BigDecimal.valueOf(requestDto.getPolicyNo()),
                    requestDto.getStartDate(), requestDto.getEndDate());

            return Stream.of(hay151LifePaymentInfoList, hay153LifePaymentInfoList)
                    .flatMap(List::stream).distinct()
                    .collect(Collectors.toList());
					
---------------------------------------------------------------		


public interface Factory<S> {
	
	/**
	 * Creates an instance of type S
	 * @return an instance of S
	 */
	public S create();
	

}

package com.avivasa.maf.patterns.observer;

import java.util.Set;
import java.util.concurrent.ConcurrentHashMap;

public class ConcreteObservable<T> implements Observable <T> {

    private Set<Observer<T>> observers = ConcurrentHashMap.newKeySet();

    public void addObserver(Observer<T> o) {
	observers.add(o);
    }

    public void notifyObservers(T param) {
	for (Observer<T> obs : observers) {
	    obs.update(this, param);
	}
    }

    @Override
    public void removeObserver(Observer<T> o) {
	observers.remove(o);
    }
}


package com.avivasa.maf.patterns.observer;

public interface Observable <T> {

    public void addObserver(Observer<T> o);
    
    public void removeObserver(Observer<T> o);
    
    public void notifyObservers(T param);
}


package com.avivasa.maf.patterns.observer;

public interface Observer<T> {
    public void update(Observable<T> object, T data);
}


package com.avivasa.maf.patterns.strategy;

import java.util.Map;
import java.util.concurrent.ConcurrentHashMap;

/**
 * 
 * <p>
 * This class is a generic base implementation of the strategy factory selector.<br>
 * Factory design pattern describes how to delegate object creation to hide creation details.<br>
 * Strategy design pattern describes to use use different implementations of a method on different situtations.
 * 
 * <p>
 * Strategy selector helps to choose different strategy factories at runtime based on a Key <K>.
 * A strategy key can be any type that compliants with the requirements of a {@link java.util.Map} key.
 * 
 * <p>
 * A {@link com.avivasa.maf.patterns.strategy.StrategyFactory} 
 * must register itself in its 
 * {@link com.avivasa.maf.patterns.strategy.StrategyFactory#register()} 
 * method to a concrete implementation of this class by calling either 
 * {@link BaseStrategyFactorySelector#registerDefaultStrategyFactory(StrategyFactory)} 
 * or 
 * {@link BaseStrategyFactorySelector#registerStrategyFactory(Object, StrategyFactory)}.
 * 
 * @param <K> strategy factory key to identify a strategy factory
 * @param <F> concrete implementation of a {@link StrategyFactory}
 * 
 * @author isimsek
 */


public class BaseStrategyFactorySelector<K,F extends StrategyFactory<?>> {

	Map<K, F> strategyFactories = new ConcurrentHashMap<K, F>();

	F defaultStrategyFactory;

	/**
	 * <p>registers a strategy factory to this strategy factory selector
	 * @param strategyKey a key to uniquely identify a strategy factory
	 * @param factory a strategy factory
	 */
	public void registerStrategyFactory(K strategyKey, F factory) {
		strategyFactories.put(strategyKey, factory);
	}

	/**
	 * registers the default strategy factory. 
	 * This factory will be returned if the given key K couldnt be found in registered factories
	 * @param factory a strategy factory to be used as default
	 */
	public void registerDefaultStrategyFactory(F factory) {
		defaultStrategyFactory = factory;
	}

	/**
	 * is used to get a strategy factory.
	 * @param strategyKey a key to uniquely identify a strategy factory
	 * @return registered strategy factory with given key. If there is no registered factory with this key or the key is null
	 * than returns the default strategy factory.
	 */
	public F getStrategyFactory(K strategyKey) {
		
		if (strategyKey!=null && strategyFactories.containsKey(strategyKey)) {
			return strategyFactories.get(strategyKey);
		}
		return defaultStrategyFactory;
	}

}

package com.avivasa.maf.patterns.strategy;

import com.avivasa.maf.patterns.factory.Factory;

/**
 * 

 *
 *This interface is a base description of a strategy pattern object factory
 *
 * @param <S> generic Type to be created
 * 
 * @author isimsek
 */
public interface StrategyFactory<S> extends Factory<S> {

	/**
	 * registers the created concrete StrategyFactory to a strategy factory selector registry.
	 * 
	 * @see com.avivasa.maf.patterns.strategy.BaseStrategyFactorySelector
	 */
	public void register();

}


package com.avivasa.maf.service.individual.selfservice.enums;

import com.avivasa.maf.service.individual.selfservice.model.SendPensionExitDocumentModelDto;
import com.avivasa.maf.util.MafUtils;
import lombok.AllArgsConstructor;
import lombok.Getter;
import lombok.NoArgsConstructor;
import org.apache.commons.lang.StringUtils;
import java.util.Arrays;
import java.util.List;
import java.util.stream.Collectors;

/**
 *     TRANSFER_NOTIFICATION_LIST,//Aktarım Bildirim Cetveli
 *     TRANSFER_INFO_FORM,//Aktarım Bilgi Formu
 *     TRANSFER_DEMAND_FORM;//Aktarım Talep Formu
 *
 *
 *     TRANSFER_NOTIFICATION_LIST,
 * 	   TRANSFER_INFO_FORM,
 * 	   TRANSFER_DEMAND_FORM;
 */

@AllArgsConstructor
@NoArgsConstructor
@Getter
public enum TransferDocumentModelEnum {

	TRANSFER_INFO_FORM(1,
			        "Aktarım Bilgi Formu",
			"E{contractNo} Aktarım Bilgi Formu"),

	TRANSFER_DEMAND_FORM(2,
			        "Aktarım Talep Formu",
			"E{contractNo} Aktarım Talep Formu"),

	TRANSFER_NOTIFICATION_LIST(3,
					"Aktarım Bildirim Cetveli",
			"E{contractNo} Aktarım Bildirim Cetveli"),

	ACCOUNT_COMBINE_DEMAND_FORM(4,
			        "Hesap Birleştirme Talep Formu",
			"E{contractNo} Hesap Birleştirme Talep Formu"),

	ACCOUNT_COMBINE_NOTIFICATION_LIST(5,
			        "Hesap Birleştirme Bildirim Cetveli",
			"E{contractNo} Hesap Birleştirme Bildirim Cetveli"),

	ACCOUNT_COMBINE_DEMAND_FORM_FOR_IGES(6,
			"Birikimlerin Transferi Talep Formu",
			"E{contractNo} Birikimlerin Transferi Talep Formu"),

	ACCOUNT_COMBINE_NOTIFICATION_LIST_FOR_IGES(7,
			"Birikimlerin Transferi Bildirim Cetveli",
			"E{contractNo} Birikimlerin Transferi Bildirim Cetveli"),

	TRANSFER_EMPTY(8,"","");

	private Integer key;
	private String name;
	private String attachmentName;

	public static TransferDocumentModelEnum findDocumentWithKey(Integer key){
	   return Arrays.stream(TransferDocumentModelEnum.values()).
			   filter(val->val.key==key).
			   findFirst().
			   orElse(TRANSFER_EMPTY);
	}

	public static String getAttachmentName(Integer key) {
		String attachmentName =findDocumentWithKey(key).getAttachmentName();
		return attachmentName!=null?attachmentName:StringUtils.EMPTY;
	}

	public static boolean hasTransferDocument(List<SendPensionExitDocumentModelDto> exitDocuments){

		List<String> documentKeyList = exitDocuments.stream().
				filter(a->a.getIsTransfer()).
				map(b->findDocumentWithKey(b.getDocumentKey()).getName()).
				collect(Collectors.toList());

		if(MafUtils.isEmpty(documentKeyList)){
			return false;
		}

		return true;
	}

	public static String getTransferDocumentNameInfo(List<SendPensionExitDocumentModelDto> exitDocuments){

		if(!hasTransferDocument(exitDocuments)){
			return StringUtils.EMPTY;
		}

		List<String> documentKeyList = exitDocuments.stream().
				                        filter(a->a.getIsTransfer()).
				                        map(b->findDocumentWithKey(b.getDocumentKey()).getName()).
										collect(Collectors.toList());



		StringBuilder documentName = new StringBuilder();

		for (String docName :documentKeyList) {
			documentName.append(docName);
			documentName.append(" , ");
		}

		documentName.delete(documentName.length()-3, documentName.length()) ;


		return documentName.toString();
	}
}
						
					
















