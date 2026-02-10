<p><b>Not:</b>Basit javascrit işlemleri için cromeda F12 yaparak consolu kullanabiliriz. Consolu temizlemek için <b>clear()</b> metodu consola yazılıp enter'a basilirsa consol temizlenir.Eğer crome'un console ekranında alt satırdan code yazmaya devam etmek için <b>shift+Enter</b> tuşuna basılarak alt satıra geçilir ve böylelikle code'umuzu yeni satırda yazmaya devam edebiliriz.</p>

### Escepe character

<p>Javascriptte escape karakteri algılamaması için  "\" karakteri kullanılır.Bu işaret kullanılınca arkasından gelen escape karakteri derlenmmez </p>

![image](https://user-images.githubusercontent.com/8522891/159952811-c5340f50-66b0-4e55-b9ae-0f3e79803ffd.png)
***
### Number

<p>Number fonksiyonu string bir değeri sayi'ya parse etmeye yarar. Örnekteki gibi prompt ile ekranda alınan değerler string'dir sonrasında Number ile parse edilere iki sayı toplanır.</p>

```javascript
var sayi1 = prompt("Sayi 1?"); //5

var sayi2 = prompt("Sayi 2?"); //5

var toplam = Number(sayi1)+Number(sayi2);

console.log(toplam); //10
```
***
## Function

<p>Fonksiyonlar nesnedir dolayısıyla referesanları vardır. Fonksiyonlar object yani nesne olduğu için propertileri vardır. Aşağıdaki örnekte inceleyebilirsiniz.Function'lar <b>Function Declarion</b> ve <b>Function Expression</b> olarak iki şekilde oluşturulur.</p>

```javascript
function square (num1,num2){
   return (num1+num2);
}

console.log(square.name);//square
console.log(square.length);//2

```

### Function Declaration

<p>Function declaration hoisted'dir. Yani javascript kodu çalışınca önce Function Declarion'lar çalışır halde yerleştirilir. Dolayısıyla function'nı önce veya sonra çalıştırmakta sorun yoktur her türlü çalışır çünkü sistemde hazır vaziyettedir.

```javascript

function sumTwoDigit(a,b){ //Parametre
    console.log(a+b);
}

sumTwoDigit(3,5); //8 //Arguman -->Invoke

sumTwoDigit(4); //NaN

sumTwoDigit(); //NaN

```
### Function Expression

<p>Function Expression fonksiyonlar first function class'dır ve hoisted değildir yani javascript kodları çalışınca sisteme öncede setlenmez.</p>

```javascript

var functionOne = function message(){  //Func name is optional'dır.(İsim verilmek zorunda değil)
    console.log("Hello world");
}

functionOne();
//Hello world

```

```javascript

function sumTwoDigit(a,b){
    return a+b;
}

var sumResult = sumTwoDigit(3,5);

console.log(sumResult); //8

```
<p>Fonksiyonların function expression olarak kullanılmasının amacı fonksiyonu bir değişken olarak kullanmaktır. Aşağıdaki örneklerde görüldüğü gibi function expression olarak fonksiyonlar array ve object içersinde kullanılmıştır.</p>

```javascript

const myArr = [6,"Deniz",function() {console.log("Array Element")}];

myArr[2](); //Array Element

```
```javascript

const myObj ={
   age:5,
   name:"Ali",
   func: function() {console.log("Object Element")}  
};

myObj.func(); //Object Element

```
<p>Function expression fonctionlar iç içe çağrılabilir. Aşağıdaki örnekleri inceleyebilirsiniz.</p>

```javascript

const myFunc = function (num){
   return function toDouble(){
       console.log(num*2);
   }
}

myFunc(7)(); //14

const result = myFunc(7);
result()  //14


const addFive = function(num,func){
   console.log(num+func());
}

addFive(10,function() {return 5}); //15


```
### IIFE (Immediately Invocable Function Expression)

<p>Javascript engin çalışmaya başlayınca bu tarz fonksiyonlar kendi kendine çalışırşar.</p>

```javascript
console.log(20 + (function() {return 10;})());//30
```

```javascript
const sumResult = function(){
    return (5+6);
}();

console.log(sumResult);//11
```

### Arrow Function

```javascript

const functionTwo = ()=>{
   console.log("Hello world");
   console.log("Hello man");
}

functionTwo();
//Hello world
// Hello man

```

```javascript

const functionThree = (message)=>{
   console.log(message);
}

functionThree("Hello world");
// Hello world

```
```javascript

var sum = (number1,number2)=>{
     return number1+number2
}

let sumResult = sum(3,4);

console.log(sumResult); //7

```
<p>Normal function'nın arrow function'na dönüştürülme adımları aşağıdaki gibidir.</p>

```javascript

console.log(square(4));//16

//Function declaration hoisted'dir. Yani javascript kodu çalışınca önce Function Declarion'lar çalışır halde yerleştirilir. Dolayısıyla function'nı önce veya sonra çalıştırmakta sorun yoktur her türlü çalışır çünkü sistemde hazır vaziyettedir.
function square(num){
    return (num*num);
}

//Function Expression hoisted değildir yani öncesinde çalıştırılmaz.
const square = function(num){
    return (num*num);
}

console.log(square2(6));//36

const square = function (num){return (num*num)}; //Function Expression tek satırda yazılabilir.

//Arrow Function Expression
const square =(num)=>{return (num*num)}; //square ismindeki functionda <b>function</b> keyword'ü kaldırılır sonrasında => işareti eklenerek arrow function'na çevrilir 
const square= num=>(num*num);//function tek parametre aldığı için parantezde kaldırılılabilir.

console.log(square(8));//64
console.log(square(8));//64
console.log(square(8));//64

```
<p>Arrow function içerisinde kullanılan <b>this</b> keyword'ü arrow function'nin içinde bulunduğu  objeyi referans göstermez, global window nesnesini referans gösterir.</p>

```javascript

window.name="Ali";

const  person = {
    name: "kemal",

    tellName :()=> {
        console.log(this); //Window {window: Window, self: Window, document: document, name: 'Ali', location: Location, …}
        console.log(this.name); //Ali
    }
}

person.tellName();

```
<p>Eğer arrow function normal bir function içerisinde ise ve normal function da bir obje'nin içerisinde ise arrow function normal function gösterdiği this'i referans gösterir.Çünkü arrow function'nin kendine ait bir this'i yoktur dışarıdaki nesneyi referans gösterir.</p> 

```javascript
const  kemal = {
    name:"kemal",
    funcy:function (){
        console.log(this);  //{name: 'kemal', funcy: ƒ}
        setTimeout( ()=>{
            console.log(this); //{name: 'kemal', funcy: ƒ}
        },20)
    }
}

kemal.funcy();
```

<p>Arrow function'nın kendine ait bir this olmadığından içinde bulunduğu objenin değil de dışarıdaki objeyi yani window nesnesini referans gösterir.</p>

```javascript
window.year=100;

const myObj = {
    year:2020,
    showYear1: function (){
        console.log(this.year,this) //2020 {year: 2020, showYear1: ƒ, showYear2: ƒ}
    },
    showYear2:()=>console.log(this.year,this) //100 Window {window: Window, self: Window, document: document, name: '', location: Location, …}
}

myObj.showYear1();
myObj.showYear2();
```
<b>Example<b/>

```javascript
window.name="Kemal"
window.grade=0

const student = {
    examResult:function (){
        return this.name + " " + this.grade;
    }
}

const student1= {
    name:"Ahmet",
    grade:80
}

const student2 = {
    name:"Kerem",
    grade:77
}


console.log(student.examResult.call(student1));//Ahmet 80
console.log(student.examResult.call(student2));//Kerem 77

```
<b>Example<b/>

```javascript
window.name="Kemal"
window.grade=0

const student = {
    examResult: ()=>{
        return this.name + " " + this.grade;
    }
}

const student1= {
    name:"Ahmet",
    grade:80
}

const student2 = {
    name:"Kerem",
    grade:77
}


console.log(student.examResult.call(student1)); //Kemal 0
console.log(student.examResult.call(student2));  //Kemal 0
```
<b>Example<b/>

<p>Javascript deki map fonksiyonunun hem normal function ile hem de arrow function ile kullanım örneği aşağıdaki gibidir</p>

```javascript
const numbers = [1,2,3,4,5];

const kareler1 = numbers.map(function(number){
   return number * number
});

console.log(kareler1) //[1, 4, 9, 16, 25]


const kareler2 = numbers.map(number => number*number);

console.log(kareler2) //[1, 4, 9, 16, 25]
```


### Short Method Syntax

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

console.log(person.fullName());//John Doe

```
<p>Yukarıdaki örnekteki obje içerisindeki function kısaltılarak yazılabilir.<b>function</b> anahtar kelimesi ve <b>":"</b> işareti çıkarılarak daha kısa ifade yazılırsa yine aynı sonuç alınır.<p/>

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName(){
       return this.name+" "+this.surname
   }
}

console.log(person.fullName());//John Doe

```

***
## Array

```javascript

var citys = ["Ankara","İstanbul","İzmir"];

citys[0];
//'Ankara'

```
<p>Javascript de array içersinde istediğimizi yazabiliriz hatta function bile yazabiliriz.</p>

```javascript

var functionArray = [function sumOne(){
    console.log("sum one working");
},function sumTwo(){
    console.log("sum two working");   
}];

functionArray[0](); //'sum one working'

functionArray[1](); //'sum two working'

```
<p>Javascript de array içersine istediğimiz tip de data ekleyebiliriz.</p> 

```javascript

var mixedArray = ["Ali",true,1];

mixedArray[0];//'Ali'

mixedArray[1];//true

```
### pop()  

<p>pop metodu dizinin sonundan eleman çıkarır.</p>

```javascript

var citys = ["Adana","İstanbul","İzmir"];

citys.pop(); //izmir

citys
(2) ['Adana', 'İstanbul']

```
### shift()

<p>shift metodu dizinin başından eleman siler.</p>

```javascript

var citys = ["Adana","İstanbul","İzmir"];

citys.shift();

citys
(2) ['İstanbul', 'İzmir']

```
### push()

<p>push metodu dizinin sonuna eleman ekler.<p>

```javascript

var citys = ["Adana","İstanbul","İzmir"];

citys.push("Bursa");

citys
(4) ['Adana', 'İstanbul', 'İzmir', 'Bursa']

```
### concat()

<p>concat metodu iki diziyi birleştirir ardından geriye yeni bir dizi yaratır ve bellekte yeni bir yer ayırır.</p>

```javascript
var citys = ["Adana","İstanbul","İzmir"];

var allCitys =citys.concat(["Bursa","Mersin"]);

allCitys
(5) ['Adana', 'İstanbul', 'İzmir', 'Bursa', 'Mersin']

citys
(3) ['Adana', 'İstanbul', 'İzmir']

```
### sort()

<p>sort metodu diziyi büyükten küçüğe sıralamaya yarar</p>

```javascript

var citys = ["Adana","İstanbul","Bursa"];

citys.sort();

citys
(3) ['Adana', 'Bursa', 'İstanbul']

```
### length

<p> length özelliği dizinin boyutunu döner.</p>

```javascript

var citys = ["Adana","İstanbul","İzmir"];

citys.length //3

```
<p><b>length</b> bir özelliktir metod değildir. Sonuna parantez konulmaz.</p>

![image](https://user-images.githubusercontent.com/8522891/160080957-7ab4c30d-625d-4b18-9ac2-23c1f0f5dd4d.png)

### map()

<p>map metodu data transformasyonu içi kullanılır.<p>

```javascript

const numberArray = [1,2,3,4];

const mapArray=numberArray.map(num=>num*3);

console.log(mapArray); //[3, 6, 9, 12]

```
### filter()

<p>filter metodu filtlereme işlemi yapar.<p>

```javascript

const numberArray = [1,2,3,4];

const filterArray = numberArray.filter(number=>number>2);

console.log(filterArray);// [3, 4]

```
### reduce()

reduce metodu bir dizideki toplama işlemini yapar.

```javascript

const numberArray = [1,2,3,4];

const total = numberArray.reduce((acc,number)=>{
    return acc+number;
});

console.log(total); // 10
```
<p>Aşağıdaki örnekteki gibi istersek 10 başlangıç değeri atanabilir.

```javascript
const numberArray = [1,2,3,4];
const total = numberArray.reduce((acc,number)=>{
    return acc+number;
},10);

console.log(total);//20
```
***
## Object

<p>javascript'de objeler ve diziler referans tip'dir. Bellekteki adresleri farklıdır bu yüzden dizilerin veya objelerin karşılaştırmasında hep false dönecektir çünkü referansları farklıdır.</p>

```javascript

[]===[] //false

[1,2]===[1,2] //false

var objectOne={value:1};
var objectTwo={value:1};

objectOne===objectTwo //false

```
### Object Notation(Object Literal)
<p>Javascript'de obje tanımı aşağıdaki gibi kıvırcık parantez içerisinde yapılmaktadır bu oluşturma şekline <b>object literal</b> denmektedir. Obje içerisinde sadece primitive değerler değil aynı zamanda array ve functionda tanımlanmaktadır ayrıca obje içerisindeki değişkenler runtime'da değiştirilebilmektedir.<p/>

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   languages:["Turkish","English","Spanish"],
   fullName:function(){
      return this.name+" "+this.surname
   },
   address:{
       city:"Balıkesir",
       district:"Akçay"
   }
}

console.log(person.fullName());//John Doe
```
javascript'de objeler genişletilebilmektedir. Olmayan bir property eklenebilmektedir. Örneğin yukarıdaki örnekte job isminde bir property yok ama istersek bunu direk aşağıdaki gibi ekleyebiliriz.

```javascript
person.job="student";
console.log(person.job);//student
```
javascript'de objenin property'lerin değerlerine <b>dot notation</b> ile aşağıdaki gibi erişilebilir.

```javascript
console.log(person.age);//40
```

```javascript

javascript'de objenin özelliklerine aşağıdaki gibi bracket Notation ile erişilebilmektedir.

console.log(person['age']); //40

console.log(person['fullName']());// John Doe

console.log(person['surname']);// Doe

```
<b>Example:</b>

```javascript
var person = {name:"Jack",
              surname:"Nacol",
              age:40,
              email:"jack.nacol@gmail.com",
              firends:["Neo","Mark","Pole"],
              saveInfo: function(){
                  console.log("save Info")
              }           
             }
```
```javascript
person.age //40

person.name //Jack

person.saveInfo() //save Info
```

```javascript
person.name="Donald"

person.name //Donald' 
```
<b>Example:</b>

```javascript

var users = [
            {email:"jack.nacol@gmail.com",password:"12345"},
            {email:"neo.bil@gmail.com",password:"12345"}
];

var tivits = [
   {email:"jack.nacol@gmail.com",tivit:"today is good"},
   {email:"jack.nacol@gmail.com",tivit:"today is good but it is boring"},
   {email:"neo.bil@gmail.com",tivit:"it is time to go away"}
];

var email = prompt("email?");

var password = prompt("password?");


function login(){
   if((email==users[0].email && password==users[0].password) || 
      (email==users[1].email && password==users[1].password)){
        console.log(tivits);    
   }else{
     console.log("Username and password are wrong!");
   }
}


login(email,password);

```
[web](https://run.plnkr.co/plunks/wN1HIT1PTePc5U3A/)  [code](https://embed.plnkr.co/plunk/wN1HIT1PTePc5U3A)

### Constructor(Yapıcı)

<p>Constructor ile iki şekilde nesne üretilir.JavaScript'te ES5 versiyonunda sınıflar function ve prototype kullanarak tanımlanır. Constructor fonksiyonu, sınıfın tanımlandığı function içerisinde tanımlanır</p>

**1-)** <p>Fonksiyon içerisinde obj ismindeki objeyi genişleterek constructor üzerinden obje üretmek. Bu tarz fonksiyonlara constructor fonksiyon denir.</p>

```javascript

function Person(name,surname,age){
    const obj = {};
    obj.name=name;
    obj.surname=surname;
    obj.age=age;
    obj.fullName=function(){
       return this.name+" "+this.surname
    }

    return obj;
}

const person1 = new Person("John","Doe",40);
const person2 = new Person("Ricardo","Quaresma",38);

console.log(person1); //{name: 'John', surname: 'Doe', age: 40, fullName: ƒ}
console.log(person1.name); //John
console.log(person1.fullName()); //John Doe
console.log(person2); //{name: 'Ricardo', surname: 'Quaresma', age: 38, fullName: ƒ}

```
**2-)**

<p>This parametresi genişletilerek constructor üzerinden obje üretmek.Bu tarz fonksiyonlara constructor fonksiyon denir.</p>

```javascript

function Person(name,surname,age){
    this.name=name;
    this.surname=surname;
    this.age=age;
    this.fullName=function(){
       return this.name+" "+this.surname
    }
}

const person1 = new Person("John","Doe",40);
const person2 = new Person("Ricardo","Quaresma",38);

console.log(person1); //Person {name: 'John', surname: 'Doe', age: 40, fullName: ƒ}
console.log(person1.name); //John
console.log(person1.fullName()); //John Doe
console.log(person2); //Person {name: 'Ricardo', surname: 'Quaresma', age: 38, fullName: ƒ}

```
**3-)**

<p>JavaScript'de Constructor, bir sınıfın yeni bir örneği oluşturulduğunda çağrılan bir metoddur.Constructor metodu, nesnenin özelliklerinin veya diğer özelliklerinin başlangıç değerlerini ayalar.</p>

<p>JavaScript'te ES5 versiyonunda sınıflar function ve prototype kullanarak tanımlanır.Constructor fonksiyonu, sınıfın tanımlandığı function içerisinde tanımlanır.</p>

```javascript
function Araba(renk) {
    this.renk = renk;
    this.hız = 0;
}

Araba.prototype.hızlandır = function() {
    this.hız += 10;
};

let araba = new Araba("siyah");
console.log(araba.renk); // "siyah"
console.log(araba.hız); // 

```



### built in new Object

<p>javascript kütüphanesinden gelen build in new Object ile obje yaratılabilir.</p>

```javascript

const person1 = new Object();

person1.name='John';
person1.surname='Doe';
person1.age=40;
person1.fullName=function(){
  console.log(this);      -------------------------->// {name: 'John', surname: 'Doe', age: 40, fullName: ƒ}
  return this.name + " " + this.surname;
}

console.log(person1); //{name: 'John', surname: 'Doe', age: 40, fullName: ƒ}
console.log(person1.age); //40
console.log(person1.fullName());//John Doe

```
### Object.create() built in metodu ile obje yaratma

```javascript
const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

console.log(person); //{name: 'John', surname: 'Doe', age: 40, fullName: ƒ}

const deniz= Object.create(person);
deniz.name="Deniz";
deniz.surname="Sofware";
deniz.age=5;

console.log(deniz); //{name: 'Deniz', surname: 'Sofware', age: 5}
console.log(deniz.fullName()); //Deniz Sofware 
/*
yeni yaratılan nesnede fullName metodu yok fakat deniz nesnesi var olan person nesnesi 
üzerinden yaratıldığı için inheritance mantığı ile gider person üzerindeki fullName 
methodunu çalıştırır.
*/
```

### This

<p>Javascript'de this keyword'ü scope seviyesinde için bulunduğu objenin kendisini döner.</p>

<p>Aşağıdaki gibi console'la direk ana sayfada herhangi bir method'un içinde olmadan this verirsek window'un kendisini verir.<p>

```javascript

//obj func() --->this obj
//this ---> global object ---> window(global)

console.log(this); //Window {window: Window, self: Window, document: #document, name: "", location: Location, ...}

console.log(this===window); //true

console.log(this.location); //Location {ancestorOrigins: DOMStringList, href: "http://localhost:63342/javascript/object_info/index.html", origin:"http://localhost:63342", protocol: "http:", host: "localhost:63342", ...}

console.log(this.location.href); //http://localhost:63342/javascript/object_info/index.html

console.log(window.location.href); //http://localhost:63342/javascript/object_info/index.html

this.alert(1);  === window.alert(1); === alert(1); //her üç method da aynı sonucu verir. Her objenin önünde görünmeyen this veya window vardır.

```
<p> Aşağıdaki örnekte this.name globaldeki name'i görür console.log(name) ise sadece Kemal'i görür.</p>

```javascript

const name = "Kemal";

console.log(name); //Kemal
console.log(this.name); //Deniz

//function declaration
function func1(){
    this.name="Deniz";

}

```
<p>Function bir objenin (nesnesnin) içerisindeyse this objeyi gösteri, diğer durumda yani function bir objeye ait değilse window nesnesini yani globali referans verir.<p>

```javascript

const  kemal = {
    name:"kemal",
    funcy:function (){
        console.log(this==kemal); //true döner çünkü function bir obje içersindedir
    }
}
console.log(kemal.funcy());


```
<p>Aşağıdaki örnekte funcy ismindeki function funcy2 değişkenine atanmış dolayısıyla funcy2  bir nesne içerisinde olmadığından dolayı function içerisindeki this window nesnesini görür.</p>

```javascript

const  kemal = {
    name:"kemal",
    funcy:function (){
        console.log(this==kemal);//false döner 
        console.log(this==window);//true döner burada this bir global nesne olan window'u referansını gösterir.
    }
}

const funcy2 = kemal.funcy;
console.log(funcy2());

```
<p>Kendi başına bir anonim function'nın this'i globaldeki window nesnesine eşittir.</p>

```javascript

const  kemal = {
    name:"kemal",
    funcy:function (){
        console.log(this==kemal);//true
        setTimeout(function (){
            console.log(this==kemal);//false
            console.log(this==window);//true
        },20)
    }
}

kemal.funcy();

```
<b>Example:</b>

```javascript

const kemal = {
    name:"Kemal",
    age:5,
    surname:"Kaya",
    fullName: function(){
        console.log(this);       //--------------------->{name: 'Kemal', age: 5, surname: 'Kaya', mother: {…}, fullName: ƒ}
        return this.name+ " " + this.surname;
    },

    mother :{
        name:"Beste",
        age:40,
        surname:"Kaya",
        fullName: function(){
            console.log(this);  //--------------------->{name: 'Beste', age: 40, surname: 'Kaya', fullName: ƒ}
            return this.name+ " " + this.surname;
        },
    }

}

console.log(kemal);                   //{name: 'Kemal', age: 5, surname: 'Kaya', mother: {…}, fullName: ƒ}
console.log(kemal.fullName());        //Kemal Kaya

console.log(kemal.mother);            //{name: 'Beste', age: 40, surname: 'Kaya', fullName: ƒ}
console.log(kemal.mother.fullName()); //Beste Kaya

```

***
## Iteration

### Standart for

```javascript

for(i=1;i<=10;i++){
    console.log(i);
}

var citys = ['Ankara','İstanbul','İzmir','Adana'];

for(i=0;i<citys.length;i++){
  console.log(citys[i]);
}
/*
Ankara
İstanbul
İzmir
Adana
*/

```

### forEach

```javascript

var citys = ['Ankara','İstanbul','İzmir','Adana'];

citys.forEach(function(city){
    console.log(city);
});
/*
Ankara
İstanbul
İzmir
Adana
*/

const numberArray = [1,2,3,4];
const squareArray= [];

numberArray.forEach(number=>{
   squareArray.push(number*number);      
});

console.log(squareArray); //[1, 4, 9, 16]
```

### for of

<p>ES6 ile birlikte çıkmış bir for çeşitididir.</p>

```javascript

const cars = ["BMW", "Volvo", "Mini"];

for (let x of cars) {
  console.log(x);
}

/*
BMW
Volvo
Mini
*/

```

### while

```javascript

var i=1;
while(i<=10){
  console.log("i="+i);
  i++;
}

/*
i=1
i=2
i=3
i=4
i=5
i=6
i=7
i=8
i=9
i=10
*/
```
### do while
<p>do-while döngüsünde önce kod'lar çalışır sonra şart kontrolü yapılır.</p>

```javascript
var i=1;

do{
  console.log(i);
  i++;  
}while(i<=10);

```
<p>do-while da şart uymasa bile çalışacak kod bir kere de olsa çalışır.</p>

```javascript

//Birkere de olsa çalışır

var i = 1;

do{
  console.log(i);  
}while(i>10)
//1

```

## String
### indexOf

<p>Bir string'deki veya array'deki aranan elemanın pozisyonunu bulur eğer bulamazsa -1 döner.Aranan eleman birden fazla ise array'deki veya string'deki ilk elemanın pozisyonunu getirir.</p>

```javascript

let text = "Hello world, welcome to the universe.";
let result = text.indexOf("welcome");
console.log(result); //13

```
indexOf **case sensitive** dır.Büyük küçük harf duyarlılığı vardır.

```javascript

let text = "Hello world, welcome to the universe.";
let result = text.indexOf("Welcome");
console.log(result); //-1

```
<p>Aranan eleman birden fazla ise array'deki veya string'deki ilk elemanın pozisyonunu getirir.</p>

```javascript

let text = "Hello world, welcome to the universe.";
let result = text.indexOf("e");
console.log(result); //1

```
<p>indexOf ile belli bir pozisyondan sonraki ilk elemanın pozisyonun bul şekilde pozisyon vererek de işlem yapılabilir.Aşağıdaki örnekte 5 pozisyonundan sonraki ilk "e" harfinin poziyonu 14 dür.</p>

```javascript

let text = "Hello world, welcome to the universe.";
let result = text.indexOf("e",5); //string.indexOf(searchvalue, start)
console.log(result);//14

```
<p>Arrayde de aynı string'deki gibi aynı işlemler yapılabilmektedir.</p>

```javascript

let languages = ["Java", "JavaScript", "Python", "JavaScript"];
let index = languages.indexOf("Python");
console.log(index);//2

```

***
## Document Object

<p>Html yapısı tree şeklindedir, web sayfaları yüklenirken browser sayfanın Document Object Model'ini yaratır. Javascript ile bu yapıya müdahale edilebilir.</p>

![image](https://user-images.githubusercontent.com/8522891/162325603-8669a483-9b74-45df-b203-58cc6c347c63.png)

### innerHtml

<p><b>innerHTml</b> bir objenin içeriğini okumak hem de içeriğini değiştirmek için kullanılan bir yapıdır.

```javascript

<!doctype html>
<html>
  <head>
  
  </head>
      
  <body>
    <p id="bio">Hello Plunker!</p>
  </body>

  <script>
     document.getElementById("bio").innerHTML="Hellooo";
   </script>

</html>

```
[web](https://run.plnkr.co/plunks/n4UMsjMZOV0XwqaP/) [code](https://embed.plnkr.co/plunk/n4UMsjMZOV0XwqaP/)
***
### getElementsByTagName

<p>Html kodları içerisinde html kodunu tag ismi ile yakalamaya yarayan bir yapıdır. Geriye liste döner çünkü aynı html sayfası içerisinde aynı tag'den bir kaç tane olabilir.

```javascript

 var tumListeler = document.getElementsByTagName("ul");   //geri ye liste döner
 var sehirler = tumListeler[0];

 var tumElemanlar = sehirler.getElementsByTagName("li");

 for(i=0;i<tumElemanlar.length;i++){
     alert(tumElemanlar[i].innerHTML);
 }

```
[web](https://run.plnkr.co/plunks/Iazbu9ZM33yPsXuR/)  [code](https://embed.plnkr.co/plunk/Iazbu9ZM33yPsXuR)
***
### getElementsByClassName

<p><b>getElementsByClassName</b> yapısı parantez içinde verilen isimdeki css class'larını kullanan elementleri geriye liste olarak döner.</p>

```javascript

 var classElemanlari = document.getElementsByClassName("intro1"); // geriye liste döner

 alert(classElemanlari[0].innerHTML);

```
[web](https://run.plnkr.co/plunks/YYUwg16E1whwRLi7/) [code](https://embed.plnkr.co/plunk/YYUwg16E1whwRLi7)

***
### querySelectorAll

<p><b>querySelectorAll</b> yapısı parantez içinde verilen class ismi ve bu class'ı kullanan tag'leri geriye liste olarak döner.</p>

```javascript

var classElemanlari = document.querySelectorAll("p.intro1"); //geriye liste döner

alert(classElemanlari[0].innerHTML);

```
[web](https://run.plnkr.co/plunks/bhyXGAhqbX0itYxq/) [code](https://embed.plnkr.co/plunk/bhyXGAhqbX0itYxq)

***

### getElementsByName

<p><b>getElementsByName</b> yapısı ile elementlerin name attribute'ü ile element objesi yakalanır ve value,id vb. değerlere erişilebilir.</p>

```html

<!doctype html>
<html>
  <body>
    <input type="text" name="musteriAdi" value="Riza çalimbay" />
  </body>

  <script>
       var isimElemanlari = document.getElementsByName('musteriAdi'); // geriye list döner
       alert(isimElemanlari[0].value);
  </script>

</html>

```
[web](https://run.plnkr.co/plunks/LRUA5mfGZCiEeYnl/) [code](https://embed.plnkr.co/plunk/LRUA5mfGZCiEeYnl)
***

### addEventListener

<p><b>addEventListener</b> yapısı elementlere click,mouseover vb. eventler tanımlamalar için kullanılır.</p>

```html
<!doctype html>
<html>
  <body>
    <p id="agac" style="background-color:red">
       Ağaç değeri
    </p>
    <div id="div1">
        <p id="p1">Bu kısım P1</p>
        <p id="p2">Bu kısım P2</p>
    </div>
  </body>

  <script>
       var agac = document.getElementById("agac").addEventListener("click",rengiDegistir);

       function rengiDegistir(){
          document.getElementById("div1").style.color="red";
       }
  </script>
</html>

```
[web](https://run.plnkr.co/plunks/j8uCKuk0MjWPDl1D/) [code](https://embed.plnkr.co/plunk/j8uCKuk0MjWPDl1D)

***
### childNodes and nodeValue

<p><b>childNodes</b> html'deki alt node'lara erişmek için kullanılır, geriye list döner. nodeValue node'ların value'larını okur.</p>

```html

<!doctype html>
<html>
  <body>
    
    <ul id="city">
       <li>Ankara</li>
       <li>İstanbul</li>
       <li>İzmir</li>
       <li>Adana</li>
       <li>Van</li>
    </ul> 
  
    <p id="agac">
       Ağaç değeri
    </p>

  </body>

  <script>
    var agac = document.getElementById("agac");  
    alert(agac.childNodes[0].nodeValue);
    
    document.getElementById("city").childNodes[1].style.backgroundColor="yellow";

    alert(document.getElementById("city").childNodes[1].childNodes[0].nodeValue);
  </script>

</html>

```
[web](https://run.plnkr.co/plunks/UQxqE2A1rGc4k3S1/) [code](https://embed.plnkr.co/plunk/UQxqE2A1rGc4k3S1)

***
### createTextNode,createElement,insertBefore

<b>createElement</b> yeni yaratılacak elementin belirtildiği method'dur.
<b>createTextNode</b> yeni yaratılacak elementin içereceği text'in belirtildiği method'dur.
<b>insertBefore</b> yeni yaratılacak elementin nereye konulanacağını belirten method'dur.

```html

<!doctype html>
<html>
  <body>
    
    <div id="div1">
        <p id="p1">Bu kısım P1</p>
        <p id="p2">Bu kısım P2</p>
    </div>

  </body>

  <script>
       var baslik = document.createElement("h2");
       var node = document.createTextNode("Merhaba JavaScript");

       baslik.appendChild(node);
   
       var div1 = document.getElementById("div1");
       var p2 = document.getElementById("p2");
    
       div1.insertBefore(baslik,p2);

       alert("P2 siliniyor");
       div1.removeChild(p2);
  </script>
</html>

```
[web](https://run.plnkr.co/plunks/gro7Fhg6uibL1teX/) [code](https://embed.plnkr.co/plunk/gro7Fhg6uibL1teX)
***
### replaceChild

<p><b>replaceChild</b> metodu bir elementin başka bir elementin yerine geçmesini sağlar.</p>

```html

<!doctype html>
<html>
  <body>
    
    <div id="div1">
        <p id="p1">Bu kısım P1</p>
        <p id="p2">Bu kısım P2</p>
    </div>

  </body>

  <script>
       var baslik = document.createElement("h2");
       var node = document.createTextNode("Merhaba JavaScript");

       baslik.appendChild(node);
   
       var div1 = document.getElementById("div1");
       var p2 = document.getElementById("p2");
    
       div1.replaceChild(baslik,p2);
  </script>
</html>
```
[web](https://run.plnkr.co/plunks/aj9K3DWHavkXXCF4/) [code](https://embed.plnkr.co/plunk/aj9K3DWHavkXXCF4)


***
## var vs. let

<p>var keyword'ü javascript'de artık legacy kodu'dur. Ecmascript 6 ile birlikte değişkenler let keyword'ü ile tanımlanmaktadır.var ile aynı değişken ismi aynı scope'da tanımlanabilir ve sistem hata vermez fakat let buna izinmez sistem hata verir.

```javascript

 var city="Ankara";
 var city="İstanbul"; //hata vermez

 let townShip="Çankaya";
 let townShip="Kadıköy"; //hata verir ----> Uncaught SyntaxError: Identifier 'townShip' has already been declared

 function getCity() {
    console.log(sehir);
    conosle.log(townShip);
 }

 getCity();

```
Aşağıdaki örnekte city değişkeni var olarak function içersinde tanımlanmıştır sonrasında function dışından erişilmeye çalışılmıştır. Bu şekilde bir erişim olamaz sistem hata verir, var'ın skope'u sadece function içersindedir. 

```javascript

 function getcity() {
   var city="Ankara";
    console.log(city);
 }

 
 getcity();
 console.log(city); //Uncaught ReferenceError: city is not defined at <anonymous>:10:14

```
<p>For döngülerinde i başlangıç değeri default var'dır ve i değerine döngü dışından erişilebilir, fakat let kullanırsa o zaman erişilemez, erişilmeye çalışılırsa da sistem hata verir.</p>

```javascript

for (var i=0;i<10;i++) {

}

console.log(i); //10

for (let i=0;i<10;i++) {

}
console.log(i);// hata verir --->VM1360:5 Uncaught ReferenceError: i is not defined at <anonymous>:5:13

```

<p>VAR global scope ve functional scope'dur.</p>

```javascript
var x=1;
console.log("resultOne="+x); //resultOne=1

if(x===1){
  var x =10;
  console.log("resultTwo="+x); //resultTwo=10 
}

console.log("resultThree="+x); // resultThree=10

//Bu örnekte x if bloğunda dır,functional scope içerisinde olmadığında dolayı X 'in global scope daki değeri if içerisinde 10 ile değiştirir. 
```
<p>LET block scope'dur</p>

```javascript
let y=1;
console.log("resultOne="+y); //resultOne=1

if(y===1){
  let y = 10;
  console.log("resultTwo="+y); //resultTwo=10
}

console.log("resultThree="+y); //resultThree=1

```
### Hosting

javascript kodu okumaya başlayınca önce var değişkenlerine <b>undefined</b> atıyor sonra var değerleri atıyor. Ama let'de böyle bir durum yok var gibi önce undefined atanmıyor aşağıdaki örneklerde bu durumu görebilirsiniz. Yani javascript var değişkenleri yukarıya taşıyor ve undefined yapıyor.Bu duruma hosting denir.

```javascript
console.log(y); //undefined
var y= 2;
```

```javascript
console.log(y); //hata verir   --->Uncaught ReferenceError: y is not defined
let y=6;
```

***
## const

<p>const olarak tanımlanmış bir değişkene bir kere değer atanır sonrasında aynı değişkene tekrar değer atanırsa hata verir.</p>

```javascript

const surname='kaya';

surname='deniz' // hata verir ---> Uncaught TypeError: Assignment to constant variable. at <anonymous>:3:8

```
<p>const için  mutlaka başlangıç değeri atanmalıdır aksi taktirde hata verir.</p>

```javascript

const name ;  //hata verir ---> Uncaught SyntaxError: Missing initializer in const declaration
name="zeynep"

```

<p>const olarak tanımlanmış dizi değişkenine tekrar bir dizi tanımlanırsa hata verir ,fakat aynı diziye push ile değer atarsak hata vermez çünkü push ile değişkenin referans'ı değişmez, aynı referansa sadece yeni bir değer atanır.</p>

```javascript

const citys = ['Adana','İzmir','Kahramanmaraş'];

citys.push('Bursa'); //hata vermez

console.log(citys);// ['Adana', 'İzmir', 'Kahramanmaraş', 'Bursa']

citys = ['Mardin','Sivas']; // hata verir  --->Uncaught TypeError: Assignment to constant variable.at <anonymous>:1:7

```
const ile kullanılan array veya objelerin içeriği değiştirilebilir, fakat referansı değişmez yani bellekteki adresi değişince hata verir.

```javascript

const student = {
    name:"Kemal",
    age:5
}

student.name="Deniz"; //hata vermez

console.log(student); //{name: 'Deniz', age: 5}

```
<p>Aşağıdaki örnekteki gibi student isimli nesnesi tekrar oluşturulursa hata verir. Çünkü bellekteki referans değişir.</p> 

```javascript
const student = {
    name:"Kemal",
    age:5
}

student={       // hata verir  --->Uncaught SyntaxError: Invalid shorthand property initializer
   name="Ali",
   age=5 
}    

console.log(student);
```
<p>const değişkenlerin hosting özelliği yoktur.Ayrıca const değişkenleri tanımlandığı scope içerisinde kullanılabilir.</p>

### Object freeze

<p>Eğer bir objenin içeriğini değiştirmek istemiyorsak <b>Object.freeze</b> metodunu kullanırız.</p>

```javascript

const student = {
    name:"Kemal",
    age:5
}

Object.freeze(student);

student.name="Ali";

console.log(student);// {name: 'Kemal', age: 5}

```
***
## Class info

<p>Javascriptde class özelliği ES6 ile birlikte gelmiştir.Javascript'de prototype özellik vardır yani bir obje veya sınıfda tanımı olmaya yeni propertiler ile genişletilebilir. Örneğin bir sınıfda isim propertisi yoktur fakat eklenebilir. Aslında bir sınıfdaki propertiler this keywordü ile prototype  olarak eklenir yani aslında default olarak bir class da hiçbir properti yoktur.</p>

```javascript
class Araba {
  constructor(renk) {
    this.renk = renk;
    this.hiz = 0;
  }

  hizlandir() {
    this.hiz += 10;
  }
}

let araba = new Araba("siyah");
araba.hizlandir();
console.log(araba.hiz);
```


```javascript

class Personal {

  constructor(name,surname){
      this.name_=name;
      this.surname_=surname;
  }

  save(){
    console.log(`Personel saved : ${this.name_}`);
  }
}

const personel = new Personal("Deniz","Boz");

personel.save();

console.log(personel.surname_);

```
[web](https://run.plnkr.co/plunks/wzasyadWAEmFyWAw/) [code](https://embed.plnkr.co/plunk/wzasyadWAEmFyWAw)

<p>Javascript de class'lar da bir fonksiyondur. Class içersine yazılan bir fonksiyonu javascript engine prototype içerisine alır.Dolayısıyla her yaratılan nesnede metot bir defa yaratılmış olur.</p>

```javascript

class Person {
   constructor(name,surname,age) {
     this.name=name;
     this.surname=surname;
     this.age=age;
     this.friends=["Kerem","Arda"]
   }

   fullName(){ //Claas içerisine koyulan methotlar prototype'a eklenir.Yani her nesne için birtane yaratılmış olur
     return this.name+" "+this.surname;
   }
}

const person1 = new Person("Deniz","Aslan",25);

const person2 = new Person("Ali","Ekber",40);

console.log(person1);
/*
Person {name: 'Deniz', surname: 'Aslan', age: 25, friends: Array(2)}
  age: 25
  friends: (2) ['Kerem', 'Arda']
  name: "Deniz"
  surname: "Aslan"
  [[Prototype]]: Object
    constructor: ƒ Person(name, surname, age)
    fullName: ƒ fullName()
    [[Prototype]]: Object
 */
console.log(person1.fullName()); //Deniz Aslan
console.log(person1.friends); //['Kerem', 'Arda']

person2.friends.push("Yılmaz")

console.log(person2);
/*
Person {name: 'Ali', surname: 'Ekber', age: 40, friends: Array(3)}
  age: 40
  friends: (3) ['Kerem', 'Arda', 'Yılmaz']
  name: "Ali"
  surname: "Ekber"
  [[Prototype]]: Object
    constructor: ƒ Person(name, surname, age)
    fullName: ƒ fullName()
    [[Prototype]]: Object
 */
console.log(person2.fullName()); //Ali Ekber
console.log(person2.friends); //['Kerem', 'Arda', 'Yılmaz']

console.log(typeof  Person); //function javascriptde class'larda bir metot'dur

```
### Class declaration ve expression

<p>Javascriptde class'lar  class declaration ve class expression olarak iki şekilde yazılır.</p>

```javascript

//Class declaration
class Person {
   constructor(name,surname,age) {
     this.name=name;
     this.surname=surname;
     this.age=age;
     this.friends=["Kerem","Arda"]
   }

   fullName(){ 
     return this.name+" "+this.surname;
   }
}

const person1 = new Person("Deniz","Aslan",25);
const person2 = new Person("Ali","Ekber",40);
```


```javascript

//class expression
const Person =class {
  constructor(name,surname,age) {
    this.name=name;
    this.surname=surname;
    this.age=age;
    this.friends=["Kerem","Arda"]
  }

  fullName(){ 
    return this.name+" "+this.surname;
  }
}

const person1 = new Person("Deniz","Aslan",25);
const person2 = new Person("Ali","Ekber",40);
```
### Inheritance

<p>Javascript'de miras alınan sıfındaki(baseClass ya da süper class) constructor'ın birden çok parametresi varsa subClass üzerinde nesne yaratılırken super üzerinden ortak propertyler baseClass geçilmelidir.Eğer bu işlem yapılmazsa hata alınır. Aşağıdaki örneği inceleyebilirsiniz.</p>

```javascript

class Person {
    constructor(name,surname,age) {
        this.name=name;
        this.surname=surname;
        this.age=age;
    }

    fullName(){
        return this.name+" "+this.surname;
    }
}

class Engineer extends Person{
    constructor(name,surname,age,job) {
        super(name,surname,age);
        this.job=job;
    }
}


const mahir = new Person("Mahir","Yılmaz",10);
const ali = new Engineer("Ali","Deniz",40,"Softwaer Engineer");

console.log(mahir);
console.log(ali);

```

### Polymorphism (Çok Biçimlilik)

<p>JavaScript'de Polymorphism (çok biçimlilik), aynı metodun farklı tipte nesneler için farklı işlevler yerine getirebildiği bir kavramdır. Bu sayede, kodun daha esnek ve genel olarak kullanılabilir hale gelmesi sağlanır.

JavaScript'de polymorphism için "overriding" ve "overloading" gibi yöntemler kullanılabilir.

Overriding: Bir sınıfın alt sınıfı, alt sınıfın ihtiyacına göre aynı isimli bir metodu farklı bir şekilde tanımlayabilir. Bu sayede, alt sınıfın metodu üst sınıfın metodunu geçersiz kılar ve kullanıcının beklentilerine göre daha uygun bir işlev yerine getirir.</p>

```javascript

class Shape {
    draw() {
        console.log("Şekil çiziliyor.");
    }
}
class Circle extends Shape {
    draw(radius) {
        console.log(`${radius} radiuslu bir daire çiziliyor.`);
    }
}
let shape = new Shape();
let circle = new Circle();
shape.draw(); // "Şekil çiziliyor."
circle.draw(5); // "5 radiuslu bir daire çiziliyor."

```
<p>Overloading: Aynı metod adı ile farklı parametre sayısı veya tipi ile metodlar tanımlanabilir. Bu sayede metodun farklı ihtiyaçlar için farklı işlevler yerine getirebildiği gibi, kodun daha okunaklı ve anlaşılır hale gelir. JavaScript dilinde bu özellik yer almaz ancak yazılımcılar kendileri bu yöntemi kullanabilir. Örnek olarak:</p>

```javascript
class Calculator {
    add(a, b) {
        return a + b;
    }
    add(a, b, c) {
        return a + b + c;
    }
}

let calculator = new Calculator();
console.log(calculator.add(1, 2)); // Output: 3
console.log(calculator.add(1, 2, 3)); // Output: 6
```

<p>JavaScript polymorphism özellikleri ile, kodun daha esnek ve genel olarak kullanılabilir hale gelmesi sağlanır. Bu sayede kodun okunaklılığı ve anlaşılırlığı arttırılır.<p>

### Abstraction (Soyutlama)
<p>Sınıfların, nesnelerin oluşturulduğu sınıfın sadece gerekli olan özelliklerini ve metotlarını göstermesidir. Örnek olarak;</p>

```javascript
class Database {
    constructor(data) {
        this._data = data;
    }
    getData() {
        return this._data;
    }
    setData(value) {
        this._data = value;
    }
}

class DataController extends Database {
    constructor(data) {
        super(data);
    }
    getData() {
        return "Data: " + super.getData();
    }
}

let dataController = new DataController("Database Data");
console.log(dataController.getData()); // "Data: Database Data"
```
<p>
Bu örnekte, Database sınıfı içerisinde sadece _data özelliği ve getData ve setData metotları tanımlanmıştır. DataController sınıfı ise bu sınıftan kalıtım almıştır ve sadece getData metodunu kendine özgü olarak tanımlamıştır. Bu özellikle, sadece gerekli olan özellikleri ve metotları göstererek sınıflar arasındaki bağımlılığı azaltmıştır.

Abstraction, sınıfların sadece gerekli olan özelliklerini ve metotlarını göstermesi ile elde edilen bir yapıdır. Bu sayede kodun okunabilirliği ve anlaşılabilirliği arttırılır. Bu yapı ile sınıflar arasında daha az bağımlılık oluşur ve sadece gerekli olan özellikler ve metotlar kullanılır.

Bu terimler JavaScript'te OOP kavramlarının temelini oluşturur ve nesne yönelimli programlamada sıklıkla kullanılır.
</p>


## Private , public ve Encapsulation (Kapsülleme)
<p>Javascript de class yapısında # işareti property'lerin veya metotların başına kullanılırsa private yapmış oluruz bu şekilde sacede class içerisinde erişilenilir dışarıda nerişilemez.Nesnelerin özelliklerinin ve metotlarının dışarıdan erişilmemesi için kullanılan yapıdır. Bu sayede nesnenin özellikleri ve metotları güvenli bir şekilde kullanılabilir. JavaScript'te encapsulation, "private" ve "public" anahtar sözcükleri ile uygulanabilir. Örneğin, aşağıdaki kod bloğunda "Araba" sınıfı "renk" özelliği için "private" ve "hızlandır" metodu için "public" tanımlaması yapılmıştır</p> 

```javascript

class Araba {
    #renk;
    constructor(renk) {
        this.#renk = renk;
    }
    getRenk() {
        return this.#renk;
    }
    setRenk(renk) {
        this.#renk = renk;
    }
    hızlandır() {
        this.hız += 10;
    }
}
let araba = new Araba("siyah");
console.log(araba.getRenk()); // "siyah"
araba.setRenk("kırmızı");
console.log(araba.getRenk()); // "kırmızı"
araba.hızlandır();

```

***
## Prototype

* <p>javascript de her obje yaratılırken prototype olarak obje nesnesini alır.</p>

```javascript

const person={
   name: 'John',
   surname:'Doe',
   age:40,
   fullName: function() {
      return this.name+" "+this.surname;   
   }
}

console.log(person);
```
![image](https://user-images.githubusercontent.com/8522891/167254003-37ccf440-a217-46d4-b75f-b74904d05a7e.png)

```javascript
console.log(person.toString()); //[object Object]

console.log(person.hasOwnProperty('name')); // true

console.log(person.hasOwnProperty('job')); // false
```
<p><b>Object + name , surname , age , fullName() ---->Person<b/><p/>

* <p>Kısacası object javascript de temel nesnedir.</p>

```javascript
function Person(name,surname,age){
    this.name=name;
    this.surname=surname;
    this.age=age;
    this.fullName=function(){
       return this.name+" "+this.surname
    }
}

const person1 = new Person("John","Doe",40);

console.log(person1);
```
<p>person1'in consol çıktısı aşağıdaki gibidir.</p>

![image](https://user-images.githubusercontent.com/8522891/167254672-970928d2-2206-4269-ae26-28ca895ad745.png)

<p><b>Object + name , surname , age , fullName() ---->Person---->person1<b/><p/>

* <p>Bu örnekte Constuctor yardımı ile  person1 nesnesi oluşturuldu. Bu örnekte person1'in prototype'i Person, Person'nın prototype Object'dir. Bu örnekte person1 nesnesinin özellikleri yani name, surname, age ve fullName özellikleri Constructor üzerinden gelmektedir.</p>

* <p>Bir nesnenin object prototype'ındaki method'lar değiştirilebilir.</p>

```javascript
person1.toString = function(){
   return "Deniz";
}
console.log(person1.toString());//Deniz
```
* <p>Default olarak gelen Object prototype üzerinde istersek ortak özellikleri ve method'ları ekleyebiliriz.<b>Person.prototype.fullName</b> olarak ortak olan fullName metodunu prototype üzerinde tanımlayabiliriz, böylelikle her nesne yaratılınca bir daha fullName metodu tekrar yazılmasına gerek yoktur.Direk object prototype nesnesi üzerinden çalıştırabiliriz.</p>

<b>Example</b>

```javascript

function Person (name,age){
   this.name=name;
   this.age=age;
}

Person.prototype.fullName=function(){
   return this.name+" "+this.surname;
}

Person.prototype.surname="Kaya";

const person1 = new Person("Deniz",10);

console.log(person1);

```
![image](https://user-images.githubusercontent.com/8522891/167258631-75c3dbca-bc14-45c3-bd24-c69a7e61458e.png)

```javascript
const person2 = new Person("Ali",4);
console.log(person2);
```
![image](https://user-images.githubusercontent.com/8522891/167258682-92e79bb9-825d-4485-8052-2a74ce304d28.png)

<b>Example</b>

```javascript

function Person(name,surname,age){
  this.name=name;
  this.surname=surname;
  this.age=age
 // this.fullName=fullName

}

Person.prototype.fullName=function(){
  return this.name+" "+this.surname
}

Person.prototype.friends=["Ali","Deniz"];


//function fullName() {
  //return this.name + " " + this.surname
//}

const person1 = new Person("John","Doe",40);
person1.friends.push("Kaya");
console.log(person1.fullName());//John Doe

console.log(person1.friends); //(3)['Ali', 'Deniz', 'Kaya']

const person2 = new Person("John","Doe",40);

console.log(person2.friends); //(3)['Ali', 'Deniz', 'Kaya']

console.log(person2);
```

<p>person2'in consol çıktısı aşağıdaki gibidir.</p>

![image](https://user-images.githubusercontent.com/8522891/177034276-77993127-1ed9-4fc3-bd73-e5f4a916ae8c.png)


* <b>Object.create</b> ile bir obje üzerinde obje yaratılınca eski objenin tüm özellikleri yeni objenin prototype'ında otomatik yerleştirilir.

```javascript
const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

console.log(person); //{name: 'John', surname: 'Doe', age: 40, fullName: ƒ}

const deniz= Object.create(person);
deniz.age=5;
```

```javascript
console.log(deniz);
```
![image](https://user-images.githubusercontent.com/8522891/167259223-6c582d2f-d2ec-493b-8b60-082c7c171c87.png)

```javascript

console.log(deniz.fullName()); //John Doe

console.log(deniz.hasOwnProperty("age"));//true---> sadece ana objeyi kontrol eder dolayısı ile true döner

console.log(deniz.hasOwnProperty("surname"));//false---> surname özelliği object prototype'ı üzerinde olduğu için false

console.log("surname" in deniz);//true---> hem ana objeyi hem de prototype'ı kontrol ettiği için true

```
## New Object Syntax

### Shorthand Properties

<p>javascript'de obje oluşturulurken key ve value değişkenleri aynı isimde iseler o zaman sadece key veya sadece value değişkenleri yazmamız yeterlidir.</p>

```javascript
let name="Deniz",age=5;

const myObjOne = {
   name:name,
   age:age 
}

const myObjTwo = {
   name,
   age 
}

console.log(myObjOne.name);//Deniz
console.log(myObjTwo.name);//Deniz
```
### Computed Property Names
<p>javascript'de obje yaratılırken property adı yani key adı bracket notation olarak eklenerek value değeri atanabilir. ES5 ve ES6 versiyonlarında farklı olarak bu işlem yapılmaktadır. Aşağıdaki örnekleri inceleyebilirsiniz. Her iki şekilde de sorunsuz çalışacaktır.</p>

* <b>Example ES5</b>

<p>ES5 de bu işlemi yaparken önce boş bir nesne oluşturuluyor sonra atama yapılıyor.</p>

```javascript
let prop ="name";

let myObjOne = {};

myObjOne[prop]="Ali";

console.log(myObjOne);//{name: 'Ali'}
```
* <b>Example ES6</b>

<p>ES6 da ise ES5 den farklı olarak direk obje yaratılırken atama yapılabiliyor. ES5 deki gibi boş nesne yaratıldıktan sonra atama yapılmasına gerek yok direk obje yaratılırken atama yapılabilir.<p/>

```javascript
let prop ="name";

let myObjTwo ={
    [prop]:"Deniz"
}

console.log(myObjTwo);//{name: 'Deniz'}
```
### Object Destructuring

<p>Destructuring, diziler ve objeler gibi veri yapılarının öğelerini ayırmak için kullanılabilir. Yani bir objenin ve dizinin içerisindeki property'lerin değişkenlere aktarılması işlemine denir. Aşağıdaki örnekte önce eski yöntemde nasıl parçalandığını göstereceğim sonra destructuring yöntemine örneğimizi evireceğim.</p>

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

let myVar1 = person.name;
console.log(myVar1);//John

let myVar2 = person.surname;
console.log(myVar2);//Doe

```
<p>Yukarıdaki örnekte eskiden dot notation ile obje değerleri değişkenlere aktarılmaktaydı. Sonrasında aşağıdaki gibi daha kısa bir yöntem olan destructuring çıkınca daha kısa olan destructuring kullanılmaya başlandı.</p> 

* <b>Example</b>

```javascript
const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

let {name:myVar1,surname:myVar2}=person;

console.log(myVar1);//John

console.log(myVar2);//Doe

```
* <b>Example</b>

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

let {name:name,surname:surname}=person;

console.log(name);//John

console.log(surname);//Doe

```
<p>Eğer key ve value değişken isimleri aynı ise sadece key veya sadece value değişken adını yazmamız yeterlidir. Yukarıdaki örneği referans alarak aşağıdaki örneği inceleyebilirsiniz.</p>

<p>Eğer destructuring yapılacak object undefind ise destructuring yaparken hata alınacaktır.</p>

* <b>Example</b>

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

let {name,surname}=person;

console.log(name);//John

console.log(surname);//Doe

```
* <b>Example</b>

```javascript

const books = [
    {      
      title: "Kırmızı Pazartesi",
      author: "Haruki Murakami",
      pageNum: 296,
      imageURL: "https://i.idefix.com/cache/600x600-0/originals/0000000064101-1.jpg",
      topic: "1968-1970 yılları arasında geçen olaylar, o günün toplumsal gerçeklerini de satırlara taşıyor. Ama romanın odağında bu toplumsal olaylar değil üçlü bir aşk var. Gençliğin rüzgârıyla hareketlenen İmkânsızın Şarkısını ölümle erken karşılaşan gençlerin hayatı yönlendiriyor. Hiçbir şeyin önem taşımadığı, amaçsızlığın ağır bastığı, özgür seksin kol gezdiği bir öğrenci hayatı... Ama diğer yanda da yoğun duygular var... İmkânsız aşklar, imkânsız şarkılar söyleten. Hemen hemen her Japon gencinin okuduğu roman anayurdu dışında da çok kişi tarafından sahipleniliyor."
    },
    {      
      title: "Şeker Portakalı",
      author: "Jose Muro de Vasconselos",
      pageNum: 200,
      imageURL: "https://i.idefix.com/cache/600x600-0/originals/0000000064031-1.jpg",
      topic: "İrlandalı yazar Bram Stoker’ın, iki taraf arasındaki bu irade ve güç çatışmasını işlediği ve korku edebiyatının başyapıtlarından biri sayılan Dracula, yayımlanmasının üzerinden yüz yılı aşkın süre geçmesine karşın, bugün de aynı ilgiyle okunuyor."
    },
    {      
      title: "En Uzun Yüzyıl",
      author: "İlber Ortaylı",
      pageNum: 296,
      imageURL: "https://i.idefix.com/cache/600x600-0/originals/0001744876001-1.jpg",
      topic: "1968-1970 yılları arasında geçen olaylar, o günün toplumsal gerçeklerini de satırlara taşıyor. Ama romanın odağında bu toplumsal olaylar değil üçlü bir aşk var. Gençliğin rüzgârıyla hareketlenen İmkânsızın Şarkısını ölümle erken karşılaşan gençlerin hayatı yönlendiriyor. Hiçbir şeyin önem taşımadığı, amaçsızlığın ağır bastığı, özgür seksin kol gezdiği bir öğrenci hayatı... Ama diğer yanda da yoğun duygular var... İmkânsız aşklar, imkânsız şarkılar söyleten. Hemen hemen her Japon gencinin okuduğu roman anayurdu dışında da çok kişi tarafından sahipleniliyor."
    },
    {      
      title: "Dracula",
      author: "Bram Stoker",
      pageNum: 200,
      imageURL: "https://i.idefix.com/cache/600x600-0/originals/0001828853001-1.jpg",
      topic: "İrlandalı yazar Bram Stoker’ın, iki taraf arasındaki bu irade ve güç çatışmasını işlediği ve korku edebiyatının başyapıtlarından biri sayılan Dracula, yayımlanmasının üzerinden yüz yılı aşkın süre geçmesine karşın, bugün de aynı ilgiyle okunuyor."
    },
    {      
      title: "Karamazov Kardeşler",
      author: "Fyodor Mihayloviç Dostoyevski",
      pageNum: 200,
      imageURL: "https://i.idefix.com/cache/600x600-0/originals/0001803800001-1.jpg",
      topic: "İrlandalı yazar Bram Stoker’ın, iki taraf arasındaki bu irade ve güç çatışmasını işlediği ve korku edebiyatının başyapıtlarından biri sayılan Dracula, yayımlanmasının üzerinden yüz yılı aşkın süre geçmesine karşın, bugün de aynı ilgiyle okunuyor."
    },
    {      
      title: "Sultanın Korsanları",
      author: "Emrah Safa Gürcan",
      pageNum: 296,
      imageURL: "https://i.idefix.com/cache/600x600-0/originals/0001780787001-1.jpg",
      topic: "1968-1970 yılları arasında geçen olaylar, o günün toplumsal gerçeklerini de satırlara taşıyor. Ama romanın odağında bu toplumsal olaylar değil üçlü bir aşk var. Gençliğin rüzgârıyla hareketlenen İmkânsızın Şarkısını ölümle erken karşılaşan gençlerin hayatı yönlendiriyor. Hiçbir şeyin önem taşımadığı, amaçsızlığın ağır bastığı, özgür seksin kol gezdiği bir öğrenci hayatı... Ama diğer yanda da yoğun duygular var... İmkânsız aşklar, imkânsız şarkılar söyleten. Hemen hemen her Japon gencinin okuduğu roman anayurdu dışında da çok kişi tarafından sahipleniliyor."
    }
    ];

  for (const {title, author, pageNum} of books) {
        console.log(title + ': ' + author + ': ' + pageNum);
  }
 
/*
 Kırmızı Pazartesi: Haruki Murakami: 296
 Şeker Portakalı: Jose Muro de Vasconselos: 200
 En Uzun Yüzyıl: İlber Ortaylı: 296
 Dracula: Bram Stoker: 200
 Karamazov Kardeşler: Fyodor Mihayloviç Dostoyevski: 200
 Sultanın Korsanları: Emrah Safa Gürcan: 296
*/
```
* <b>Example</b>

Diziler için destructuring, dizinin öğelerini tek tek ele almak yerine, dizinin öğelerini tek bir deyim kullanarak ele almanızı sağlar. Aşağıdaki örnekte, bir dizinin öğelerini destructuring kullanarak ele alıyoruz:

```javascript
const colors = ['red', 'blue', 'green'];
const [firstColor, secondColor, thirdColor] = colors;
console.log(firstColor); // Output: red
console.log(secondColor); // Output: blue
console.log(thirdColor); // Output: green
```
* <b>Example</b>

```javascript
const person = {
    
  name:"Ali Keser",
  age:30,
  location:"Sivas"
};

const newPerson = {
   ...person
};

console.log(newPerson);//{name: 'Ali Keser', age: 30, location: 'Sivas'}

const {name,...person3}=person;

console.log(name);//Ali Keser

console.log(person3);//{age: 30, location: 'Sivas'}

const person2 = {
   name,
   age:25,
   location:"Sivas" 
};

console.log(person2);//'Ali Keser', age: 25, location: 'Sivas'}

```



### Spread Operator in Object Literals

<p>Spread operator'ü sayesinde biz ya var olan bir nesnenin özelliklerini kopyalamada veya nesneleri birleştirmede kullanırız.</p>

* <b>Example</b>

<p>Aşağıdaki örnekte spread operatörü ile nesne kopyalama işlemi yapılmıştır.</p>

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName(){
       return this.name+" "+this.surname
   }
}

