
## Kullanılan komutlar

<b>npm install -g create-react-app</b> =Bilgisayara react yüklemek için kullanılan komuttur.

<b>npx create-react-app name</b> = Yeni bir proje yaratmak için kullanılan komuttur.

<b>package.json</b> paketlerin konfigürasyonlarının tutulduğu dosyadır.

## Component

<p>React da üst component alt component’e veri taşıyabiliyor fakat alt component üst component’e veri taşıyamıyor. Yani react one way binging'dir,angular gibi two way binding değildir.</p>

![image](https://user-images.githubusercontent.com/8522891/163708868-45237049-a2e1-426c-8f8d-2535a3aed234.png)

<p>React da component hiyerarşisi aşağıdaki gibidir. İç içe bir component yapısı vardır. Alt component üst component’in içindedir.</p>

![image](https://user-images.githubusercontent.com/8522891/163709157-7ac0763d-275d-4a95-a6a4-e7dc5fe596df.png)

<p>React da data en alttaki component’e data taşıyabilmek için sıra sıra componentleri gezmek gerekir zıplayıp en son component’e veri aktarılamaz. React da geliştirme ana component de başlanır. Ana component içerisine alt componentler koyularak geliştirme tamamlanır.</p>

![image](https://user-images.githubusercontent.com/8522891/163709351-2d42ab05-6a20-41b3-a18c-0320bf519d8f.png)

<p>React da runtime de sadece değişen component render olur. React bunu algoritmik olarak virtual dom tekniği ile sağlıyor. Bu şekilde çok büyük performans sağlıyor.</p> 
                                                                                                                      

React da componentler üç şekilde dir:
1.	Fonksiyon componentler.
2.	Class componentler.
3.	Reat hooks yapısı ile oluşturulan componentler.

<p>React da componentler arasında jsx dediğimiz javascript xml denen bir yapı kullanılmaktadır. Componentlerin içersinde ana bir tag olan div tagini olması gerekiyor ana tag içersinde alt tagler yazma şeklinde tag mimarisi vardır. Ana tag olan div container içerisine yazılmayan tagler hata verir.
Componentler pascalcase olarak isimlendirilmektedir yani kelimelerin ilk harfi büyük olacak şekilde isimlendirilmektedir.</p>

## ReactStrap

