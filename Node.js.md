### ECMAScript Nedir?

* <b>Tanım:</b> ECMAScript, JavaScript programlama dilinin resmi standartıdır. Teknik literatürde ECMA-262 olarak adlandırılan bu standart, ECMA International adlı kuruluş tarafından yönetilir.

* <b>İsimlendirme ve Ticari Haklar:</b> JavaScript terimi üzerindeki ticari haklar nedeniyle, dilin resmi standartlaştırılmasında "ECMAScript" ismi tercih edilmiştir.

* <b>Teknik Kapsam:</b> ECMA International, bilgi ve iletişim sistemlerinin standartlaştırılmasına adanmış bir endüstri derneğidir. Bu standart; dilin sahip olması gereken temel sözdizimini (syntax), veri tiplerini, nesnelerini ve mantıksal kuralları tanımlayan teknik bir şartnamedir (spesifikasyon).

* <b>Amacı:</b> Farklı tarayıcıların ve çalışma ortamlarının (Node.js, Chrome, Firefox vb.) aynı dili "aynı şekilde" yorumlamasını sağlamaktır; böylece yazdığınız kod her ortamda tutarlı çalışır.

* <b>İlişki Modeli:</b>

   * <b>ECMAScript (ECMA-262):</b> Kural kitabı (spesifikasyon).

   * <b>JavaScript:</b> Bu kural kitabına göre hayata geçirilmiş, çalışan dil.

* <b>Sürümler (ES6, ES2022, vb.):</b> Her yıl yayınlanan güncellemeler, dilin kapasitesini artıran yeni özelliklerin (örneğin; class yapısı, arrow functions, modules) ECMA-262 kural kitabına eklenmiş halidir.

<p>ECMA-262, JavaScript programlama dilinin resmi standartı olan ECMAScript'in teknik doküman numarasıdır. ECMA International, geliştirdiği her standarda benzersiz bir sayı kodu atar; "262" numarası da bu dil standardı için belirlenmiş teknik tanımlayıcıdır.
Bu belge, bir dilin sahip olması gereken temel sözdizimini (syntax), veri tiplerini ve mantıksal kuralları tanımlayan teknik şartnamedir (spesifikasyon).
"ECMAScript" dilin resmi adı veya markası iken, "ECMA-262" bu dilin tüm kurallarının yazılı olduğu resmi teknik belgeye verilen isimdir.</p>

### JavaScript ve Çalışma Ortamları (Runtime)

<p>JavaScript'in kendisi sadece bir dildir (ECMAScript standardı); tek başına diske erişemez veya web sayfası çizemez. Yeteneklerini çalıştığı ortamdan alır.</p>

<u><b>1. Ortak Çekirdek (Motor)</b></u>

<p>V8 (Google): Hem Tarayıcı hem de Node.js'in "beyni"dir. Sadece saf JavaScript kodunu (ES standartlarını) çalıştırır.</p>

