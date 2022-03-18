
[Table](#Table)

[Container](#Container)

## Table

<p>Bootstrap da basit bir şekilde bootstrap'in sağladığı class ile table'lara css giydirilebilir.</p>

```html

<!doctype html>
<html>
  <head>
      <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/css/bootstrap.min.css" integrity="sha384-TX8t27EcRE3e/ihU7zmQxVncDAy5uIKz4rEkgIXeMed4M0jlfIDPvg6uqKI2xXr2" crossorigin="anonymous">
  </head>


  <body>
    <div class="container">
      <table class="table table-striped table-bordered table-hover">
          <thead class="table-dark">
              <tr >
                <td>Id</td>
                <td>Product Name</td>
                <td>Category</td>
                <td>Price</td>
                <td>Stock quantity</td>
              </tr>
          <thead>
          <tbody>
              <tr class="table-success">
                <td>1</td>
                <td>Laptop</td>
                <td>Mac Computer</td>
                <td>3000</td>
                <td>3</td> 
              </tr>

              <tr class="table-danger">
                <td>2</td>
                <td>Laptop</td>
                <td>Asus Computer</td>
                <td>5000</td>
                <td>4</td> 
              </tr>

              <tr  class="table-warning">
                <td>3</td>
                <td>Laptop</td>
                <td>Lenova Computer</td>
                <td>3500</td>
                <td>4</td> 
              </tr>
          </tbody>
      </table>

       <table class="table table-dark table-striped table-hover table-borderless">
          <thead>
              <tr>
                <td>Id</td>
                <td>Product Name</td>
                <td>Category</td>
                <td>Price</td>
                <td>Stock quantity</td>
              </tr>
          <thead>
          <tbody>
              <tr>
                <td>1</td>
                <td>Laptop</td>
                <td>Mac Computer</td>
                <td>3000</td>
                <td>3</td> 
              </tr>

              <tr>
                <td>2</td>
                <td>Laptop</td>
                <td>Asus Computer</td>
                <td>5000</td>
                <td>4</td> 
              </tr>

              <tr>
                <td>3</td>
                <td>Laptop</td>
                <td>Lenova Computer</td>
                <td>3500</td>
                <td>4</td> 
              </tr>
          </tbody>
      </table>
     </div>
  </body>
</html>
```
| CSS class                                           | Explain       
| -------------                                       |:-------------:                                                      |
| table                                               | Tabloya direk hazır  css'ler giydirir.                              |
| table-striped                                       | Tabloya şerit şeklinde css'ler giydirir.                            | 
| table-bordered                                      | Tabloya kenarlık veriri.                                            |
| table-borderless                                    | Tablodaki kenarlıkları kaldırır.                                    |
| table-hover                                         | Satır üzerinde hareket sağlar.                                      |    
| container                                           | Çift sayıya denk gelen satırları boyar.                             | 
| table-dark,table-success,table-danger,table-warning | Table,thead,tr,td vb birçok yere renk vermeyi sağlar.               |                                                                    
| container                                           | Ekranı row ve col parametreleri ile bölere reponsive özellik veriri.|


![image](https://user-images.githubusercontent.com/8522891/158960163-8a6f9271-de02-4f43-b185-062ccb0367e6.png)


[[https://embed.plnkr.co/plunk/J3MMP0VQT8z62rGY]]

***

## Container

<p>Container ekranı row ve col parametreleri ile böler ve reponsive özellik veriri.</p>

```html

<!doctype html>

<html>
  <head>
    <link rel="stylesheet" href="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/css/bootstrap.min.css" integrity="sha384-TX8t27EcRE3e/ihU7zmQxVncDAy5uIKz4rEkgIXeMed4M0jlfIDPvg6uqKI2xXr2" crossorigin="anonymous">
  </head>

  <body>
     <div class="jumbotron text-center">
          <h2>Kolon 1</h2>         
          <p>Başarının yolu, konuşmayı bırakmak ve yapmaya başlamaktır</p> 
     </div>
     <div class="container">
        <div class="row">
          <div class="col-md-4">
              <h2>Kolon 1</h2>
              <p>Başarının yolu, konuşmayı bırakmak ve yapmaya başlamaktır</p>
              <p>Başarının yolu, konuşmayı bırakmak ve yapmaya başlamaktır</p> 
          </div>
           <div class="col-md-4">
              <h2>Kolon 1</h2>
              <p>Başarının yolu, konuşmayı bırakmak ve yapmaya başlamaktır</p>
              <p>Başarının yolu, konuşmayı bırakmak ve yapmaya başlamaktır</p> 
          </div>
          <div class="col-md-4">
              <h2>Kolon 1</h2>
              <p>Başarının yolu, konuşmayı bırakmak ve yapmaya başlamaktır</p>
              <p>Başarının yolu, konuşmayı bırakmak ve yapmaya başlamaktır</p> 
          </div>

        </div>
     </div>
  </body>
</html>
```
![image](https://user-images.githubusercontent.com/8522891/158960700-8519f652-f3c6-4b00-8010-cce98be6d48e.png)

[[https://embed.plnkr.co/plunk/MNnrkgBh2UEwkOXT]]

***
