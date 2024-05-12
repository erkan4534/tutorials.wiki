[Format](#Format)

[Layout](#Layout)

[Form Tag](#Form-Tag)

## Format
```html
<!DOCTYPE html>

<html>
  <head>
    <link rel="stylesheet" href="lib/style.css" />                            
    <script src="lib/script.js"></script>
  </head>

  <body>
    Happy <b> Boy </b><br />
    Happy <strong> Boy </strong><br />
    Happy <em> Boy </em><br />
    Happy <i> Boy </i><br />
    Happy <small> Boy </small><br />
    Happy <sub> Boy </sub><br />
    Happy <sup> Boy </sup><br />
    Happy <ins> Boy </ins><br />
    Happy <del> Boy </del><br />
    Happy <mark> Boy </mark>
  </body>
</html>
```
<img width="268" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/217c1290-bc83-4ae7-a123-0e6dc223ba75">

***
## Layout

```html
<header>
  Bu bir başlık, sayfanın başlığı  
<header>

<nav>
  <ul>
    <li>Ankara</li>
    <li>İstanbul</li>
    <li>Adana</li>
  <ul>
</nav>

<article>
   Burası ana kısım
</article>

<footer>
   Copright &copy;
</footer>

```
<img width="170" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/4873ab3d-2f48-4826-acd7-b2f35e35e513">

***

## Form Tag

```html

<form action="formmm.html">
     
     <table>

         <tr>
            <td><label>First Name :<Label></td>
            <td><input name="firstName" type="text" required/><td>
         </tr> 

         <tr>
            <td><label>Password :<Label></td>
            <td><input name="password" type="password" required/></td> 
         </tr>

         <tr>
           <td><label>Gender :<Label></td>
           <td>
             <select name="gender">
                <option>Erkek</option>
                <option>Kadın</option>
             </select>
           </td> 
         </tr>

         <tr>
           <td><label>En sevdiğiniz araba :<Label></td>
           <td>
             <select name="car" size="5" multiple >
                <option>Volvo</option>
                <option>BMW</option>
                <option>Mercedes</option>
                <option>Audi</option>
                <option>Renault</option>
                <option>Peugeot</option>
             </select>
           </td> 
         </tr>

         <tr>
           <td><label>About :<Label></td>
           <td>
             <textarea name="biography" rows="4" cols="30"></textarea>
           </td> 
         </tr>

         <tr>
           <td>
             <input type="submit" value="Save"/>
           </td>
         </tr>

         <tr>
           <td>
             <button onclick="alert('Press save')">Save</button>
           </td>
         </tr> 

     </table>

</form>

```
<img width="512" alt="image" src="https://github.com/erkan4534/tutorials/assets/8522891/0cd53c96-81c3-43b1-aea4-fb72d52214af">