<u><b>2. Farklı Ortamlar (API'ler)</b></u>

<p>Motorun üzerine binen "ekstra yetenekler" ortamdan ortama değişir:</p>

<b>Tarayıcı (Browser):</b>

Eklenen API'ler: DOM (document), BOM (window), Fetch, Canvas.

Amacı: Kullanıcı arayüzü oluşturmak ve görsel etkileşim sağlamak.

<b>Node.js:</b>

Eklenen API'ler: fs (dosya sistemi), http (ağ), path, os, crypto.

Amacı: İşletim sistemiyle konuşmak, dosya işlemleri yapmak ve sunucu (backend) yönetmek.

<b>Özet Formül</b>

<b>Uygulama = V8 (Dil/Mantık) + Ortam API'leri (Kütüphaneler/Araçlar)</b>

<p>Bu not, hem front-end hem de back-end tarafındaki farkı anlaman için yeterli olacaktır. Başka bir teknik konuda not almana yardımcı olmamı ister misin?</p>

<img width="482" height="379" alt="image" src="https://github.com/user-attachments/assets/88cf52b5-da53-4764-8e40-81193197b3dd" />


<b>Node.js'in yapısını oluşturan üç ana klasör ve içerikleri şöyledir:</b>

1. Dependencies (Bağımlılıklar) Klasörü: Node.js'in işlevselliği için gerekli olan dış kodları barındırır. Bunlardan en önemlisi, Chrome tarayıcısında da kullanılan V8 JavaScript motorudur. Bir diğeri ise dosya sistemi ve ağ gibi işletim sistemi özelliklerine erişimi sağlayan, açık kaynaklı "libuv" kütüphanesidir.

2. Source (Kaynak) Klasörü: Node.js'in C++ kaynak kodlarını içerir. JavaScript dilinin düşük seviyeli işlevlerle başa çıkma kapasitesi bulunmadığından, bu tür işlevler C++ ile yazılmıştır.

3. Lib (Kütüphane) Klasörü: JavaScript geliştiricilerinin C++ özelliklerine erişimini kolaylaştıran JavaScript kodlarını barındırır. Örneğin, dosya sistemiyle etkileşim için kullanılan fs.js dosyası bu klasörde yer alır.

<b>Özet:</b>

* Node.js, JavaScript kodlarını tarayıcı dışında çalıştırmayı sağlayan açık kaynaklı ve çapraz platform(linux,windows,mac) bir çalışma ortamıdır.
* Çeşitli türde uygulamalar geliştirebilmek amacıyla JavaScript'e yeni özellikler ekler.
* Temel bileşenleri, JavaScript ile etkileşime geçen C++ kodları ve bu kodlara JavaScript üzerinden erişimi sağlayan kütüphanelerdir.
* Web API'lerine erişimi olmayan, tarayıcı dışı bir ortamdır.


### JavaScript ES6+ Array Metotları

```node.js
//! Array form
const string = "hello";
const arrayFromString = Array.from(string);
console.log(string); //hello
console.log(arrayFromString); //[ 'h', 'e', 'l', 'l', 'o' ]

//! find()
const ages = [3, 10, 18, 20, 22, 26];
const adult = ages.find((age) => {
  return age >= 18;
});
console.log(adult); //18

//! filter() yeni dizi döner
const agesFilter = [3, 10, 18, 20, 22, 26];
const adultFilter = ages.filter((age) => age >= 18);
console.log(adultFilter); //[ 18, 20, 22, 26 ]

//! filter() yeni dizi döner
const agesFilterEven = [3, 10, 18, 20, 22, 26];
const adultFilterEven = ages.filter((age) => age % 2 === 0);
console.log(adultFilterEven); //[ 10, 18, 20, 22, 26 ]

//! findIndex()
const agesFindIndex = [3, 10, 18, 20, 22, 26];
const adultFindIndex = ages.findIndex((age) => age > 18);
console.log(adultFindIndex); //3

//! includes()
const fruits = ["apple", "banana", "mango"];
console.log(fruits.includes("mango")); //true

//! map() map yeni dizi döner
const numbers = [1, 2, 3, 4, 5];
const squaredNumber = numbers.map((number) => number * number);
console.log(squaredNumber); //[ 1, 4, 9, 16, 25 ]

//! forEach
let newMyUsers = [];  //forEach dizi dönmez
const forEachVal = numbers.forEach((number) => {
  // newMyUsers.push(number * number); //push eski bir yöntem onun yerine spread operatörü ile dizi doldurulur.
  newMyUsers = [...newMyUsers, number * number];
});

console.log(newMyUsers); //[ 1, 4, 9, 16, 25 ]

//! reduce
const reduceNumbers = [1, 2, 3, 4, 5, 6, 7, 8, 9, 10];
const sum = reduceNumbers.reduce((previousValue, currentValue) => {
  return previousValue + currentValue;
}, 0);
console.log(sum); //55

const str = "Hello World!";
console.log(str.startsWith("Hello")); //true
console.log(str.startsWith("World", 6)); //true

console.log(str.endsWith("World!")); //true
console.log(str.endsWith("orld!")); //true

console.log(str.includes("llo")); //true

//! repeat
const strRepeat = "Hello ";
console.log(strRepeat.repeat(5));

const user = { name: "Ahmet", age: 30 };
const entries = Object.entries(user);
console.log(entries); //[ [ 'name', 'Ahmet' ], [ 'age', 30 ] ]

const values = Object.values(user);
console.log(values); //[ 'Ahmet', 30 ]

const keys = Object.keys(user);
console.log(keys); //[ 'name', 'age' ]

```
### addEventListener

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Göster/Gizle Örneği</title>
  </head>
  <body>
    <button id="toggleButton">Göster/Gizle</button>
    <p id="content" style="display: none">
      Bu metin gösterilecek veya gizlenecek.
    </p>
    <script src="index.js"></script>
  </body>
</html>

```
```node.js

//index.js

const toggleButton = document.getElementById("toggleButton");

toggleButton.addEventListener("click", function () {
  const content = document.getElementById("content");
  if (content.style.display === "none") {
    content.style.display = "block";
  } else {
    content.style.display = "none";
  }
});

console.log(document);


```

### Template Literals

<p>Template literals string birleştirme işlemleri için kullanılmaktadır.</p>

```node.js

const isim = "Erkan";

const selamlama = `Merhaba, ${isim}`;

console.log(selamlama); //Merhaba Erkan

```
### Descructuring assigment

```node.js

const sayilar = [1,2,3];
const [bir,iki,uc]=sayilar;

console.log(bir); //1
console.log(iki); //2
console.log(uc);  //3

```
```node.js

const sayilar = [1,2,3];
const [bir,,uc]=sayilar;

console.log(bir); //1
console.log(uc);  //3

```
```node.js

const sayilar = [1,2,3];
const [bir]=sayilar;
console.log(bir); //1

```
```node.js

const person = {
   name:"Kaya",
   age:30
}

const {name,age}=person

console.log(name); //Kaya
console.log(age);  //30

```

```node.js

const person = {
   name:"Kaya",
   age:30
}

const {name:ad,age:yas}=person

console.log(ad);  //Kaya
console.log(yas); //30

```

### Spread Operator

<p>Hem Dizi hem de obje birleştirme işlemlerinde kullanılan bir yöntemdir.</p>

```node.js

const firstArray = [1,2,3];
const secondArray = [4,5,6];

console.log(...firstArray,...secondArray); //1 2 3 4 5 6

```
```node.js

const person = {name:"Kaya",age:40};
const address= {city:"istanbul",country:"Türkiye"}

const personInfo = {...person,...address};
console.log(personInfo); //{name: 'Kaya', age: 40, city: 'istanbul', country: 'Türkiye'}

```
### Rest Operator

<p>Rest operator'ü ile dizi gibi işlemler yapılabilir.</p>

```node.js

function sum(...numbers){
  return numbers.reduce((total,number)=>total+number,0);
}

console.log(sum(1,2,3,4,5,6,7)); //28

```

### Promise

<p>javascript single thread'dir.</p>
<p>Promise metodunu içerisi sekrondur fakat metodun çağrıldığı yer asekrondur yani kodu akışını etkilemez.</p>

```node.js
 console.log(1);
 setTimeout(() => { //()=> callback bir fonksiyondur.Callback fonksiyon en son çalışır.Callback                                         
  console.log(2);   //fonksiyon asekron bir yapı sağlar.Kullanım olarak eskidir.          
 }, 1000);          //Artık callback yerine promise veya async await yapısı kullanılmaktadır.    
 console.log(3);
//1
//3
//2

```
```node.js

const myPromise = new Promise((resolve, refect) => {
  const condition = true;
  if (condition) {
    resolve("İşlem başarılı!");
  } else {
    refect("İşlem başarısız!");
  }
});

myPromise
  .then((value) => {
    console.log(value); //İşlem başarılı!
    return "Erkan";
  })
  .then((value) => {
    console.log(value); //Erkan
  })
  .catch((error) => console.log(error))
  .finally(() => {
    console.log("İşlem tamamlandı!"); ///İşlem tamamlandı!
  });

//İşlem başarılı!
//Erkan
//İşlem tamamlandı!

```

```node.js

const myPromise = new Promise((resolve, refect) => {
  const condition = true;
  if (condition) {
    resolve("İşlem başarılı!");
  } else {
    refect("İşlem başarısız!");
  }
});

const numbers = [1, 2, 3, 4, 5, 6];
myPromise
  .then((value) => numbers.filter((number) => number > 2))
  .then(() => "Erkan")
  .then((value) => {
    console.log(value);
  })
  .catch((error) => console.log(error))
  .finally(() => {
    console.log("İşlem tamamlandı!");
  });
console.log("beklemeden çalıştım!");

//beklemeden çalıştım!
//Erkan
//İşlem tamamlandı!

```
### async await

<p>async metodunu içerisi sekrondur fakat metodun çağrıldığı yer asekrondur yani kodu akışını etkilemez.</p>

```node.js

async function myFunction() {
  try {
    const res = await fetch("https://jsonplaceholder.typicode.com/todos");
    const jsonRes = await res.json();
    console.log(jsonRes);
  } catch (error) {
    console.log(error);
  } finally {
    console.log("İşlem tamamlandı!");
  }
}

myFunction();

/*
 { userId: 1, id: 1, title: 'delectus aut autem', completed: false },
  {
    userId: 1,
    id: 2,
    title: 'quis ut nam facilis et officia qui',
    completed: false
  }
İşlem tamamlandı!
*/
```

## Modül Nedir?

Node.js'te modüller, kendi bağlamına sahip, yeniden kullanılabilir ve kapsüllenmiş kod bloklarıdır. Node.js'te her dosya ayrı bir modül olarak ele alınır ve bu durum kodun daha düzenli ve yönetilebilir olmasını sağlar.

### Node.js Modül Türleri

Node.js'teki modüller üç ana kategoriye ayrılır:

* <b>Yerel (Local) Modüller:</b> Kendi uygulamamız içinde oluşturduğumuz, özelleştirilebilir ve uygulamanın belirli ihtiyaçlarına göre şekillendirilebilen modüllerdir.
* <b>Dahili (Built-in) Modüller:</b> Node.js'in içerisinde önceden tanımlı olarak gelen; http, fs ve path gibi ekstra kuruluma gerek kalmadan doğrudan kullanılabilen modüllerdir.
* <b>Üçüncü Taraf (Third party) Modüller:</b> Diğer geliştiriciler tarafından yazılmış ve genellikle npm (Node Package Manager) aracılığıyla erişilebilen, genişletilebilirlik ve yeniden kullanılabilirlik sağlayan modüllerdir.

### Local Module ve Module exports

<p>Node js de her dosya bir modul'dür.</p>

```node.js

add.js dosyası

const add = (a, b) => {
  return a + b;
};

module.exports = add; //Node js'de her fonksiyon bir modüldür.Eğer modulü başka 
                      //bir yerde kullanmak istiyorsak export etmeliyiz.
```

<p>Export edilen modülü istediğimiz yerde require ile belirterek kullanabiliriz.</p>

```node.js

index.js dosyası

const add = require("./add");
const sum1 = add(10, 50); //60
console.log(sum1);

const addFunction = require("./add");
const sum2 = addFunction (10, 40); //50
console.log(sum2);

```
### iife

<p>Node.js de modul'ler iife ile oluşturulmaktadır.Dolayısla aynı değişken adının başka bir module' de kullanılmasına olanak sağlar.Node.js modül kodlarını kendi kpasamında çalıştırmak için IIFE (immediately invoked Function Expression) desenini kullanır.Bu her modülün bir fonksiyon içerisinde sarılı olduğu ve bu fonksiyonun hemen çağrıldığı anlamına gelir.Bu yüntem, her modülün kendi özel kapsamını oluşturulmasını sağlar.Node.js'de her modül,kendi özel kapsamına sahiptir.Bu modüller arasında değişken ve fonksiyon adı çakışmalarını önler.</p>

```node.js
(function (message) {
  const superHero = " Batman";
  console.log(message + superHero);
})("Hello");

(function (message) {
  const superHero = " Superman";
  console.log(message + superHero);
})("Hi");

```

<p>Bir ana modül (örneğin index.js), diğer modülleri require fonksiyonu kullanarak içe aktarabilir. Bu durumda, her bir modülün içindeki kodlar kendi kapsamında çalıştırılır. Örneğin, index.js içerisinde batman.js ve superman.js modüllerini içe aktardığımızda, her iki modülde tanımlanan superhero değişkeni kendi modüllerinde geçerli olur ve bir çakışma meydana gelmez.</p>

```node.js
// batman.js
const superhero = "Batman";
console.log(superhero);

// superman.js
const superhero = "Superman";
console.log(superhero);
```

```node.js
// index.js
require('./batman');
require('./superman');
```

<p>Node js modülü ile birlikte aşağıdaki beş parametere otomatik olarak gelmektedir.</p>

```node.js

(function(exports, require, module, __filename, __dirname) {
    // Modül kodu burada yer alır
});

```

Bu parametrelerin her biri, modülün işlevselliği için önemlidir:

<b>exports:</b> Modülün dışa aktardığı öğeleri tanımlar.

<b>require:</b> Diğer modülleri yüklemek için kullanılır.

<b>module:</b> Mevcut modülle ilgili bilgileri içerir.

<b>__filename:</b> Modülün dosya yolunu verir.

<b>__dirname:</b> Modülün bulunduğu dizinin yolunu verir.

### Module Caching

<p>Node.js'de bir modül ilk kez require ile çağrıldığında, modülün içeriği yüklenir ve önbelleğe alınır. Bu, modül tekrar çağrıldığında, Node.js'in daha önce önbelleğe alınan sürümü kullanmasını sağlar. Bu durum, modülün her seferinde yeniden yüklenmesini engeller, böylece performansı artırır.</p>

```node.js
class SuperHero {
    constructor(name) {
        this.name = name;
    }
    getName() {
        return this.name;
    }
    setName(name) {
        this.name = name;
    }
}
module.exports = new SuperHero("Batman");

// index.js
const superHero = require('./super-hero');
console.log(superHero.getName()); // Batman
superhero.setName("Superman");
console.log(superHero.getName()); // Superman

const newSuperHero = require('./super-hero');
console.log(newSuperHero.getName()); // Superman
```
<p>Bu örnekte, super-hero modülünün name özelliği "Batman" olarak başlar, daha sonra "Superman" olarak değiştirilir. newSuperHero ile modülü yeniden içe aktardığımızda, değiştirilmiş "Superman" ismini alırız. Bu, modülün önbelleğe alındığının ve aynı örneğin kullanıldığının bir göstergesidir.</p>

<p>Modül önbelleğe alma, performans açısından yararlı olsa da, bazı durumlarda farklı modül örnekleri oluşturmak isteyebiliriz. Bunu başarmak için, sınıfı doğrudan dışa aktarabilir ve her require çağrısında yeni bir örnek oluşturabiliriz.</p>

```node.js

class SuperHero {
  constructor(name) {
    this.name = name;
  }

  getName() {
    return this.name;
  }

  setName(name) {
    this.name = name;
  }
}

module.exports = SuperHero;

```

```node.js

// index.js güncellenmiş versiyonu
const SuperHero = require("./super-hero");
const batman = new SuperHero("Batman");
batman.setName("erkan");

const superman = new SuperHero("Superman");
console.log(superman.getName()); //Superman

```

### Import Export Patterns

#### 1. Desen: Tek Değişken veya Fonksiyon Dışa Aktarma

<p>Bu desende, tek bir değişken veya fonksiyon module.exports aracılığıyla dışa aktarılır. Örneğin, math.js içinde bir add fonksiyonu tanımlayıp, bu fonksiyonu dışa aktarabiliriz.</p>

```node.js
// math.js
function add(a, b) {
    return a + b;
}
module.exports = add;

// index.js
const add = require('./math');
console.log(add(2, 3)); // 5
```

#### 2. Desen: Fonksiyonu Direkt module.exports Olarak Tanımlama

<p>Bu desende, fonksiyon doğrudan module.exports olarak tanımlanır. Bu, bir önceki desenin daha kısa bir versiyonudur.</p>

```node.js
// math.js
module.exports = function add(a, b) {
    return a + b;
};

// index.js
const add = require('./math');
console.log(add(2, 3)); // 5
```

#### 3. Desen: Birden Fazla Değişken veya Fonksiyon Dışa Aktarma

<p>Birden fazla değişken veya fonksiyon dışa aktarmak için bir nesne kullanılır. Bu nesne, dışa aktarılacak öğeleri içerir.</p>

```node.js
// math.js
function add(a, b) {
    return a + b;
}
function subtract(a, b) {
    return a - b;
}
module.exports = { add, subtract };

// index.js
const math = require('./math');
console.log(math.add(2, 3)); // 5
console.log(math.subtract(2, 3)); // -1
```

#### 4. Desen: Fonksiyonları Direkt module.exports Nesnesine Tanımlama

<p>Her fonksiyon, module.exports nesnesine doğrudan atanır. Bu, üçüncü desenin alternatif bir yaklaşımıdır.</p>

```node.js
// math.js
module.exports.add = function add(a, b) {
    return a + b;
};
module.exports.subtract = function subtract(a, b) {
    return a - b;
};

// index.js
const math = require('./math');
console.log(math.add(2, 3)); // 5
console.log(math.subtract(2, 3)); // -1
```

#### 5. Desen: exports Kullanımı

<p>exports değişkeni, module.exports'a kısayol olarak kullanılır. Ancak bu kullanım, bazı durumlarda kafa karışıklığına yol açabilir.</p>

```node.js
// math.js
exports.add = function add(a, b) {
    return a + b;
};
exports.subtract = function subtract(a, b) {
    return a - b;
};

// index.js
const math = require('./math');
console.log(math.add(2, 3)); // 5
console.log(math.subtract(2, 3)); // -1
```

<p>Her fonksiyon, module.exports nesnesine doğrudan atanır. Bu, üçüncü desenin alternatif bir yaklaşımıdır.</p>

### Module.exports ve exports Arasındaki Farklar

<p>exports kullanırken, sadece mevcut nesneye özellik ekleyebilirsiniz. Eğer exports'a yeni bir değer atarsanız, bu module.exports ile olan referans bağını koparır ve beklenmeyen sonuçlara yol açabilir. Bu durumu JavaScript'teki nesne referansları ile açıklamak mümkündür.</p>

```node.js
let obj1 = { name: "Bruce Wayne" };
let obj2 = obj1;
obj2.name = "Clark Kent";
console.log(obj1.name); // "Clark Kent"

obj2 = { name: "Clark Kent" };
console.log(obj1.name); // "Bruce Wayne"
```

<b>Örnek Senaryo</b>

```node.js
//add.js
function add (a,b){
    return a+b;
}

exports  = add
```

//index.js

```node.js
const add  =require('./add.js');
console.log(add(3,5));
```
<p>Console çıktısı aşağıdaki gibidir.</p>

```node.js
Cannot find module 'D:\project\nodejs\emin_basbayan_2026\index.jsü'
    at Module._resolveFilename (node:internal/modules/cjs/loader:1517:15)
    at wrapResolveFilename (node:internal/modules/cjs/loader:1071:27)
    at defaultResolveImplForCJSLoading (node:internal/modules/cjs/loader:1095:10)
    at resolveForCJSWithHooks (node:internal/modules/cjs/loader:1122:12)
    at Module._load (node:internal/modules/cjs/loader:1294:5)
    at wrapModuleLoad (node:internal/modules/cjs/loader:255:19)
    at Module.executeUserEntryPoint [as runMain] (node:internal/modules/run_main:154:5)
    at node:internal/main/run_main_module:33:47 {
  code: 'MODULE_NOT_FOUND',
  requireStack: []
```

<p><b>module.exports</b> ve <b>exports</b> arasındaki temel fark, <b>exports</b>'un <b>module.exports</b> ile olan referans ilişkisidir. <b>exports</b>'a yeni bir değer atamak bu ilişkiyi bozar ve <b>module.exports</b> ile olan bağı koparır. <b>module.exports</b>, modül dışa aktarmada daha esnek ve güvenilir bir yöntemdir ve genellikle tercih edilir. Modül dışa aktarma işlemlerinde bu farkın bilinmesi, beklenmeyen hataların önlenmesi açısından önemlidir.<p>

### ES Module

<p>Node.js'de geleneksel olarak CommonJS modül formatı kullanılmıştır. Ancak, ES2015 (ECMAScript 2015) ile JavaScript diline resmi bir modül sistemi eklenmiştir.</p>

<p>ES Modülleri, JavaScript'in standart modül sistemidir. Bu sistem, modül tanımlamalarını ve içe aktarmalarını <b>export</b> ve <b>import</b> anahtar kelimeleri ile yapar. ES Modülleri, kodun daha düzenli ve modüler bir şekilde organize edilmesini sağlar.</p>

#### Tek Değişken veya Fonksiyon Dışa Aktarma (Default Export)

```node.js
// math-esm.mjs
export default function add(a, b) {
    return a + b;
}

// main.mjs
import add from './math-esm.mjs';
console.log(add(5, 5)); // 10
```

#### Birden Fazla Değişken veya Fonksiyon Dışa Aktarma (Named Export)

```node.js
// math-esm.mjs
export const add = (a, b) => a + b;
export const subtract = (a, b) => a - b;

// main.mjs - Tüm İçe Aktarımları Bir Objede Toplama
import * as math from './math-esm.mjs';
console.log(math.add(5, 5)); // 10
console.log(math.subtract(5, 5)); // 0

// main.mjs - Belirli İçe Aktarımları Seçme
import { add, subtract } from './math-esm.mjs';
console.log(add(5, 5)); // 10
console.log(subtract(5, 5)); // 0

//ES Modüllerinde de destructuring kullanarak sadece ihtiyaç duyulan fonksiyonları veya değişkenleri içe aktarabiliriz.
```

```node.js
// math-esm.mjs
const add = (a, b) => a + b;
const subtract = (a, b) => a - b;

export default {
 add,
 subtract 
}

import {add,substract} from './math-esm.mjs';

console.log(add(5, 5)); // 10
console.log(subtract(5, 5)); // 0
```



<b>ES Modülleri ve CommonJS Arasındaki Farklar</b>

* Dosya Uzantısı: ES Modülleri için .mjs, CommonJS için .js kullanılır.
* Dışa Aktarma: ES Modülleri export anahtar kelimesini kullanırken, CommonJS module.exports kullanır.
* İçe Aktarma: ES Modülleri import anahtar kelimesini, CommonJS require() fonksiyonunu kullanır.


<p>ES Modülleri, Node.js ve modern JavaScript uygulamalarında giderek daha fazla kullanılmaktadır. Bu modül sistemi, JavaScript'in standartlarla uyumlu, daha modüler ve temiz kod yazımını destekler. Ancak, mevcut projelerde hâlâ yaygın olarak CommonJS kullanılmaktadır. Node.js geliştiricileri için her iki modül sistemini de anlamak önemlidir.</p>


### import JSON ve watch mode


<p>JSON, JavaScript Object Notation'ın kısaltmasıdır ve web sunucuları ile sıkça kullanılan bir veri alışverişi formatıdır. Node.js'de, .json uzantılı bir dosyayı bir modül gibi içe aktarabiliriz. Bunun için require fonksiyonunu kullanırız. Örneğin, data.json adında bir dosya oluşturup içine bir JavaScript nesnesi yerleştirebilir ve sonra bu dosyayı içeri aktarabiliriz.</p>


```node.js

//data.json

{
  "name": "Emin Başbayan",
  "address": {
    "country": "Turkey",
    "city": "İstanbul"
  }
}
```

<p>JSON verileri, Node.js tarafından otomatik olarak bir JavaScript nesnesine dönüştürülür. JSON dosyalarını içe aktarırken .json uzantısını belirtmek zorunda değilsiniz, ancak aynı adla bir .js dosyası varsa, Node.js önce .js dosyasını arayacaktır. Bu nedenle, hataları önlemek için uzantıyı belirtmek genellikle daha iyidir.</p>


```node.js

//index.js

const data = require("./data.json");

console.log(data);

// node --watch index.js

```

<p>Node.js 18 sürümü ile tanıtılan bir diğer önemli özellik ise 'watch mode' veya 'gözetleme modu'dur. Bu mod, kodunuzda bir değişiklik yapıldığında Node.js sürecini otomatik olarak yeniden başlatır. Bu, özellikle sürekli olarak kod değişiklikleri yapıp çıktıyı kontrol etmeniz gereken durumlarda oldukça kullanışlıdır.</p>

<p>node --watch index.js medotu ile dosyalarda değişiklik olunca sistem otomatik olarak algılar ve update edilir,bu metot ile programdaki değişikliği görmek için restart'a gerek duyulmaz.</p>

### Path Module

<b>1. basename Metodu</b>

<p>Bu metod, verilen yolun son bölümünü (dosya veya dizin adı) döndürür.</p>

```node.js
console.log(path.basename(__filename)); // index.js
console.log(path.basename(__dirname));  // node.js
```

<b>2. extname Metodu</b>

<p>Bu metod, yolun uzantısını döndürür.</p>

```node.js
console.log(path.extname(__filename)); // .js
```

<b>3. parse Metodu</b>

<p>Bu metod, yolun ayrıntılı parçalarını içeren bir nesne döndürür.</p>

```node.js
let parsedPath = path.parse(__filename);
console.log(parsedPath);
```

<b>4. format Metodu</b>

<p>Bu metod, parse metoduyla elde edilen nesneyi tekrar bir yol stringine dönüştürür.</p>

```node.js
console.log(path.format(parsedPath)); // __filename ile aynı yol
```

<b>5.isAbsolute Metodu</b>

<p>Bu metod, yolun mutlak (absolute) olup olmadığını kontrol eder.</p>

```node.js
console.log(path.isAbsolute(__filename)); // true
console.log(path.isAbsolute('./data.json')); // false
```

<b>6. join Metodu</b>

<p>Bu metod, verilen yol segmentlerini birleştirir ve normalize eder.</p>

```node.js
console.log(path.join('folder1', 'folder2', 'index.html')); // 'folder1/folder2/index.html'
```

<b>7. resolve Metodu</b>

<p>Bu metod, verilen yol segmentlerini birleştirerek mutlak bir yol oluşturur.</p>

```node.js
console.log(path.resolve('folder1', 'folder2', 'index.html')); // Mutlak yol
```

<b>Örnek:</b>

```node.js

const path = require("node:path");

console.log(path.basename(__filename)); //index.js
console.log(path.basename(__dirname));  //emin_basbayan_2026

console.log(path.extname(__filename)); //.js
console.log(path.extname(__dirname));

console.log(path.parse(__filename));

/*
{
  root: 'D:\\',
  dir: 'D:\\project\\nodejs\\emin_basbayan_2026',
  base: 'index.js',
  ext: '.js',
  name: 'index'
}
*/


console.log(path.format(path.parse(__filename))); // D:\project\nodejs\emin_basbayan_2026\index.js

console.log(__filename); //D:\project\nodejs\emin_basbayan_2026\index.js
console.log(__dirname);  //D:\project\nodejs\emin_basbayan_2026

console.log(
  path.join(__dirname, "folder1", "folder2", "folder3", "index.html") // D:\project\nodejs\emin_basbayan_2026\folder1\folder2\folder3\index.html
);

console.log(path.join("/folder1", "folder2", "folder3", "index.html")); // \folder1\folder2\folder3\index.html
console.log(path.join("/folder1", "//folder2", "folder3", "index.html")); // \folder1\folder2\folder3\index.html
console.log(path.join("/folder1", "//folder2", "folder3", "../index.html")); // \folder1\folder2\index.html


console.log(path.resolve("/folder1", "folder2", "folder3", "index.html")); // D:\folder1\folder2\folder3\index.html
console.log(path.resolve("folder1", "folder2", "folder3", "index.html"));  // D:\project\nodejs\emin_basbayan_2026\folder1\folder2\folder3\index.html
console.log(path.resolve("/folder1", "//folder2", "folder3", "index.html")); // D:\folder2\folder3\index.html
console.log(path.resolve("/folder1", "//folder2", "folder3", "../index.html")); // D:\folder2\index.html
console.log(path.resolve("folder1", "//folder2", "folder3", "../index.html")); // D:\folder2\index.html

```

### Callback Pattern

<p>Node.js'de geri çağırma deseni, asenkron programlamada yaygın olarak kullanılır. JavaScript'te fonksiyonlar, birinci sınıf nesnelerdir, yani bir fonksiyon başka bir fonksiyona argüman olarak geçirilebilir ya da bir fonksiyondan değer olarak dönebilir.</p>

<p>Bu kavramı anlamak için basit bir örnek üzerinden gidelim:</p>

```node.js
function hello(name) {
    console.log(`Hello, ${name}`);
}

function helloName(helloFn) {
    const name = 'Emin';
    helloFn(name);
}

helloName(hello);
```

<p>Yukarıdaki örnekte, helloNamefonksiyonu, başka bir fonksiyonu (hello) argüman olarak alıp çağırır. Burada hello fonksiyonu bir geri çağırma fonksiyonu olup helloNameise bir yüksek mertebe fonksiyondur.</p>

<b>Senkron ve Asenkron Geri Çağırma</b>

Geri çağırma fonksiyonları iki ana kategoriye ayrılır: senkron ve asenkron.

* Senkron Geri Çağırma: Bu tip geri çağırma, yüksek mertebe fonksiyon içinde hemen çalıştırılır. Örneğin, Array metodlarında kullanılan geri çağırma fonksiyonları (map, filter, sort gibi) senkron geri çağırma örnekleridir.

* Asenkron Geri Çağırma: Asenkron operasyonlar tamamlandıktan sonra kodun devam etmesi ya da resume edilmesi için kullanılır. Node.js'de dosya okuma, veritabanı sorguları ve ağ istekleri gibi işlemler genellikle asenkron gerçekleştirilir.

<b>Asenkron Geri Çağırmanın Önemi</b>

<p>Node.js'in asenkron yapısı, uygulamanın engellenmesini önler. Örneğin, dosya okuma işlemi ya da ağ isteği gerçekleştirilirken, bu işlemler tamamlanana kadar Node.js uygulamasının diğer bölümleri engellenmez. Böylece, uygulamanın performansı ve yanıt süresi artar.</p>

<b>Özet</b>

<p>Node.js'de geri çağırma deseni, platformun temel özelliklerinden biridir ve asenkron programlamanın anlaşılmasında kritik bir rol oynar. Özetle:/p>

1. JavaScript'te fonksiyonlar birinci sınıf nesnelerdir ve diğer fonksiyonlara argüman olarak geçilebilirler.
2. Geri çağırma fonksiyonları, başka bir fonksiyona argüman olarak geçirilen fonksiyonlardır.
3. Geri çağırma fonksiyonları senkron ve asenkron olmak üzere ikiye ayrılır.
4. Asenkron geri çağırma, Node.js'in asenkron doğasında önemli bir rol oynar ve uygulamanın engellenmesini önler.

Geri çağırma deseni, Node.js programlamada performans ve verimliliği artıran önemli bir konsepttir. Bu desenin etkin kullanımı, uygulamaların daha hızlı ve etkili olmasını sağlar.




### EventEmitter

<b>Example</b>

```node.js

const EventEmitter = require("node:events");

// Yeni bir event yayıncısı (emitter) oluştur
const eventEmitter = new EventEmitter();

// Özel bir event dinleyicisi ekleyin
eventEmitter.on("hello", () => {
  console.log("Hello World!");
});

// "hello" eventini tetikle
eventEmitter.emit("hello");

```
<b>Example</b>

```node.js
const EventEmitter = require("node:events");

const eventEmitter = new EventEmitter();

eventEmitter.on("orderPizza", (size, topping, quantity) => {
  console.log(
    `${quantity} adet ${size} boyutunda pizza pişiriliyor. İçindekiler: ${topping}`
  );
});

// large ise: ücretsiz içecek servisi kazandınız.
eventEmitter.on("orderPizza", (size)=>{
    if(size === "large"){
        console.log("Ücretsiz içecek servisi kazandınız.");
    }
})

eventEmitter.emit("orderPizza", "large", "mantar, sucuk, sosis, mısır", 5);

/*
5 adet large boyutunda pizza pişiriliyor. İçindekiler: mantar, sucuk, sosis, mısır
Ücretsiz içecek servisi kazandınız.
*/

```
<b>Example</b>

```node.js 

//drink-machine.js

class DrinkMachine {
  serveDrink(size) {
    if (size === "large") {
      console.log("Ücretsiz içecek servisi yapıldı!");
    }
  }
}

module.exports = DrinkMachine;

```

```node.js

//pizza-shop.js

const EventEmitter = require("node:events");

class PizzaShop extends EventEmitter {
  constructor() {
    super();
    this.orderNumber = 0;
  }

  order(size, topping, quantity) {
    this.orderNumber++;
    this.emit("orderPizza", size, topping, quantity);
  }

  displayOrderNumber() {
    console.log(`Mevcut sipariş numarısı : ${this.orderNumber}`);
  }
}

module.exports = PizzaShop;

```

```node.js

//index.js

const PizzaShop = require("./pizza-shop.js");
const DrinkMachine = require("./drink-machine.js");

const pizzaShop = new PizzaShop();
const drinkMachine = new DrinkMachine();

pizzaShop.on("orderPizza", (size, topping, quantity) => {
  console.log(
    `${quantity} adet ${size} boyutunda pizza sipariş verildi. İçindekiler: ${topping}`
  );
  drinkMachine.serveDrink(size);
});

pizzaShop.order("large", "mantar", 5);
pizzaShop.order("small", "mısır", 2);
pizzaShop.displayOrderNumber();

```

<p>EventEmitter sınıfını genişleterek kendi özel modüllerimizi oluşturabiliriz.Bu yaklaşım, event tabanlı mimariyi kullanarak modüler ve bakımı kolay uygulamalar geliştirmemize olanak tanır.Kendi eventlerimizi yayabilir ve bu olaylara çeşitli şekillerde yanıt verebiliriz.</p>

### fs module

```node.js

const fs = require("node:fs");

//! Senkron dosya okuma
 const txtFile = fs.readFileSync("./file.txt", "utf-8");
 console.log(txtFile);  

//! Senkron dosya okuma
//uft-8 gibi encoding demezsek eğer txtFile.toString() diyerekte okuma yapabiliriz. toString demezsek buffer olarak decimal sayılar görürüz.
 const txtFile = fs.readFileSync("./file.txt");
 console.log(txtFile.toString());

//! Asenkron dosya okuma
 fs.readFile("./file.txt", (err, data) => {
   setTimeout(() => {
     if (err) {
       console.log("Dosya okunurken bir hata oluştu:", err);
     } else {
       console.log(data.toString());
     }
   }, 3000);
 });
 console.log("async");

//! Senkron dosya içine yazı yazma işlemi
 fs.writeFileSync("./file2.txt", "Hello World!");

//! Asenkron dosya içine yazı yazma işlemi
 fs.writeFile("./file3.txt", "Emin Başbayan", (err) => {
   if (err) {
     console.log("Dosya işleminde bir hata oluştu:", err);
   }else{
     console.log("Dosya işlemi başarılı!");
   }
 });

//! Dosya içine yazıyı asenkron ekleme (append)
 fs.writeFile("./file3.txt", "BilGen Yazılım Akademi", { flag: "a" }, (err) => {
   if (err) {
     console.log("Dosya işleminde bir hata oluştu:", err);
   } else {
     console.log("Dosya işlemi başarılı!");
   }
 });

//! Dosya silme işlemi
fs.unlink("./file3.txt", (err) => {
  if (err) {
    console.log("Dosya silinemedi:", err);
    return;
  }
  console.log("Dosya başarıyla silindi!");
});

```
#### then - catch ile fs kullanımı

<p>fs deki readFile metodunu promises yapısı ile kullanarak catch işleminden yararlanılabiliriz.</p>

```node.js
const fs = require("node:fs/promises");

console.log("first");

fs.readFile("./file.txt","utf-8")
.then((data)=>console.log(data))
.catch((error)=>console.log(error));

console.log("seccond");
```

#### async - await ile fs kullanımı

```node.js

const fs = require("node:fs/promises");

console.log("first");

async function readFile(){
    try{
        const data = await fs.readFile("./file.txt","utf-8");
         console.log(data);
    }catch(error){
        console.log(error);
    }
}

readFile();

console.log("seccond");

//console çıktısı aşıdaki gibidir, file içerisinde "çok iyi developer olacağım" yazısı var.
/*
first
seccond
çok iyi developer olacağım
*/

```

<p>await önündeki metot asekron olmalıdır.Örnek await fs.readFile("./file.txt","utf-8");  readFile metodu asekrondur.</p>

### Buffers

<p>Buffer ön bellekte dataları tutar ve parça parça okuma yapar.Buffer default olarak dataları hexa decimal 16 olarak tutmaktadır.</p>

```node.js

const buffer = new Buffer("BilGen");

buffer.write("Emin");

console.log(buffer);
// console.log(buffer.toString("hex"));
// console.log(buffer.toString("ascii"));
console.log(buffer.toString());
console.log(buffer.toJSON());

```
<img width="542" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/239f21e9-5329-4015-b059-44c5122a640b">

### Streams

<p>Stream ile datalar parçalı parçalı okuma ve yazma yapılır.Bu işleme chuck teknoloji denmektedir.Böylece performans kazanımı olur.</p>

<p>Büyük dosyaları (video, büyük loglar vb.) belleği (RAM) şişirmeden, parça parça (chunk) okumak ve yazmak.Klasik yöntem (fs.readFile) dosyanın tamamını bir anda RAM'e yükler.Stream yöntemi ise veriyi damla damla işler; işlenen parça RAM'den silinir, sıradaki okunur.

<b>Okuma Akışı (createReadStream):</b>

<p>Veriyi belirlenen boyut kadar (highWaterMark) parçalara (chunk) ayırarak okur.highWaterMark belirtilmezse varsayılan olarak 64 KB kullanılır.</p>

<b>Yazma Akışı (writeableStream.write):</b>

<p>Okuyucudan gelen parça boyutu ne kadarsa hedef dosyaya o boyutta yazar.</p>

<b>Backpressure (Basınç Kontrolü):</b>

Yazma akışındaki highWaterMark bir parça boyutu değil, tampon (buffer) kapasitesidir.Disk yavaş kalıp tampon dolarsa, sistem okuma akışına "biraz yavaşla" sinyali göndererek uygulamanın çökmesini önler.

```node.js

const fs = require("node:fs");

const readableStream = fs.createReadStream("./file.txt", {
  encoding: "utf-8",
  highWaterMark: 2,
});

const writeableStream = fs.createWriteStream("./file3.txt");

readableStream.on("data", (chunk) => {
  console.log(chunk);
  writeableStream.write(chunk);
});

```

#### pipes

<p>Node.js'deki pipes, veri akışlarını yönetmek için güçlü ve esnek bir araçtır. Otomatik akış yönetimi, hafıza optimizasyonu ve hata yönetimi ile pipes, büyük veri setleri ve karmaşık akış işlemleri için idealdir. readableStream.on("data", callback) yöntemi ise daha düşük seviyeli bir kontrol sağlar ve özel durumlarda kullanışlı olabilir. Her iki yöntem de farklı ihtiyaçlara hizmet eder ve Node.js uygulamalarında verimli veri işleme için önemlidir.Node.js'de pipes (borular), veri akışlarını daha etkin bir şekilde yönetmek için kullanılan bir özelliktir.</p>

```node.js

const fs = require("node:fs");

const readableStream = fs.createReadStream("./file.txt", {
  encoding: "utf-8",
  highWaterMark: 2,
});

const writeableStream = fs.createWriteStream("./file3.txt");

readableStream.pipe(writeableStream); //burada pipe write gibi yazma işlemi yapar.

```

```node.js

const fs = require("node:fs");
const zlib = require("node:zlib");

const gzip = zlib.createGzip();

const readableStream = fs.createReadStream("./file.txt", {
  encoding: "utf-8",
  highWaterMark: 2,
});

readableStream.pipe(gzip).pipe(fs.WriteStream("./file3.txt.gz"));

```

### Uygulama

```node.js

// 1- fs modülünü kullanarak, belirli bir dizindeki bir dosyayı okuyun. Bu dosya, basit bir metin dosyası olabilir.

// 2- Dosyanın içeriğini konsola yazdırın.
// path modülünü kullanarak, dosyanın tam yolunu (absolute path) hesaplayın ve bu yolu konsola yazdırın.

// 3- Dosyanın adını ve uzantısını ayırarak konsola yazdırın.

const fs = require("node:fs");
const path = require("node:path");

// Dosya yolu
const dosyaYolu = path.join(__dirname, "file.txt");

// Dosya okuma
fs.readFile(dosyaYolu, "utf-8", (err, data) => {
  if (err) {
    console.log("Dosya okunurken bir hata oluştu:", hata);
    return;
  }
  console.log("Dosya içeriği:", data);
});

// Tam yolu
console.log("Tam dosya yolu:", dosyaYolu);

// Dosya adı ve uzantısı
console.log("Dosya adı:", path.basename(dosyaYolu));
console.log("Dosya uzantısı:", path.extname(dosyaYolu));

```
### Creating a Node Server

```node.js


const http = require("node:http");

const server = http.createServer((request, response) => {
  response.writeHead(200, { "Content-Type": "text/plain" });
  response.end("Hello World!");
});

server.listen(3000, () => {
  console.log("Server runnig on port 3000");
});

```
#### a) JSON response

```node.js

const http = require("node:http");

const server = http.createServer((request, response) => {
  const person = {
    firstName: "Emin",
    lastName: "Başbayan",
  };

  response.writeHead(200, { "Content-Type": "application/json" });
  response.end(JSON.stringify(person));
});

server.listen(3000, () => {
  console.log("Server runnig on port 3000");
});

```

<p><b>JSON.stringify(person)</b> ifadesi objeyi json formatına döndürür.</p>

#### b) html response 

<b>uygulama-1</b>

```node.js
const http = require("node:http");

const server = http.createServer((request, response) => {
  response.writeHead(200, { "Content-Type": "text/html" });
  response.end("<h1>Hello World!</h1>");
});

server.listen(3000, () => {
  console.log("Server runnig on port 3000");
});
```

<b>uygulama-2</b>

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Node.js Eğitimi</title>
  </head>
  <body>
    <h1>From index.html</h1>
  </body>
</html>

```

```node.js

const http = require("node:http");
const fs = require("node:fs");

const server = http.createServer((request, response) => {
  const person = {
    firstName: "Emin",
    lastName: "Başbayan",
  };

  response.writeHead(200, { "Content-Type": "text/html" });
  // fs.createReadStream(__dirname + "/index.html").pipe(response);
  const html = fs.readFileSync("./index.html", "utf-8");
  response.end(html);
});

server.listen(3000, () => {
  console.log("Server runnig on port 3000");
});
```

<b>uygulama-3</b>

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Node.js Eğitimi</title>
  </head>
  <body>
    <h1>From index.html</h1>
  </body>
</html>

```

```node.js

const http = require("node:http");
const fs = require("node:fs");

const server = http.createServer((request, response) => {
  const person = {
    firstName: "Emin",
    lastName: "Başbayan",
  };

  response.writeHead(200, { "Content-Type": "text/html" });
  fs.createReadStream(__dirname + "/index.html").pipe(response);
});

server.listen(3000, () => {
  console.log("Server runnig on port 3000");
});

```
#### c) html template

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Node.js Eğitimi</title>
  </head>
  <body>
    <h1>Hello {{name}}, welcome to Node.js</h1>
  </body>
</html>

```

```node.js

const http = require("node:http");
const fs = require("node:fs");

const server = http.createServer((request, response) => {
  const name = "Arda";

  response.writeHead(200, { "Content-Type": "text/html" });
  let html = fs.readFileSync("./index.html", "utf-8");
  html = html.replace("{{name}}", name);
  response.end(html);
});

server.listen(3000, () => {
  console.log("Server runnig on port 3000");
});

```
#### d) http routing

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Node.js Eğitimi</title>
  </head>
  <body>
    <h1>Hello {{name}}, welcome to Node.js</h1>
  </body>
</html>

```

```node.js

const fs = require("node:fs");

const server = http.createServer((request, response) => {
  if (request.url === "/") {
    const name = "Arda";
    response.writeHead(200, { "Content-Type": "text/html" });
    let html = fs.readFileSync("./index.html", "utf-8");
    html = html.replace("{{name}}", name);
    response.end(html);
  } else if (request.url === "/products") {
    response.writeHead(200, { "Content-Type": "text/plain" });
    response.end("Products Page");
  } else if (request.url === "/api") {
    response.writeHead(200, { "Content-Type": "application/json" });
    response.end(
      JSON.stringify({
        firsName: "Emin",
        lastName: "Başbayan",
      })
    );
  } else {
    response.writeHead(404);
    response.end("Page not found!");
  }
});

const PORT = 3000;

server.listen(PORT, () => {
  console.log(`Server runnig on port ${PORT}`);
});

```

<p><b>request.url</b> özelliği ile gelen URL sorgu dizgisini alabiliyoruz ve gelen url'e göre if ve else ile veya switch ile sayfa yönlendirmesi yapabiliyoruz. Ayrıca, <b>request.method</b> özelliği ile HTTP metodlarına <b>(GET, POST, PUT, DELETE)</b> göre de farklı işlemler yapabiliriz.</p>

### Proje oluşturma

<p>Öncelikle yeni bir proje klasörü oluşturalım:</p>

```node.js
mkdir express-baslangic
cd express-baslangic
```

<p>Ardından bir Node.js projesi başlatalım:</p>

```node.js
npm init -y
```

<p>Bu komut proje klasöründe bir package.json dosyası oluşturur.</p>

<p>Örnek başlangıç yapısı:</p>

```node.js
express-baslangic/
├── package.json
└── server.js
```

<p>Daha sonra HTML sayfalarımızı eklediğimizde proje yapımız şu hâle gelecektir:</p>

```node.js
express-baslangic/
├── views/
│   ├── index.html
│   ├── new-page.html
│   └── 404.html
├── package.json
└── server.js
```

### Express Kurulumu

<p>Express’i projeye normal bir bağımlılık olarak eklemek için şu komutu çalıştırırız:</p>

```bash
npm install express
```

<p>Bunun kısa yazımı da kullanılabilir:</p>

```bash
npm i express
```

<p>Express, <b>package.json</b> dosyasındaki <b>dependencies</b> alanına otomatik olarak eklenir. Güncel npm kullanımında ayrıca --save parametresi yazılması gerekmez. Resmî Express kurulum dokümanı da kurulumu <b>npm install express</b> komutuyla göstermektedir.</p>

Örnek:

```node.js
{
  "dependencies": {
    "express": "^5.0.0"
  }
}
```

### İlk Express Uygulamasını Oluşturma

<p>server.js dosyamızı oluşturalım:</p>

```node.js
const express = require("express");

const app = express();
const PORT = process.env.PORT || 3500;

app.listen(PORT, () => {
  console.log(`Sunucu ${PORT} portunda çalışıyor.`);
});
```

#### Express uygulaması oluşturma

```node.js
const app = express();
```

<p>express() fonksiyonu çağrıldığında bir Express uygulama nesnesi oluşturulur.</p>

Bu nesne üzerinden:

* Route tanımlayabiliriz.
* Middleware ekleyebiliriz.
* Sunucuyu başlatabiliriz.
* Ayarları yönetebiliriz.
* HTTP isteklerine cevap verebiliriz.

<p>Express örneklerinde bu nesne genellikle <b>app</b> adıyla tanımlanır.</p>


### Express 5 Route Sözdizimi Hakkında Önemli Not

<p>Eski Express eğitimlerinde şu tür route tanımları görülebilir:</p>

```node.js
app.get("/index(.html)?", handler);
```

veya

```node.js
app.get("/*", handler);
```

<p>Ancak Express 5’te string route kalıplarının davranışında önemli değişiklikler yapılmıştır:</p>

* İsimsiz * wildcard kullanımı değiştirilmiştir.
* ? karakteri artık eski biçimde optional route parçası olarak kullanılamaz.
* Bazı düzenli ifade karakterleri string route içinde desteklenmez.
* Wildcard parametrelerine isim verilmesi gerekir.

<p>Express 5 de yapı aşağıdaki gibi değiştirilmiştir:</p>

```node.js
app.get(["/", "/index", "/index.html"], handler);
```

### Express Api and Middlewear

```node.js

const express = require("express");
const fs = require("fs");
const app = express();
const path = require("node:path");


app.use(express.json()); //json'ni javascript'e çevirir.

const filePath = "data.json";

const readData = () => {
  const jsonData = fs.readFileSync(filePath);
  return JSON.parse(jsonData);
};

const writeData = (users) => {
  fs.writeFileSync(filePath, JSON.stringify(users, null, 2));
};

//read
app.get("/", (req, res) => {
  const data = readData();
  res.json(data);
});

//create
app.post("/", (req, res) => {
  const newUser = req.body;
  let users = readData();
  users = [...users, newUser];
  writeData(users);
  res.status(201).json(users);
});

//update
app.put("/:id", (req, res) => {
  const { id } = req.params;
  const updateData = req.body;
  let users = readData();

  users = users.map((user) =>
    user.id === Number(id) ? { ...user, ...updateData } : user
  );
  writeData(users);
  res.json(users);
});

//delete
app.delete("/:id", (req, res) => {
  const id = req.params.id;
  let users = readData();
  users = users.filter((user) => user.id !== Number(id));
  writeData(users);
  res.status(204).json(users);
});

app.get("^/$|index(.html)?", (req, res) => {
  res.status(200).sendFile(path.join(__dirname, "views", "index.html"));
});

app.get("/products(.html)?", (req, res) => {
  res.status(200).sendFile(path.join(__dirname, "views", "products.html"));
});

app.get("/new-page.html", (req, res) => {
  res.status(200).sendFile(path.join(__dirname, "views", "new-page.html"));
});

app.get("/old-page", (req, res) => {
  res.redirect(301, "/new-page.html");
});

app.get("/api/customers", (req, res) => {
  res.status(200).json([
    {
      name: "Emin Başbayan",
      address: {
        country: "Turkey",
        city: "İstanbul",
      },
    },
  ]);
});

app.get(
  "/admin.html",
  (req, res, next) => {
    req.customData = "Erkan Yildirim";
    next();
  },
  (req, res, next) => {
    console.log(req.customData);
    next();
  },
  (req, res) => {
    res.send("Finish!");
  }
);

//app.use((req, res) => {
//res.status(404).send("Page not found!");
//});

app.all("*", (req, res) => {
  res.status(404).sendFile(path.join(__dirname, "views", "404.html"));
});

const port = 3000;
app.listen(port, () => {
  console.log(`Server running on port ${port}`);
});


```
### Geliştirme Ortamı İçin Nodemon Kurulumu

<p>Normalde sunucumuzu şu komutla çalıştırabiliriz:</p>

```node.js
node server.js
```

<p>Ancak dosyada değişiklik yaptığımızda sunucuyu kapatıp yeniden başlatmamız gerekir.Bu işlemi otomatikleştirmek için nodemon kullanabiliriz:</p>

```node.js
npm install --save-dev nodemon
```

<p>Ardından package.json dosyasına bir geliştirme komutu ekleyelim:</p>

```json
{
  "scripts": {
    "start": "node server.js",
    "dev": "nodemon server.js"
  }
}
```

<p>Artık geliştirme sunucusunu şu komutla çalıştırabiliriz:</p>

```node.js
npm run dev
```

<p>server.js dosyasında değişiklik yapıp kaydettiğimizde nodemon sunucuyu otomatik olarak yeniden başlatır.</p>

#### nodemon configuration

```json

//package.json

{
  "name": "2024-2-nodejs-bootcamp",
  "version": "1.0.0",
  "main": "index.js",
  "scripts": {
    "test": "echo \"Error: no test specified\" && exit 1",
    "start": "node server.js",
    "dev": "nodemon server.js",
    "watch": "node --watch server.js"
  },
  "keywords": [],
  "author": "",
  "license": "ISC",
  "description": "",
  "dependencies": {
    "express": "^4.19.2",
    "nodemon": "^3.1.0"
  }
}

```
### Route
#### server.js
```node.js

//server.js

const path = require("node:path");
const express = require("express");
const cors = require("cors");
const cookieParser = require("cookie-parser");
const mongoose = require("mongoose");
const app = express();
const errorHandler = require("./middleware/errorHandler");
const reqHandler = require("./middleware/reqHandler");
const verifyJWT = require("./middleware/verifyJWT.js");

require("dotenv").config();

const mongoDbConnect = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("Connected to mongoDb!");
  } catch (err) {
    console.log(err);
  }
};

