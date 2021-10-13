[String'i tersde yazdırma](#revers-string)

[RecursionFactorial](#Recursion)

[findDuplicateChars](#findDuplicateChars)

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
###### Recursion
### <b>`RecursionFactorial`</b>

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