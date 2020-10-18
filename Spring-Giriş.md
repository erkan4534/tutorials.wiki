
* [Giriş](#Giriş)
* [Coupled-and-Decoupled](#Coupled-and-Decoupled)


# Giriş

Spring, java uygulamalari/application gelistirmek icin kullanilan lightweight bir frameworktur.

Spring in cikis noktasi ;
[Expert-One-One-Design-Development](https://www.amazon.com/Expert-One-One-Design-Development/dp/0764543857)

lightweight -> class ya da projenin küçük olması az kod olması değil , minimal impact yani bir değişiklik yapıldığında minimum etki olması ve minimum düzeyde kod yazma ihtiyacı.


https://spring.io/projects
Spring Framework kismi->
core kisim + mvc kismi + aop bu proje/framework bunyesinde yer almaktadir.

http://projects.spring.io/spring-framework/

Spring, Java EE içerisinde yer almaz. JavaEE in bir alternatifi olarak düşünebiliriz.

IOC / inversion of control
IOC -> bağımlılıkların/dependencies/obje oluşturulması/yönetilmesi işini developer'dan al , external olarak hallet.

Dependency Injection -> dependency injection bir IOC tekniğidir.
DI IS-A IOC
DI tekniği IOC nin bir alt kümesidir.

Bu kavram sadece Spring'e özgü değildir.örneğin jsfte -> @ManagedProperty annotationini vardır.CDI -> @Inject annotationi vardır.

IoC prensibi sadece Java ya özgü değildir.

code to interface prensibi

servlet objelerini , servlet engine'in yönettiği gibi , springte de bir container yapısı yer almaktadır. DI mekanizmasını bu container sağlamaktadır.

https://www.jcp.org/en/jsr/detail?id=330

**DI tekniginin faydalari;**

* reduced glue code/yapışık kodları azaltmak
* kodların birbiriyle olan yapışıklık durumunu azaltmaktadır.
* uygulama konfigurasyonunu basitleştirmek.
* kodun test edilebilir özelliğine katkı sağlar.
* kaliteli uygulama geliştirmek için



**IOC tekniğini ikiye ayırabiliriz**
 1. Dependency Lookup --> Eksi bir yaklaşımdır. Mesela tomcat de JNDI örneği bir look up örneğidir.
Tomcat look up yaklaşımı ile datasource oluşturmakta tomcat'a bırakılmaktadır.
 1. Dependency Injection


Spring Expression Language
Validation
JSR 303: Bean Validation

Data
JDBC , Hibernate , JPA , JDO gibi yapilarla son derece uyumlu calismaktadir.

Transaction support
spring, declarative programatic transaction yonetimi icin destek saglamaktadir.

mvc 

web service
jax-rs , jax-ws , hessian, jms

job scheduling
quartz

# Coupled-and-Decoupled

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