const whiteList = [
  "https://www.google.com.tr",
  "https://bilgisayargenetigi.com",
  "http://localhost:3000",
  "http://127.0.0.1:5500",
];

app.use(reqHandler);

const corsOptions = {
  origin: (origin, callback) => {
    if (whiteList.indexOf(origin) !== -1 || !origin) {
      callback(null, true);
    } else {
      callback(new Error("Bu adrese izin verilmedi!"));
    }
  },
};

// Middleware to parse JSON bodies
app.use(express.json());

// Middleware for cookies
app.use(cookieParser());

// Cross Origin Resource Sharing (CORS)
app.use(cors(corsOptions));

// form verilerini ayrıştırmak için middleware
app.use(express.urlencoded({ extended: false }));

// routes
app.use("/", require("./routes/route.js"));
app.use("/register", require("./routes/register.js"));
app.use("/auth", require("./routes/auth.js"));
app.use("/logout", require("./routes/logout.js"));
app.use("/refresh", require("./routes/refresh.js"));

app.use(verifyJWT);
app.use("/products", require("./routes/api/products.js"));

app.all("*", (req, res) => {
  res.status(404).sendFile(path.join(__dirname, "views", "404.html"));
});

app.use(errorHandler);

const port = 3000;
app.listen(port, () => {
  console.log(`Server runnig on port ${port}`);
  mongoDbConnect();
});


