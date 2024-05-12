
**Css nedir?**
<p>Html elemanlarının stillendirmesinde kullanılan yazılım diline css denir.</p>

## Margin

Margin verilen element üstteki, alttaki, soldaki ve sağdaki element ile arasında boşluk koymaya yarar.

```html

<!doctype html>

<html>
  <head>
    <style>
       body {
          background-color: white;
       }

       div {
         border: 1px solid black;
         margin-top:100px;
         margin-left:30px;
         margin-right:30px;
         background-color: red;
       }
    </style>

  </head>
  <body>
     <div>
        It always seems impossible until it's done
     </div>
  </body>
</html>


```

<img width="517" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/aef19f9c-7b88-463d-a5c5-643ce6fdc6e8">

***
## Padding

Padding verilen element içerdiği elemente, yazıya vb. objelere kedisi ile arasında içerden boşluk verir.

```html

<!doctype html>

<html>
  <head>
    <style>
       body {
          background-color: white;
       }

       div {
         border: 1px solid black;
         padding-top:100px;
         padding-left:30px;
         padding-bottom:30px;
         background-color: red;
       }
    </style>

  </head>
  <body>
     <div>
        It always seems impossible until it's done
     </div>
  </body>
</html>

```
<img width="489" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/4d79f015-3e16-46d3-a080-497ece9e41ed">

***
## Table Css

```html
<!DOCTYPE html>
<html>
  <head>
    <style>
      table {
        border-collapse: collapse;
        width: 100%;
      }
      table,
      th,
      td {
        border: 1px solid black;
      }
      th {
        height: 30px;
        text-align: left;
      }
      td {
        height: 40px;
        vertical-align: center;
        text-align: left;
        padding-left: 10px;
      }
      tr:hover {
        background-color: black;
      }
      tr:nth-child(even) {
        background-color: yellow;
      }
      tr:nth-child(odd) {
        background-color: red;
      }
    </style>
  </head>
  <body>
    <table>
      <th>Name</th>
      <th>Surname</th>
      <th>Age</th>
      <tr>
        <td>Ali</td>
        <td>Deniz</td>
        <td>24</td>
      </tr>
      <tr>
        <td>Hasan</td>
        <td>Hüsseyin</td>
        <td>50</td>
      </tr>
      <tr>
        <td>Kerem</td>
        <td>Kaya</td>
        <td>40</td>
      </tr>
      <tr>
        <td>Asli</td>
        <td>Çakır</td>
        <td>32</td>
      </tr>
    </table>
  </body>
</html>
```
<img width="617" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/bc6bc000-3e31-4842-9d33-67c71b70311f">

[[https://embed.plnkr.co/plunk/rg0jEQKB7NSXXYif]]


| CSS                      | Explain       
| -------------            |:-------------:|
| vertical-align:center    | Hücre içerisindeki yazıları dikeyde hizalar.                                                                |
| text-align:left          | Hücre içerisindeki yazıları yatayda hizalar.                                                                | 
| border-collapse:collapse | Profil şekilli borderları çizgi haline getirir.                                                             |
| tr:hover                 | Satır üzerinde hareket sağlar.                                                                              |    
| tr:nth-child(even)       | Çift sayıya denk gelen satırları boyar.                                                                     | 
| tr:nth-child(odd)        | Tek  sayıya denk gelen satırları boyar.                                                                     |
| border: 1px solid black  | Profil şeklinde siyah kenarlı border oluşturur. Sadece piksel vermek border oluşması için yeterli değildir. |

***
## input focus

```html

<!DOCTYPE html>

<html>
  <head>
    <style>
       input[type=text],input[type=password] {
          padding:10px;
          border:1px solid green;
          color:white;
          background-color:#3CBC8D;
       }
        
       input[type=text]:focus,input[type=password]:focus {
          background-color:lightblue;
       }

       .myClass{
          color:red;
          background-color:blue;
          width:100%;
       }


    </style>
  </head>

  <body>
    <table>
      <caption class="myClass">
          Form
      </caption>
      <tr>
        <td>Ad:</td>
        <td><input type="text"/></td>
      </tr>

      <tr>
        <td>Email:</td>
        <td><input type="text"/></td>
      </tr>

      <tr>
        <td>Şifre:</td>
        <td><input type="password"/></td>
      </tr>

      <tr>
        <td colspan="2"><input type="submit"/></td>
      </tr>

    </table>
  </body>
</html>
```

<img width="193" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/5e8982d2-a7d6-4cef-ba89-2906c576649e">

[[https://embed.plnkr.co/plunk/1S0Szwkgesxp6bvk]]

## text-transform

<p>Html elemanlarının(buton gibi) üzerine yazılan yazının harflerinin hepsini büyük yapmaya veya küçük yapmaya yarar.<p/>

```html
<style>
  button {
    color: #065fd4;
    background-color: rgb(0, 0, 0);
    border: 1px #065fd4 solid;
    width: 72px;
    height: 37px;
    text-transform: uppercase;  /* html elemanı olan buton'nun üzerindeki yazının harflerini büyük yapar veya "lowercase" ile de küçük yapar.Başka özelliklerde var internet'den bakabilirsiniz.*/
    border-radius: 2px;
    cursor: pointer;
  }
</style>

<button>Katıl</button>
```
<img width="62" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/04850d60-acda-45dc-994d-4f54526f0b58">

## cursor

<p>Html elemanlarının üzerine gelince el işareti çıkmasını sağlar.<p/>

```html
<style>
  button {
    color: #065fd4;
    background-color: rgb(0, 0, 0);
    border: 1px #065fd4 solid;
    width: 72px;
    height: 37px;
    text-transform: uppercase; 
    border-radius: 2px;
    cursor: pointer; /*Html elemanlarının üzerine gelince el işareti çıkmasını sağlar.*/
  }
</style>

<button>Katıl</button>
```
<img width="62" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/04850d60-acda-45dc-994d-4f54526f0b58">


