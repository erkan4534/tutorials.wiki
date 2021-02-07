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