```
<b><i>app.use(express.urlencoded({ extended: false }));</i></b>

<p>Bu middleware, gelen POST isteklerinde URL kodlamalı verileri ayrıştırır ve req.body nesnesine ekler. Örneğin, form gönderildiğinde username ve password alanları req.body nesnesinde erişilebilir hale gelir.</p>

<b><i>app.use(errorHandler);</i></b>

<p>Eğer herhangi bir middleware içinde veya route tanımlarında bir hata meydana gelirse, Express bu hatayı yakalar ve <b>errorHandler</b> middleware'ine iletir. <b>Express.js</b> middleware zincirinde bir middleware'in hata işleyici olarak tanınması için dört argümana sahip olması gerekmektedir: <b>err, req, res ve next</b>. Bu dört argüman, middleware'in bir hata işleyici olduğunu belirtir ve yalnızca bir hata meydana geldiğinde çağrılır. Diğer middleware'ler ise genellikle üç argümana sahiptir: <b>req, res ve next</b>.</p>

<b><i>app.use(express.json());</i></b>

<p>İstemciden gelen POST, PUT veya diğer HTTP isteklerinde gönderilen JSON verilerini ayrıştırmak için <b>app.use(express.json())</b> kullanılır. Bu middleware, gelen JSON verilerini JavaScript nesnesine dönüştürür ve req.body nesnesine ekler. Bu sayede, sunucu tarafında gelen verileri işleyebilir ve kullanabilirsiniz.</p>

#### route.js

```node.js

//route.js

const express = require("express");
const router = express.Router();

const fs = require("fs");
const path = require("path");

const filePath = "data.json";

const readData = () => {
  const jsonData = fs.readFileSync(filePath);
  return JSON.parse(jsonData);
};

const writeData = (users) => {
  fs.writeFileSync(filePath, JSON.stringify(users, null, 2));
};

// index.html dosyasını işleyen route
router.get("/", (req, res) => {
  res.status(200).sendFile(path.join(__dirname, "..", "views", "index.html"));
});

// form verilerini işleyen route
router.post("/submit-form", (req, res) => {
  const username = req.body.username;
  const password = req.body.password;
  res.send(`Username: ${username}, Password: ${password}`);
});

//! CRUD

// read
router.get("/api/users/get-all", (req, res) => {
  const data = readData();
  res.json(data);
});

// create
router.post("/api/users/create", (req, res) => {
  const newUser = req.body;
  let users = readData();
  users = [...users, newUser];
  fs.writeFileSync(filePath, JSON.stringify(users, null, 2));
  res.status(201).json(users);
});

