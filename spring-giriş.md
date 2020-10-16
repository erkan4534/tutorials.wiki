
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

bu kavram sadece Spring'e özgü değildir.
örneğin jsfte -> @ManagedProperty annotationini vardır.
CDI -> @Inject annotationi vardır.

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


// Spring Expression Language
// Validation
// JSR 303: Bean Validation

// Data
// JDBC , Hibernate , JPA , JDO gibi yapilarla son derece uyumlu calismaktadir.

// Transaction support
// spring, declarative programatic transaction yonetimi icin destek saglamaktadir.

// mvc 

// web service
// jax-rs , jax-ws , hessian, jms

// job scheduling
// quartz
