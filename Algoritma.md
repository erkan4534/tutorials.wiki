[String'i tersde yazdırma](#revers-string)

[RecursionFactorial](#RecursionFactorial)

[findDuplicateChars](#findDuplicateChars)

[Verilen dizide İkici büyüğü bulma algoritması](#printTwoMaxNumber)

[AsalSayilar](#AsalSayilar)


###### revers-string
### <b>`String'i tersde yazdırma.`</b>

```java
public class TersdenYazdirma {

	public static void main(String[] args) {
		
		String text="erkan";
		
		StringBuffer buffer = new StringBuffer();
		
		for (int i = 0; i < text.length(); i++) {
			
			buffer.append(text.charAt((text.length()-1)-i));

		}
		
		System.out.println(buffer.toString());	
		
	}	
}

```
***
#### RecursionFactorial

```java
public class RecursionFactorial {
  
	
	static int factorial(int n){
		
		if(n==0){
			return 1;
		}
		
		return n*factorial(n-1);
		
	}
	
	
	public static void main(String[] args) {
		
		System.out.println(factorial(5));
		
	}
}


```
***
### findDuplicateChars

```java

	private void findDuplicateChars(String str) {

		Map<Character, Integer> mapStr = new HashMap<Character, Integer>();
		char[] chrs = str.toCharArray();

		for (char c : chrs) {
			if (mapStr.containsKey(c)) {
				mapStr.put(c, mapStr.get(c) + 1);
			} else {
				mapStr.put(c, 1);
			}
		}

		System.out.println("Letter Count");
		mapStr.entrySet().stream().filter(map -> map.getValue() > 1).forEach(key -> {
			System.out.println(key.getKey()+"      "+key.getValue());
		});
	}

	public static void main(String[] args) {
		DuplicateCharsInString dcs = new DuplicateCharsInString();
		dcs.findDuplicateChars("Andamaan");
	}
```

***
###### printTwoMaxNumber
### <b>`Verilen dizide İkici büyüğü bulma algoritması`</b>
```java

public class Maxtwo {

	private void printTwoMaxNumber(int[] num) {

		int maxOne=0; int maxTwo=0;
		
		for (int i : num) {
			
			if(i>maxOne){
				maxTwo=maxOne;
				maxOne=i;
			}
			
			else if(maxTwo<i){
				maxTwo=i;
			}
			
		}
		
		System.out.println("maxOne: "+maxOne+" maxTwo: "+maxTwo);
		
	}

	public static void main(String[] args) {
		int num[] = { 5, 34, 78, 2, 45, 1, 99, 23,3,79 };
		Maxtwo mx = new Maxtwo();
		mx.printTwoMaxNumber(num);

	}

}

```
***
### AsalSayilar 
```java

public class AsalSayilar {

	public static void main(String[] args) {

		@SuppressWarnings("resource")
		Scanner scanner = new Scanner(System.in);

		System.out.println("Bir Sayı Giriniz : ");

		boolean asal = true;

		int sayi = scanner.nextInt();

		if (sayi <= 1)

			System.out.println("1 den büyük pozitif tam sayılar asal olabilir ");

		else {

			for (int i = 2; i < sayi; i++) {

				int kalan = sayi % i;

				if (kalan == 0) {

					asal = false;

					break;

				}

			}

			if (asal) {

				System.out.println("Girdiğiniz Sayi Asal Sayıdır… ");

			} else {

				System.out.println("Girdiğiniz Sayi Asal Degildir… ");

			}

		}

	}

}

```