// update
router.put("/api/users/:id", (req, res) => {
  const { id } = req.params;
  const updatedData = req.body;
  let users = readData();
  users = users.map((user) =>
    user.id === Number(id) ? { ...user, ...updatedData } : user
  );
  writeData(users);
  res.json(users);
});

// delete
router.delete("/api/users/:id", (req, res) => {
  const id = req.params.id;
  let users = readData();
  users = users.filter((user) => user.id !== Number(id));
  writeData(users);
  res.status(204).json(users);
});

module.exports = router;

```
<p><b>res.json</b> metodu, JavaScript nesnesini JSON formatına dönüştürerek HTTP yanıtının gövdesine ekler. Bu metot, Express.js içinde sıkça kullanılır ve otomatik olarak yanıtın Content-Type başlığını application/json olarak ayarlar.</p>

#### products.js

```node.js

//products.js

const express = require("express");
const {
  getAllProducts,
  createNewProduct,
  updateProduct,
  getProductById,
  deleteProduct,
} = require("../../controllers/productsController");
const router = express.Router();

router
  .route("/")
  .get(getAllProducts)
  .post(createNewProduct)
  .put(updateProduct)
  .delete(deleteProduct);

router.route("/:productId").get(getProductById);

module.exports = router;

```
#### productsController.js

```javascript

//productsController.js

const data = {};
data.products = require("../models/products.json");

const getAllProducts = (req, res) => {
  res.json(data.products);
};

const createNewProduct = (req, res) => {
  res.json({
    productName: req.body.productName,
    categoryName: req.body.categoryName,
  });
};

const updateProduct = (req, res) => {
  res.json({
    productName: req.body.productName,
    categoryName: req.body.categoryName,
  });
};

const deleteProduct = (req, res) => {
  res.json({
    id: req.body.id,
  });
};

const getProductById = (req, res) => {
  const productId = req.params.productId;
  const findProduct = data.products.find(
    (item) => item.id === Number(productId)
  );
  res.json(findProduct);
};

module.exports = {
  getAllProducts,
  createNewProduct,
  updateProduct,
  deleteProduct,
  getProductById,
};


```
<b><i>const data = {};
data.products = require("../models/products.json");</i></b>

<p><b>require</b> ifadesi, belirtilen JSON dosyasını okuyup otomatik olarak parse eder ve bir JavaScript nesnesi olarak yükler.</p>

#### errorHandler.js

```node.js

//errorHandler.js

const logEvents = require("./logEvents");

const errorHandler = (err, req, res, next) => {
  logEvents(`${err.name}: ${err.message}`, "errLog.txt");
  next();
};

module.exports = errorHandler;

```
#### logEvents.js

```node.js

//logEvents.js

const { v4: uuid } = require("uuid");
const { format } = require("date-fns");

const fs = require("node:fs");
const fsPromises = require("node:fs/promises");
const path = require("node:path");

const logEvents = async (message, fileName) => {
  const dateTime = `${format(new Date(), "yyyyMMdd\tHH:mm:ss")}`;
  const logItem = `\n${dateTime}\t${uuid()}\t${message}`;
  try {
    if (!fs.existsSync(path.join(__dirname, "..", "logs"))) {
      await fsPromises.mkdir(path.join(__dirname, "..", "logs"));
    }
    await fsPromises.appendFile(
      path.join(__dirname, "..", "logs", fileName),
      logItem
    );
  } catch (error) {
    console.log(error);
  }
};

module.exports = logEvents;

```

<p>

<b>logItem</b>, loglanacak olan mesajı formatlayarak belirli bir dosyaya eklemeyi amaçlayan bir değişkendir. Bu değişken, loglama işlemi sırasında kaydedilecek olan tüm bilgileri içeren bir string oluşturur. Bu string, tarih ve saat bilgisi, benzersiz bir kimlik (UUID) ve log mesajını içerir. <b>logItem</b>, dosyaya yazılacak olan log kaydını temsil eder.

</p>


#### reqHandler.js

```node.js 

//reqHandler.js

const logEvents = require("./logEvents");

const reqHandler = (req, res, next) => {
  logEvents(`${req.method}\t${req.headers.origin}\t${req.url}`, "reqLog.txt");
  next();
};

module.exports = reqHandler;

```
### Authentication

| npm  | url |
| ------------- | ------------- |
| npm i bcrypt  | https://www.npmjs.com/package/bcrypt  |
| npm i cors    | https://www.npmjs.com/package/cors  |
| npm i date-fns    | https://www.npmjs.com/package/date-fns  |
| npm i uuid    | https://www.npmjs.com/package/uuid  |
| npm i express    | https://www.npmjs.com/package/express  |
| npm i nodemon   | https://www.npmjs.com/package/nodemon |

#### server.js

```node.js

//server.js

const path = require("node:path");
const express = require("express");
const cors = require("cors");
const app = express();
const errorHandler = require("./middleware/errorHandler");
const reqHandler = require("./middleware/reqHandler");

const whiteList = [
  "https://www.google.com.tr",
  "https://bilgisayargenetigi.com",
  "http://localhost:3000",
  "http://127.0.0.1:5500",
];

app.use(reqHandler);

const corsOptions = {
  origin: (origin, callback) => {
    if (whiteList.indexOf(origin) !== -1 || !origin) {
      callback(null, true);
    } else {
      callback(new Error("Bu adrese izin verilmedi!"));
    }
  },
};

// Middleware to parse JSON bodies
app.use(express.json());

// Cross Origin Resource Sharing (CORS)
app.use(cors(corsOptions));

// form verilerini ayrıştırmak için middleware
app.use(express.urlencoded({ extended: false }));

// routes
app.use("/", require("./routes/route.js"));
app.use("/products", require("./routes/api/products.js"));
app.use("/register", require("./routes/register.js"));
app.use("/auth", require("./routes/auth.js"));

app.all("*", (req, res) => {
  res.status(404).sendFile(path.join(__dirname, "views", "404.html"));
});

app.use(errorHandler);

const port = 3000;
app.listen(port, () => {
  console.log(`Server runnig on port ${port}`);
});

```
#### auth.js

```node.js

//auth.js

const express = require("express");
const router = express.Router();
const authController = require("../controllers/authController");

router.post("/", authController.handleLogin);

module.exports = router;


```

#### authController.js

_**const bcrypt = require("bcrypt");**_ şifreleme işlemleri için kullanılan bir yapıdır.<b>npm i bcrypt</b> komutu ile sisteme indirilmelidir.

_**const match = await bcrypt.compare(pwd, foundUser.password);**_  bcrypt.compare, pwd değişkeni ile girilen hash'li şifre karşılaştırması yapmaktadır.

```node.js

//authController.js

const usersDB = {
  users: require("../models/users.json"),
};

const bcrypt = require("bcrypt");

const handleLogin = async (req, res) => {
  const { user, pwd } = req.body;

  if (!user || !pwd) {
    return res.status(400).json({
      message: "Username and password are required!",
    });
  }

  const foundUser = usersDB.users.find((person) => person.username === user);

  if (!foundUser) {
    return res.status(401).json({
      message: "Böyle bir kullanıcı bulunamadı!",
    });
  }

  const match = await bcrypt.compare(pwd, foundUser.password);

  if (match) {
    return res.status(200).json({
      success: `user ${user} is log in!`,
    });
  }

  res.status(401).json({
    message: "Şifre yanlış!",
  });
};

module.exports = {
  handleLogin,
};

```
#### register.js

```register.js

//register.js

const express = require("express");
const router = express.Router();
const registerController = require("../controllers/registerController");

router.post("/", registerController.handleNewUser);

module.exports = router;


```

#### registerController.js

_**const hashedPwd = await bcrypt.hash(pwd, 10);**_ pwd değişkeni ile girilen şifreyi 10 hassasiyetinde hash'li şifre üretmektedir.

```node.js

//registerController.js

const usersDB = {
  users: require("../models/users.json"),
  setUsers: function (data) {
    this.users = data;
  },
};

const fsPromises = require("node:fs/promises");
const path = require("node:path");

const bcrypt = require("bcrypt");

const handleNewUser = async (req, res) => {
  const user = req.body.user;
  const pwd = req.body.pwd;

  if (!user || !pwd) {
    return res.status(400).json({
      message: "Username and password are required!",
    });
  }

  const duplicate = usersDB.users.find((person) => person.username === user);
  if (duplicate) return res.sendStatus(409);

  try {
    const hashedPwd = await bcrypt.hash(pwd, 10);

    const newUser = {
      username: user,
      password: hashedPwd,
    };

    usersDB.setUsers([...usersDB.users, newUser]);
    await fsPromises.writeFile(
      path.join(__dirname, "..", "models", "users.json"),
      JSON.stringify(usersDB.users)
    );

    res.status(201).json({
      success: `New user ${user} created!`,
    });
  } catch (error) {
    console.log(error);
  }
};

module.exports = {
  handleNewUser,
};


```
#### Access token secret & Refresh token secret

| npm  | url |
| ------------- | ------------- |
| npm i jsonwebtoken  | https://www.npmjs.com/package/jsonwebtoken  |
| npm i dotenv  | https://www.npmjs.com/package/dotenv  |

<b>require("crypto").randomBytes(32).toString('hex')</b>

<img width="479" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/c624d7e3-7a99-4378-a5fc-6cef7790c6d8">

#### authController.js

<b>require("dotenv").config()</b> ifadesi, Node.js uygulamalarında .env dosyasındaki çevresel değişkenleri yüklemek ve bu değişkenlere erişim sağlamak için kullanılır. Bu, özellikle hassas bilgilerin (örneğin, API anahtarları, veritabanı bağlantı bilgileri, gizli anahtarlar vb.) kodda doğrudan yer almasını önlemek amacıyla kullanılır.

<b>require("dotenv").config()</b> ifadesi, .env dosyasını yükler ve bu dosyada tanımlanan tüm çevresel değişkenleri process.env nesnesine ekler. Bu sayede, kodunuzun herhangi bir yerinde bu değişkenlere erişebilirsiniz.

```node.js 

//authController.js

const usersDB = {
  users: require("../models/users.json"),
  setUsers: function (data) {
    this.users = data;
  },
};

const fsPromises = require("node:fs/promises");
const path = require("node:path");

const bcrypt = require("bcrypt");
const jwt = require("jsonwebtoken");
require("dotenv").config();

const handleLogin = async (req, res) => {
  const { user, pwd } = req.body;

  if (!user || !pwd) {
    return res.status(400).json({
      message: "Username and password are required!",
    });
  }

  const foundUser = usersDB.users.find((person) => person.username === user);

  if (!foundUser) {
    return res.status(401).json({
      message: "Böyle bir kullanıcı bulunamadı!",
    });
  }

  const match = await bcrypt.compare(pwd, foundUser.password);

  if (match) {
    const accessToken = jwt.sign(
      { username: foundUser.username },
      process.env.ACCESS_TOKEN_SECRET,
      {
        algorithm: "HS256",
        expiresIn: "2m",
      }
    );

    const refreshToken = jwt.sign(
      { username: foundUser.username },
      process.env.REFRESH_TOKEN_SECRET,
      {
        algorithm: "HS256",
        expiresIn: "1d",
      }
    );

    const otherUsers = usersDB.users.filter((person) => {
      return person.username !== foundUser.username;
    });

    const currentUser = { ...foundUser, refreshToken }; //refreshToken users.json dosyasına yazılmaktadır.
    usersDB.setUsers([...otherUsers, currentUser]);

    await fsPromises.writeFile(
      path.join(__dirname, "..", "models", "users.json"),
      JSON.stringify(usersDB.users)
    );

    res.cookie("jwt", refreshToken, {
      httpOnly: true,
      maxAge: 24 * 60 * 60 * 1000, // one day
    });

    return res.status(200).json({
      accessToken,
      success: `user ${user} is log in!`,
    });
  }

  res.status(401).json({
    message: "Şifre yanlış!",
  });
};

module.exports = {
  handleLogin,
};


```

##### JWT Amaç ve İşlev

```node.js

const accessToken = jwt.sign(
      { username: foundUser.username },
      process.env.ACCESS_TOKEN_SECRET,
      {
        algorithm: "HS256",
        expiresIn: "2m",
      }
    );

```

<b>1. JWT (JSON Web Token) Oluşturma:</b>

Amaç: JWT, kullanıcıların kimliğini doğrulamak ve bu doğrulamanın sonucu olarak güvenli bir şekilde veri alışverişi yapmak için kullanılan kompakt, URL güvenli bir temsil biçimidir. Bu tokenlar, kullanıcının kimliğini ve diğer bilgileri içeren, güvenli bir şekilde imzalanmış ve opsiyonel olarak şifrelenmiş bir dizi JSON objesidir.
Kullanıcı Bilgilerini Taşıma:

<b>2. Kod: { username: foundUser.username }</b>

Amaç: Bu kısım, JWT'nin payload (yük) bölümünde taşınacak kullanıcı bilgilerini tanımlar. Burada sadece kullanıcının kullanıcı adını taşıyan basit bir obje oluşturulmuştur. Bu obje, token'ı alan tarafa kullanıcının kimliğini doğrulamak için kullanılır.
Gizli Anahtar Kullanma:

<b>Kod: process.env.ACCESS_TOKEN_SECRET</b>
Amaç: Bu, token'ı imzalamak için kullanılan gizli anahtardır. Bu anahtar, token'ın güvenliğini sağlar ve token'ın değiştirilmediğini doğrular. .env dosyasından alınan bu değer, uygulamanın güvenlik ayarlarına göre değişebilir ve kodda hard-coded edilmemesi önerilir.
Algoritma Belirleme:

<b>Kod: algorithm: "HS256"</b>
Amaç: Bu, token'ı imzalamak için kullanılacak algoritmayı belirtir. HS256, HMAC-SHA256 (Hash-based Message Authentication Code with SHA-256) algoritmasını temsil eder ve JWT'nin imzasını oluşturmak için kullanılır.
Geçerlilik Süresi Belirleme:

<b>Kod: expiresIn: "2m"</b>
Amaç: Bu, oluşturulan token'ın ne kadar süreyle geçerli olacağını belirtir. Bu örnekte, token 2 dakika geçerli olacaktır. Bu sürenin sonunda token geçerliliğini yitirir ve kullanıcının yeniden kimlik doğrulaması yapması gerekir.

<b>Özet</b>
Bu kod parçası, başarılı bir kimlik doğrulamasından sonra bir JWT oluşturur ve bu token'ı kullanıcıya döner. Token, kullanıcı bilgilerini (örneğin, kullanıcı adı) taşır ve belirtilen bir süre boyunca geçerlidir. Bu token, kullanıcı ile sunucu arasındaki iletişimde kimlik doğrulama ve yetkilendirme amacıyla kullanılır. Ayrıca, token'ın imzalanması, token'ın güvenliğini sağlar ve token'ın geçerli olduğunu doğrular.

#### verifyJWT.js

```node.js

const jwt = require("jsonwebtoken");
require("dotenv").config();

const verifyToken = (req, res, next) => {
  const authHeader = req.headers["authorization"];
  if (!authHeader) return res.sendStatus(401);
  const token = authHeader.split(" ")[1]; //Bearer kısmını almaz sadece token kısmını alır.
  jwt.verify(token, process.env.ACCESS_TOKEN_SECRET, (err, decoded) => {
    if (err) return res.sendStatus(403);
    req.user = decoded.username;
    next();
  });
};

