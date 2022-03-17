
[Margin](#margin)

[Padding](#padding)

[Table Css (hover,nth-child,vertical-align,text-align,border-collapse,border) ](#Table-Css)

[input focus](#input-focus)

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

![](https://github.com/erkan4534/tutorials/blob/main/margin.JPG)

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

![](https://github.com/erkan4534/tutorials/blob/main/margin.JPG)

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
![](https://github.com/erkan4534/tutorials/blob/main/table_css.JPG)

Live Demo: [demo](https://example.com){target="_blank"}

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

https://run.plnkr.co/preview/cl0u5ek7j0009386r480pdrkq/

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
![](https://github.com/erkan4534/tutorials/blob/main/input-focus.jpg)

[[https://embed.plnkr.co/plunk/1S0Szwkgesxp6bvk]]

***
<dl>
  <dt>Definition list</dt>
  <dd>Is something people use sometimes.</dd>

  <dt>Markdown in HTML</dt>
  <dd>Does *not* work **very** well. Use HTML <em><iframe src="https://www.w3schools.com" title="W3Schools Free Online Web Tutorials">
</iframe></em>.</dd>
</dl>