let person2 = {...person};

console.log(person2);

/*
{name: 'John', surname: 'Doe', age: 40, fullName: ƒ}
age: 40
fullName: ƒ fullName()
name: "John"
surname: "Doe"
[[Prototype]]: Object
*/

```
* <b>Example</b>

<p>Aşağıdaki örnekte spread operatörü ile iki objenin birleştirilerek yeni bir nesne yaratılma işlemi yapılmıştır.</p>

```javascript

let obje1 = {
   name:"Ali",
   surname:"Kemal"
}

let obje2 = {
   job:"Student",
   age:"40" 
}

let newObje = {...obje1,...obje2};

console.log(newObje);

/*{name: 'Ali', surname: 'Kemal', job: 'Student', age: '40'}*/

```
<p>İstersek araya başka bir özellik(property) daha ekleyebiliriz. Ekleyeceğimiz yeni özellikte yeni obje içerisinde görülecektir.</p>

```javascript

let newObje2 = {...obje1,school:'Marmara üniversitesi',...obje2};

console.log(newObje2);
/*{name: 'Ali', surname: 'Kemal', school: 'Marmara üniversitesi', job: 'Student', age: '40'}*/

```
* <b>Example</b>

```javascript
let numbers = [1,2,3,4];
let newNumers1 = [...numbers,5];
console.log("newNumers1",newNumers1); //(5) [1, 2, 3, 4, 5]
let newNumers2 = [5,...numbers];
console.log("newNumers2",newNumers2);//(5) [5, 1, 2, 3, 4]
```
* <b>Example</b>

```javascript
const user = {
   name:"Ali",
   surname:"Keser"
};


