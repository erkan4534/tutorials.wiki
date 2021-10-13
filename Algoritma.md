[String'i tersde yazdırma](#revers-string)


***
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