module.exports = verifyToken;


```
<b>jwt.verify</b> fonksiyonu başarılı bir doğrulama işlemi gerçekleştirdiğinde, decoded değişkeni JWT'nin payload kısmındaki bilgileri içerir. Bu bilgiler, JWT oluşturulurken payload kısmına eklenen tüm verileri kapsar ve genellikle kimlik doğrulama ve yetkilendirme işlemlerinde kullanılır. Header ve signature bilgileri decoded değişkeninde yer almaz; bu bilgiler doğrulama işlemi sırasında kontrol edilir ancak doğrudan erişim sağlanmaz.


<b>jwt.verify Fonksiyonunun İşleyişi</b>

1. <b>Token Ayrıştırma:</b>

JWT, üç parçadan oluşan bir dize olarak temsil edilir: header (başlık), payload (yük), ve signature (imza). jwt.verify fonksiyonu ilk olarak bu parçaları ayırır.
JWT şu formattadır: header.payload.signature

2. <b>Base64URL Çözümleme:</b>

header ve payload Base64URL ile kodlanmıştır. jwt.verify bu parçaları Base64URL formatından çözümleyerek orijinal JSON nesnelerine dönüştürür.

3. <b>İmza Doğrulama:</b>

Token oluşturulurken kullanılan gizli anahtar (secret) ve algoritma ile token'ın imzasını tekrar hesaplar.
Bu imza, token'ın header ve payload kısımlarının doğruluğunu garanti eder. jwt.verify, verilen secret (bu durumda process.env.ACCESS_TOKEN_SECRET) ve token'ın header kısmında belirtilen algoritmayı kullanarak token'ın imzasını doğrular.
Eğer hesaplanan imza, token'ın içindeki imza ile eşleşmezse, token geçersiz sayılır ve hata döndürülür.

4. <b>Kapsam ve Süre Kontrolü:</b>

JWT'nin payload kısmında genellikle token'ın süresinin dolup dolmadığını belirten bir exp (expiration) alanı bulunur. jwt.verify, bu alandaki zaman damgasını kontrol eder.
Eğer token'ın süresi dolmuşsa, doğrulama başarısız olur ve bir hata döndürülür.

5. <b>Ek Kriterler:</b>

Ayrıca, payload kısmında belirli kriterlere göre token'ın geçerliliği kontrol edilebilir. Örneğin, belirli bir kullanıcıya veya role ait olup olmadığı gibi.

#### refreshTokenController.js

```node.js

//refreshTokenController.js

const usersDB = {
  users: require("../models/users.json"),
  setUsers: function (data) {
    this.users = data;
  },
};

const jwt = require("jsonwebtoken");
require("dotenv").config();

const handleRefreshToken = (req, res) => {
  const cookies = req.cookies;
  if (!cookies?.jwt) return res.sendStatus(401);
  const refreshToken = cookies.jwt;

  const foundUser = usersDB.users.find((person) => {
    return person.refreshToken === refreshToken;
  });

  if (!foundUser) return res.sendStatus(403);

  jwt.verify(
    refreshToken,
    process.env.REFRESH_TOKEN_SECRET,   //Belli bir süre sonra ACCESS_TOKEN_SECRET süresi bittiğinden 
                                        //dolayı sistemde refresh servisi ile refresh token 
                                        //üzerinden access token alınır.
                       
    (err, decoded) => {
      if (err || foundUser.username !== decoded.username) {
        return res.sendStatus(403);
      }

      const accessToken = jwt.sign(
        { username: decoded.username },
        process.env.ACCESS_TOKEN_SECRET,
        {
          expiresIn: "2m",
        }
      );
      res.json({ accessToken });
    }
  );
};

module.exports = {
  handleRefreshToken,
};


```
### Libuv

<p>Node.js çalışma zamanı, JavaScript programlarını tarayıcı dışında çalıştırmak için gerekli tüm bileşenleri sağlayan bir ortamdır.Bu ortamın temel bileşenleri şunlardır:</p>

<img width="278" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/0760bddf-45c8-4e40-ae47-00de8427e3e5">

<b>V8:</b> <p>Google tarafından geliştirilen ve JavaScript kodunu makine koduna dönüştüren bir JavaScript motorudur. V8, yüksek performanslı JavaScript yürütmesi sağlar ve Node.js'nin çekirdek bileşenlerinden biridir.</p>

<b>libuv:</b> <p>Asenkron I/O işlemleri ve olay döngüsü yönetimi gibi düşük seviyeli görevleri yerine getiren bir kütüphanedir. libuv, Node.js'nin asenkron olay tabanlı mimarisini mümkün kılarak, yüksek verimli ve ölçeklenebilir uygulamalar geliştirilmesine olanak tanır.</p>

<b>C++ Özellikleri:</b>

<p>Node.js, düşük seviyeli sistem görevlerini gerçekleştirmek için C++ ile yazılmış bazı özelliklere sahiptir. Bu özellikler arasında dosya sistemi erişimi, ağ işlemleri ve diğer sistem kaynaklarına erişim bulunur. Bu sayede, Node.js JavaScript kütüphanesi üzerinden bu özelliklere erişim sağlanabilir.</p>

<b>Node.js ve Asenkron Davranış</b>

<p>Eğer JavaScript bu kadar kısıtlayıcı ise, fs.readFile veya http.createServer gibi yöntemlerin asenkron davranışını nasıl açıklarız? Bu noktada, sadece JavaScript'in kendisi bu asenkron davranışı açıklamak için yeterli değildir. Node.js, JavaScript'in dışında yeni parçalara ihtiyaç duyar ve bu parçalardan biri de harici bağımlılık olan libuv'dir.</p>

<p>Libuv, Node.js'nin asenkron olay tabanlı mimarisinin temelini oluşturur. Bu kütüphane, asenkron I/O işlemlerini yönetir ve Node.js'nin yüksek performanslı, ölçeklenebilir uygulamalar geliştirmesine olanak tanır. Libuv, olay döngüsü yönetimi, asenkron I/O işlemleri ve diğer düşük seviyeli görevleri yerine getirir.</p>

#### Node.js libuv Nedir ve Nasıl Çalışır?

<p>
Node.js, hızlı ve ölçeklenebilir ağ uygulamaları oluşturmak için kullanılan popüler bir JavaScript çalışma zamanı ortamıdır. Bu başarının arkasındaki önemli unsurlardan biri, C dilinde yazılmış olan ve Node.js'nin asenkron, non-blocking (engelleyici olmayan) işlemlerini yöneten libuv kütüphanesidir.

Libuv, çok platformlu (cross-platform) ve açık kaynak kodlu bir kütüphanedir. Başlangıçta Node.js için geliştirilmiş olsa da, diğer projelerde de yaygın olarak kullanılmaktadır. Libuv'nin temel amacı, asenkron I/O işlemlerini (girdi/çıktı işlemleri) yönetmek ve bu işlemlerin işletim sistemi düzeyindeki karmaşıklığını uygulama geliştiricilerinden gizlemektir. Libuv, bu karmaşıklığı yönetmek için iki ana mekanizma kullanır: Thread pool (iş parçacığı havuzu) ve event loop (olay döngüsü).
</p>

<img width="399" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/6d518dcd-9ef8-4014-95c0-17e0f80b147d">

<b>Libuv İsminin Kökeni ve Anlamı</b>

Libuv'nin ismi, "library for Unix and V8" (Unix ve V8 için kütüphane) kelimelerinden gelmektedir. Bu isim, libuv'nin Node.js'nin ihtiyaçlarını karşılamak üzere tasarlandığını ve iki ana bileşene dayandığını ifade eder:

<b>1.</b> Unix: Libuv, çok platformlu bir kütüphane olduğu için Unix tabanlı sistemlerle uyumludur. Bununla birlikte, Windows gibi diğer işletim sistemlerini de destekler. Bu çok platformlu desteği sayesinde, Node.js uygulamaları farklı işletim sistemlerinde tutarlı bir şekilde çalışabilir.

<b>2.</b> V8: V8, Google tarafından geliştirilen ve Node.js'nin JavaScript motoru olarak kullanılan yüksek performanslı bir JavaScript motorudur. Libuv, V8 motorunun üzerinde çalışarak, Node.js'nin asenkron I/O işlemlerini yönetmesine olanak tanır. V8'in hızını ve verimliliğini kullanarak, Node.js'nin yüksek performanslı asenkron işlemleri gerçekleştirmesine yardımcı olur.

Libuv, bu iki bileşenin ihtiyaçlarını karşılamak üzere tasarlanmış ve adını bu bileşenlerden almıştır. Bu isim, libuv'nin temel amaçlarını ve işlevlerini özetleyen bir nitelik taşır.

#### libuv Nasıl Çalışır?

<p>Libuv'nin çalışma prensibi, iki ana bileşen üzerine kuruludur: thread pool ve event loop. Bu iki bileşen, asenkron işlemleri yönetmenin temel yollarını sağlar.</p>

<img width="572" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/3ed6fe4f-2799-404a-af0a-b59c1f91a2cd">

<b>Thread Pool</b>

Thread pool, CPU'ya bağlı işlemlerin asenkron olarak yürütülmesini sağlar. Özellikle, dosya sistemi işlemleri, DNS sorguları ve bazı kriptografik işlemler gibi zaman alan işlemler, thread pool tarafından yönetilir. Bu işlemler, ana iş parçacığını bloke etmeden arka planda yürütülür. Thread pool, belirli sayıda iş parçacığından oluşur ve bu iş parçacıkları, görev kuyruğundan aldıkları işleri sırayla işler. Böylece, yoğun CPU işlemleri bile ana iş parçacığını bloke etmeden gerçekleştirilebilir.

<b>Event Loop</b>

Event loop, Node.js'nin kalbinde yer alır ve tüm asenkron işlemleri yönetir. Olay döngüsü, işlemleri sıraya koyar ve uygun olduklarında çalıştırır. Bu döngü, sürekli olarak çalışır ve olay kuyruğunda bekleyen görevleri işler. Event loop'un temel çalışma adımları şu şekildedir:

**1. Timers (Zamanlayıcılar):** setTimeout ve setInterval gibi zamanlayıcı işlevleri kontrol eder ve süresi dolanları yürütür.

**2. I/O Callbacks (I/O Geri Aramaları):** Tamamlanan I/O işlemlerinin geri aramalarını yürütür.

**3. Idle, Prepare:** İç işlemler için ayrılmış adımlardır.

**4. Poll (Anket):** Yeni I/O olaylarını bekler ve mevcut I/O olaylarını işler.

**5. Check:** setImmediate geri aramalarını yürütür.

**6. Close Callbacks (Kapatma Geri Aramaları):** Kapatma olayları için geri aramaları işler, örneğin soket kapanışları.

Event loop, bu adımları döngüsel olarak tekrarlar ve her bir adımda, sıradaki uygun görevleri işler. Bu sayede, Node.js tek bir iş parçacığında çalışırken bile yüksek performanslı asenkron işlemleri yönetebilir.

#### Asekro işlemleri çalışma şekli aşağıdaki gibidir.

**1. Event Loop Kuyruğu (Event Loop Queue):**

* Event Loop, bir kuyruk (queue) ile çalışır. Bu kuyrukta farklı görevler (örneğin, I/O işlemleri, zamanlayıcılar, vs.) sıraya konur.

**2. Thread Pool:**

* Engelleyici (blocking) I/O işlemleri veya CPU yoğun işlemler event loop tarafından libuv'nin thread pool'una gönderilir.
* libuv, bu işlemleri havuzdaki iş parçacıklarından (threads) birine atar.

**3. İşlem Tamamlandığında:**

Thread Pool'daki bir iş tamamlandığında, sonuç libuv tarafından event loop'a geri bildirilir.
Bu noktada, tamamlanmış işin geri çağırma fonksiyonu (callback) event loop kuyruğuna eklenir.

**4. Call Stack:**

* Event Loop, kuyruğundaki işleri birer birer alır ve çağrı yığınına (call stack) yerleştirir.
* Çağrı yığınına eklenen iş, JavaScript tarafından işlenir ve sonlandırılır.

Bu süreç, aşağıdaki adımlar halinde özetlenebilir:

* Event Loop kuyruğundaki bir iş alınır.
* Eğer iş engelleyici bir I/O işlemi gerektiriyorsa, bu iş libuv'nin thread pool'una aktarılır.
* Thread pool'daki bir iş tamamlandığında, sonuç event loop'a geri bildirilir ve ilgili geri çağırma fonksiyonu event loop kuyruğuna eklenir.
* Event Loop, kuyruğundaki geri çağırma fonksiyonunu çağrı yığınına yerleştirir ve yürütülmesini sağlar.

Bu mekanizma sayesinde Node.js, tek bir iş parçacığı üzerinde çalışırken yüksek performanslı ve ölçeklenebilir uygulamalar geliştirilmesine olanak tanır.


#### Network I/O

<p>Node.js, dosya okuma/yazma (readFile) ve şifreleme (pbkdf2) gibi işlemleri yürütmek için Libuv'un thread pool mekanizmasını kullanır. Bu işlemler, Node.js'in ana iş parçacığının bloklanmasını önlemek için Libuv'un thread pool'unda, yani ayrı iş parçacıklarında gerçekleştirilir.</p>

<p>Ancak, https.request gibi network I/O işlemlerinde durum farklıdır. Node.js, bu tür işlemleri gerçekleştirirken Libuv'un thread pool'unu kullanmaz. Bunun yerine, network I/O işlemleri, işletim sisteminin çekirdeğine (kernel) devredilir ve bu çekirdek, işlemleri asenkron olarak yönetir.</p>


```node.js

const https = require("node:https");

const CALL_LIMIT = 30;

const start = Date.now();

for (let i = 0; i < CALL_LIMIT; i++) {
  https
    .request("https://google.com", (res) => {
      res.on("data", () => {});
      res.on("end", () => {
        console.log(`Request: ${i + 1}: ${Date.now() - start} ms`);
      });
    })
    .end();
}

console.log("bitiş");

