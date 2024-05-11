
### Module exports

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



