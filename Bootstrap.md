
[Table](#Table)

[Container](#Container)

[Form Checkbox Radio Select Textarea](#Form-Checkbox-Radio-Select-Textarea)

[List Combobox](#List-Combobox)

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
## Form Checkbox Radio Select Textarea

```html

<!DOCTYPE html>
<html lang="en">
  <head>
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/css/bootstrap.min.css"
      integrity="sha384-TX8t27EcRE3e/ihU7zmQxVncDAy5uIKz4rEkgIXeMed4M0jlfIDPvg6uqKI2xXr2"
      crossorigin="anonymous"
    />
  </head>
  <body>

   <div class="container">
      <div class="col-md-6">
          <form>
            <div class="form-group">
                <label for="firstName">First Name:</label>
                <input type="text" class="form-control" id="firstName" placeholder="First Name"/>
            <div>

            <div class="form-group">
                <label for="lastName">Last Name:</label>
                <input type="text" class="form-control" id="lastName" placeholder="Last Name"/>
            <div> 

            <div class="form-group">
                <label for="email">Email:</label>
                <input type="email" class="form-control" id="email" placeholder="E-mail"/>
            <div> 

            <div class="form-group">
                <label for="password">Password:</label>
                <input type="password" class="form-control" id="password" placeholder="Password"/>
            <div>

            <div class="form-group">
                <label for="city">City:</label>
                <select class="form-control" id="city">
                    <option>Ankara</option>
                    <option>İstanbul</option>
                    <option>İzmir</option>
                </select>
            <div>

            <div class="form-group">
                <label for="bio">About:</label>
                <textarea rows="3" class="form-control" id="bio"></textarea>
            <div>

            <div class="form-check disabled">
                <label class="form-check-label" for="term">
                  <input type="checkbox" checked="true" disabled class="form-check-input">
                    I accept the terms:
                  </input>
                </label>
            </div>

            <div class="form-check">
                <label class="form-check-label" for="term">
                  <input type="checkbox" class="form-check-input">
                    I accept the terms:
                  </input>
                </label>
            </div> 

            <div class="form-check">
                <label class="form-check-label" for="term">
                  <input type="checkbox" class="form-check-input">
                    I accept the terms:
                  </input>
                </label>
            </div>

             <div class="form-check">
                <label class="form-check-label" name="radio" for="radio">
                  <input type="radio" class="form-check-input" name="radio"     id="radio" >
                     Option
                  </input>
                </label>
             </div>

             <div class="form-check">
                <label class="form-check-label" for="radio">
                  <input type="radio" class="form-check-input" name="radio" id="radio">
                    Option
                  </input>
                </label>
             </div>

             <div class="form-check">
                <label class="form-check-label" for="radio">
                  <input type="radio" class="form-check-input" name="radio" id="radio">
                     Option
                  </input>
                </label>
             </div>

            <button type="submit" class="btn btn-success" >Send</button> 
          </form> 
      </div>
   </div>

  </body>

   <script
      src="https://code.jquery.com/jquery-3.5.1.slim.min.js"
      integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj"
      crossorigin="anonymous"
    ></script>
    <script
      src="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-ho+j7jyWK8fNQe+A12Hb8AhRq26LrZ/JpcUGGOn+Y7RsweNrtN/tE3MoK7ZeZDyx"
      crossorigin="anonymous"
    ></script>

</html>

```
![image](https://user-images.githubusercontent.com/8522891/159042375-1aaa097b-895c-4bc1-88fb-3702eea1ba81.png)

https://embed.plnkr.co/plunk/upvhAabjHd4f4Mk6
***

## List Combobox

```html
<!DOCTYPE html>
<html lang="en">
  <head>
    <link
      rel="stylesheet"
      href="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/css/bootstrap.min.css"
      integrity="sha384-TX8t27EcRE3e/ihU7zmQxVncDAy5uIKz4rEkgIXeMed4M0jlfIDPvg6uqKI2xXr2"
      crossorigin="anonymous"
    />
  </head>
  <body>

    <div class="container">
        <div class="col-md-3">
           <ul class="list-group">
              <li class="list-group-item">İzmit</li>
              <li class="list-group-item">Tekirdağ</li>
              <li class="list-group-item">İstanbul</li>
           </ul>
        </div>
        <br><br>
        <div class="col-md-3">
            <div class="list-group">
               <a href="#" class="list-group-item list-group-item-action disabled">İzmit<a>
               <a href="#" class="list-group-item list-group-item-action active">Tekirdağ</a>
               <a href="#" class="list-group-item list-group-item-action">İstanbul</a>
            </div>   
        </div>

        <br><br>
        <div class="col-md-3">
            <div class="list-group">
               <a href="#" class="list-group-item list-group-item-action disabled">İzmit<a>
               <a href="#" class="list-group-item list-group-item-action list-group-item-primary">Tekirdağ</a>
               <a href="#" class="list-group-item list-group-item-action list-group-item-warning">Tekirdağ</a>
               <a href="#" class="list-group-item list-group-item-action">İstanbul</a>
            </div>   
        </div>

    </div>

  </body>

   <script
      src="https://code.jquery.com/jquery-3.5.1.slim.min.js"
      integrity="sha384-DfXdz2htPH0lsSSs5nCTpuj/zy4C+OGpamoFVy38MVBnE+IbbVYUew+OrCXaRkfj"
      crossorigin="anonymous"
    ></script>
    <script
      src="https://cdn.jsdelivr.net/npm/bootstrap@4.5.3/dist/js/bootstrap.bundle.min.js"
      integrity="sha384-ho+j7jyWK8fNQe+A12Hb8AhRq26LrZ/JpcUGGOn+Y7RsweNrtN/tE3MoK7ZeZDyx"
      crossorigin="anonymous"
    ></script>

</html>
```
![image](https://user-images.githubusercontent.com/8522891/159044914-0fd22231-9b2f-476f-be6a-ce117c4b1fc6.png)

https://embed.plnkr.co/plunk/cIpZRLngBKa4zDLs

***