```

##### İşletim Sistemlerine Özgü Asenkron Mekanizmalar

İşletim sistemleri, network I/O işlemleri için kendi asenkron mekanizmalarını kullanır:

* Linux: epoll, yüksek sayıda ağ bağlantısını etkin bir şekilde yönetebilen bir I/O olay bildirim mekanizmasıdır.

* macOS: kqueue, çeşitli türde olayları izlemek için kullanılan bir mekanizmadır.

* Windows: I/O Tamamlama Bağlantı Noktaları (I/O Completion Ports - IOCP), yüksek performanslı I/O işlemleri için bir model sunar


<img width="584" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/d12365bb-9a07-4842-91c6-d327222f165e">

<p>Bu mekanizmalar, Node.js uygulamalarının ağ I/O işlemlerini verimli bir şekilde yönetmesini ve ölçeklendirmesini sağlar. İşletim sistemi çekirdeğinin bu asenkron işlemleri yönetmesi, Node.js uygulamalarının yüksek trafikli durumlarda bile hızlı ve verimli kalmasını sağlar.</p>

<p>Node.js, ağ I/O işlemlerinde Libuv'un thread pool'unu kullanmaktan ziyade, işletim sisteminin asenkron I/O mekanizmalarına güvenir. Bu yaklaşım, ağ isteklerinin ve yanıtlarının yüksek verimlilikle işlenmesini sağlar ve Node.js'in ana iş parçacığının bu süreçte bloklanmadan diğer görevlere devam etmesine olanak tanır. Bu özellik, Node.js'in ağ tabanlı uygulamalar için ideal bir platform olmasının temel nedenlerinden biridir. CPU yoğun işlemler ve dosya I/O işlemleri için Libuv thread pool kullanılırken, network I/O gibi işlemler için işletim sisteminin yerleşik asenkron özellikleri tercih edilir. Bu, Node.js uygulamalarının performansını ve ölçeklenebilirliğini artıran önemli bir faktördür.</p>

<p>İşletim sistemlerinin asenkron I/O mekanizmaları, genellikle düşük seviyede etkin ve verimli şekilde çalışır ve bu, iş parçacıkları açmak yerine I/O olaylarını (events) yönetmeye odaklanır.</p>

#### Event Loop: Merkezi Koordinatör

Event Loop, Node.js’in kalbinde yer alır ve senkron ve asenkron kodların düzgün bir şekilde çalışmasını sağlayan merkezi bir mekanizmadır. JavaScript'in tek iş parçacıklı yapısı nedeniyle, Event Loop, bu tek iş parçacığı üzerinde asenkron işlemleri koordine ederek verimli bir şekilde çalıştırır.

##### Event Loop’un Görevleri:

* Koordinasyon: Event loop, senkron ve asenkron görevlerin ne zaman ve nasıl yürütüleceğini koordine eder.

* Callback Yürütme: Kuyruklarda bekleyen callback fonksiyonlarını yürütür.

* Görev Planlama: Asenkron görevlerin çalışma sırasını belirler ve uygun kuyruklara yerleştirir.

<img width="800" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/b4c7b5de-d391-42ed-bec0-8ec8c299e15f">




##### Event Loop’un İşleyişi:

Event Loop, Node.js uygulamanız çalıştığı sürece sürekli dönen bir döngüdür. Bu döngü, çeşitli kuyruklarda (queues) bulunan görevleri (tasks) belirli bir sırayla işler. Her döngüde, Event Loop şu adımları takip eder:

Microtask Queue: process.nextTick ve Promise callback'leri işlenir.

<b>1.</b> Timer Queue: Zamanlayıcı (setTimeout, setInterval) callback'leri yürütülür.

<b>2.</b> Microtask Queue: Timer görevlerinden sonra tekrar kontrol edilir.

<b>3.</b> IO Queue: Asenkron I/O operasyonlarının callback'leri yürütülür.

<b>4.</b> Microtask Queue: I/O görevlerinden sonra tekrar kontrol edilir.

<b>5.</b> Check Queue: setImmediate fonksiyonunun callback'leri yürütülür.

<b>6.</b> Microtask Queue: Check görevlerinden sonra tekrar kontrol edilir.

<b>7.</b> Close Queue: Asenkron görevlerin kapanış olaylarına bağlı callback'ler yürütülür.

<b>8.</b> Microtask Queue: Döngü sonunda tekrar kontrol edilir.

Bu adımlar, her event loop döngüsünde tekrarlanır. Yeni görevler eklendikçe, event loop bu görevleri uygun kuyruklara ekler ve sırasıyla işler.


![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](https://res.cloudinary.com/bg-forum/image/upload/v1705746409/bg-forum/rmdavp89kncvw3fc0ldj.gif)

Event loop queue ları aşağıdaki sırada işler.

1. Microtask queue
2. Timer gueue
3. I/O queue
4. Check queue
5. Close queue


Node.js Event Loop Yapısı:

Node.js event loop, farklı türde görevlerin yürütüldüğü altı ana kuyruktan oluşur:

1. Next Queue: process.nextTick tarafından oluşturulan görevlerin saklandığı kuyruk.

2. Promise Queue: Promise.resolve().then ile oluşturulan görevlerin saklandığı kuyruk.

3. Timer Queue: setTimeout ve setInterval gibi zamanlayıcı fonksiyonları tarafından oluşturulan görevlerin saklandığı kuyruk.

4. Input-Output (I/O) Queue: I/O işlemleri için kullanılan kuyruk.

5. Check Queue: setImmediate tarafından oluşturulan görevlerin saklandığı kuyruk.

6. Close Queue: close event'lerinin işlenmesi için kullanılan kuyruk.

Bu kuyruklar, event loop içerisinde belirli bir sırayla işlenir ve her biri farklı türde görevleri işler.



<b>Mikro Görev Kuyrukları(MICROTASK QUEUE):</b>

Mikro görev kuyrukları, next queue ve promise queue olarak ikiye ayrılır. Bu kuyruklar, event loop'un belirli aşamalarında öncelikli olarak işlenir. Mikro görev kuyrukları, özellikle yüksek öncelikli küçük görevlerin hızlı bir şekilde işlenmesi için kullanılır.

<b>Process.nextTick ve Promise.resolve:</b>

<b>process.nextTick:</b> Bu yöntem, bir callback fonksiyonunu next tick kuyruğuna ekler. process.nextTick, event loop'un bir sonraki aşamasına geçmeden önce çalıştırılacak küçük görevleri tanımlamak için kullanılır.

<b>Kullanımı:</b> process.nextTick(callbackFonksiyonu)

<b>Promise.resolve().then:</b> Bu yöntem, bir callback fonksiyonunu promise kuyruğuna ekler. Promise.resolve().then, Promise'ların tamamlanmasının ardından çalıştırılacak görevleri tanımlar.

<b>Kullanımı:</b> Promise.resolve().then(callbackFonksiyonu)

<b>Example:</b>

```node.js

process.nextTick(() => console.log("process.nextTick 1"));
process.nextTick(() => {
    console.log("process.nextTick 2");
    process.nextTick(() =>
        console.log("next tick içinde iç next tick")
    );
});

process.nextTick(() => console.log("process.nextTick 3"));
Promise.resolve().then(() => console.log("Promise.resolve 1"));
Promise.resolve().then(() => {
    console.log("Promise.resolve 2");
    process.nextTick(() =>
        console.log("Promise then bloğu içinde iç next tick")
    );
});
Promise.resolve().then(() => console.log("Promise.resolve 3"));

/*
process.nextTick 1
process.nextTick 2
process.nextTick 3
next tick içinde iç next tick
Promise.resolve 1
Promise.resolve 2
Promise.resolve 3
Promise then bloğu içinde iç next tick
*/
```

<p>
<b>Sonuç:</b> İlk olarak, process.nextTick içindeki callback fonksiyonları çalıştırılır. İç içe olan process.nextTick fonksiyonları, dıştakiler tamamlanana kadar çalıştırılmaz. Sonrasında, Promise.resolve().then içindeki callback fonksiyonları çalıştırılır. Bu durum, next tick kuyruğunun promise kuyruğuna göre öncelikli olduğunu bir kez daha doğrular.
</p>


![Screenshot of a comment on a GitHub issue showing an image, added in the Markdown, of an Octocat smiling and raising a tentacle.](https://res.cloudinary.com/bg-forum/image/upload/v1705755064/bg-forum/wuaa1lfopgmlcjq0xzzq.gif)


<b>Önemli Notlar:</b>

<b>process.nextTick</b>'in aşırı kullanımı, event loop’un diğer bölümlerinin çalışmasını engelleyebilir. Bu, I/O kuyruğunun çalışmasını engelleyerek performans sorunlarına yol açabilir. process.nextTick, iki ana amaç için kullanılmalıdır:

1. Kullanıcıların hataları işlemesine, gereksiz kaynakları temizlemesine veya isteği yeniden denemesine izin vermek.

2. Çağrı yığını çözüldükten ancak event loop devam etmeden önce bir callback çalıştırmak.


#### I/O Polling

<p>I/O polling, Node.js'in I/O operasyonlarını nasıl yönettiğini anlamak için kritik bir kavramdır. Olay döngüsü, I/O kuyruğuna ulaştığında, tamamlanmış I/O operasyonları için callback'leri kuyruğa eklemek üzere polling yapar. Polling işlemi, I/O işlemlerinin tamamlanıp tamamlanmadığını kontrol eder ve tamamlanmış işlemler için callback'leri kuyruğa ekler.</p>

#### Check Kuyruğu ve setImmediate
Check kuyruğu, olay döngüsünün check aşamasında yürütülen callback'leri içerir. setImmediate fonksiyonu, bu kuyruğa bir callback eklemek için kullanılır. setImmediate, mevcut I/O operasyonları tamamlandıktan hemen sonra yürütülmek üzere bir callback ekler. Bu, zamanlamanın kritik olduğu durumlarda kullanışlıdır ve genellikle process.nextTick ile karşılaştırılır.

<b>setImmediate ve process.nextTick arasındaki farklar:</b>

1. <b>process.nextTick:</b> Bu fonksiyon, mevcut operasyon tamamlandıktan hemen sonra çalıştırılacak bir callback ekler. Micro task kuyruğunda yer alır ve Promise callback'leriyle birlikte işlenir.

2. <b>setImmediate:</b> Bu fonksiyon, olay döngüsünün check aşamasında çalıştırılacak bir callback ekler. Check kuyruğunda yer alır ve I/O operasyonları tamamlandıktan sonra işlenir.

<b>Example:</b>

```node.js

const fs = require("fs");

process.nextTick(() => {
  console.log("nextTick");
});

Promise.resolve().then(() => {
  console.log("Promise");
});

setTimeout(() => {
  console.log("setTimeout");
}, 0);

fs.readFile(__filename, (err, data) => {
  console.log("readFile");
});

setImmediate(() => {
  console.log("setImmediate");
});

/*
nextTick
Promise
setTimeout
setImmediate 
readFile
*/
```
<p>setImmediate , readFile de önce çalışmasını sebebi check queue lar io işlemi tamamlandıktan sonra polling kontrol ediyor callback'i callstack'e atıyor callback çalıştırılmadan önce setImmediate çalışır ,bu yüzden readFile dan önce çalışır.</p>

<b>Example:</b>

```node.js

const fs = require("fs");

fs.readFile(__filename, (err, data) => {
  console.log("Read File Callback");
  setImmediate(() => console.log("ReadFile içinde Set Immediate Callback"));
  process.nextTick(() => {
    console.log("ReadFile içinde Next Tick Callback");
  });

  Promise.resolve().then(() => {
    console.log("ReadFile içinde Promise Callback");
  });
});

process.nextTick(() => {
  console.log("Next Tick Callback");
});

Promise.resolve().then(() => {
  console.log("Promise Callback");
});

setTimeout(() => {
  console.log("Set Timeout Callback");
}, 0);

/*
Next Tick Callback
Promise Callback
Set Timeout Callback
Read File Callback
ReadFile içinde Next Tick Callback
ReadFile içinde Promise Callback
ReadFile içinde Set Immediate Callback
*/
```
<b>Example:</b>

```node.js

setImmediate(() => console.log("Set Immediate Callback 1"));

setImmediate(() => {
  console.log("Set Immediate Callback 2");
  process.nextTick(() => {
    console.log("Set Immediate 2 içinde Next Tick Callback");
  });

  Promise.resolve().then(() => {
    console.log("Set Immediate 2 içinde Promise Callback");
  });
});

setImmediate(() => console.log("Set Immediate Callback 3"));

/*
Set Immediate Callback 1
Set Immediate Callback 2
Set Immediate 2 içinde Next Tick Callback
Set Immediate 2 içinde Promise Callback
Set Immediate Callback 3
*/
```

#### Close Queue

<p>
Close Queue, bir kaynak (örneğin bir dosya veya ağ bağlantısı) kapandığında tetiklenen callback fonksiyonlarının kuyruklandığı yerdir. Close Queue'nun en önemli özelliklerinden biri, diğer tüm kuyruklar boşaldıktan sonra çalıştırılmasıdır. Bu, kaynakların temizlenmesi ve kapanma işlemlerinin diğer tüm işlemler tamamlandıktan sonra yapılmasını sağlar.Kısaca diğer asekron metotlardan sonra en son çalışan queue'dur.
</p>

```node.js

const fs = require("fs");

// Readable stream oluşturuluyor
const readableStream = fs.createReadStream(__filename);

// Stream kapatılıyor
readableStream.close();

// Close event dinleniyor
readableStream.on("close", () => {
  console.log("readableStream close event callback");
});

// Diğer asenkron metotlar
setImmediate(() => console.log("setImmediate 1"));
setTimeout(() => console.log("setTimeout 1"), 0);
Promise.resolve().then(() => console.log("Promise.resolve 1"));
process.nextTick(() => console.log("process.nextTick 1"));

/*

process.nextTick 1
Promise.resolve 1
setTimeout 1
setImmediate 1
readableStream close event callback

*/

```

<b>Event Loop ve Kuyrukların Yürütülme Sırası
Event Loop, her döngüsünde aşağıdaki adımları izler:</b>

**1.** **Call Stack'in Boşaltılması:** İlk olarak, call stack'teki tüm senkron kodlar çalıştırılır.

**2.** **Next Tick Queue:** process.nextTick ile kuyruklanan callback'ler çalıştırılır.

**3.** **Promise Queue:** Promise'lerin resolve veya reject edilmesiyle kuyruklanan callback'ler çalıştırılır.

**4.** **Timer Queue:** setTimeout ve setInterval ile kuyruklanan callback'ler çalıştırılır.

**5.** **IO Queue:** Asenkron IO operasyonları tamamlandığında kuyruklanan callback'ler çalıştırılır.

**6.** **Check Queue:** setImmediate ile kuyruklanan callback'ler çalıştırılır.

**7.** **Close Queue:** Close event'leri ile kuyruklanan callback'ler çalıştırılır.

Note: Bazı durumlarda readFile işlemi 1 saniyenin altında olunca timeout dan önce çalışabilir.Çok az gerçekleşen bir durumdur. setTimeout'a bir zaman vermezseniz default da 1 dir.Zamana 0 verirsenizde 1 dir.Böyle durumlarda file işlemi 1 saniye altında olursa setTimeout dan önce çalışabilir.

### Socket
 #### WebSocket

<b>npm i ws</b> komutu ile önce ws modulü sisteme yüklenir.

```node.js

const express = require("express");
const http = require("http");
const WebSocket = require("ws");

const app = express();
const server = http.createServer(app);
const wss = new WebSocket.Server({ server });

app.get("/", (req, res) => {
  res.sendFile(__dirname + "/index.html");
});

wss.on("connection", (ws) => {
  console.log("Bir kullanici bağlandi!");

  ws.on("close", () => {
    console.log("Bir kullanici ayrildi!");
  });
});

const PORT = process.env.PORT || 3001;
server.listen(PORT, () => {
  console.log(`Sunucu ${PORT} portunda çalışıyor.`);
});

```
Websoket için mutlaka öncesinde bir server kurulmalı.http.createServer ile http server kurulacak sonrasında WebSocket.Server'a bu yaratılan server parametre olarak gönderilecek.Sonrasında da server.listen ile port dinlenerek bağlantı kurulacak.

```node.js

wss.on("connection", (ws) => {       //connection yapılınca bu metot çalışır.
  console.log("Bir kullanici bağlandi!");

  ws.on("close", () => { //connection kapatılınca bu metot çalışır.
    console.log("Bir kullanici ayrildi!");
  });
});