const newUser = {
  ...user,
  age:25  
};

console.log("newUser",newUser); //newUser {name: 'Ali', surname: 'Keser', age: 25}
```


### Rest Operator in Object Literals

<p>Rest operatörü ile object destructuring ile kalan özelliklerin başka bir nesneye dönüştürmeye yarar.</p>

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

const {name,...rest}=person;  /*İstersek "rest" ismini değiştirip başka isim verebiliriz. Örneğin "rest" yerine "info" ismini verebiliriz.*/

console.log(name); //John

console.log(rest); //{surname: 'Doe', age: 40, fullName: ƒ}
```
<p>Aşağıdaki örnekte ...srgs ismindeki rest operatörü ile aynı dizi gibi istediğimiz kadar eleman gönderebiliriz.Rest operatörlerini dizi işlemleri gibi kullanabiliriz.</p>

```javascript
let sum = (...args)=>{
   return args.reduce((acc,current)=>acc+current);
};

console.log(sum(10,20,30,40));//100
```

### Object Values - Object Entries

<p>Bir object'teki key ve value değerlerininiz array olarak bize veren javascript'i fonksiyonlarıdır. Üç çeşiti vardır :</p>

* Object.keys();

* Object.values();

* Object.entries();

```javascript

const person = {
   name:"John",
   surname:"Doe",
   age:40,
   fullName:function(){
       return this.name+" "+this.surname
   }
}

console.log(Object.keys(person)); /*(4) ['name', 'surname', 'age', 'fullName']  ---->key değerlerini array olarak verir.*/

console.log(Object.values(person));/*(4) ['John', 'Doe', 40, ƒ] ---->value değerlerini array olarak verir.*/

console.log(Object.entries(person));/*[Array(2), Array(2), Array(2), Array(2)] ---->key ve value değerlerinin herbirini array olarak verir.*/


```
## Call stack function ve Call back nedir?

