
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

<p>

<b>Imperative = </b> Direk çalışma mantığıdır yani bir butona basınca direk ilgili fonksiyon çalışır ve değişiklik sistem yansır

<b> Declarative = </b> Yapılacak işin dolaylı olarak yapılmasıdır.

React programdaki olan bir değişkliği direk htmlde dom yapısına müdahe ederek yapmaz.Virtual dom üzerinde değişiklikleri sisteme yansıtır dolayısıyla react declarative(dolaylı) mantıkla çalışmaktadır.React'da vistual dom yapısı react-dom kütüphanesinden gelmektedir.(import ReactDOM from 'react-dom')

![image](https://user-images.githubusercontent.com/8522891/206324264-241862cc-2735-4d56-aa71-bb575effbf38.png)

</p>


<p>React da runtime de sadece değişen component render olur. React bunu algoritmik olarak virtual dom tekniği ile sağlıyor. Bu şekilde çok büyük performans sağlıyor.</p> 
                                                                                                                      

React da componentler üç şekilde dir:
1.	Fonksiyon componentler.
2.	Class componentler.
3.	Reat hooks yapısı ile oluşturulan componentler.

<p>React da componentler içerisinde yazılan söz(syntax) dizimi için jsx dediğimiz javascript xml denen bir yapı kullanılmaktadır. Componentlerin içersinde ana bir tag olan div tagini olması gerekiyor ana tag içersinde alt tagler yazma şeklinde tag mimarisi vardır. Ana tag olan div container içerisine yazılmayan tagler hata verir.
Componentler pascalcase olarak isimlendirilmektedir yani kelimelerin ilk harfi büyük olacak şekilde isimlendirilmektedir.</p>

<p>

react kodları es6 es7 hatta üzeri versiyonlar ile yazılıyor, tarayıcının bu kodları
anlaması için react arkada babel ve webpack kullanmaktadır.React da JSX codeları babel ve webpack yardımı ile tarayıcının anlayacağı javascript code'larına dönüştürülmektedir.

node_module klasörü projemizin çalıması için gerekli olan paketleri tutulduğu klasördür.

React bize sayfanın tamamının tekrar yüklenmesin  değilde sadece ilgili component da olan değişikliğin tekrar yüklenmesini sağlar.Bu 
özellik reactda yüksek performans olarak özelliğini ön plana çıkarmaktadır.

JSX ,javascript'inimze html benzeri bir yapı eklenerek oluşturulmuz bir syntax'dır diyebiliriz.

React da metot içersinideki JSX codelarını return edebilmek için bir tane parent elementi içerisinde olmalı.

Propslar ile veri iletimi sağlanır.props lar parent dan child'a doğru gönderilmektedir.Yani tek yönde aktarım olmaktadır.

</p>

<p>React da {} arasına aşağıdaki örnekteki gibi javascript kodları yazılabilmektedir.

<b>Example</b>
```javascript

const names = ['Ali','Kemal','Mustafa'];

function App(){

    const str1='Click';
    const str2='Me';

    return (
            <div>
                {names.map(firstName=><h1>{firstName}</h1>)}
                <h1>Faruk</h1>

                <button type="button" style={{padding:'10px',color:'white',backgroundColor:'blue',border:'2px solid yellow'}}>{str1.concat(str2)}</button>

            </div>
        );
}


ReactDOM.render(
    <App/>,
    document.querySelector('#root')  //document.getElementById('root')
);


```
## Childeren Props

<p>Componentler iç içe kullanılabilir.İçerideki component dışarıdaki component'in yani ana cmponent'in children'nı dır.Ana component'de {props.children} şeklinde çağrılarak işlem yapılır.Aşağıdaki örneği inceleyebilirsiniz.</p>

<b>Example</b>

```javascript

import React from 'react';
import ReactDOM from 'react-dom';
import Card from './components/Card'
import Collapse from "./components/Collapse";

function App() {

    return (
        <div>

            <div className="card-group">

                <Collapse href="collapseExample1">
                    <Card
                        cardTitle="Card Title I"
                        cardText="Lorem Ipsum Text I"
                        updatedTime="Last Updated 1 mim ago"
                        image="https://picsum.photos/id/1/200/300"/>
                </Collapse>

                <Collapse href="collapseExample2">
                    <Card cardTitle="Card Title II"
                          cardText="Lorem Ipsum Text II"
                          updatedTime="Last Updated 2 mim ago"
                          image="https://picsum.photos/id/10/200/300"/>
                </Collapse>

                <Collapse href="collapseExample3">
                    <Card cardTitle="Card Title III"
                          cardText="Lorem Ipsum Text III"
                          updatedTime="Last Updated 3 mim ago"
                          image="https://picsum.photos/id/100/200/300"/>
                </Collapse>
            </div>


        </div>
    );
}

ReactDOM.render(
    <App/>,
    document.querySelector('#root')  //document.getElementById('root')
);

```
```javascript
import React from 'react';

const Collapse = (props) => {
    console.log(props.children)
    return (<div>

        <a className="btn btn-primary" data-bs-toggle="collapse" href={"#".concat(props.href)} role="button" aria-expanded="false" aria-controls="collapseExample">
                Link with href
        </a>
        <div className="collapse" id={props.href}>
            {props.children} //children component'in ana componentdeki kullanım şekli.children componentde bir props dır ve props gibi davranır.
        </div>
    </div>);
};

export default Collapse;

```
<p>Children componentde bir props dır ve props gibi davranır.Browserdaki console görüntüsü aşağıdaki gibidir.</p>

![image](https://user-images.githubusercontent.com/8522891/207990834-33beea25-9ea5-4cb1-a262-55161b1ed1d8.png)

```javascript

import React from 'react';

const Card = (props) => {
    console.log(props)
    return (
        <div className="card">
            <img src={props.image}  className="card-img-top" alt="..."/>
            <div className="card-body">
                <h5 className="card-title">{props.cardTitle}</h5>
                <p className="card-text">{props.cardText}</p>
                <p className="card-text"><small className="text-muted">{props.updatedTime}</small></p>
            </div>
        </div>
    );
};

export default Card;
```

![image](https://user-images.githubusercontent.com/8522891/207990074-00fdad58-4409-4570-8ba0-2a21b6b30159.png)

## Component

<p>
React'da function component ve class base component olmak üzere iki şekilde component vardır.State kullanmadığımız sadece props lar ile işlem yaptığımızda function component kullanıyoruz.Hem state'leri hem de props'ları kullanma durumunda class component'leri kullanıyoruz.Artık hooks yapısı ile state'leri hem functional hem de class componentlerde kullanabiliyoruz.
</p>


```javascript

function Welcome(props) {
    return <h1>Hello, {props.name}</h1>;
}

class Welcome extends React.Component {
    render() {
        return <h1>Hello, {this.props.name}</h1>;//Buradaki this yaratılan herbir Welcome component'i belirtir.
    }
}
```
<p>Class component'lerdeki render fonksiyonu, eğer statlerde bir değişiklik olunca component'i tekrar çalıştırmak için react tarafından kullanılmaktadır.</p>

Class component'den bir instance yaratılırken aşağıdaki sıradaki metotlar çalışır.

* constructor()
* static getDerivedStateFromProps()
* render()
* componentDidMount()


## DefaultProps

<p>React da eğer props'lardan birinin boş gelmesi durumunda boş olan props'ın default olarak bir değer gelmesini istiyorsak defaultProps yapısını kullanırız.Aşağıdaki örnekte cardTitle props'ı boş gelirse default olarak "Default Card Title" değeri cardTitle props'ı setlenir.</p>

```javascript

class Card extends React.Component{
    render(){
        return (
            <div className="card w-100">
                <img src={this.props.image}  className="card-img-top" alt="..."/>
                <div className="card-body">
                    <h5 className="card-title">{this.props.cardTitle}</h5>
                    <p className="card-text">{this.props.cardText}</p>
                    <p className="card-text"><small className="text-muted">{this.props.updatedTime}</small></p>
                </div>
            </div>
        );
    }
}

Card.defaultProps={
    cardTitle :"Default Card Title"
}
```

## PropTypes

<p>propTypes ile props'a ait olan veri tipinin ve boş olamaması sınırlandırılabilir.Aşağıdaki örnekte cardText props'ı string gelmeli ve boş olmamalı aksi takdirde browser'ın console'unda hatalar çıkar.</p>

```javascript

class Card extends React.Component{
    render(){
        return (
            <div className="card w-100">
                <img src={this.props.image}  className="card-img-top" alt="..."/>
                <div className="card-body">
                    <h5 className="card-title">{this.props.cardTitle}</h5>
                    <p className="card-text">{this.props.cardText}</p>
                    <p className="card-text"><small className="text-muted">{this.props.updatedTime}</small></p>
                </div>
            </div>
        );
    }
}

Card.propTypes ={
    cardText: PropTypes.string.isRequired
}

```
## State

<p>State kelime anlamı durum demektir.React de state, react component'ın o anki durumuna ait özellikleri tutan javascript nesnesidir.Props'lar ve state'ler arasında fark vardır.Props'ların içeriği değiştirilemez fakat state'lerin içeriği değiştirilebilir.

setState den sonra render metodu tekrar çalıştırılır ve durumu değişen componentler  render olur yani güncel datalar component'e yansımış olur.

</p>

https://react-collapse-ex.stackblitz.io/

https://stackblitz.com/edit/react-collapse-ex

<p>State'ler constructor içerisinde yazılmaktadır.</p>

```javascript
  constructor() {
         super();
         this.state={
             showContent:false
         }
     }
```
<p>State'ler aşağıdaki gibi kısa bir şekilde de yazılabilmektedir.Bu yazım şeklide aslında arka tarafta constructor içerisinde yazılmaktadır.</p>

```javascript
    state={showContent:false}
```

<p>React da State updates işlemi asekrondur.Update isteği yapılacağı zaman update işlemini hemen olacağı garanti edilemez.Bu yüzden aşağıdaki ikinci state patern'nı kullanılmaktadır.Ikinic örnekte call back fonksiyonu kullanılmıştır.Normal fonksiyonlar çalıştıktan sonra call back fonksiyonu çalışacağından dolayı update işlemi garanti edilmiş olur.</p>

```javascript
this.setState({
   movies:newMovieList
})

this.setState((state)=>({movies:newMovieList})) //call back fonsiyonu kullanılmıştır.
      
```


## Component lifecycles

![image](https://user-images.githubusercontent.com/8522891/213868115-82ea6f7b-9911-4d3b-a93d-479d0c4f80f7.png)

* **componentDidMount()**  Component mount olduktan sonra yani tree içerisine yerleştirildikten sonra hemen çalışan metotdur.Yani componentler dom'a yerleştik sonra çalışan metotdur.State'ler eğer componetDidMount içerisine yazılırsa render metodu bir daha çalışır.
* **componentDidUpdate()** Component'de update işlemi olduktan sonra çalışan metotdur.Bu metot component ilk initial render olduğu zaman çalışmaz sonradan update işlemi olduğu zaman çalışır.
* **componentWillUnmount()** Component unmount olmadan önce  yani silinmeden önce çalışan metotdur.

## Event

<p>Event olarak kullanılan metodun kullanım şekli iki şekilde dir.Comment olarak gerekli açıklama aşağıdaki örneklerde açıklanmıştır.</p>

1. 
```javascript

import React from 'react';

const MovieList =(props) =>{
    
       function handleClick(){
          console.log("it is working");
       }

        return (
            <div className="row">
                {props.movies.map((movie) => (
                    <div className="col-lg-4" key={movie.id}>
                        <div className="card mb-4 shadow-sm">
                            <img src={movie.imageURL}
                                 className="card-img-top"
                                 alt="Sample Movie"/>
                            <div className="card-body">
                                <h5 className="card-title">{movie.name}</h5>
                                <p className="card-text">{movie.overview}</p>
                                <div className="d-flex justify-content-between align-items-center">         
                                    <button type="button" onClick={handleClick()}                                                                                                                                                                                                                        
                                    className="btn btn-md btn-outline-danger">Delete</button>
                                     /*
                                       handleClick() şeklinde sonuna 
                                       parantez konulursa her return de 
                                       handleClick metodu çalışır.
                                     */
                                    <h4><span className="badge text-bg-primary">{movie.rating}</span></h4>
                                </div>
                            </div>
                        </div>
                    </div>
                ))}
            </div>
        )
}

export default MovieList;

```
2. 
```javascript

import React from 'react';

const MovieList =(props) =>{

       function handleClick(){
           console.log("it is working");
       }

        return (
            <div className="row">
                {props.movies.map((movie) => (
                    <div className="col-lg-4" key={movie.id}>
                        <div className="card mb-4 shadow-sm">
                            <img src={movie.imageURL}
                                 className="card-img-top"
                                 alt="Sample Movie"/>
                            <div className="card-body">
                                <h5 className="card-title">{movie.name}</h5>
                                <p className="card-text">{movie.overview}</p>
                                <div className="d-flex justify-content-between align-items-center">
                                    <button type="button" onClick={handleClick}
                                     className="btn btn-md btn-outline-danger">Delete</button>
                                     /*
                                       handleClick şeklinde sonuna 
                                       parantez konulmazsa her return'de 
                                       handleClick metodu çalışmaz sadece butona 
                                       tıklayınca onClick event'i çalışır. 
                                     */
                                    <h4><span className="badge text-bg-primary">{movie.rating}</span></h4>
                                </div>
                            </div>
                        </div>
                    </div>
                ))}
            </div>
        )
}

export default MovieList;

```
<p>Onlick vb. event handler yapısına arrow function olarak da function lar eklenebilir.Return çalışır çalışmaz arrow function çalışmaz tıklanınca sadece çalışır.</p>

```javascript
<button type="button" onClick={(event)=>console.log(event)} className="btn btn-md btn-outline-danger">Delete</button>
```
<p>Event handler'lar varsayılan olarak <b>event</b> isminde bir nesne sağlar.Bu <b>event</b> nesnesi event'ler hakkında bilgilere eğişmemizi sağlar.</p>

```javascript

const MovieList =(props) =>{

       function handleClick(event){  //varsayılan olarak event nesnesi gelmektedir.
        console.log(event.pageY);    //Bu nesne ile event hakkında bilgiler öğrenilmektedir.         
       }

        return (
            <div className="row">
                {props.movies.map((movie) => (
                    <div className="col-lg-4" key={movie.id}>
                        <div className="card mb-4 shadow-sm">
                            <img src={movie.imageURL}
                                 className="card-img-top"
                                 alt="Sample Movie"/>
                            <div className="card-body">
                                <h5 className="card-title">{movie.name}</h5>
                                <p className="card-text">{movie.overview}</p>
                                <div className="d-flex justify-content-between align-items-center">
                                    <button type="button" onClick={handleClick}
                                            className="btn btn-md btn-outline-danger">Delete</button>
                                    <h4><span className="badge text-bg-primary">{movie.rating}</span></h4>
                                </div>
                            </div>
                        </div>
                    </div>
                ))}
            </div>
        )
}

```
## DefaultPrevented

<p>Form elemanın varsayılan submit davranışını engelmek için kullanılan bir metotdur.Yani eğer bu metodu submit metodunu altına koymazsak eğer rastgele enter'a basarsak form submit olur ki bu istediğimiz bir durum değil bunu engellemek için form'un submit handler altına aşağıdaki gibi metot yazılması gerekir.</p>

```javascript
import React, {Component} from 'react';

class SearchBar extends Component {

    state = {
        searchQuery:""
    } 
                                        
    handleFormSubmit = (event) =>{    // Bu metodu konyunca formun varsayılan sumbmit özelliği engellenmiş 
       event.defaultPrevented();      // olur böylelikle enter'a basınca submit olması engellenemiş olur.  
    }                                    
                                                           
    render() {
        return (
            <form onSubmit={this.handleFormSubmit}>
                <div className="row mb-5">
                    <div className="col-12">
                       <input onChange={(event)=>this.setState({searchQuery:event.target.value})}
                              type="text"
                              className="form-control"
                              placeholder="Search a movie"
                              value={this.state.searchQuery}
                       />
                    </div>
                </div>
            </form>
        )
    }
}

```

## install JSON Server

**npm install json-server**

Create a db.json file with some data

```json

{
  "posts": [
    { "id": 1, "title": "json-server", "author": "typicode" }
  ],
  "comments": [
    { "id": 1, "body": "some comment", "postId": 1 }
  ],
  "profile": { "name": "typicode" }
}

```
Start JSON Server

**json-server --watch db.json**

Farklı bir port ile çalıştırmak istersek <b>--port</b> parametresini kullanırız.

**json-server --watch db.json --port 3004**

https://jsonplaceholder.typicode.com/

https://github.com/typicode/json-server   (json server kurulumu ve fake database kurulumu hakkından bilgileri bulabilirsiniz)

https://www.npmjs.com/package/json-server (Aynı şekilde json server kurulumu ve fake database kurulumu hakkından burada da bilgileri bulabilirsiniz)

## Axios

<p>Axios http istekleri yapmamızı sağlayan promise tabanlı bir kütüphanedir.Projeye <b>npm i axios</b> komutu ile eklenmelidir.</p>

https://www.npmjs.com/package/axios

```javascript
   async componentDidMount() {
        const  baseURL  ="http://localhost:3002/movies";
        const response = await axios.get(baseURL);
        console.log(response.data);           //axios kütüphanesi ile direk datayı fetch fonksiyondaki gibi json'na parse etmeden response.data şeklinde 
        this.setState({movies:response.data}) //kullanabiliyoruz.Çünkü response.data zaten geriye json format dönmektedir
        
    }
```

```javascript
  deleteMovie = async (movie)=>{
        const  baseURL  = `http://localhost:3002/movies/${movie.id}`;
        await axios.delete(baseURL);
        const newMovieList = this.state.movies.filter(
            m=>m.id!==movie.id
        );

        this.setState((state)=>({
            movies:newMovieList
        }))
    }
```

## Fetch

fetch() asekran olarak network sorguları yapmamızı sağlan bir fonksiyondur ve bize bir promise döner.Bu fonksiyon direk javascript içersinden gelmektedir.Ekstradan proje npm paketleri ile yüklemeye gerek yoktur.

```javascript
 async componentDidMount() {
        const  baseURL  ="http://localhost:3002/movies";
        const response = await fetch(baseURL);
        console.log(response);
        const data = await response.json(); //fetch fonksiyonu ile data çekildikten sonra response json'na çevrilmesi gerekiyor.Bunun için json() metodu 
        console.log(data);                  //kullanılır.
        this.setState({movies:data})      
  }
```

```javascript
  deleteMovie = async (movie)=>{
            const  baseURL  = `http://localhost:3002/movies/${movie.id}`;
            await fetch(baseURL,{
                method:"DELETE"
            })

            const newMovieList = this.state.movies.filter(
                m=>m.id!==movie.id
            );

            this.setState((state)=>({movies:newMovieList}))
    }
```

## ReactStrap

<p>Reactstrap bootstrap’in uygulanmasını sağlayan bir kütüphanedir.</p>

https://reactstrap.github.io/

Reactstrap’ı projeye eklemek için aşağıdaki komut çalıştırılır.

<b>npm install  reactstrap</b>

<p>Ardından aşağıdaki importtu index.js’e eklenir böylece hem bootstrap’in kendisi hemde reactstrap’in kullanımı mümkün olur.Ardından da <b>npm install bootstrap</b> komutu çalıştırılır.</p>

<b>import 'bootstrap/dist/css/bootstrap.min.css';</b>

index.js ana javascript konfigürasyon dosyamızdır.

<p>reactstrap’ı npm deyip ekleyebileceğimiz gibi package.json dosyasındaki dependencies bölümüne reactstrap kodu eklenerek de yapılabilir.</p>

```json
"dependencies": {
    "@testing-library/jest-dom": "^5.11.6",
    "@testing-library/react": "^11.2.2",
    "@testing-library/user-event": "^12.2.2",
    "react": "^17.0.1",
    "react-dom": "^17.0.1",
    "react-scripts": "4.0.0",
    "reactstrap": "^8.7.1",    //"reactstrap": "^8.7.1" ekleyerekte reactstrap eklenebilir.
    "web-vitals": "^0.2.4"
  },

```


### ReactDOM Nedir?

<p>ReactDOM, React bileşenlerini gerçek HTML DOM’una bağlayan kütüphanedir.React ile oluşturulan component’lerin tarayıcıda görünmesini sağlar.</p>

**ReactDOM’un Görevi**

**ReactDOM şu işlemleri yapar:**

* React component’lerini DOM’a render eder.
* React uygulamasını HTML’deki root elementine bağlar.
* DOM güncellemelerini React adına yönetir.

### Babel ve webpack

<p>Webpack, projedeki JavaScript, CSS ve diğer dosyaları birleştirip düzenleyen, optimize eden ve tarayıcıya uygun hale getiren bir module bundler’dır.</p>

<p>Babel, modern JavaScript ve JSX kodlarını eski tarayıcıların anlayabileceği JavaScript koduna dönüştüren bir compiler’dır.</p>

<p>Babel kodu derler, Webpack ise derlenen kodu ve diğer dosyaları birleştirip tarayıcıya hazır hale getirir.</p>

### Tek State de çalışmak ve prevState kullanımı tekniği

```javascript

import { useState } from "react";
import "./ProductForm.css";

const ProductForm = () => {
  //const [productName, setProductName] = useState("");
  //const [productPrice, setProductPrice] = useState("");
  //const [imageUrl, setImageUrl] = useState("");

  const [productData, setProductData] = useState({
    productName: "",
    productPrice: "",
    imageUrl: "",
  });

  const titleChangeHandler = (event) => {
    // setProductData({
    // ...productData,
    // productName: event.target.value,
    //});
    setProductData((prevState) => {
      return {
        ...prevState,
        productName: event.target.value,
      };
    });
  };

  const priceChangeHandler = (event) => {
    //setProductData({
    //...productData,
    //productPrice: event.target.value,
    //});

    setProductData((prevState) => {
      return {
        ...prevState,
        productPrice: event.target.value,
      };
    });
  };

  const imageChangeHandler = (event) => {
    // setProductData({
    // ...productData,
    // imageUrl: event.target.value,
    //});

    setProductData((prevState) => {
      return {
        ...prevState,
        imageUrl: event.target.value,
      };
    });
  };

  console.log(productData);

  return (
    <form className="product-form">
      <div className="product-form-input">
        <label>Ürün Adı {productData.productName}</label>
        <input
          type="text"
          placeholder="Ürün Adı Giriniz..."
          onChange={titleChangeHandler}
        />
      </div>
      <div className="product-form-input">
        <label>Ürün Fiyatı {productData.productPrice}₺</label>
        <input
          type="number"
          placeholder="Ürün Fiyatı Giriniz..."
          onChange={priceChangeHandler}
        />
      </div>
      <div className="product-form-input">
        <label>Ürün Görseli {productData.imageUrl}</label>
        <input
          type="text"
          placeholder="Ürün Görseli Giriniz..."
          onChange={imageChangeHandler}
        />
      </div>
      <button className="product-form-button">Ürün Ekle</button>
    </form>
  );
};

export default ProductForm;

```