```


Yukarıdaki kod aşağıdaki komut ile çalıştırılcak.

<b>D:\project\nodejs\2024-2-nodejs-bootcamp\socket>node --watch server.js</b>

Sonrasında postmandan aşağıdaki gibi new butonuna basıp çıkap ekrandan websoket seçilerek <b>ws://localhost:3001</b> yazılır ve Connet butonuna basılarak bağlantı sağlanır.

<img width="952" alt="image" src="https://github.com/user-attachments/assets/60325ad3-8833-448a-8661-8b7751571812">

Daha sonra aşağıdaki html bloğu yazılır ardından websoket server ayağa kaldırılır ve sonrasında html'ın olduğu dizine gidilice html browserdan çağrılınca bir kullanıcı bağlandı yazısı görülecektir.

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>WebSocket Project</title>
  </head>
  <body>
    <script>
      document.addEventListener("DOMContentLoaded", () => {
        const socket = new WebSocket(`ws://${window.location.host}`);

        socket.addEventListener("open", () => {
          console.log("Bağlanti açildi!");
        });

        socket.addEventListener("close", () => {
          console.log("Bağlanti kapandi!");
        });
      });
    </script>
  </body>
</html>

```

#### Socket.IO

https://socket.io/

##### Socket.IO Nedir?

<p>Socket.IO, Node.js tabanlı uygulamalarda gerçek zamanlı, çift yönlü iletişim sağlamak için kullanılan güçlü bir kütüphanedir. İstemci ve sunucu arasında düşük gecikmeli ve güvenilir bir bağlantı kurar. Özellikle sohbet uygulamaları, canlı veri akışı ve anlık bildirimler gibi senaryolar için idealdir.</p>

##### Socket.IO'nun Avantajları

1. **Çift Yönlü İletişim:** Hem sunucudan istemciye hem de istemciden sunucuya veri gönderebilir.
2. **Olay Tabanlı Mimari:** Belirli olaylar üzerine tetiklenen fonksiyonlar yazılabilir.
3. **Otomatik Bağlantı Yönetimi:** Bağlantı kesildiğinde otomatik olarak yeniden bağlanır.
4. **Geniş Tarayıcı Desteği:** Eski tarayıcılar dahil olmak üzere geniş bir tarayıcı yelpazesinde çalışır.
5. **Düşük Gecikme:** Gerçek zamanlı uygulamalar için optimize edilmiştir.

##### Sunucu Kurulumu

İlk olarak, Socket.IO'nun sunucu tarafı için gerekli olan paketler kurulmalıdır.

<b>npm install express socket.io
</b>

<b>Example:</b>

```node.js

const express = require("express");
const http = require("http");
const { Server } = require("socket.io");

const app = express();
const server = http.createServer(app);
const io = new Server(server);         //server kurulur

io.on("connection", (socket) => {    
  console.log("Bir kullanici bağlandi!");

  socket.on("message", (message) => {
    console.log(`Mesaj: ${message}`);
  });

  socket.on("disconnect", () => {  
    console.log("Bir kullanici ayrildi!");
  });
});

const PORT = process.env.PORT || 3001;
server.listen(PORT, () => {
  console.log(`Sunucu ${PORT} portunda çalışıyor.`);
});

```
<p>Yukarıdaki code aşağıdaki gibi çalıştırılır.</p>

<b>D:\project\nodejs\2024-2-nodejs-bootcamp\socket>node --watch server.js</b>

Postmandan aşağıdaki gibi new butonuna basıp çıkap ekrandan socket.io seçilerek <b>ws://localhost:3001</b> yazılır ve Connet butonuna basılarak bağlantı sağlanır.

<img width="1021" alt="image" src="https://github.com/user-attachments/assets/48ff81a1-40dc-475d-985a-62dd99fd06e5">

<p>Frontend den gönderilen mesajlar socket.on metodunda "message" keyword'ü ile aşağıdaki code örneğindeki gibi event tetiklenir.</p>

```node.js

  socket.on("message", (message) => {
    console.log(`Mesaj: ${message}`);
  });

```
<p>Frontend den bağlantı koparılması için socket.on metoduna "disconnect" keyword'ü gönderilerek event tetiklenir. </p>

```node.js
  socket.on("disconnect", () => {  
    console.log("Bir kullanici ayrildi!");
  });

```

<b>Example:<b/>

```node.js

//server.js

const express = require("express");
const http = require("http");
const { Server } = require("socket.io");

const app = express();
const server = http.createServer(app);
const io = new Server(server);

app.get("/", (req, res) => {
  res.sendFile(`${__dirname}/index.html`);
});

io.on("connection", (socket) => {
  console.log("Bir kullanici bağlandi!");

  socket.on("message", (message) => { //frontend'den emit edilen mesajlar socket.on metodunda yakalanır.
    console.log(`Mesaj: ${message}`);
    io.emit("message", message); //browser dan bu socket'e connect olan tüm client'lar frontend'den yazılan mesajları görebilimesini sağlar.Mesajlar                                                   
  });                           //cliet tarafındaki on.socket metoduna iletilir ve mesajları tüm client'lar görür.


  socket.on("disconnect", () => {
    console.log("Bir kullanici ayrildi!");
  });
});

const PORT = process.env.PORT || 3001;
server.listen(PORT, () => {
  console.log(`Sunucu ${PORT} portunda çalışıyor.`);
});


```

```html
<!--index.html-->

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>WebSocket Project</title>
    <style>
      ul {
        list-style: none;
        padding: 0;
      }
      li {
        padding: 8px;
        margin-bottom: 10px;
        background-color: #f4f4f4;
      }
      input {
        padding: 10px;
        width: 300px;
      }
      button {
        padding: 10px;
      }
    </style>
  </head>
  <body>
    <form id="form">
      <input id="input" type="text" autocomplete="off" />
      <button>Gönder</button>
    </form>

    <ul id="messages"></ul>

    <script src="/socket.io/socket.io.js"></script>  <!--node module altındaki socket io'u direk görür-->
    <script>
      document.addEventListener("DOMContentLoaded", () => {
        const socket = io();

        socket.on("message", (message) => {  //socket.io üzerinde yazılan tüm mesajları tüm clientlar görür.
          const item = document.createElement("li");
          item.textContent = message;
          document.getElementById("messages").appendChild(item);
        });

        const form = document.getElementById("form");
        const input = document.getElementById("input");

        form.addEventListener("submit", (e) => {
          e.preventDefault();
          if (!input.value.trim()) {
            return;
          }
          socket.emit("message", input.value); //input değerleri socket.on metoduna iletilir.
          input.value = "";
        });
      });
    </script>
  </body>
</html>


```

### Node.js Projesi Başlatma

<p>Bir klasör oluşturun ve bu klasörde terminal veya komut istemcisini açın. Aşağıdaki komutu girerek yeni bir Node.js projesi başlatın:<p>

```npm

npm init -y

```

<p>Bu komut, varsayılan ayarlarla package.json dosyasını oluşturacaktır.</p>

```npm

npm install express

```

<p>Bu komut, Express.js kütüphanesini projenize ekler ve node_modules klasörü altında yer almasını sağlar.</p>

```node.js

const express = require('express');
const app = express();
const port = 3000;

app.get('/', (req, res) => {
  res.send('Merhaba Dünya!');
});

app.listen(port, () => {
  console.log(`Uygulama <http://localhost>:${port} adresinde çalışıyor.`);
});

```
<p>Son olarak, oluşturduğunuz uygulamayı çalıştırmak için terminal veya komut istemcisine aşağıdaki komutu girin:</p>

```npm

node app.js

```

<p>Tarayıcınızda <b>http://localhost:3000</b> adresine giderek uygulamanızın çalıştığını görebilirsiniz.</p>

### Stripe

| Referans siteler |
| ------------- |
| https://docs.stripe.com/api/checkout/sessions/create |
| https://dashboard.stripe.com/test/dashboard |
| https://docs.stripe.com/stripe-js/react |
| https://docs.stripe.com/get-started |
| https://www.npmjs.com/package/stripe |
| https://js.stripe.com/v3/ |


**payment.html**

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <meta charset="UTF-8" />
    <meta name="viewport" content="width=device-width, initial-scale=1.0" />
    <title>Payment Page</title>
    <style>
      .product-container {
        width: 300px;
        margin: 0 auto;
        text-align: center;
        border: 1px solid #ddd;
        padding: 20px;
        border-radius: 5px;
      }

      .product-container img {
        width: 100%;
        height: auto;
      }
    </style>
  </head>
  <body>
    <div class="product-container">
      <img src="https://fakestoreapi.com/img/81fPKd-2AYL._AC_SL1500_.jpg" />
      <div class="product-details">
        <h2>Product Name</h2>
        <p>$10.00</p>
      </div>
      <div class="checkout">
        <button class="btn btn-lg" id="checkout-button">Buy Now</button>
      </div>
    </div>

    <script src="https://js.stripe.com/v3/"></script>
    <script> 
      const stripePublicKey =
        "pk_test_51Q46CsGYfdyxym3qvC7rnJZKwbOjZWjMkXUJC3ZyhgaVfaWZDuhXtxYtimXYTWHrnBerualVjjZ3kBCjWfhfacCv00SJpWcr6q"; 
      const apiUrl = "http://localhost:3000";

      const checkoutButton = document.getElementById("checkout-button");

      const product = { name: "Çanta", price: 10000, quantity: 1 };

      const stripe = Stripe(stripePublicKey);

      checkoutButton.addEventListener("click", async () => {
        const body = {
          products: [product],
          user: { email: "customer@example.com" },
        };   

        try {
          const res = await fetch(`${apiUrl}/stripe`, {
            method: "POST",
            headers: { "Content-Type": "application/json" },
            body: JSON.stringify(body),
          });

          if (!res.ok) {
            alert("Payment Failed.");
            return;
          }

          const session = await res.json();

          const result = await stripe.redirectToCheckout({ //backend'de stripe'dan gelen session redirectToCheckout metoduna parametre olarak gönderilir
            sessionId: session.id,                         //stripe ın alışveriş ekranına yönlendirilir.
          });

          if (result.error) {
            throw new Error(result.error.message);
          }
        } catch (error) {
          console.log(error);
          alert("Payment Failed.");
        }
      });
    </script>
  </body>
</html>

```
<p> Stripe sitesinden public key ve secret key  alınır, public key  frontend tarafına koyulur, secret key backend tarafında .env dosyasına koyulur, böylelikle frontend ve backend arasında strip'ın anlayacağı bir bağlantı kurulmuş olur. </p>

**stripeController.js**

```node.js

const dotenv = require("dotenv");
dotenv.config();
const stripe = require("stripe")(process.env.STRIPE_SECRET_KEY);

const createCheckoutSession = async (req, res) => {
  const { products, user } = req.body;

  const lineItems = products.map((product) => ({
    price_data: {
      currency: "usd",
      product_data: {
        name: product.name,
      },
      unit_amount: Math.round(product.price * 100),
    },
    quantity: product.quantity,
  }));

  try {
    const session = await stripe.checkout.sessions.create({ //stripe'ın create metodu ile json formatına ilgili datalar stripe'a gönderilir ve aynı                                                                                                                                                
      payment_method_types: ["card"],                       //zamanda ekran stripe ödeme ekranına yönlendirilir.Eğer ödeme işlemi başarılı olursa                                                       
      line_items: lineItems,                                //ekran başarı olarak tanımladığımız ekran yönlenir ,eğer başarısız olursa başarısız ekrana                                                        
      mode: "payment",                                      //yönlendirilir.
      success_url: `${process.env.CLIENT_DOMAIN}/success`, 
      cancel_url: `${process.env.CLIENT_DOMAIN}/cancel`,
    });

    res.status(200).json({ id: session.id });
  } catch (error) {
    console.log(error);
    res.status(500).json({ error: "Server error." });
  }
};

module.exports = { createCheckoutSession };

```
<p>stripe'ın create metodu json formatına ilgili datalar stripe'a gönderilir ve aynı zamanda ekran stripe ödeme ekranına yönlendirilir.Eğer ödeme işlemi başarılı olursa ekran başarı olarak tanımladığımız ekrana yönlenir ,eğer başarısız olursa başarısız ekrana yönlendirilir.</p>

**stripe.js**

```node.js

const express = require("express");
const router = express.Router();
const { createCheckoutSession } = require("../controllers/stripeController");

router.post("/", createCheckoutSession);

module.exports = router;

```
**server.js**

```node.js

const path = require("node:path");
const express = require("express");
const cors = require("cors");
const cookieParser = require("cookie-parser");
const mongoose = require("mongoose");
const app = express();
const errorHandler = require("./middleware/errorHandler");
const reqHandler = require("./middleware/reqHandler");
const verifyJWT = require("./middleware/verifyJWT.js");

require("dotenv").config();

const mongoDbConnect = async () => {
  try {
    await mongoose.connect(process.env.MONGO_URI);
    console.log("Connected to mongoDb!");
  } catch (err) {
    console.log(err);
  }
};

const whiteList = [
  "https://www.google.com.tr",
  "https://bilgisayargenetigi.com",
  "http://localhost:3000",
  "http://127.0.0.1:5500",
  "null",
];

app.use(reqHandler);

const corsOptions = {
  origin: (origin, callback) => {
    if (whiteList.indexOf(origin) !== -1 || !origin) {
      callback(null, true);
    } else {
      callback(new Error("Bu adrese izin verilmedi!"));
    }
  },
};

// Middleware to parse JSON bodies
app.use(express.json());

// Middleware for cookies
app.use(cookieParser());

// Cross Origin Resource Sharing (CORS)
app.use(cors(corsOptions));

// form verilerini ayrıştırmak için middleware
app.use(express.urlencoded({ extended: false }));

// routes
app.use("/", require("./routes/route.js"));
app.use("/register", require("./routes/register.js"));
app.use("/auth", require("./routes/auth.js"));
app.use("/logout", require("./routes/logout.js"));
app.use("/refresh", require("./routes/refresh.js"));
app.use("/stripe", require("./routes/stripe.js"));

app.use(verifyJWT);
app.use("/products", require("./routes/api/products.js"));

app.all("*", (req, res) => {
  res.status(404).sendFile(path.join(__dirname, "views", "404.html"));
});

app.use(errorHandler);

const port = 3000;
app.listen(port, () => {
  console.log(`Server runnig on port ${port}`);
  mongoDbConnect();
});


```
**.env**

```js

ACCESS_TOKEN_SECRET=11368cfd425605ced68379d1d5a1caeb820287f2d268738c4815c5fb9fe1f607
REFRESH_TOKEN_SECRET=adb4cbf6638966233aa6be46876871f5a971e4698da9bb8d1d128557e6f49e44
MONGO_URI=mongodb+srv://erkan1234:fKpJKOqL1PeICvhG@cluster0.s7cztiv.mongodb.net/nodejs-tutorial

CLIENT_DOMAIN=http://localhost:3000

STRIPE_SECRET_KEY=sk_test_51Q46CsGYfdyxym3qTzZwf4FOwCj6HctxLBxVLPzrlXKbkBg1MoMrA08jaZQiLEDkANudRGmlnfiT62NSaaN5cZM100jotdun06

```
