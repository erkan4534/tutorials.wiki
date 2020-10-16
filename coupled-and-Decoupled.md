Spring coupled olan bir sistemi decoupled yapmaktadır. Örnekler aşağıdaki gibidir


`package _01.coupled.model;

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
}`
