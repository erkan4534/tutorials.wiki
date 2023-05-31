[Stringi tersden yazdırma](#Stringi-tersden-yazdırma)

[Recursion Factorial](#Recursion-Factorial)

[Find Duplicate Chars](#Find-Duplicate-Chars)

[Verilen dizide ikici büyüğü bulma algoritması (Print Two Max Number)](#Verilen-dizide-ikici-büyüğü-bulma-algoritması)

[Asal Sayilar](#Asal-Sayilar)

[Find Middle Index](#Find-Middle-Index)

[Find Max Value](#Find-Max-Value)

## Stringi tersden yazdırma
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

```java
public class TersdenYazdirma {

    public static void main(String[] args) {

        String input = "erkan";

        char[] try1 = input.toCharArray();

        for (int i = try1.length - 1; i >= 0; i--)
                System.out.print(try1[i]);
    }	
}

```
***
## Recursion Factorial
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
## Find Duplicate Chars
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
## Verilen dizide ikici büyüğü bulma algoritması 
(Print Two Max Number) 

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
## Asal Sayilar 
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
## Find Middle Index 
```java
public class FindMiddleIndex {

	public static int findMiddleIndex(int[] numbers) throws Exception {

		int endIndex = numbers.length - 1;
		int startIndex = 0;
		int sumLeft = 0;
		int sumRight = 0;

		while (true) {
			
			if (sumLeft > sumRight) {
				
				sumRight += numbers[endIndex];
				endIndex = endIndex - 1;
				
			} else {
				
				sumLeft += numbers[startIndex];
				startIndex = startIndex + 1;
			}

			if (startIndex > endIndex) {
				
				if (sumLeft == sumRight) {
					break;
				} else {
					throw new Exception("Pass proper array");
				}
				
			}
			
		}
		return endIndex;
	}

	public static void main(String[] args) {
		int[] num = { 2, 4, 4, 2, 5, 4, 3 };
		try {
			System.out.println("MiddleIndex: " + findMiddleIndex(num));
		} catch (Exception ex) {
			System.out.println(ex.getMessage());
		}

	}

}

```
## Find Max Value 
```java
public class Largest {

	public static void main(String[] args) {
		System.out.println(maxValue());
	}

	private static int maxValue() {
		int arr[] = { 10, 324, 45, 90, 9808 };

		int max = arr[0];

		for (int i = 0; i < arr.length; i++) {
			if (arr[i] > max) {
				max = arr[i];
			}
		}

		return max;
	}
}

//result 9808

```

