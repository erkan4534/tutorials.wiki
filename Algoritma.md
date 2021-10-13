[String'i tersde yazdırma](#revers-string)

[RecursionFactorial](#Recursion)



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