<p>Javascript sigle thread ve synchronous'dır.Yani javascript belir bir zamanda tek bir yapar ve bu işleri sıralı bir şekilde yapar.</p>
<p>Javascript'in synchronous olması sıralı işlemlerde eksik veri getirme veya bir işin bloklanması sonucu sonraki adıma geçememe sorunları yaratabilmektedir.</p>

<p><b>Call stack</b> fonksiyonların çalışma sırası belirtir. Aşağıdaki örnekteki gibi fonksiyonlar sıra ile çalışır. Bu örnek fonksiyonların call stack de çalışma sırasını göstermektedir</p>

```javascript

function add(a, b) {
    return a + b;
}

function average(a, b) {
    return add(a, b) / 2;
}

let x = average(10, 20);

console.log("result="+x);  //result=15

```
![image](https://user-images.githubusercontent.com/8522891/191309190-ceddbdd9-ab44-4a62-9ca0-9ee3b45ba41d.png)

<p>Javascipt'deki synchronous yapıdan dolayı oluşan sorunların önüne geçmek için callback functionlar gibi yapılar kullanılarak sanki asynchronous işlemler oluyormuş gibi işlemler yapılır.</p>

<p>Javascirpt'de önce callstack deki normal fonksiyonlar çalışır sonra callback sırasındaki callback fonksiyonlar çalışır.Normal fonksiyonların çalışması bitmeden callback fonksiyonlar çalışmaz. Bu işlemi javascript'de event loop yönetmektedir.</p>

```javascript

function task(message) {
    // emulate time consuming task
    let n = 10000000000;
    while (n > 0){
        n--;
    }
    console.log(message);
}

console.log("1");

setTimeout(() => {
    console.log("2");
}, 1000);

console.log("3");

console.log("4");

task("islem tamamlandi");

```
Console çıktısı aşağıdaki gibidir:

![image](https://user-images.githubusercontent.com/8522891/191313324-5220568b-6994-4fcd-8879-ed834068bf94.png)

![image](https://user-images.githubusercontent.com/8522891/191315418-3429fcb7-aaa7-4774-a49e-4b42761443e3.png)


<p>Call back geri çağırma fonksiyonudur.Call back bir iş yapıldıktan sonra başka işlemin yapılması demektir veya bir işleminin tamamlandığı şeklinde geri bildirim yapar.Bir fonksiyon başka bir fonksiyona arguman olarak geliyorsa arguman olarak gelen fonksiyon callback fonksiyondur.Call back javascript'in asekro çalışma için bulduğu çözümlerden bir tanesidir.</p>

<p>Aşağıdaki örnekte myName metodu başka bir metoda arguman olarak geçtiği için call back fonksiyondur. Aşağıdaki örnekte 3 saniye sonra myName fonksiyonu geri çağrılıyor ,dolayısıyla myName bir call back fonksiyondur deriz.</p>

```javascript

const myName =()=>{
    console.log("Hello word");
}

setTimeout(myName,3000);

//Kısa yazım şekli aşağıdaki gibidir

setTimeout(()=>{
    console.log("Hello word");
},3000);

```
<b>Example<b/>

```html

<!DOCTYPE html>
<html lang="en">
<head>
  <title>A JavaScript project</title>
</head>
<body>
  <button>Click</button>
  <script src="main.js"></script>
</body>
</html>


```

```javascript

const btn = document.querySelector("button");

addText = () => {   //addText metodu bir call back fonksiyonudur.
    let pElem = document.createElement('P');
    pElem.textContent='This is a n';
    document.body.appendChild(pElem);
}

btn.addEventListener("click", addText);

//Kısa yazım şekli aşağıdaki gibidir

const btn = document.querySelector("button");

btn.addEventListener("click", () => {
    let pElem = document.createElement('P');
    pElem.textContent='This is a n';
    document.body.appendChild(pElem);
});

```
<b>Example<b/>

```javascript

const books =[
    {name:"Pinball 1973",author:"Haruki Murakami"},
    {name:"Özgürlük",author:"Zygmunt Bauman"},
    {name:"Türkiye'de Çağdaşlama",author:"Niyazi Berkes"}        
 ];
 
 const listBooks = function () {
     books.map((book,index)=>{
        console.log(book,index);                      
     })
 }
 
 const addNewBook = (newBook,callback)=>{
     books.push(newBook);
     callback();
 }
 
 
 addNewBook({name:"Berlin Hatıralarım",author:"Hüsrev Gerede"},listBooks);


/*
Console çıktısı aşağıdaki gibidir:

{ name: 'Pinball 1973', author: 'Haruki Murakami' } 0
{ name: 'Özgürlük', author: 'Zygmunt Bauman' } 1
{ name: "Türkiye'de Çağdaşlama", author: 'Niyazi Berkes' } 2
{ name: 'Berlin Hatıralarım', author: 'Hüsrev Gerede' } 3

*/

```

<p>Callback fonsiyonlarda bir işlem tamamlandıktan sonra diğer işlemin geçmesini sağlamak için iç içe callback fonsiyonu kullanılır.Örneği aşağıdaki örnekte A,B,C harflerini sıra ile yazmak istiyoruz lakin setTimeout fonksiyonu kullanıldığında dolayı her defasında  farklı sıra gelmektedir.</p>

<p>Her ne kadar sırayla çağırılmış olsalar da printAll fonksiyonu her çağırıldığında A, B, C harfeleri farklı sırayla loglanır.<b>printString</b> fonksiyonu asynchronous çalışır. A, B, C için her fonksiyon sırayla çalıştırılır ancak setTimeOut fonksiyonundan dolayı farklı zamanlarda gercekleşirler. Bu da A, B, C harflerinin farklı sırayla loglanmasına sebep olur.</p>

```javascript

function printString(string) {
  setTimeout(() => {
    console.log(string);
  }, Math.floor(Math.random() * 100) + 1);
}

function printAll() {
  printString("A");
  printString("B");
  printString("C");
}
printAll();

```

<p>Callback fonksiyonları bağımsız bir değişken olarak başka bir fonksiyona geçirilen ve ilk fonksiyonun işlemi tamamlandıktan sonra diger fonksiyonun işlevini başlatan fonksiyonlardır. Callbackler genellikle asynchronous işlemler tamamlandıktan sonra kod yürütülmesine devam etmek için kullanılır.</p>

<p>
Gördüğünüz gibi bu sefer A,B, C harflerini sırayla yazdırmayı başardık lakin kodumuz oldukça karışık gözüküyor. Zaten callbakleri nerede ve ne zaman kullanacağımıza bu nedenle özen göstermeliyiz. Çünkü fonksiyon içinde fonksiyonları kullanmaya başladıkça kodu okumak gittikçe zorlaşacak ve zamanla <b>Callback Hell</b> adı verilen problem ortaya çıkacak
</p>

```javascript
function addString(previous, current, callback){
  setTimeout(() => {
      callback((previous + ' ' + current))
    },Math.floor(Math.random() * 100) + 1
  )
}

function addAll(){
  addString('', 'A', result => {
    addString(result, 'B', result => {
      addString(result, 'C', result => {
       console.log(result)
      })
    })
  })
}
addAll()

//Output:
A B C

```

## Promise

<p>Promise asynchronous işlem yapmımızı sağlan javascript nesnesidir.Promiseler, <b>Callback Hell</b> durumundan kaçınmak için ve beklenmeyen durumla karşılaşıldığında hata kontrolünün daha rahat yapılabilmesi için geliştirilmiş ES6 olarak bilinen ECMAScript 2015 ile bize sunulan asynchronous bir yapıdır.</p>
<p>Promise yaratılırken parametre olarak gönderilen function'na executer function denir.Bu function  resolve ve reject olmak üzere iki parametre 
alır.Resolve yapılan işlemin başarılı olduğunu belirtir.Reject ise yapılan işlemin başarısız olduğunu gösterir.</p>
 
```javascript
 const promise1 = new Promise(function (resolve,reject){
     resolve();
   //reject();     
 });

 console.log(promise1);
```
<p>Promise nesnemizi iki tane önemli özelli var.Bunlar <b>PromiseState</b> ve <b>PromiseResult</b>'dır.PromiseState promisin durumunu belirtir, örneğin bir api'dan data çekilirken data çekiline kadar durum pending olur.Eğer data başarılı bir şekilde çekildiyse o zaman durum <b>fulfilled</b> olur.Data api'den çekilirken hata oluşursa bu sefer durum <b>rejected</b> olur.</p>

<b>pending (undefined) - fullfilled - rejected => PROMISE STATE</b>

![image](https://user-images.githubusercontent.com/8522891/193153578-2918269f-f3b0-4d0c-8358-2ff5d528e1a5.png)

<p>Promise ait <b>PromiseResult</b> özelliği, api veya başka bir sistemden dönülen işlem başarılı ise datayı gösterir.Eğer bir hatadan dolayı reject olursa bu sefer <b>PromiseResult</b> özelliğine hata olduğunda dair bilgi set'lenebilir.Pending drumunda <b>PromiseResult</b> özelliğine undefined
setlenir.</p>

```javascript
 const promise1 = new Promise(function (resolve,reject){
    resolve('DATA');
    //reject('ERROR');  
 });
 
 console.log(promise1);
```
![image](https://user-images.githubusercontent.com/8522891/193155616-ed963c5a-f48d-4094-b174-189dd7a2bc7a.png)

<p>Promis'in durumunu pending'den başka bir duruma değiştiren ilk işlem geçerlidir.İlk işlemden sonra yazılan resolve ve rejectler atık durumu değiştirmez.Yani bir promise'in durumu yalnızca birkez değiştirilebilir.</p>

```javascript
 const promise1 = new Promise(function (resolve,reject){
    resolve('DATA');
    resolve('DATA2');//ilk yazılan resolve dan sonra yazılan bu resolve artık durum değiştiremez.
    reject('ERROR'); //ilk yazılan resolve dan sonra yazılan bu reject artık durum değiştiremez.
    reject('ERROR2');//ilk yazılan resolve dan sonra yazılan bu reject artık durum değiştiremez. 
 });
 
 console.log(promise1);
```
![image](https://user-images.githubusercontent.com/8522891/193158486-57415dcd-b57d-4afe-b748-120a57803b46.png)

<p>Promise'de başarılı durumularda resolve içerisindeki data'ya yani PromiseResult sonucuna direk ulaşamayız bunu için then yapısını kullanırız.</p>

```javascript

 const promise1 = new Promise(function (resolve,reject){
    resolve('DATA');
 });
 
promise1.then(value => console.log(value)); //DATA

```
<p>Promise'de başarısız durumularda reject içerisindeki data'ya yani PromiseResult sonucuna direk ulaşamayız bunu için catch yapısını kullanırız.</p>

```javascript

const promise1 = new Promise(function (resolve,reject){
    reject('ERROR');
});

promise1.catch(reason => console.log(reason)); //ERROR

```
<p>Promise'in arrow function' olarak kullanım şekli aşağıdaki gibidir.</p>

```javascript

const promise1 = new Promise( (resolve,reject)=>{
    resolve();
});

promise1.then(()=>{
    console.log('VERİLER ALINDI')
})
```
<p><b>finally</b> metodu hem reject de hem de resolve çalışan bir metotdur.Ayrıca <b>then</b>,<b>catch</b> ve <b>finally</b> metotları arka arkaya aşağıdaki gibi yazılabilir.</p>

```javascript

const promise1 = new Promise( (resolve,reject)=>{
    //reject();
    resolve();
});

promise1
 .then(()=>{
     console.log('VERİLER ALINDI')
})
 .catch(() => {
     console.log('VERİLER ALINMADI')
})
.finally(()=>{
    console.log('HER DURUMDA ÇALIŞIR')    
 })

```
<p>İstersek reject durumunu then ile de yakalayabiliriz,ikici parametre olarak reject için callback fonksiyonu tanımlayabiliriz,kullanımı çok tercih edilmez.</p>

```javascript

const promise1 = new Promise( (resolve,reject)=>{
    reject();
   // resolve();
});

promise1
 .then(()=>{
     console.log('VERİLER ALINDI')
},() => {
     console.log('VERİLER ALINMADI') //VERİLER ALINMADI
 })

```
<b>Example:</b>

```javascript

const books =[
    {name:"Pinball 1973",author:"Haruki Murakami"},
    {name:"Özgürlük",author:"Zygmunt Bauman"},
    {name:"Türkiye'de Çağdaşlama",author:"Niyazi Berkes"}
];

const listBooks = function () {
    books.map((book,index)=>{
        console.log(book,index);
    })
}

const addNewBook = (newBook)=>{
    const promise1 = new Promise((resolve,reject)=>{
        books.push(newBook);
        resolve(books);
        //reject();
    });

    return promise1;
}


addNewBook({name:"Berlin Hatıralarım",author:"Hüsrev Gerede"})
    .then(()=>{
        console.log('Yeni List');
        listBooks();
    }).catch(()=>{
        console.log('Hata alindi');
    });

```

<b>Example:</b>

```javascript

const addTwoNumbers = (num1,num2)=> {
    const promise2 = new Promise((resolve, reject) => {
        const sum = num1 + num2;
        (typeof num1 !== 'number' || typeof num2 !== 'number')
            ? reject('2 SAYI GIRMENIZ GEREKIR')
            : resolve(sum)
    })

    return promise2;
}


addTwoNumbers(4,'8')
    .then( (value) => {
        console.log('TOPLAM: ',value)
    })
    .catch((reason) => {
        console.log('HATA: ',reason)
})

result: HATA:  2 SAYI GIRMENIZ GEREKIR

```

<p>
Gördüğünüz gibi callback kullanmak yerine tüm fonksiyonu bir promise içerisine koyduk. Bu promise sonucunda fonksiyonumuz ya resolve olacak ya da reject. Ayrıca promiselerde eğer işlem başarılı olursa then( ) , başarısız olursa ve hata durumu olursa catch( ) fonksiyonlarının içine girer. Bu yapıya ise <b>Promise Chain</b> denir.
</p>

<p>Aşağıdaki örnekte A,B,C harflerini sırası ile yazdırmak için promise kullanılmıştır eğer promise kullanılmasaydı setTimeout fonsiyonundan dolayı sıra ile yazılmazdı.Gördüğünüz gibi A,B, C harflerini sırayla yazdırmayı başardık. Kod yapısına baktığımızda ise ilk fonksiyonun diğer fonksiyonun sonucunu return ettiğini ve sonucun bir sonraki fonsiyona gönderildiğini görürüz.</p>

```javascript

function addString(previous, current) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(previous + " " + current);
    }, Math.floor(Math.random() * 100) + 1);
  });
}

function addAll() {
  addString("", "A")
    .then((result) => {
      return addString(result, "B");
    })
    .then((result) => {
      return addString(result, "C");
    })
    .then((result) => {
      console.log(result);
    })
    .catch((error) => console.log(error));
}
addAll();

//Output: A B C

```

Diğer kısma geçmeden önce promise yapısı ile ilgili <b>promise.all( )</b> ve <b>promise.race( )</b>, <b>promise.allSettled( )</b> ve <b>promise.any( )</b> özelliklerinden de bahsetmek istiyorum.

<b>Promise.all( )</b>, birden fazla promise tek bir <b>then( )</b> ve <b>catch( )</b> ile yazılabiliyor. Promise’lerden biri <b>reject( )</b> olursa direk <b>catch( )</b>’e girer. Tüm Promise başarıyla tamamlanmasını bekler.

<b>Promise.race( )</b>, ise promiselerden en önce hangi promise tamamlanırsa onun sonucunu alır.

<b>Promise.allSettled( )</b>, tüm Promise başarılı, başarısız işletimleri bitince sonuçlarını status leri ile birlikte geriye döner.

<b>Promise.any( )</b>, bu yöntem, yerine getiren ilk promisi döndürmek için kullanışlıdır. Bir promise yerine getirildikten sonra kısa devre yapar, bu nedenle bir resolve olmuş bir promise bulduktan sonra diğer promiselerin tamamlanmasını beklemez.


## Async

<p>
Async/Await yapısı asynchronous işlemleri daha anlaşılması kolay bir hale getiren ECMAScript 2017 ile kullanıma sunulan promise tabanlı bir Javascript özelliğidir.

Fonksiyon önüne async yazdığımız zaman o fonksiyon artık asekron olur ve geriye promise döner.Aşağıdaki örnekte aynı promise gibi then ile asekron metodun sonucu fonksiyon ile alınabilir ve başka metoda gönderilerek işlemler yapılabilir, aynı şekilde error varsa da error fonksiyon 
ile mesaj alınıp başka metoda gönderilerek işlem yapılabilir.
</p>

```javascript

function myDisplayer(some) {
  console.log(some) //Hello
}

async function myFunction() {return "Hello";}

myFunction().then(
  function(value) {myDisplayer(value);}, //Burada sadece başarılı sonuc dönen metot çalışır hata almadığında dolayı hata alan metot çalışmaz.
  function(error) {myDisplayer(error);}
);

```
**result:Hello**

<p>İstersek sadece error sonucu yakalayan metodu kullanmayıp sadece normal başarılı sonucu veren metodu kullanabiliriz</p>

```javascript

function myDisplayer(some) {
  console.log(some)
}

async function myFunction() {return "Hello";}

myFunction().then(
  function(value) {myDisplayer(value);}
);

```
<p>Eğer <b>async</b> fonksiyonyon içerisinde bir işlemin sonuçlanmasını bekletmek istiyorsa <b>await</b> keywor'ü kullanılır bu keyword ile yapılan işlem bitmeden diğer işleme sistem geçmez. <b>await</b> keyword'ü sadece başında async yazan fonksiyonlar içerisinde kullanılır.</p>

<b>Example:</b>

```javascript

   async componentDidMount() {
        const  baseURL  ="http://localhost:3002/movies";
        const response = await fetch(baseURL); //Tüm filmler çekilene kadar bekler sonra bir sonraki code çalışmaya devam eder
        console.log(response);
        const data = await response.json(); //Tüm response json tipine parse edilene kadar bekler sonra bir sonraki code bloğu çalışmaya devam eder.
        console.log(data);
        this.setState({movies:data})
    }

```

<p>Aşağıdaki örnekte gördüğünüz gibi A,B ve C harflerini sırayla yazdırdık.Ayrıca <b>addAll()</b> fonksiyonu içinde geçen <b>async</b> sözcüğü JavaScript’in <b>async/await</b> sözdizimini kullandığımızı bilmesini sağlar ve Await kullanmak istiyorsanız bu sözcüğü kullanmanız şarttır. Aksi taktirde hata alırsınız.</p>

<p>Async-Await özelliği istek atarken ve o istekten dönen cevaplara göre işlem yapıyorsak sık kullanılan bir yapıdır.</p>

```javascript

function addString(previous, current) {
  return new Promise((resolve, reject) => {
    setTimeout(() => {
      resolve(previous + " " + current);
    }, Math.floor(Math.random() * 100) + 1);
  });
}
async function addAll() {
  let toPrint = await addString("", "A");
  toPrint = await addString(toPrint, "B");
  toPrint = await addString(toPrint, "C");
  console.log(toPrint);
}
addAll();

//Output: A B C

```

## Fetch
<p> <b>fetch()</b> asekran olarak network sorguları yapmamızı sağlan bir fonksiyondur ve bize bir promise döner.</p>

## Array splice() Method

<p> <b>Array splice()</b> metodu array'e eleman ekleme veya silme için kullanılan bir metotdur.Üçtane parametresi vardır.İlk parametre index dir,ekleme yapılacak veya silinecek index'i belirtir.Eğer silme yapılacaksa remove_count parametresine verilen index'den başlanarak silinecek eleman sayısı belirtilir.Eğer sıfır verilirse hiç bir silme olmaz,item_list parametresinede eklenecek yeni elemanlar virgülle belirtilir ve belirtilen index başlanarak eleman eklenir.<b>splice()</b> metodu ile yapılan işlemlerde yeni bir array dönmez var olan array modifiye edilir.</p>

<b>Array.splice( index, remove_count, item_list )</b>

<b>Example<b/>
```javascript
let webDvlop = ["HTML", "CSS", "JS", "Bootstrap"];
 
console.log(webDvlop);
 
// Add 'React_Native' and 'Php' after removing 'JS'.
let removed = webDvlop.splice(2, 1, 'PHP', 'React_Native')
 
console.log(webDvlop);
console.log(removed);
 
// No Removing only Insertion from 2nd
// index from the ending
webDvlop.splice(-2, 0, 'React')
console.log(webDvlop)

/*
Output:
HTML,CSS,JS,Bootstrap
HTML,CSS,PHP,React_Native,Bootstrap
JS
HTML,CSS,PHP,React,React_Native,Bootstrap
*/
```
<b>Example<b/>
```javascript
let languages = ['C++', 'Java', 'Html', 'Python', 'C'];
 
console.log(languages);
 
// Add 'Julia' and 'Php' after removing 'Html'.
let removed = languages.splice(2, 1, 'Julia', 'Php')
 
console.log(languages);
console.log(removed);
 
// No Removing only Insertion from 2nd index from the ending
languages.splice(-2, 0, 'Pascal')
console.log(languages)

/*
Output:
C++,Java,Html,Python,C
C++,Java,Julia,Php,Python,C
Html
C++,Java,Julia,Php,Pascal,Python,C 
*/
```
## import and export

<p>Javascript de bir değişken veya function başka js dosyalarında çağrılabilmesini istiyorsak export keywork'ünü kullanmalıyız.Export edilen değişken veya function'lar, import etmek istediğimiz js dosyası içerisinde import ifadesi içerisinde değişken ve functionları kıvırcık({}) parantez içerisine yazmamız gerekir.Eğer export dosyası içerisinde default anahtar keywork'ünü bir function veya değişken başında kullanırsak  import ettiğimiz yerde kıvırcık parantez dışında belirtmeliyiz.Bir js dosyası içerisinde default anahtar keywork'ünü sadece bir kere kullanabiliriz.</p>

<b>dosya1.js</b>

```javascript
export const name = "Ali";
export const age = 30;


export default function getKPS(){ //default kullanım şekli bir function'da bu şekilde kullanılabilir.
    return "text";
}

//export default function (){  //default kullanım şekli bir function'da bu şekilde de kullanılabilir.
  //  return "text";
//}


//export default ()=>{ //default kullanım şekli bir function'da bu şekilde de kullanılabilir.
  //  return "text";
//}

```

<b>dosya2.js</b>

```javascript
import getKPS, {name,age} from "./dosya1.js";

console.log(name); //Ali
console.log(age);  //30

const result = getKPS(); //getKPS yerine başka isimde yazsak çalışacaktır çünkü dosya1.js dosyasında default yapılmıştır.
console.log(result); //text

```
<p>Bu şekilde export ve import ile modüler bir yapı sağlayarak gereksiz kod yazımının önüne geçmiş oluruz.</p>

##  Reference ve Primitive Tipler

<p>Javascript de iki tip vardır.Biri reference tip diğeri primitive tip'dir.Javascript de Primitive Types, temel veri türleridir ve değer ataması yapılırken değerin kendisi atanır. Javascript Reference Types, nesne, dizi gibi veri türleridir ve değer ataması yapılırken referans atanır. Yani, değişkenin içindeki değer değişebilir ve bu değişiklik diğer değişkenlere de yansıyabilir.</p>
<p>Aşağıdaki örnek, Javascript'de Reference ve Primitive Types (Referans ve Basit Türler) arasındaki farkı gösterir.</p>

```javascript
// Primitive Type: Number
let primitiveNum = 10;
let primitiveNum2 = primitiveNum;

primitiveNum2 = 20;
console.log(primitiveNum); // 10
console.log(primitiveNum2); // 20

// Reference Type: Object
let object = {value: 10};
let object2 = object;

object2.value = 20;
console.log(object.value); // 20
console.log(object2.value); // 20
```
<p>Bu örnekte, primitiveNum değişkeni basit bir tür olan Number türünde tanımlanır ve primitiveNum2 değişkenine atanır. object ise, object2'ye atanır ve value property'si atanır. Primitive türler, atama işlemi sonucu yeni bir değer oluştururlar. Ancak, reference türler ise, atama işlemi sonucu aynı nesnenin referansını içerir ve her iki değişken de aynı nesnenin değerine erişebilir.</p>

<p>Burada Reference Type sorununu spread operatörü kullanılarak çözebiliriz:</p>

```javascript
// Reference Type: Object
let object = {value: 10};
let object2 = {...object};

object2.value = 20;
console.log(object.value); // 10
console.log(object2.value); // 20
```

<p>Burada, object2 için spread operatörü kullanılarak object nesnesinin kopyası oluşturuldu. Böylece, her iki değişken de farklı nesnelere referans eder ve değer değiştirilirken birbirlerine etkilemezler.</p>