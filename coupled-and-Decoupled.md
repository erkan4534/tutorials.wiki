Spring coupled olan bir sistemi decoupled yapmaktadır. Örnekler aşağıdaki gibidir

```
package _01.coupled.model;

public class Car {
	
    //Car Has-A Tire
    private Tire tire;
    
    public Car() {
    	//coupled
    	tire = new Tire();
    }
    
    public void go() {
    	tire.userTire();
    }
}
```

```
package _01.coupled.model;

public class Tire {
	
   public void userTire() {
      System.out.println("drive....");   
   }
}

```

```
package _01.coupled.test;

import _01.coupled.model.Car;

public class CoupledTest {
    
       public static void main(String[] args) {
	   Car car = new Car();
	   car.go();
	}
}

```




output =drive....

burada Car sınıfı Tire sınıfına direk bağlıdır böylelikle Tire sınıfından direk etkilenmektedir. Başka bir lastik markası mesela lassa gelse if ile kontrol edilmek sozundadır.


