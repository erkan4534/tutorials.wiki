# Giriş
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