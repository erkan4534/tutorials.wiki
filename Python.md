
## Giriş 

```python
print("Hello World") #Hello World

isim="Çağrı" #string

yas=32 #integer

pi=3.14 #float

askerlik=True #bool

borc=False

gorev=None #nonetype null demektir.

isimler=["johny","tony","herkel","hans"]

print(yas) #yas

type(yas) #int olarak değişkenin tipini verir.

type(isim) #str olarak değişkenin tipini verir.

len(isim) #5 olarak kararter uzunluğunu verir.

```

## diziler, upper(), lower(), title(), replace(), title(), replace(), capitalize(), split(), in, not in

```python

isim="Çağrı"

isim[0] #'Ç'

isim[-1] #'ı'

isim[0:2] #'Ça'

isim[:2] #'Ça'

isim[3:] #'rı'

metin="rerererarara"

metin[::2] #'rrrrrr'

metin.upper() #RERERERARARA

metin.lower() #rerererarara

metin.title() #Rerererarara

metin.replace("E","O") #RORORORARARA

cumle="ali ata bak"

cumle.title() #Ali Ata Bak

cumle.capitalize() #Ali ata bak

cumle.split(" ") #['ali', 'ata', 'bak']

cumle.count("ali") #1

cumle[2:5] #i a

"a" in "cağrı" #True

"a" not in "çağrı" #False

```

<b>Örnek:</b>

```python

!pip install wikipedia

import wikipedia

wikipedia.set_lang('tr')

sorgu= wikipedia.page('Sivas')

sorgu.content #Sivas ile ilgili yazıları döner

sorgu.content.count('Sivas') #content de kaç tane Sivas kelimesi geçer onun döner ,sonuç 92 dir.

sorgu.content.count(' ') #content içerisinde kaçtane boşlu var onu döner.

sorgu.content.count('Sivas')*100/sorgu.content.count(' ') #3.9349871685201028

```
### dizi detay

```python

liste=[1903,1919,1920,1923,"ali",[1,2,3]]

liste[0] #1903

liste[-1] #[1, 2, 3]

liste[0:3] #[1903, 1919, 1920]

len(liste) #6

liste[5][1] #2

liste.append(19)  #[1903, 1919, 1920, 1923, 'ali', [1, 2, 3], 19] liste sonuna 19 ekler.

liste.remove("ali") #listeden 'ali' yi siler.

liste.insert(0,20) #[20, 1903, 1919, 1920, 1923, 'ali', [1, 2, 3], 19] listenin ilk index'ine 20 sayısını ekler.

liste[0:1]+liste[5:] #[20, 'ali', [1, 2, 3], 19]

liste.count(19) #1

liste.index(1903) #1

```

```python
x=[4,5]
y=[8,8]

x+y #[4, 5, 8, 8]

x*5 #[4, 5, 4, 5, 4, 5, 4, 5, 4, 5]

x.extend(y) #x'i concole'a yazdırırsak alacağımız sonuç bu olacaktır [4, 5, 8, 8]

```

```python
dir(x)  #List ile ilgili tüm metotları verir.
```

### pop(), sort(), reverse(), append(), copy(), clear(), del

```python
x = [4, 5, 8, 8]

x.pop() #dizi sonunda bir eleman siler.

x.sort() #dizi sıraya koyar. Sonuç olarak bu şekilde var [4, 5, 8] 

x.reverse() #dizi'yi terse döndürür. [8, 5, 4]


a=x

x.append(20) # diziye bir eleman ekler.Hem a değikeninde hem de x değişkeninde 20 değeri görünür. [8, 5, 4, 20]

z=a.copy() # a.copy() metodu yeni bir disi yaratır.Dolayısıyla a'ya eklenen değeri z göremez

a.append(120)

```
<img width="142" alt="image" src="https://github.com/user-attachments/assets/4434e64d-8c87-4f73-9eeb-549e4941db2d" />

```python
z.clear()  #[] z deki tüm listeyi temizler
```

```python
del z   #z değişkenini bellekten siler, tekrar z yine çağırmaya çalışırsanız 'NameError: name 'z' is not defined' hatası alırsınız
```

## isupper(), islower(), istitle(), dir()

```python

isim="çağrı"

isim.isupper() #False

isim.islower() #True

isim.istitle() #False

dir(isim) #string ile ilgi tüm metotları döner


```


## Matematiksel ifadeler +, -, *, **, pow(), /, //, %, ==, !=, >, >=, <, <=, isnumeric(), int(), str(), float()

```python

sayi1=1903

sayi2 =7

sayi1+sayi2 #1910

sayi1-sayi2 #1896

sayi1*2 #3806

5**2 #25 üst alma

pow(5,2) #25

10/5 #2.0

11//5 #2 bölümün sadece tam kısmını alma

13%4 #1 mod alır, yani kalanı verir.

sayi1==sayi2 #False

sayi1!=sayi2 #True

sayi1>sayi2 #True

sayi1<sayi2 #False

sayi1<=sayi2 #False

sayi1>=sayi2 #True

16**0.5 #4.0 karekök alır

number="10"

number.isnumeric() #True isnumeric sadece sayısal ifadeler var mı yok mu onu kontrol eder.

number+number #'1010'

int(number+number)*5 #5050

str(5) #'5'

float(5) #5.0

```

## ascii_lowercase, ascii_uppercase, punctuation, digits 

```python

import string

string.ascii_lowercase #'abcdefghijklmnopqrstuvwxyz'    String'lerde kullanılan küçük harf karakter kümelerini temsil eden sabitlerdir.

string.ascii_uppercase #'ABCDEFGHIJKLMNOPQRSTUVWXYZ'    String'lerde kullanılan büyük harf karakter kümelerini temsil eden sabitlerdir.

string.punctuation #'!"#$%&'()*+,-./:;<=>?@[\]^_`{|}~' String'lerde kullanılan noktalama karakter kümelerini temsil eden sabitlerdir.

string.digits #'0123456789' String'lerde kullanılan sayısal karakter kümelerini temsil eden sabitlerdir.

```

## random, choice, choices, join, shuffle

```python

import random

random.choice("çağrı") #'ç'  rastgele bir karakter seçer

random.choices("çağrı",k=3) #['ç', 'ı', 'ı']   "çağrı" stringinden 3 tane rastgele karakter seçer

a=random.choices("çağrı",k=3,weights=[1,1,20,1,1])

#"çağrı" içinden 3 karakter seçilir ama ağırlıklı olarak seçim yapılır.
# Burada 'ğ' karakterinin seçilme olasılığı çok daha yüksek (20 kat).

",".join(a) #'ğ,ç,ğ' birleştirmeye yarar

isimler=["ali","veli","ayşe"]

random.shuffle(isimler) #shuffle listenin elemanlarının sırasını karıştırır, rastgele değiştirir yeni bir liste vermez.

```
<p><b>Örnek: Ad ve soyad girilerek thy.com uzantılı bir domain yazdırma uygulaması aşağıdaki gibidir.</b></p>

```python

isim=input("isim giriniz")
soyisim=input("Soyisim giriniz")
domain="thy.com"

tamisim= isim+soyisim
tamisim=tamisim.lower();
tamisim=tamisim.replace(" ","")
tamisim=tamisim.replace("ç","c")
tamisim=tamisim.replace("ö","o")
tamisim=tamisim.replace("ş","s")
tamisim=tamisim.replace("ğ","g")
tamisim=tamisim.replace("ı","i")

email= tamisim+"@"+domain

print(email)

#isim girinizerkan
#Soyisim girinizyildirim
#erkanyildirim@thy.com

```

<p><b>Örnek: Basit bir şifre oluşturma algoritması aşağıdaki gibidir.</b></p>

```python

import string
import random

bh = string.ascii_uppercase
kh = string.ascii_lowercase
sy = string.punctuation
dg = string.digits

bhsec = random.choices(bh, k=2)
khsec = random.choices(kh, k=2)
sysec = random.choices(sy, k=2)
dgsec = random.choices(dg, k=2)

sifre = dgsec + bhsec + sysec + khsec

random.shuffle(sifre)

print("".join(sifre))

```
<b>Örnek:</b>

```python
import streamlit as st
import string
import random

st.title("Onlar arkadan havlarlar larlarlar")

bh = string.ascii_uppercase
kh = string.ascii_lowercase
sy = string.punctuation
dg = string.digits

bhsec = random.choices(bh, k=2)
khsec = random.choices(kh, k=2)
sysec = random.choices(sy, k=2)
dgsec = random.choices(dg, k=2)

sifre = dgsec + bhsec + sysec + khsec

random.shuffle(sifre)

password="".join(sifre)

isim= st.text_input("isim giriniz")
soyisim= st.text_input("Soyisim giriniz")
domain="thy.com"

tamisim= isim+soyisim
tamisim=tamisim.lower()
tamisim=tamisim.replace(" ","")
tamisim=tamisim.replace("ç","c")
tamisim=tamisim.replace("ö","o")
tamisim=tamisim.replace("ş","s")
tamisim=tamisim.replace("ğ","g")
tamisim=tamisim.replace("ı","i")

email= tamisim+"@"+domain

st.write(password)
st.write(email)
```

## if, elif, else

```python

if 5>13:
  print("Çalışıyor")
else:
  print("Çalışmıyor")

print("Bura hep çalışıyor")

#Çalışmıyor
#Bura hep çalışıyor

```

```python

yas=22

if yas<16:
  print("Ehliyet alamazsınız")

elif yas<18:
  print("Motor Ehliyeti Alabilir")

elif yas<25:
  print("Motor ve Otomobil Ehliyeti Alabilirisiniz")

else:
  print("Motor , Otomobil ve Otobüs Ehliyeti Alabilir")

#Motor ve Otomobil Ehliyeti Alabilirisiniz

```
<b>Örnek:</b>

<p>https://www.verginet.net/dtt/1/gelirvergisitarifesi_3804.aspx</p>
<p>streamlit</p>
<p>brüt maaş girilecek</p>
<p>net maaş ve vergi hesaplanacak</p>
<p>ayrıca aylık ortalama ve brüt maaş</p>
<p>streamlit cloud da yayın alternatif huggingface</p>

<p>pip streamlit install</p>
<p>streamlit run main.py</p>

```python

brut= 1500000
v158  =158000*0.15
v330 = (330000-158000)*0.20
v800= (800000-330000)*0.27
v4300= (4300000-800000)*0.35

if brut<158000:
  vergi=brut*0.15

elif brut<330000:
  vergi=v158+((brut-158000)*0.20)

elif brut<800000:
  vergi=v158+v330+((brut-330000)*0.27)

elif brut<4300000:
  vergi=v158+v330+v800+((brut-800000)*0.35)

else:
  vergi=v158+v330+v800+v4300+((brut-4300000)*0.40)

print("Toplam Vergi:",vergi,"Net Gelir",brut-vergi,"Aylık Net",(brut-vergi)/12

```
<b>Örnek:</b>

```python
## pip install streamlit
import streamlit as st

brut= st.number_input("Yıllık Brüt Gelirinizi Giriniz")
v158  =158000*0.15
v330 = (330000-158000)*0.20
v800= (800000-330000)*0.27
v4300= (4300000-800000)*0.35

if brut<158000:
  vergi=brut*0.15

elif brut<330000:
  vergi=v158+((brut-158000)*0.20)

elif brut<800000:
  vergi=v158+v330+((brut-330000)*0.27)

elif brut<4300000:
  vergi=v158+v330+v800+((brut-800000)*0.35)

else:
  vergi=v158+v330+v800+v4300+((brut-4300000)*0.40)
  st.balloons()

st.write("Toplam Vergi:",vergi,"Net Gelir",brut-vergi,"Aylık Net",(brut-vergi)/12)
```

<b>Örnek:</b>

```python
sayi=input("Sayi giriniz")

sayi = int(sayi)
if(sayi%2==0):
  print("sayi çifttir")
else:
  print("sayi tektir.")
```
<p>Sayi giriniz5</p>
<p>sayi tektir.</p>


<b>Örnek:</b>

```python
email = input("Email Adres Giriniz ")

if "@edu.tr" in email:
  print("Bu öğrenci email'idir")
else:
  print("Bu öğrenci email'i değildir")
```
<p>Email Adres Giriniz erkan@edu.tr</p>
<p>Bu öğrenci email'idir</p>

<b>Örnek:</b>

```python
email = input("Email Adres Giriniz")
#edu.tr

if email[-6:]=="edu.tr":
  print("Hoşgeldiniz")
else:
  print("Bu bir üniversite emaili değil")

```
<p>Email Adres Giriniz</p>
<p>Bu bir üniversite emaili değil</p>

<b>Örnek:</b>

```python
email = input("Email Adres Giriniz ")
#edu.tr

if "@" in email and email.endswith("edu.tr"):
  print("Hoşgeldiniz")
else:
  print("Bir şeyler yanlış gidiyor")
```

<p>Email Adres Giriniz erkan@edu.tr</p>
<p>Hoşgeldiniz</p>

## For, while

```python
a=[1,3,5,20,30,40]

for sayi in a:
  if sayi%2==0:
    print(sayi)

print("bitti") 

'''
20
30
40
bitti
'''

```

```python
isimler=["ali","veli","ömer"]
nesneler=["okula","işe","spora"]
eylemler=["geldi","gitti","başladı"]

say=0
for isim in isimler:
  for nesne in nesneler:
    for eylem in eylemler:
      print(isim,nesne,eylem)
      say=say+1

print(say)

'''
ali okula geldi
ali okula gitti
ali okula başladı
ali işe geldi
ali işe gitti
ali işe başladı
ali spora geldi
ali spora gitti
ali spora başladı
veli okula geldi
veli okula gitti
veli okula başladı
veli işe geldi
veli işe gitti
veli işe başladı
veli spora geldi
veli spora gitti
veli spora başladı
ömer okula geldi
ömer okula gitti
ömer okula başladı
ömer işe geldi
ömer işe gitti
ömer işe başladı
ömer spora geldi
ömer spora gitti
ömer spora başladı
27
'''
```

```python

hayvanlar=["kedi","köpek","at","kelebek"]


for hayvan in hayvanlar:
  print(hayvan[-3:])  

'''
edi
pek
at
bek
'''
```

```python

sayi=10
while sayi>3:
  print('şampiyon beşiktaş')
  sayi=sayi-1
  print(sayi)

print("Bitti")

'''
şampiyon beşiktaş
9
şampiyon beşiktaş
8
şampiyon beşiktaş
7
şampiyon beşiktaş
6
şampiyon beşiktaş
5
şampiyon beşiktaş
4
şampiyon beşiktaş
3
Bitti
'''

```

```python

toplam=0
for a in range(1,10):
  toplam=toplam+a

print(toplam) #45

```

```python
toplam=0
sayi=1

while sayi<10:
  toplam=toplam+sayi
  sayi=sayi+1

print(toplam) #45
````

<b>Örnek:</b>3'den 20 ye kadar olan sayıların çarpımı nedir?

```python
carpim=1
for a in range(3,20):
  carpim=carpim*a

print(carpim) #60822550204416000


sayi=3
carpim=1
while sayi<20:
  carpim=carpim*sayi
  sayi=sayi+1

print(carpim) #60822550204416000

```

<b>Örnek:</b> Basit bir sözlük yapınız

```python
import random

sozluk={
    "air condition":"klima",
    "table":"masa",
    "yacht":"yat",
    "anchor":"çapa",
    "wave":"dalga",
    "wall":"duvar"
}

while len(sozluk)!=0:
  kelime=random.choice(list(sozluk.keys()))
  tahmin= input(f"{kelime} ingilizce karşılığı:")
  dogrusu=sozluk.get(kelime)
  if tahmin==dogrusu:
    print("Tebrikler Doğru bldiniz")
    sozluk.pop(kelime)
  else:
    print(f"Yanlış Bildiniz Doğrusu:{dogrusu}")

print("Tebrikler bu aşamayı geçtiniz")

'''
anchor ingilizce karşılığı:air
Yanlış Bildiniz Doğrusu:çapa
wall ingilizce karşılığı:duvar
Tebrikler Doğru bldiniz
table ingilizce karşılığı:masa
Tebrikler Doğru bldiniz
yacht ingilizce karşılığı:yat
Tebrikler Doğru bldiniz
anchor ingilizce karşılığı:çapa
Tebrikler Doğru bldiniz
air condition ingilizce karşılığı:klima
Tebrikler Doğru bldiniz
wave ingilizce karşılığı:dalga
Tebrikler Doğru bldiniz
Tebrikler bu aşamayı geçtiniz
'''
````

### sum

```python
yillar=[1903,1919,1920,1923,1938,1974,2002,2008,2025]

sum(yillar)
```

```python
toplam=0

for i in yillar:
  if i%2==0:
    toplam=toplam+i

print(toplam) #9842
```

### range

<p><b>range(start, stop, step)</b> yapısı sadece int (tam sayı) değerleri üretir.Float, string ya da başka bir veri türü desteklemez.</p>

```python
list(range(10))  #[0, 1, 2, 3, 4, 5, 6, 7, 8, 9]

list(range(3,10)) #[3, 4, 5, 6, 7, 8, 9]

list(range(3,10,2)) #[3, 5, 7, 9]

for i in range(4):
  print(i)

'''
0
1
2
3
'''
```

<p><b>Örnek:</b> Birden 100'e kadar olan sayıların toplamını bulunuz</p>

```python
total=0
for sayi in range(100):
  total= total+sayi
 
print(total) #4950
```
<p><b>Örnek:</b> Faktöriyel hesaplayan bir uygulama yazınız</p>

```python
sayi = input("tam sayı giriniz ")
sayi= int(sayi)

carpim=1
for sayi in range(1,sayi+1):
  carpim=carpim*sayi

print(carpim)

#tam sayı giriniz 10
#3628800

```

## Dictionary(dict)

```python
yillar={
    1903:"BJK Kuruluşu",
    1919:"Atatürk'ün Samsuna Çıkışı",
    1920:"TBMM",
    1923:"Cumhuriyet",
    1938:"Atatürk'ün Ölümü",
    1974:"Kıbrıs Barış Harekatı",
    2002:"Dünya Kupası",
    2008:"Avrupa Kupası",
    2025:"Harikalar Yılı"
}

yillar.keys()  #dict_keys([1903, 1919, 1920, 1923, 1938, 1974, 2002, 2008, 2025])

yillar.values() #dict_values(['BJK Kuruluşu', "Atatürk'ün Samsuna Çıkışı", 'TBMM', 'Cumhuriyet', "Atatürk'ün Ölümü", 'Kıbrıs Barış Harekatı', 'Dünya Kupası', 'Avrupa Kupası', 'Harikalar Yılı'])

yillar.get(1974) #Kıbrıs Barış Harekatı

yillar[1974] #Kıbrıs Barış Harekatı

yillar.get(1914) #listede olmayan bir değeri çekmek istediğimizde hata almaz.

yillar[1914] #listede olmayan bir değeri çekmek istediğimizde hata alır.

yillar.update({1453:"İstanbul'un Fethi",1992:"Çağrı Gümgör"})  #listeye yeni bir item ekler

yillar.items() #dict_items([(1903, 'BJK Kuruluşu'), (1919, "Atatürk'ün Samsuna Çıkışı"), (1920, 'TBMM'), (1923, 'Cumhuriyet'), (1938, "Atatürk'ün Ölümü"), (1974, 'Kıbrıs Barış Harekatı'), (2002, 'Dünya Kupası'), (2008, 'Avrupa Kupası'), (2025, 'Harikalar Yılı'), (1683, 'Viyana Kuşatması'), (1453, "İstanbul'un Fethi"), (1992, 'Çağrı Gümgör')])



```

```python
yillar[1923]=["Cumhuriyet","İstanbul Düşmanda Kurtuluşu"] #1923'lü kaydı günceller ve bir dizi ekler.

'''
{1903: 'BJK Kuruluşu',
 1919: "Atatürk'ün Samsuna Çıkışı",
 1920: 'TBMM',
 1923: ['Cumhuriyet', 'İstanbul Düşmanda Kurtuluşu'],
 1938: "Atatürk'ün Ölümü",
 1974: 'Kıbrıs Barış Harekatı',
 2002: 'Dünya Kupası',
 2008: 'Avrupa Kupası',
 2025: 'Harikalar Yılı',
 1683: 'Viyana Kuşatması',
 1453: "İstanbul'un Fethi",
 1992: 'Çağrı Gümgör'}
'''

yillar[1903]={
    "Nisan":"Bjk Kuruldu",
    "Mayıs":"Mario Gomez transferi"
}  

#1903'lü kaydı iki elemanı olan bir dictionary ile günceller

'''
{1903: {'Nisan': 'Bjk Kuruldu', 'Mayıs': 'Mario Gomez transferi'},
 1919: "Atatürk'ün Samsuna Çıkışı",
 1920: 'TBMM',
 1923: ['Cumhuriyet', 'İstanbul Düşmanda Kurtuluşu'],
 1938: "Atatürk'ün Ölümü",
 1974: 'Kıbrıs Barış Harekatı',
 2002: 'Dünya Kupası',
 2008: 'Avrupa Kupası',
 2025: 'Harikalar Yılı',
 1683: 'Viyana Kuşatması',
 1453: "İstanbul'un Fethi",
 1992: 'Çağrı Gümgör'}
'''

```

<b>Örnek:</b>

```python

x=[
    {
      "isim":"Mario Gomez",
      "uyruk":"Alman",
      "dogum":1978,
      "mevki":"Santrafor",
      "takım":"Beşiktaş"
    },
    {
        "isim":"Uche",
        "uyruk":"Nijerya",
        "dogum":1967,
        "mevki":"stoper",
        "takım":"fenerbahçe"
    },
    {
        "isim":"felipe melo",
        "uyruk":"brezilya",
        "dogum":1983,
        "mevki":"ortasaha",
        "takım":"galatasaray"
    }
]

isim=input("isim giriniz ")
for player in x:
  if isim in player.get("isim"):
    print(player)

#isim giriniz Uche
#{'isim': 'Uche', 'uyruk': 'Nijerya', 'dogum': 1967, 'mevki': 'stoper', 'takım': 'fenerbahçe'}

for player in x:
  if player.get("dogum")>1970:
    print(player)

#{'isim': 'Mario Gomez', 'uyruk': 'Alman', 'dogum': 1978, 'mevki': 'Santrafor', 'takım': 'Beşiktaş'}
#{'isim': 'felipe melo', 'uyruk': 'brezilya', 'dogum': 1983, 'mevki': 'ortasaha', 'takım': 'galatasaray'}

```

## Request

```python
import requests

r=requests.get('https://api.coinlore.net/api/tickers/')
data=r.json()

data.keys()  #dict_keys(['data', 'info'])

veri=data.get('data')

type(veri) #list


for coin in veri:
  yedigun=coin.get("percent_change_7d")
  yedigun=float(yedigun)
  if yedigun>=5:
    print(coin.get('name'), coin.get('price_usd'),yedigun)


'''
Bitcoin 88415.72 6.25
Ethereum 2088.67 10.25
XRP 2.47 5.97
Solana 142.39 11.49
Dogecoin 0.183299 6.67
TRON 0.229258 8.16
Staked Ether 2088.01 10.17
Wrapped Bitcoin 88282.49 6.26
ChainLink 15.13 11.01
TON Coin 3.73 7.3
Stellar 0.290884 7.75
Avalanche 21.42 16.13
Cryptonex 45.15 6.52
Sui 2.43 7.24
WETH 2082.49 9.24
Bitget Token 4.85 9.83
Polkadot 4.69 7.23
Uniswap 7.06 14.54
Wrapped Beacon ETH 2225.76 10.45
Monero 221.55 5.28
Cult DAO 0.000835 8.63
NEAR Protocol 2.94 16.02
Aptos 5.87 10.2
Pepe 0.000008 15.29
Aave 192.51 15.16
Ondo 0.904608 8.54
Bittensor 272.24 10.46
VeChain 0.026345 7.38
Kaspa 0.080294 7.67
Render 3.84 22.04
Filecoin 3.15 8.67
Sonic (prev. FTM) 0.607750 20.97
Cosmos 4.92 7.87
Celestia 3.65 7.12
Fantom 0.633029 22.94
Algorand 0.203076 7.69
Arbitrum 0.392049 8.7
Fetch.ai 0.555697 8.04
Ethena 0.401468 9.3
Maker 1269.21 6.19
Binance Staked SOL 148.60 11.9
Immutable 0.625334 12.92
Stacks 0.685875 9.39
Injective Protocol 10.54 7.98
The Graph 0.102699 10.0
Theta Token 0.975917 9.3
Bonk 0.000014 30.83
Lido DAO 1.08 14.16
XinFin Network 0.074803 11.13
EOS 0.573189 18.9
PancakeSwap 2.62 22.7
Nexo 1.18 11.84
The Sandbox 0.300511 6.96
Ultima 21263.88 9.18
Gala 0.018172 9.03
Floki Inu 0.000068 11.35
Curve DAO Token 0.503125 19.66
Jito 2.27 5.89
Ethereum Name Service 17.74 8.3
Pyth Network 0.166022 11.66
Telcoin 0.006540 20.34
Helium 3.37 5.57
Fartcoin 0.589253 89.58
IOTA 0.191110 7.73
SPX6900 0.621774 59.1
'''

```

<b>Örnek:</b>

```python

import requests
url = "https://api.coinlore.net/api/tickers/"

response = requests.get(url)
veri = response.json()

veri = veri['data']
coinler = {}

for i in veri:
  isim = i.get('name')
  fiyat = float(i.get('price_usd'))
  coinler.update({isim:fiyat})

coin1 = input("Elinizdeki Coin")
miktar = 10
coin2 = input("Hedef Coin")

fiyat1 = coinler.get(coin1)
fiyat2 = coinler.get(coin2)

fiyat1/fiyat2*miktar

'''
Elinizdeki CoinBitcoin
Hedef CoinEthereum
430.9146105346771
'''
```

## AI

```python

!pip install -q -U google-generativeai

# Import the Python SDK
import google.generativeai as genai
# Used to securely store your API key
from google.colab import userdata

genai.configure(api_key="AIzaSyC8BDdPDYuQfYUp9uejOIYUuV1uGpP1NIw")

model = genai.GenerativeModel('gemini-2.0-flash')

response = model.generate_content("java dilini öğrenmem için detaylandır")
print(response.text)

```

<p>Aşağıdaki örnek için yararlanılan siteler:</p>

https://mixedanalytics.com/blog/list-actually-free-open-no-auth-needed-apis/

https://aistudio.google.com/apikey

https://ai.google.dev/gemini-api/docs/quickstart?lang=python


```python

!pip install -q -U google-generativeai

import requests
import google.generativeai as genai
from google.colab import userdata

genai.configure(api_key="AIzaSyC8BDdPDYuQfYUp9uejOIYUuV1uGpP1NIw")
model = genai.GenerativeModel('gemini-2.0-flash')

response = requests.get("https://techcrunch.com/wp-json/wp/v2/posts?per_page=100&context=embed")

veri=response.json()

haberler=""

mewsList = {}

for haber in veri:
  haberler=haberler+haber['title']['rendered']
  haberler=haberler+haber['excerpt']['rendered']

prompt=haberler+" ---> bu haberlerde nasqad veya diğer borsalarda işlem gören firmaları çıkart haber içeriğine göre yükselme otansiyel en yüksek 5 hisse senedinin ismini yazdır"

response = model.generate_content(prompt)
print(response.text)

```
<b>Örnek:</b>

```python
#pip install streamlit

import streamlit as st
import requests
import google.generativeai as genai
genai.configure(api_key="AIzaSyC8BDdPDYuQfYUp9uejOIYUuV1uGpP1NIw")
model = genai.GenerativeModel('gemini-2.0-flash')

url = "https://api.coinlore.net/api/tickers/"
response = requests.get(url)
veri = response.json()
veri = veri['data']
coinler = {}

for i in veri:
  isim = i.get('name')
  fiyat = float(i.get('price_usd'))
  coinler.update({isim:fiyat})

coinlist = list(coinler.keys())
coin1 = st.sidebar.selectbox("Eldeki Coin",coinlist)
miktar = st.sidebar.number_input("Miktar",value=1)
coin2 = st.sidebar.selectbox("Hedef Coin",coinlist)

fiyat1 = coinler.get(coin1)
fiyat2 = coinler.get(coin2)

sonuc = fiyat1/fiyat2*miktar

st.sidebar.write(miktar,"adet",coin1,sonuc,"adet",coin2,"değerindedir")
#streamlit run main.py
#https://www.notpaylas.com.tr/yusufcoin

prompt= st.chat_input("Exchange değerlerini yaz")

if prompt:
  st.write("Ben:",prompt)
  mesaj=str(coinler)+" bu bilgilere göre kısa şunu cevapla "+prompt
  response = model.generate_content(mesaj)
  st.write("Yapay Zeka",response.text)
```

## help 

<p><b>help()</b> fonksiyonu, Python'da bir nesne, fonksiyon veya modül hakkında yardım (dokümantasyon) gösterir.</p>

```python
help(print)

'''
Help on built-in function print in module builtins:

print(*args, sep=' ', end='\n', file=None, flush=False)
    Prints the values to a stream, or to sys.stdout by default.
    
    sep
      string inserted between values, default a space.
    end
      string appended after the last value, default a newline.
    file
      a file-like object (stream); defaults to the current sys.stdout.
    flush
      whether to forcibly flush the stream.
'''

```
## def

<b>Örnek:</b>

```python

def sonharf(kelime,adet):
  return kelime[adet*-1:]

a=sonharf("ali",2)

a 

'li'

```
<b>Örnek:</b>

```python
def gizliisim(isim):
 isimler=isim.split(" ")
 sonuc=[]
 for i in isimler:
  yeni=i[0]+(len(i)-1)*("*")
  sonuc.append(yeni)

 return " ".join(sonuc)

gizliisim("Hasan Çağrı Güngör") #'H**** Ç**** G*****'

```
<b>Örnek:</b>

```python
def dairealan(r,aci=360):
  return r*r*3.14159265359*(aci/360)

dairealan(5,60) #13.089969389958334

dairealan(5) #78.53981633975

```
<b>Örnek:</b>

```python
import requests
def fiyat(coin,adet=1):
  r=requests.get('https://api.coinlore.net/api/tickers/')
  coinler=r.json()
  coinler=coinler['data']
  for c in coinler:
    if c['symbol']==coin.upper():
      sonuc=float(c['price_usd'])
      break

  return sonuc*adet

fiyat('btc') #84662.22

fiyat('eth') #1620.08

```
<b>Örnek:</b>

```python
import requests
def coinler(*coins):
  r=requests.get('https://api.coinlore.net/api/tickers/')
  coinler=r.json()
  coinler=coinler['data']
  sonuc={}
  for c in coinler:
    if c['symbol'] in coins:
      sonuc.update({c['symbol']:c['price_usd']})

  return sonuc


coinler("BTC","SOL","ETH") #{'BTC': '84414.76', 'ETH': '1611.71', 'SOL': '128.41'}
```
<b>Örnek:</b>

```python
import requests
def kopek(adet=1):
   resimler=[]
   for i in range(adet):
      r=requests.get('https://dog.ceo/api/breeds/image/random')
      veri=r.json()
      resim=veri.get('message')
      resimler.append(resim)
   return resimler

kopek(3)

'''
['https://images.dog.ceo/breeds/havanese/00100trPORTRAIT_00100_BURST20191103202017556_COVER.jpg',
 'https://images.dog.ceo/breeds/newfoundland/n02111277_6096.jpg',
 'https://images.dog.ceo/breeds/spaniel-japanese/n02085782_3021.jpg']
'''
```

<b>Örnek:</b>

```python
import xml.etree.ElementTree as et
import requests

def trendler(ulke):
  ulke=ulke.upper()
  veri=requests.get(f'https://trends.google.com/trending/rss?geo={ulke}')
  veri=veri.text
  haberler=et.fromstring(veri)
  basliklar=[]
  for haber in haberler[0]:
    if haber.tag=="item":
      for i in haber:
        if i.tag=="{https://trends.google.com/trending/rss}news_item":
          basliklar.append(i[0].text)
  return basliklar

trendler("tr")

'''
['Fenerbahçe Opet, Avrupa üçüncüsü',
 "Valencia Basket - Fenerbahçe Opet maç sonucu: 49-59 | Kadınlar EuroLeague'de üçüncülük Fenerbahçe'nin!",
 "ÇİMSA ÇBK Mersin, Avrupa'nın en büyüğü olmak için sahaya çıkıyor",
 'Talisca’dan mutlusu yok',
 'Rota yeniden oluşturuluyor: Talisca',
 'Fenerbahçe 4-1 Trabzonspor',
 'F1: McLaren’s Piastri wins Bahrain Grand Prix to spring into title frame – live reaction',
 'F1 Bahrain Grand Prix: Oscar Piastri starting on pole, with championship rivals sixth and seventh',
 'LIVE: 2025 F1 Bahrain Grand Prix',
 'F1 Bahrain GP 2025 LIVE: times, grid, results, radio & race updates',
 'LIVE COVERAGE - Formula 1 Gulf Air Bahrain Grand Prix 2025 | Formula 1®',
 'F1: McLaren’s Piastri wins Bahrain Grand Prix to spring into title frame – live reaction',
 "Göztepe galibiyeti unuttu: 1961'den bu yana bir ilk",
 "Göztepe Teknik Direktörü Stoilov: 'Hayal kırıklığı yaşıyorum!'",
 'Göztepe toparlanamıyor',
 "Trabzonspor'da Oleksandr Zubkov fırtınası! İnanılmaz performans - Trabzonspor - Spor Haberleri",
 'Danilo Sikan’ın formayı bırakmaya niyeti yok!',
 "Trabzonspor'un yıldızı formayı almak için hırs yaptı!",
 'Bandırmaspor’dan TFF’ye Stat Tepkisi: “Maçtan 3 Gün Önce Haber Verildi”',
 "STADYUM İÇİN BAKAN'LA GÖRÜŞTÜLER",
 'Boluspor’a stadyum dayatması!',
 "Trendyol Süper Lig'de 32 - 34. hafta programları açıklandı",
 "Fenerbahçe-Beşiktaş derbisinin tarihi açıklandı: Süper Lig'de 3 haftalık program belli oldu",
 'BeIN Sports tek maç satın alma var mı, ne kadar? TOD’dan FB-BJK derbisi nasıl izlenir?',
 'تشكيل مباراة ريال بيتيس ضد فياريال في الدوري الإسباني',
 'مباشر مباراة فياريال وريال بيتيس (0-0) في الدوري الإسباني 2025',
 'صراع أوروبي مشتعل... تشكيل مباراة ريال بيتيس ضد فياريال في الدوري الإسباني والقنوات الناقلة للمباراة',
 'Net Global Sivasspor Fenerbahçe | CANLI ( Trendyol Süper Lig',
 "MUHTEMEL 11'LER | Fenerbahçe Sivas deplasmanında - Fenerbahçe Haberleri",
 "Mourinho'dan sürpriz tercih: Sivasspor - Fenerbahçe maçı muhtemel 11'leri"]
'''


```

### args

<b>Örnek:</b>

```python
def toplam(*args):
  t=0
  for sayi in args:
    t=t+sayi
  return t

toplam(4,5) #9 

toplam(4,5,9) #18
```

### time sleep

<b>Örnek:</b>

```python
import time

while True:
  print("Şampiyon Beşiktaş")
  time.sleep(60)
```

## Database

```python
import sqlite3

conn=sqlite3.connect('trend.sqlite3')
c=conn.cursor()

c.execute("""CREATE TABLE IF NOT EXISTS haberler(
  baslik TEXT,
  kaynak TEXT,
  resim TEXT,
  url TEXT,
  keyword TEXT,
  trafik INTEGER,
  tarih TEXT)""")

conn.commit()


c.execute("INSERT INTO haberler VALUES(?,?,?,?,?,?,?)",("Quaresma Portoya Gitti","VOA",None,"yeniakit.com.tr","trump",1000,None))
conn.commit()

c.execute("SELECT * FROM haberler")
c.fetchall()

'''
[('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Trump Çıldırdı', 'VOA', None, 'voa.com', 'trump', 1000, None),
 ('Quaresma Portoya Gitti',
  'yeniakittt',
  None,
  'yeniakit.com.tr',
  'trump',
  1000,
  None)]
'''

c.execute("SELECT * FROM haberler WHERE url=?",('yeniakit.com.tr',))
c.fetchall()

'''
[('Quaresma Portoya Gitti',
  'VOA',
  None,
  'yeniakit.com.tr',
  'trump',
  1000,
  None)]
'''
c.execute("UPDATE haberler SET kaynak=? where url=?",('yeniakittt','yeniakit.com.tr'))
conn.commit()

c.execute("DELETE FROM haberler WHERE url=?",('yeniakit.com.tr',))
conn.commit()

```

```python
!pip install sqlitecloud

import sqlitecloud

conn=sqlitecloud.connect("sqlitecloud://cnu8afaanz.g2.sqlite.cloud:8860/chinook.sqlite?apikey=nbLJz0RAgHRxxOlUbWJFWxPGuemRQYA5dvpjnXxbBUo")

c=conn.cursor()

c.execute("CREATE TABLE IF NOT EXISTS otopark(plaka TEXT,giris TEXT)")
conn.commit()

c.execute("INSERT INTO otopark VALUES(?,?)",('06aaz816','08:45'))
conn.commit()

c.execute("SELECT * FROM otopark WHERE plaka=?",('06att816',))

sonuclar = c.fetchall()
print(f"sonuclar={sonuclar}")
if len(sonuclar)>0:
  print('zaten var')
else:
  c.execute("INSERT INTO otopark VALUES(?,?)",('06att816','08:45'))
  conn.commit()
  print('eklendi'

```
### Ödev

Proje aşağıdaki githublink'inde dir.

[https://github.com/erkan4534/trendbot/blob/main/main.py](https://github.com/erkan4534/trendbot/blob/main/main.py) 

Ayrıca aşağıdaki link'de de yayınlanmıştır.

[https://share.streamlit.io/](https://share.streamlit.io/)

```python
#Verileri çekebilme
#Verileri SqliteCloud'a aktarma
#Otomatik olarak bunları yapabilme
#Bu haberi tweet

!pip install sqlitecloud

import requests
import xml.etree.ElementTree as et
import sqlitecloud
from datetime import datetime

def trendlergetir(ulke="TR"):
  r=requests.get(f'https://trends.google.com/trending/rss?geo={ulke}')
  kod=r.status_code
  if kod==200:
    veri=r.content
    veri=et.fromstring(veri)
    trendler=[]
    for i in veri.findall('channel/item'):
      title=i[0].text
      trafik=int(i[1].text.replace("+",""))
      haberler=[]
      for etiket in i:
        if "news_item" in etiket.tag:
          newsitem={}
          newsitem['title'] = etiket[0].text
          newsitem['url'] = etiket[2].text
          newsitem['resim'] = etiket[3].text
          newsitem['kaynak'] = etiket[4].text
          haberler.append(newsitem)
      trend={}
      trend['title']=title
      trend['trafik']=trafik
      trend['haberler']=haberler
      trendler.append(trend)

    return trendler
  else:
    return False


def trendekle(title,trafik):
  conn = sqlitecloud.connect("sqlitecloud://cnu8afaanz.g2.sqlite.cloud:8860/chinook.sqlite?apikey=nbLJz0RAgHRxxOlUbWJFWxPGuemRQYA5dvpjnXxbBUo")
  c=conn.cursor()

  c.execute("SELECT rowid,* from trendler WHERE title=?",(title,))
  say=c.fetchall()
  if len(say)==0:
    simdi=str(datetime.now())
    c.execute("INSERT INTO trendler VALUES(?,?,?)",(title,trafik,simdi))
    id=c.lastrowid
    conn.commit()
    return id
  else:
    trend=say
    return trend[0][0]

def haberekle(trend,title,url,resim,kaynak):
  conn = sqlitecloud.connect("sqlitecloud://cnu8afaanz.g2.sqlite.cloud:8860/chinook.sqlite?apikey=nbLJz0RAgHRxxOlUbWJFWxPGuemRQYA5dvpjnXxbBUo")
  c=conn.cursor()

  c.execute("SELECT * FROM haberler WHERE url=?",(url,))
  say=c.fetchall()
  if len(say)==0:
    simdi=datetime.now()
    tarih=datetime.timestamp(simdi)
    c.execute("INSERT INTO haberler VALUES(?,?,?,?,?,?)",(trend,title,url,resim,kaynak,tarih))
    conn.commit()
    return True

  return False


conn = sqlitecloud.connect("sqlitecloud://cnu8afaanz.g2.sqlite.cloud:8860/chinook.sqlite?apikey=nbLJz0RAgHRxxOlUbWJFWxPGuemRQYA5dvpjnXxbBUo")
c=conn.cursor()

c.execute("CREATE TABLE IF NOT EXISTS trendler(title TEXT, trafik INTEGER,TARIH text)")
conn.commit()

c.execute("CREATE TABLE IF NOT EXISTS haberler(trend INTEGER, title TEXT,url TEXT,resim TEXT,kaynak TEXT,tarih INTEGER)")
conn.commit()

trendler = trendlergetir()
for t in trendler:
  id = trendekle(t['title'],t['trafik'])
  haberler = t['haberler']
  for h in haberler:
    haberekle(id,h['title'],h['url'],h['resim'],h['kaynak']

trendekle('test',900) #1
haberekle(1,'merhaba dünya','https://google.com','x.jpg','çağrı') #True

```

## Schedule

```python
!pip install schedule

import time
from datetime import datetime
import schedule
import requests


def selamver():
  print("Selamunaleykum")

def cuma():
  print("Hayırlı Cumalar")


def giris():
  url = "https://trendbot1.streamlit.app"
  r= requests.get(url)
  print(r.status_code)

#schedule.every(8).seconds.do(selamver)
#schedule.every().wednesday.at("16:43").do(cuma)
schedule.every(5).seconds.do(giris)

while True:
  schedule.run_pending()
  time.sleep(1)

```
## Numpy

* for döngüsü → Python seviyesinde, yavaş ve tek tek işleme yapar.
* NumPy → C seviyesinde, toplu işleme yapar ve donanımsal hızlandırmaları kullanır.

<p>Aşağıdaki örnekte numpy ve normal python'daki for döngüsü ile işlemlerin hız farkını gösteren örneği inceleyebilirsiniz.</p>

```python
import time
baslangic=time.time()
sayilar=[]
# 1'den 1 milyona kadar olan sayıların 5.kuvvetlerini ekleyin
for i in range(1,1000000):
    sayilar.append(i**10)

bitis=time.time()
sure=bitis-baslangic
print(sure)

import numpy as np
import time
baslangic=time.time()

sayilar=np.arange(1,1000000)**10
bitis=time.time()

npsure=bitis-baslangic
print(npsure)

print("oran",sure/npsure)

#0.25986385345458984
#0.00994110107421875
#oran 26.140349194167307

```

```python
skaler=np.array(1)
vektor=np.array([3,5,19,29])
matris=np.array([
    [1,3,5,7],
    [5,6,7,8],
    [10,20,3,4]
])

tensor=np.array([
    [[1,2],[3,4]],
    [[5,6],[7,8]],
    [[9,10],[11,12]]
])


tensor[0]

'''
array([[1, 2],
       [3, 4]])
'''
```
<p> <b>ndim</b> ifadesi boyutu vermektedir.</p>

```python
skaler.ndim #0

vektor.ndim #1

matris.ndim #2

tensor.ndim #3
```
![a](https://github.com/user-attachments/assets/49a44991-d28e-4ddb-8576-ae7eba6da846)

bmp'ye çevir

```python
from PIL import Image

x=Image.open('/content/a.bmp')

y=np.array(x)

y.shape #(16, 16)

```

```python
x  #  resmin kendsini basar
```

```python
for i in y:
    print(i)
```
<img width="181" alt="image" src="https://github.com/user-attachments/assets/576d7d7b-fe33-4c76-be8e-b2623e07ce0c" />

### Örnek:

<p>filtre,amerikaona,latte</p>

```python
k=np.array([[
    [30,50,100],
    [40,50,60],
    [50,60,70]],

          [
    [20,230,40],
    [5,5,5],
    [120,10,20]
          ]])
```

```python
k
```
<img width="140" alt="image" src="https://github.com/user-attachments/assets/f2839e7a-262e-44de-96db-d89abe185f97" />


### Örnek:

```python
m=np.array([
    [1,2,3,4],
    [5,6,7,8],
    [9,10,11,12],
    [13,14,15,16]
])
```
```python
m
```
<img width="119" alt="image" src="https://github.com/user-attachments/assets/0c270051-3fef-4106-9a45-b80bf9338921" />

```python
m[1,3]

# np.int64(8)
```

```python
((m[3:,1:3]*[100,150]*[0.70,0.50])-(np.array([12,12]))).sum()  #np.float64(2081.0)
```

```python
m[0]  #array([1, 2, 3, 4])
```

```python
m[0:2,0:2]


# array([[1, 2],
#       [5, 6]])
```

```python
m[2:3,1:4]  #array([[10, 11, 12]])
```

```python
m[2,1:4]  #array([10, 11, 12])
```
<b>Örnek:<b/>

```python
import numpy as np
m=np.array([[1,2,3,4],[4,5,6,7],[8,9,10,11],[78,79,80,81]])
```

```python
m
```
![image](https://github.com/user-attachments/assets/920a3289-1c49-4cd1-9a14-bc6c888d725f)

```python
m[2:,1:3]

#array([[ 9, 10],
#       [79, 80]])

```

```python
m[1:3,2:]

#array([[ 6,  7],
#       [10, 11]])

```

```python
m[1:3,2:]=np.array([[0,0],[1,1]])
```
```python
m
```
![image](https://github.com/user-attachments/assets/aec32691-4ed0-460b-961b-af46c2426c48)

```python
m*3
```
![image](https://github.com/user-attachments/assets/b0d19e3c-6ded-4119-9c61-444e67de1f4d)

```python
m+13
```
![image](https://github.com/user-attachments/assets/a64dcecc-17ad-40f0-bc48-190e442c9f29)

```python
m%5
```
![image](https://github.com/user-attachments/assets/18c6fb51-ff56-4080-9c42-c1c61454f5cc)

```python
m[0]=m[0]*5
```
```python
m
```
![image](https://github.com/user-attachments/assets/87564e80-8122-4e61-8926-ca9a3b6debf9)

```python
m==5
```
![image](https://github.com/user-attachments/assets/246d00d6-f472-40b9-8974-7f69504f640c)

<b>Örnek:</b>

![sandik](https://github.com/user-attachments/assets/597a7517-7d2e-4e7e-83e1-03c66ee8da13)

```python
import numpy as np
from PIL import Image

r=Image.open('/content/sandik.jpg')
ra=np.array(r)
y=np.where(ra>140,255,ra)
Image.fromarray(y)
```
![image](https://github.com/user-attachments/assets/fcbc250b-2a07-48cc-b720-95fe40aaafea)

<b>Örnek:</b>

```python
import numpy as np
m=np.array([[1,2,3,4],[4,5,6,7],[8,9,10,11],[78,79,80,81]])
```
```python
m
```
![image](https://github.com/user-attachments/assets/42ac54e0-0c0f-4be2-aec4-5d68a5b4fc3a)

```python
np.where(m%2==0,0,100)
```
![image](https://github.com/user-attachments/assets/e2b11085-c15f-402d-81c4-5d7d0e80d215)

### pi
```python
import numpy as np
np.pi #3.141592653589793
```
### e
```python
import numpy as np
np.e #2.718281828459045
```
### sin
```python
import numpy as np
np.sin(np.deg2rad(30)) #np.float64(0.49999999999999994)
```
### dtype
```python
import numpy as np
m=np.array([[1,2,3,4],[4,5,6,7],[8,9,10,11],[78,79,80,81]])

m.dtype #dtype('int64')
```
### astype
```python
import numpy as np
m=np.array([[1,2,3,4],[4,5,6,7],[8,9,10,11],[78,79,80,81]])
```
```python
m.astype("float128")
```
![image](https://github.com/user-attachments/assets/a7d2411b-c98a-4206-8a6a-f6d14b6cb560)

```python
m.astype("float16")
```
![image](https://github.com/user-attachments/assets/7ac5056c-ce15-4142-ae86-ad6edd6c66e8)

### array-dtype

```python
import numpy as np
x=np.array(10**99,dtype="float16")
```
```python
x #array(inf, dtype=float16)
```
```python
x.dtype  #dtype('float16')
```
<b>Örnek:</b>

```python
import numpy as np
z=np.array(["1992-04-23","2003-03-18"],dtype=np.datetime64)
```
```python
z[0]-z[1] #np.timedelta64(-3981,'D')
```
```python
np.arange("1992-04-23","2003-03-18",dtype=np.datetime64)
```
![image](https://github.com/user-attachments/assets/e988f258-d187-4723-bdab-10b38168228b)

```python
np.arange(0,10) #array([0, 1, 2, 3, 4, 5, 6, 7, 8, 9])
```
```python
np.datetime64("1992-04-23T09:20:00").astype("float32") #np.float32(704020800.0)
```
```python
np.array((-512)**0.5,np.complex128) #array(1.38552969e-15+22.627417j)
```
### min

```python
import numpy as np
m=np.array([[5, 10, 15, 20],[ 4,  5,  0,  0],[ 8,  9,  1,  1],[78, 79, 80, 81]])
```
```python
np.min(m) #np.int64(0)
```
### max

```python
import numpy as np
m=np.array([[5, 10, 15, 20],[ 4,  5,  0,  0],[ 8,  9,  1,  1],[78, 79, 80, 81]])
```
```python
np.max(m) #np.int64(81)
```
### std (standart sapma)

```python
import numpy as np
m=np.array([[5, 10, 15, 20],[ 4,  5,  0,  0],[ 8,  9,  1,  1],[78, 79, 80, 81]])
```
```python
np.std(m) #np.float64(32.038063299768915)
```
### mean (ortalama)
```python
import numpy as np
m=np.array([[5, 10, 15, 20],[ 4,  5,  0,  0],[ 8,  9,  1,  1],[78, 79, 80, 81]])
```
```python
np.mean(m) #np.float64(24.75)
```
### Sum
```python
import numpy as np
m=np.array([[5, 10, 15, 20],[ 4,  5,  0,  0],[ 8,  9,  1,  1],[78, 79, 80, 81]])
```
```python
np.sum(m) np.int64(396)
```

### <b>Örnek:</b>

<b>2 Filtre Kahve +2 Tatlı == 700</b><br/>
<b>3 kahve + 2 Tatlı =850</b>

```python
import numpy as np

x=[[2,2],[3,2]]
y=[700,850]

s=np.linalg.solve(x,y) #lineer denklem sistemi çözümü
```

```python
s #array([150., 200.])
```

```python
(s[0]*10) + (s[1]*2) #np.float64(1899.9999999999998)
```

### linspace (Belirtilen aralıklarda eşit sayıda sayı üretme)

<p>3 Kahve + 2 Tatlı + 2 Çay =1050</p></br>
<p>2 Kahve + 1 Tatlı= 400</p></br>
<p>1kahve  + 1 tatlı + 1 çay =450</p>

```python
import numpy as np

np.linspace(2,20,12) #Belirtilen aralıkta (2 ile 20 arasında), eşit aralıklı olarak 12 sayı üretir,2 ve 20 dahil.
```
![image](https://github.com/user-attachments/assets/0c53ce78-2b6d-46c3-8766-9fc336a28256)

### save (binary olarak kaydetme)

```python
import numpy as np
m=np.array([[5, 10, 15, 20],[ 4,  5,  0,  0],[ 8,  9,  1,  1],[78, 79, 80, 81]])

np.save('test.npy',m)
```
### savez_compressed (sıkıştırma işlemi)

```python
import numpy as np
m=np.array([[5, 10, 15, 20],[ 4,  5,  0,  0],[ 8,  9,  1,  1],[78, 79, 80, 81]])
```
```python
np.savez_compressed('test.npz',m)
```

### load (sıkıştırılan dosyayı açma işlemi)
```python
np.load('test.npy')
```
![image](https://github.com/user-attachments/assets/c430502a-3b40-4ebf-a15c-7dbc5ca6fe6a)

```python
np.load('test.npz')['arr_0']
```
![image](https://github.com/user-attachments/assets/46231d83-4964-4fe5-aa40-18bf0fea18d2)

### datetime and today

```python
from datetime import date

bugun=date.today()

```
```python
bugun
```
<img width="160" alt="image" src="https://github.com/user-attachments/assets/d122baa2-13e7-44df-9512-f031cfc95fa2" />


## Pandas

```python
import pandas as pd  #pandas veri analizi kütüphanesisidir
import numpy as np

pd.read_csv('/content/2021-2022 NBA Player Stats - Playoffs.csv',encoding="latin-1",delimiter=";")

```

<img width="326" alt="image" src="https://github.com/user-attachments/assets/9f9149f4-7f4b-4630-a882-efbb2c4c400d" />

[2021-2022 NBA Player Stats - Playoffs.csv](https://github.com/user-attachments/files/19980482/2021-2022 NBA Player Stats - Playoffs.csv)

```python
pd.read_excel('/content/ibb-meclis-uye-dalm.03.2025.xlsx')
```

<img width="349" alt="image" src="https://github.com/user-attachments/assets/f24f0bf8-6a41-4321-b70b-3838e0fa8396" />

```python
pd.read_json('https://raw.githubusercontent.com/mmcloughlin/starbucks/refs/heads/master/locations.json')
```

<img width="239" alt="image" src="https://github.com/user-attachments/assets/7c57d533-9d98-4dc5-be5a-f28e580c4282" />

```python
pd.read_xml("https://www.tcmb.gov.tr/kurlar/today.xml")
```

<img width="509" alt="image" src="https://github.com/user-attachments/assets/41b830a8-53ed-4259-9e2a-276d01ae8791" />

```python
df=pd.read_html('https://tr.wikipedia.org/wiki/%C3%9Clkelerin_do%C4%9Furganl%C4%B1k_oran%C4%B1na_g%C3%B6re_s%C4%B1ralan%C4%B1%C5%9F%C4%B1')[0]
df.to_excel('dogum.xlsx')
```
## Pandas Function

[1000_ml_jobs_us.csv](https://github.com/user-attachments/files/20279167/1000_ml_jobs_us.csv)

```python
import pandas as pd
import numpy as np

df=pd.read_csv('/content/1000_ml_jobs_us.csv')
```
### head
```python
df.head()
```
![image](https://github.com/user-attachments/assets/43f3650e-51af-40a2-bd53-fde7ad850592)

### shape
```python
df.shape #(997, 10)
```
### len
```python
len(df) #997
```
### size
```python
df.size #9970
```
### unique
```python
df['seniority_level'].unique()  #array(['Internship', 'Mid-Senior level', 'Entry level', 'Not Applicable','Associate', nan, 'Executive', 'Director'], dtype=object)
```
### value_counts
```python
df['seniority_level'].value_counts()
```
![image](https://github.com/user-attachments/assets/26c6651f-8d75-4919-af3e-5b58164ad157)

### values

```python
df['job_description_text'].values[0] #listenin birinci elemanını alır.
```

<img width="887" alt="image" src="https://github.com/user-attachments/assets/24337716-fd12-4dc6-a3ad-4046ad756be1" />

### contains

```python
df['job_description_text'].str.contains("$") #dolar işareti içeren text'leri yakalar
```

<img width="137" alt="image" src="https://github.com/user-attachments/assets/327ee041-b9b0-4920-986e-110e1258de32" />

### isnumeric

```python
x=df['job_description_text'].values[2]

y=x.split(" ")
sonuc=[]
for i in y:
  if i[0]=="$" and i[1].isnumeric():
    sonuc.append(i)

s="-".join(sonuc)

s
```

### apply

```python
def getprice(cell):
  x=str(cell)
  y=x.split(" ")
  sonuc=[]
  for i in y:
    if len(i)>1:
      if i[0]=="$" and i[1].isnumeric():
        sonuc.append(i)
  s="-".join(sonuc)
  return s

df["salary"]=df["job_description_text"].apply(getprice) #job_description_text den gelen listeyi alır tek tek apply metodu ile getPrie medodunu çağrır sonrasında bu liste için yeni bir salary kolonu açar.

df.head()
```
<img width="924" alt="image" src="https://github.com/user-attachments/assets/b44cfd35-c394-45e9-9d63-c4627f316e18" />

### lower
```python
def gettech(cell):
  teknolojiler= ["python","c++","pandas","numpy","sql"]
  sonuc=[]
  for t in teknolojiler:
    if t in str(cell).lower():
      sonuc.append(t)

  return ",".join(sonuc)

df["tech"]=df['job_description_text'].apply(gettech)

df.head()
```
<img width="899" alt="image" src="https://github.com/user-attachments/assets/cf300ab7-4f3a-4e2b-8aa2-a253da4fc9e2" />

```python
df['tech'].value_counts().head(10)
```

<img width="176" alt="image" src="https://github.com/user-attachments/assets/6b329e80-10a7-437d-b35d-71598b6d16fa" />

### flatten
```python
list(df['tech'].str.split(",",expand=True).values.flatten()).count("python") #752

#tech kolonu string'e çevriliyor, sonra split ile ayrılıyor. values ile NumPy dizisine dönüştürülüyor, ardından flatten ile düzleştirilerek tek boyutlu hale geliyor. Sonra list ile Python listesine dönüştürülüyor ve count ile "python" kelimesinin kaç kez geçtiği sayılıyor.

```
```python
x = np.array([[1,2,3],[4,5,6],[7,8,9]])

x.flatten()  #array([1, 2, 3, 4, 5, 6, 7, 8, 9])
```

### iloc
```python
df['tech'].iloc[992]  #python,c++

#992. index deki değeri verir
```

<p><b>iloc[0]</b>  İlk satırı Pandas Series olarak döner.</p>

<p><b>iloc[:1]</b> İlk satırı Pandas DataFrame olarak döner.iloc[0:1] ifadesi eşdeğerdir.</p>

```python
import yfinance as yf #pip install yfinance

btc=yf.download('BTC-USD','2002-01-01','2025-05-12',multi_level_index=False)
print(type(btc.loc['2020-03-27']))      # pandas.Series
print(type(btc.loc[['2020-03-27']]))    # pandas.DataFrame
```


### date_range

```python
import pandas as pd
import numpy as np

pd.read_xml("https://www.tcmb.gov.tr/kurlar/202102/15022021.xml")
```
<img width="875" alt="image" src="https://github.com/user-attachments/assets/518f72fc-4453-4801-b82a-ba1b3645c1b9" />

```python
a=pd.date_range(start='1/1/2018', end = '7/05/2025',freq='D')

yillar =a.year.astype('str')

aylar=a.month.astype('str')

aylar=np.where(aylar.str.len()==1,'0'+aylar,aylar)

yillar + aylar
```

<img width="417" alt="image" src="https://github.com/user-attachments/assets/2276a362-89bd-484b-b59a-65f5bacc5659" />

<b>Örnek:</b>

```python
import pandas as pd
import numpy as np

df= pd.read_json('https://raw.githubusercontent.com/mmcloughlin/starbucks/refs/heads/master/locations.json')

df.head()
```

<img width="383" alt="image" src="https://github.com/user-attachments/assets/a86e5d01-b9d8-4fd0-b3d6-6725f173574c" />

```python
df.shape #(25134, 6)
```

```python
df['city'].value_counts()[:20]
```

<img width="79" alt="image" src="https://github.com/user-attachments/assets/14b10a1a-332c-4ef3-9faa-9947a44fa0ae" />

### to_excel

```python
df[df['city']=='Ankara'].to_excel('ankara_sb.xlsx')
```

```python
df06 = df[df['city']=='Ankara']

len(df06) #41
```
### to_xml

```python
f1 = df['city']=='Istanbul'
f2 = df['name']!='Starbucks'

df[f1 & f2].to_xml('istfran.xml')

```

```python
#40.989165, 29.023859

df['me_lon']=29.023859
df['me_lat']=40.989165

```

```python
df.info()
```

<img width="250" alt="image" src="https://github.com/user-attachments/assets/9519af10-9d3e-4a9f-8118-eb55862b8571" />

```python
df['mesafe']=(((df['longitude']-df['me_lon'])**2)+((df['latitude']-df['me_lat'])**2))**0.5

df['mesafe']=df['mesafe']*101
```
### sort_values

```python
df.sort_values(by='mesafe')
```
<img width="619" alt="image" src="https://github.com/user-attachments/assets/c8f87d04-bccb-45a0-8025-47889dbeb64a" />

```python
df.sort_values(by='mesafe', ascending=False)
```
<img width="619" alt="image" src="https://github.com/user-attachments/assets/1df1a1d4-7902-4cd9-ab3c-33b1c8d0a383" />

### Folium

```python
import folium

me_lon=29.023859 #boylamım
me_lat=40.989165 #enlemim

m=folium.Map((me_lat,me_lon)) #bulunduğum yeri açsın
folium.Circle(location=[me_lat,me_lon],radius=10000).add_to(m) # bulunduğum yerden daire çizer

e5=df.sort_values(by="mesafe").head(5) #en yakın 5 sb

for i in range(5): #her birini haritaya ekliyorum
  folium.Marker(location=e5[['latitude','longitude']].iloc[i]).add_to(m)

m
```
<img width="640" alt="image" src="https://github.com/user-attachments/assets/c6413231-3f09-4d69-abbb-9afe8fb0b5cc" />

```python
from folium import plugins

h=folium.Map((me_lat,me_lon))

plugins.MarkerCluster(df[['latitude','longitude']]).add_to(h)
```

<img width="634" alt="image" src="https://github.com/user-attachments/assets/61693af9-c5ee-445b-9791-c8432b6c9997" />

### yfinance

pip install yfinance

```python
import yfinance as yf

bim=yf.download('BIMAS.IS','2002-01-01','2025-05-12',multi_level_index=False)
tur=yf.download('TRY=X','2002-01-01','2025-05-12',multi_level_index=False)
tes=yf.download('TSLA','2002-01-01','2025-05-12',multi_level_index=False)
btc=yf.download('BTC-USD','2002-01-01','2025-05-12',multi_level_index=False)
gld=yf.download('GC=F','2002-01-01','2025-05-12',multi_level_index=False)

gld
```
<img width="406" alt="image" src="https://github.com/user-attachments/assets/ec93852f-893b-4fc5-8c65-ea133057af89" />

```python
gld.index
```
<img width="452" alt="image" src="https://github.com/user-attachments/assets/5ce85d60-a0f9-4723-bf96-926ebe8c8b22" />

```python
mind=gld.index.min()
maxd=gld.index.max()
```

```python
mind
```
<img width="196" alt="image" src="https://github.com/user-attachments/assets/b8ac2e53-b985-4d81-936d-02a07a29a636" />

```python
maxd
```
<img width="191" alt="image" src="https://github.com/user-attachments/assets/26b3a990-c049-4f3d-8e44-9a62e7a21e01" />



### Yatırım araçlarının yıllara göre dağılım uygulaması

```python
import pandas as pd
import streamlit as st
import sqlite3
import yfinance as yf

st.markdown(
    """
     <style>
       .appview-container{
        background-color:deeppink!important
       }
     </style>
    """,unsafe_allow_html=True
)

conn = sqlite3.connect('yusuf.db')
c=conn.cursor()

c.execute("CREATE TABLE IF NOT EXISTS arac(isim TEXT,kod TEXT UNIQUE)")
conn.commit()

def aracEkle(isim,kod):
    conn=sqlite3.connect('yusuf.db')
    c=conn.cursor()
    c.execute("INSERT OR IGNORE INTO arac VALUES(?,?)",(isim,kod))
    conn.commit()

def araclar(isim=False,kod=False):
    conn = sqlite3.connect('yusuf.db')
    c = conn.cursor()
    c.execute("SELECT * FROM arac")
    veri=c.fetchall()
    df=pd.DataFrame(veri,columns=['isim','kod'])
    if isim:
        return df['isim'].values
    elif kod:
        return df['kod'].values
    return df

def aracfiyatlar(isimler,tarih,para):
    conn = sqlite3.connect('yusuf.db')
    c = conn.cursor()
    kodlar=[]
    for i in isimler:
        c.execute("SELECT kod FROM arac WHERE isim=?",(i,))
        kodlar.append(c.fetchone()[0])

    fiyatlar=[]
    for k in kodlar:
        sonuc=yf.download(k,tarih,multi_level_index=False)
        f1=list(sonuc['Close'])[0]
        f2=list(sonuc['Close'])[-1]
        fiyatlar.append(f2/f1*para)

    return isimler,fiyatlar



with st.sidebar.form('aracekle',clear_on_submit=True):
    isim=st.text_input("Yatırım Aracı İsmi")
    kod = st.text_input("Yatırım Aracı Kodu")
    btn = st.form_submit_button("Ekle")

    if btn:
        aracEkle(isim, kod)
        st.success("Başarılı Bir Şekilde Eklendi")

st.sidebar.table(araclar())


isimler=st.multiselect("Yatırım Aracı Seç",list(araclar(isim=True)))
starih=st.date_input("Yatırım Başlangıç Tarihi")
para=st.number_input("Ne kadar Yatırdın",value=100)

s=aracfiyatlar(isimler,starih,para)

st.write(s)

#for a,b in s:
#    st.write(a,b)
```

<img width="1265" alt="image" src="https://github.com/user-attachments/assets/24459da4-e10b-4aae-9805-9c8996f59589" />

### Tcmb ye göre kurların dağılımı

Not:Uygulamada bazı hatalar var 

```python
import pandas as pd
import numpy as np
import requests
import time

dates=pd.date_range('2002-01-01','2025-05-12')

df=pd.read_xml("https://www.tcmb.gov.tr/kurlar/202403/21032024.xml")
df= df[['Kod','ForexBuying']]
df=pd.DataFrame(columns=df['Kod'],index=dates)

for d in dates:
    gun=str(d.day)
    ay=str(d.month)
    yil=str(d.year)

    if len(gun)==1:
      gun="0"+gun

    if len(ay)==1:
      ay="0"+ay

    url=f"https://www.tcmb.gov.tr/kurlar/{yil}{ay}/{gun}{ay}{yil}.xml"
    r = requests.get(url)

    if r.status_code==200:
      try:
        gundf=pd.read_xml(url)
        df.loc[d]=gundf['ForexBuying'].values
        time.sleep(0.1)
      except:
        pass
```
### Pandas Function 2

<b>Örnek:</b> Aşağıdaki foksiyonlar aşağıdaki kaggle link'indeki dataya göre yapılmıştır.

https://www.kaggle.com/code/erkanyildirim/notebook548b24d3bb/edit/run/237084485

```python
df=pd.read_csv('/kaggle/input/imdb-top-250-lists-1996-2020/imdbTop250.csv')
df.head()
```
<img width="773" alt="image" src="https://github.com/user-attachments/assets/11c8057d-43aa-4b48-bccd-c1e6790b31f5" />


#### tail
<p>Son dört kaydı getirir.</p>

```python
df.tail(4) 
```

#### sample
<p>DataFrame'den rastgele 7 satır seçer ve döndürür.</p>

```python
df.sample(7) 
```

#### columns 
<p>DataFrame'deki tüm sütun adlarını verir.</p>

```python
df.columns 
```
<img width="476" alt="image" src="https://github.com/user-attachments/assets/dd75e0ea-cc69-4625-a6e5-19360f56ab10" />

#### values
<p>Pandas DataFrame'deki verileri NumPy dizisi (array) olarak verir.</p>

```python
df.values 
```
<img width="394" alt="image" src="https://github.com/user-attachments/assets/2461f4e7-9972-462b-bdb5-136923831cf0" />

#### index
<p>Pandas DataFrame'deki satırların indeks (index) bilgisini verir.</p>

```python
df.index
```
<img width="254" alt="image" src="https://github.com/user-attachments/assets/7d5bcbee-4363-4e3e-b5c7-bbe6c567b12f" />

#### DataFrame deki belirli sütünları alma

```python
df2= df[["Title","Date","Rating","Votes","Gross","Director"]]
df2.head()
```
<img width="428" alt="image" src="https://github.com/user-attachments/assets/edcec7d7-7f5a-475b-b208-1c3cede0b352" />

#### iloc
<p>DataFrame'deki 5. satırdan başlayıp 12. satıra kadar olan (12 dahil değil) satırları konuma (index sırasına) göre döndürür.</p>

```python
df.iloc[5:12]
```
<img width="796" alt="image" src="https://github.com/user-attachments/assets/6f617256-e74f-4662-9939-ea4ac0280f56" />

#### loc
<p>pandas DataFrame'den etiketlere (index değerlerine) göre 4000 ile 5000 arasındaki satırları getirir. Bu aralıkta hem başlangıç hem bitiş dahil edilir.</p>

```python
df.loc[4000:5000]
```

#### filtre
<p>DataFrame içinde "Director" sütununda "Quentin Tarantino" olan satırları filtreleyip qt adlı yeni bir DataFrame'e atar.</p>

```python
filtre=df['Director']=="Quentin Tarantino"
qt = df[filtre]
```
<p>Bu satır, bir boolean seri oluşturur.</p>
<p>Örnek: [False, True, False, True, ...] şeklinde olur.</p>
<p>qt = df[filtre] Bu satır, True olan satırları seçer ve yeni bir DataFrame (qt) oluşturur.</p>

```python
df2007 = df[df['Date']==2003]
df2007['Title'].unique()
```

```python
df[(df['Date'] >= 2003) & (df['Date'] <= 2010)]
```

#### unique

<p>Aynı ismi taşıyan filmleri sadece bir kez döndürür.Çıktı NumPy array olur.</p>

```python
qt['Title'].unique()
```

#### value_counts

<p>Quentin Tarantino'nun yönettiği filmler arasında hangi filmin kaç kez geçtiğini (kaç satırda yer aldığını) gösterir.</p>

```python
qt['Title'].value_counts()
```

#### lower

DataFrame'indeki "Title" sütunundaki tüm metinleri küçük harfe çevirir.

```python
df['Title'].str.lower()
```

#### contains

<p>DataFrame'indeki "Title" sütununda "Love" kelimesi geçen tüm satırları filtreleyip döndürür.</p>

```python
df[df['Title'].str.contains('Love')].shape
```
#### sort_values

<p>DataFrame'i sıralamak için kullanılır.</p>

```python
f1 = df['Date']>2005
f2 = df['Date']<2010

df[f1&f2].sort_values(by=['Rating','Gross'],ascending=False)
```

### pyplot

```python
import numpy as np
import pandas as pd
import matplotlib.pyplot as plt

df=pd.read_json('https://raw.githubusercontent.com/mmcloughlin/starbucks/refs/heads/master/locations.json')

```

```python
df.head()
```

<img width="422" alt="image" src="https://github.com/user-attachments/assets/8c7ac23a-9d6b-4bc1-bcce-ec6817af60e4" />

```python
with plt.xkcd():
    vc=df['country'].value_counts()
    vc=vc.iloc[:10]
    plt.style.use("ggplot")
    plt.figure(figsize=(16,6))

    renkler=(["grey"]*8)+["red"]+["grey"]

    plt.bar(vc.index,vc.values,color=renkler)
    plt.title("Ülkelerdeki Starbucks Sayısı")
    plt.xlabel("Ülke")
    plt.ylabel("Starbucks Sayısı")
    plt.savefig("starbucks.png")
    plt.show()
```

<img width="1126" alt="image" src="https://github.com/user-attachments/assets/db652f8e-7cef-4286-b1d1-8d0aaa22b52b" />


```python
df=pd.read_html('https://tr.wikipedia.org/wiki/%C3%9Clkelerin_do%C4%9Furganl%C4%B1k_oran%C4%B1na_g%C3%B6re_s%C4%B1ralan%C4%B1%C5%9F%C4%B1')[0]

#read_html web sitesindeki table'ları DataFrame olarak listeler.

```
```python
df.info()
```
<img width="314" alt="image" src="https://github.com/user-attachments/assets/a8b76f42-fa51-4fb5-83f2-117d638f8dfa" />

```python
df
```
<img width="607" alt="image" src="https://github.com/user-attachments/assets/9e991dfa-3307-4729-988f-4e3a907e4120" />

```python
df.columns=["sira","ulke","2000","2008"] #columns ile kolon adları değiştirilir
```

```python
vc = df['2008'].value_counts()
print(vc.to_string())
```

<img width="218" alt="image" src="https://github.com/user-attachments/assets/59a05764-87a0-4db1-9dec-41b57b684212" />

```python
df['2000']=df['2000'].str.replace("-","0")
df['2008']=df['2008'].str.replace("-","0")

df['2000']=df['2000'].str.replace("[kaynak belirtilmeli]","")
df['2008']=df['2008'].str.replace("[kaynak belirtilmeli]","")

df['2000']=df['2000'].str.replace(" (2004)","")
df['2008']=df['2008'].str.replace(" (2004)","")

df['2000']=df['2000'].str.replace(" (2005)","")
df['2008']=df['2008'].str.replace(" (2005)","")

df['2000']=df['2000'].str.replace(" (in 2004)","")
df['2008']=df['2008'].str.replace(" (in 2004)","")

df[['2000','2008']]=df[['2000','2008']].astype("float32") #2000 ve 2008 sütünlarını float32 ye çevirir.

df['fark']=(df['2008']-df['2000'])/df['2008']*100

df['mutlak']=df['fark'].abs() #mutlak değer.

df=df[(df['2000']!=0) & (df['2008']!=0)]
```

```python
df
```

<img width="359" alt="image" src="https://github.com/user-attachments/assets/bd380b7f-0bad-4b7e-9dbc-694fdaca7213" />

```python
df=df.sort_values(by="mutlak",ascending=False)

s=df.sample(15)

plt.style.use("ggplot")
plt.figure(figsize=(16,6))
plt.bar(s['ulke'],s['fark'])
plt.xticks(rotation=60)
plt.show()
```

<img width="783" alt="image" src="https://github.com/user-attachments/assets/7c1d335d-0f8b-4c96-b43d-86fa096d2af1" />

<b>Örnek:</b>

https://www.kaggle.com/code/erkanyildirim/notebook937b44d23b/edit

```python
df= pd.read_csv("/kaggle/input/avocado-prices/avocado.csv")
df.head()
```
<img width="788" alt="image" src="https://github.com/user-attachments/assets/d7b2f913-32b2-4909-8ba6-f8247380e607" />

```python
dfc=df[(df['type']=="conventional") & (df['region']=="Albany")]
dfc=df[(df['type']=="conventional") & (df['region']=="Atlanta")]
```

```python
plt.plot(dfc['Date'],dfc['AveragePrice'])
plt.show()
```
<img width="407" alt="image" src="https://github.com/user-attachments/assets/0ce147a5-f066-46f2-934a-b5a1b7bf500b" />

```python
df['Date']=pd.to_datetime(df['Date'])
dfc['Date']=pd.to_datetime(dfc['Date'])
```

```python
plt.plot(dfc['Date'],dfc['AveragePrice'])
plt.show()
```

<img width="397" alt="image" src="https://github.com/user-attachments/assets/53879375-7837-4c40-a3b2-4e842c87eb1d" />

```python
df.groupby(by="year").mean(numeric_only=True) #Yıllara göre gruplayıp ortalamasını verir.
```
<img width="682" alt="image" src="https://github.com/user-attachments/assets/a503f44d-e622-47a4-a3ef-7762634a18d7" />

```python
dfgr=df.groupby(by="year").mean(numeric_only=True)
plt.plot(dfgr.index,dfgr['AveragePrice'])
```

<img width="397" alt="image" src="https://github.com/user-attachments/assets/b4492952-0ed7-4256-937c-379eafd02efa" />

<p>Date sütununu kullanarak her ayın son gününe göre gruplar.(ME: Month End)</p>

```python
df.groupby(pd.Grouper(key="Date", freq="ME")).mean(numeric_only=True) 
```

<p>Date sütununu kullanarak,3 aylık periyotlarla (her 3 ayın son günü) gruplar,Her periyot için sayısal sütunların ortalamasını alır.</p>

```python
df.groupby(pd.Grouper(key="Date",freq="3ME")).mean(numeric_only=True)
```
<img width="653" alt="image" src="https://github.com/user-attachments/assets/1a9f7541-f6bd-485d-b27f-7afcea8c77a4" />

### missingno

<b>Örnek:</b>

https://www.kaggle.com/code/erkanyildirim/turkey-company

<b>!pip install missingno</b>

```python
import numpy as np 
import pandas as pd 
import missingno as msn

df=pd.read_csv('/kaggle/input/bigpicture-company-dataset/companies-2023-q4-sm.csv')
df.head(30)
```
<img width="389" alt="image" src="https://github.com/user-attachments/assets/7d7e40a0-455e-4a8f-9a53-2a076671e0a2" />

```python
df.shape #(17154017, 10)
```
```python
msn.bar(df)
```
<img width="398" alt="image" src="https://github.com/user-attachments/assets/3a4bc0e6-e893-45c3-831d-2a6dccfd3008" />

```python
msn.matrix(df)
```
<img width="380" alt="image" src="https://github.com/user-attachments/assets/3c152a80-3202-4a41-9038-b597c05e38bf" />

```python
msn.heatmap(df)
```
<img width="386" alt="image" src="https://github.com/user-attachments/assets/02118bd3-b771-47a8-a9b1-82cd2c271bb7" />

#### strip

<p>String'in önündeki ve sonunda boşlukları temizler</p>

```python
tr = df[df['country_code'].str.strip().str.upper() == 'TR']
tr['city'].value_counts()
```
<img width="159" alt="image" src="https://github.com/user-attachments/assets/c85a804b-7715-4c7e-beac-df5b2511a1a6" />


#### to_csv

<p>to_csv fonksiyonu datayı cvs olarka kaydetmeye yarar.</p>

```python
tr.to_csv('tr.company.csv')
```

#### to_excel

<p>to_excel fonksiyonu datayı excel olarka kaydetmeye yarar.</p>

```python
tr.to_excel('tr.company.csv')
```
### pie

https://www.kaggle.com/code/erkanyildirim/pie-chart-for-restorant

```python
import numpy as np 
import pandas as pd
import matplotlib.pyplot as plt

df=pd.read_csv('/kaggle/input/global-street-food-dataset/global_street_food.csv')
```

```python
df
```
<img width="401" alt="image" src="https://github.com/user-attachments/assets/fb745be0-6863-4560-a0c1-ea93cb8750f1" />

```python
ulkeler=df['Country'].value_counts()
```

```python
ulkeler.values
```

<img width="293" alt="image" src="https://github.com/user-attachments/assets/97ff929f-adaf-40e5-97be-f806f818b0a0" />

```python
ulkeler.index
```
<img width="286" alt="image" src="https://github.com/user-attachments/assets/91e12b72-bc06-49f4-b57c-cd62e54f193d" />

```python
plt.figure(figsize=(16,16))
plt.pie(ulkeler.values,labels=ulkeler.index,autopct='%1.1f%%')
plt.show()
```

<img width="323" alt="image" src="https://github.com/user-attachments/assets/23c7b9df-9117-4cc0-ad13-9fad64ff6b41" />

```python
plt.figure(figsize=(16,16))
plt.pie(ulkeler.values,labels=ulkeler.index,autopct='%1.1f%%',explode=[0,0,0,0,0.2,0,0,0,0,0,0])
plt.show()
```

<img width="332" alt="image" src="https://github.com/user-attachments/assets/f70d4bdb-c4fa-449e-a097-9955c3f971fd" />

<p>Pie için bir başka örnek aşağıdaki link den görebilirsiniz.</p>

[https://www.kaggle.com/code/erkanyildirim/himalayan-pie-charts](https://www.kaggle.com/code/erkanyildirim/himalayan-pie-charts)

### LinearRegression

https://www.kaggle.com/code/erkanyildirim/student-predict-linearregressi

```python
import numpy as np 
import pandas as pd
import matplotlib.pyplot as plt

from sklearn.linear_model import LinearRegression
```

```python
df=pd.read_csv('/kaggle/input/student-score-suitable-for-linear-regression/rounded_hours_student_scores.csv')
```

```python
df
```

<img width="139" alt="image" src="https://github.com/user-attachments/assets/cc6ff6f9-6c45-4c87-9eba-2bbd88568a11" />

```python
plt.scatter(df['Hours'],df['Scores'])
```

<img width="281" alt="image" src="https://github.com/user-attachments/assets/485c2f95-034a-423f-8408-26331e7cac41" />

```python
#y=ax+b  ---------->y
#y= a.x + a1.x+a2.x+b

lr=LinearRegression()
y = df['Scores']  #bağımlı değişken, tahmin etmek istediğimiz değişken,y bir vektördür.
x = df[['Hours']] #bağımsız değişken , x feature'lardır, y'yi etkileyen özelliklerdir.X bir çok değer olduğu içim matrisdir.

model=lr.fit(x,y)
#fit ogrenmek demektir.

model.predict([[5]])
```

```python
model.score(x,y) #0.6374231952355651
```

```python
df['tahmin']=model.predict(df[['Hours']])
df
```
<img width="106" alt="image" src="https://github.com/user-attachments/assets/041f4ac3-0561-4b7c-8c9d-a81d67c94d91" />

```python
plt.figure(figsize=(16,6))
plt.style.use("fivethirtyeight")
plt.scatter(df['Hours'],df['Scores'])
plt.plot(df['Hours'],df['tahmin'])
plt.xlabel("Çalışma Saati")
plt.ylabel("Puan")
plt.show()
```

<img width="620" alt="image" src="https://github.com/user-attachments/assets/fece3d53-9ec9-4819-acdd-0b3126459c1b" />

<b>Örnek:</b>

[https://www.kaggle.com/code/erkanyildirim/audi-a1-price](https://www.kaggle.com/code/erkanyildirim/audi-a1-price)

```python
import numpy as np # linear algebra
import pandas as pd # data processing, CSV file I/O (e.g. pd.read_csv)
from sklearn.linear_model import LinearRegression

df= pd.read_csv('/kaggle/input/audi-a1-listings/Audi_A1_listings.csv')
df=df[['Year','Mileage(miles)','Engine','PS','Number_of_Owners','Price(£)']]
df['Engine']=df['Engine'].str.replace("L","")
df['Engine']=pd.to_numeric(df['Engine'])
df.columns=["yil","mil","motor","beygir","sahip","fiyat"]

```

```python
df.sample()
```
<img width="313" alt="image" src="https://github.com/user-attachments/assets/08a193d7-b2bd-4ffb-8690-45f3547b18f3" />

```python
y=df['fiyat']
x=df.drop(columns=['fiyat'])
```

```python
x
```

<img width="268" alt="image" src="https://github.com/user-attachments/assets/0094c2e1-7363-45dc-8f73-b5c73348ecac" />

```python
lr = LinearRegression()
model= lr.fit(x,y)
model.score(x,y) #0.8853263831936202
```

```python
model.predict([[2021,20000,1.0,95,1]]) #array([20500.52013234])
```

<p><b>model.coef_</b> dizisi 𝑎𝑖 katsayılarınızı (slope’ları) tutar.
<p><b>model.intercept_</b> ise sabit terimi b verir.

<p>Regresyonda tahmin formülünüz:</b>

<img width="219" alt="image" src="https://github.com/user-attachments/assets/25bbab69-3534-4d60-84c6-3a9e930e4c75" />

```python
model.coef_
```

<img width="455" alt="image" src="https://github.com/user-attachments/assets/028d87f2-26f2-4799-a312-3a3b59c37bb6" />

```python
(model.coef_*np.array([2021,20000,1.0,95,1])).sum()+model.intercept_  #20500.520132342353
```

```python
model.intercept_  #-3006215.705272692
```

#### OneHotEncoder

[https://www.kaggle.com/code/erkanyildirim/fiat-egea-fiyat](https://www.kaggle.com/code/erkanyildirim/fiat-egea-fiyat)

<p>get_dummies kategoril sütünları 1,0 (true,false)'a çevirir.OneHotEncoder da 1,0'a çevirir.
Ama OneHotEncoder hatırlıyor neyi nasıl çevirdiğini, bir daha bir değer gelirse onu yerinize çevirir.
Yani bir daha fiat agea gelirse yerine kendisi çevirir.</p>

<b>Not:</b> Sayısal olmayan veriler yapay zeka modeline giremez, bu yüzden get_dummies ve OneHotEncoder ile kategorik veriler sayısal verilere dönüştürülür.

```python
import numpy as np 
import pandas as pd 
from sklearn.linear_model import LinearRegression
from sklearn.preprocessing import OneHotEncoder
```

```python
df=pd.read_csv('/kaggle/input/car-price-turkiye-fiat-egea-2-el-fiyatlar/fiategea.csv')
df=df.drop(columns=['sehir','marka','model'])
df.head(3)
```

<img width="370" alt="image" src="https://github.com/user-attachments/assets/42416aed-1551-42d9-ba77-c8d80b510e93" />

```python

#df=pd.get_dummies(df,columns=["motortipi","paket","renk"],dtype=int)

kat = ["motortipi","paket","renk"]

ohe = OneHotEncoder()
feature=ohe.fit_transform(df[kat]).toarray() #fit_transform ile öğretilir ve değerler çivirilir.
sut= ohe.get_feature_names_out()

df[sut]=feature

df=df.drop(columns=kat)

df
```

<img width="911" alt="image" src="https://github.com/user-attachments/assets/0ac45bd4-e621-44f8-b366-e8e9e04ff302" />

```python
y=df['fiyat']
x=df.drop('fiyat',axis=1)
```

```python
lr=LinearRegression()
model=lr.fit(x,y)
```

```python
model.score(x,y) #0.7768422191295751
```

```python
tahmin_array=[1.4,2021,107200]

aa=list(ohe.transform([["Fire","Easy","Beyaz"]]).toarray()[0])

tahmin_array=tahmin_array+aa

model.predict([tahmin_array]) #array([691948.49009036])
```

```python
aa
```

<img width="29" alt="image" src="https://github.com/user-attachments/assets/19db4211-6d73-43d6-8326-ddcf1603093f" />


### DecisionTreeClassifier

[https://www.kaggle.com/code/erkanyildirim/cancer-classifier](https://www.kaggle.com/code/erkanyildirim/cancer-classifier)

```python
import numpy as np 
import pandas as pd 

df=pd.read_csv('/kaggle/input/breast-cancer-dataset/breast-cancer.csv')
```

```python
df.head()
```

<img width="1138" alt="image" src="https://github.com/user-attachments/assets/5b142ec4-a346-432f-8f77-2b63243e6fea" />

```python
df.columns
```
<img width="452" alt="image" src="https://github.com/user-attachments/assets/f53357ae-ee30-4b4d-9503-0628ac1113bf" />

```python
df.info()
```
<img width="302" alt="image" src="https://github.com/user-attachments/assets/b6075585-e14b-45eb-b646-d3edde47a02c" />

```python
vc=df['diagnosis'].value_counts()
```

```python
import matplotlib.pyplot as plt

plt.pie(vc.values,labels=['B','M'],autopct='%1.1f%%')
plt.show()
```
<img width="296" alt="image" src="https://github.com/user-attachments/assets/ccc8c392-9e0b-4a36-8492-36921053fc7a" />

```python
df.drop('id',axis=1)
```

<img width="1158" alt="image" src="https://github.com/user-attachments/assets/6ab6f67d-f207-47e9-bf7a-31c402ffe19c" />

```python
y=df['diagnosis']
x=df.drop('diagnosis',axis=1)
```

```python
from sklearn.tree import DecisionTreeClassifier #ezberlemeye eğimli bir model iyi bir model değildir.Hem öğrenme hem ezberleme yapar,overfitting durumu olabilir.
from sklearn.model_selection import train_test_split #öğrenme kısmı burasıdır

x_train,x_test,y_train,y_test=train_test_split(x,y,train_size=0.70,random_state=42) #eğitim için datanın yüzde yetmiş kullanımıştır

tree=DecisionTreeClassifier()
model=tree.fit(x_train,y_train)
model.score(x_test,y_test) #0.9532163742690059
```

```python
tree=DecisionTreeClassifier()
model=tree.fit(x,y)
model.score(x,y) #1.0
```

```python
from sklearn.ensemble import RandomForestClassifier #birden çok DecisionTreeClassifier birleşiminde oluşur,overfitting'e karşı dirençli.
#overfiting daha az ama yavaş,hesaplama ağaçlarının iyi yerlerini seçer.
```

```python
rf=RandomForestClassifier()
model=rf.fit(x_train,y_train)
model.score(x_test,y_test) #0.9707602339181286
```

```python
rf=RandomForestClassifier(n_estimators=50) #n_estimators ağaç sayısını hesaplar.değer vermezsek default değer 100.
model=rf.fit(x_train,y_train)
model.score(x_test,y_test) #0.9649122807017544
```

<b>Örnek:</b>

[https://www.kaggle.com/code/erkanyildirim/drug-estimation](https://www.kaggle.com/code/erkanyildirim/drug-estimation)

```python
import numpy as np 
import pandas as pd

df= pd.read_csv('/kaggle/input/drug-classification/drug200.csv')
```

```python
df.head()
```
<img width="304" alt="image" src="https://github.com/user-attachments/assets/fca28f71-b273-4395-adde-3e67b1745017" />

```python
df=df.dropna()
df=pd.get_dummies(df,columns=["Sex","BP","Cholesterol"],dtype=int,drop_first=True) #drop_first aynı işlemi gören gereksiz sütünları siler, gereksiz datalardan kurtulmuş oluruz.
```

```python
x.head()
```

<img width="431" alt="image" src="https://github.com/user-attachments/assets/b97cfb44-ab46-4b07-a888-8e0302de3e30" />

```python
from sklearn.model_selection import train_test_split
from sklearn.tree import DecisionTreeClassifier
```

```python
y=df['Drug']
x=df.drop(columns=["Drug"])

x_train,x_test,y_train,y_test=train_test_split(x,y,random_state=22,train_size=0.7)

tree=DecisionTreeClassifier()
model=tree.fit(x_train,y_train)
model.score(x_test,y_test)
```

```python
from sklearn.tree import export_graphviz
import graphviz
```

```python
dot_data=export_graphviz(tree,feature_names=x.columns,filled=True,class_names=tree.classes_)
graph=graphviz.Source(dot_data)
```

```python
graph
```

<img width="569" alt="image" src="https://github.com/user-attachments/assets/b06492fb-fc45-420f-aba7-ce5bdc76fd58" />

```python
df['Drug'].unique()
```
<img width="314" alt="image" src="https://github.com/user-attachments/assets/8b70351d-d451-4546-a753-a0d036d8c7dc" />

```python
x.head()
```

<img width="292" alt="image" src="https://github.com/user-attachments/assets/40663490-6c4e-40aa-a4a7-3b84d24f859f" />

```python
model.predict([[33,13,1,0,1,1]]) #array(['drugX'], dtype=object)
```

```python
model.predict([[51,13,0,0,0,0]]) #array(['drugB'], dtype=object)
```

#### CountVectorizer

<p>Cümle şeklindeki dataları vektör haline yani sayısal verilere çeviren scikit-learn içerisinde bir sınıftır.</p>

[https://www.kaggle.com/code/erkanyildirim/duygular](https://www.kaggle.com/code/erkanyildirim/duygular)

```python
import numpy as np 
import pandas as pd 
from sklearn.model_selection import train_test_split
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.ensemble import RandomForestClassifier
from sklearn.naive_bayes import MultinomialNB
```

```python
df=pd.read_csv('/kaggle/input/trke-cmleler-ve-duygular-duygu-analizi/duygular.csv')
df=df.drop('Unnamed: 0',axis=1)
a=["seni seviyorum","seni çok seviyorum","sana aşığım","seni her şeyden çok seviyorum","sana bayılıyorum"]
b=["Aşk"]*5
c=pd.DataFrame(columns=["text","emotion"])
c['text']=a
c['emotion']=b

df=pd.concat([df,c])

df.sample(5)
```
<img width="191" alt="image" src="https://github.com/user-attachments/assets/7cb39791-6f6f-4709-bb33-579118101a82" />

```python
df.shape #(29732, 2)
```

```python
import string
def clean(text):
    text=text.lower()
    semboller=string.punctuation
    for sembol in semboller:
        text=text.replace(sembol,"")
    stopwords=['fakat','lakin','ancak','acaba', 'ama','seni', 'aslında', 'az', 'bazı', 'belki', 'biri', 'birkaç', 'birşey', 'biz', 'bu', 'çok', 'çünkü', 'da', 'daha', 'de', 'defa', 'diye', 'eğer', 'en', 'gibi', 'hem', 'hep', 'hepsi', 'her', 'hiç', 'için', 'ile', 'ise', 'kez', 'ki', 'kim', 'mı', 'mu', 'mü', 'nasıl', 'ne', 'neden', 'nerde', 'nerede', 'nereye', 'niçin', 'niye', 'o', 'sanki', 'şey', 'siz', 'şu', 'tüm', 've', 'veya', 'ya', 'yani']
    for sw in stopwords:
        text=text.replace(f" {sw} "," ")
    
    return text

df['text']=df['text'].apply(clean)
```

```python
df.sample(5)
```

<img width="171" alt="image" src="https://github.com/user-attachments/assets/8c984672-33c7-4962-8ba2-538f16d60971" />

```python
cv=CountVectorizer(max_features=2000) #cümleleri vektöre çevirir.cv ye yaz.2000 kelimeyi işleme al demektir en çok kullanan 2000 kelimeyi alır.
x=cv.fit_transform(df['text']).toarray() #hem öğretiyor hem vektörü çeviriyor.Vektör bir şeyi sayısal olark ifade eder.

# x[0]

y=df['emotion']

x_train,x_test,y_train,y_test=train_test_split(x,y,train_size=0.8,random_state=66)
```

```python
df['emotion'].unique()
```

```python
rf=RandomForestClassifier()
model=rf.fit(x_train,y_train)
model.score(x_test,y_test)  #0.9046578106608374
```

```python
tahmin=cv.transform(["seni senden çok sevdim"]).toarray()
model.predict(tahmin) #array(['Öfke'], dtype=object)
```

```python
nb=MultinomialNB()
model=nb.fit(x_train,y_train)
model.score(x_test,y_test) #0.8666554565327056
```

```python
tahmin=cv.transform(["seni senden çok sevdim"]).toarray()
model.predict(tahmin) #array(['Öfke'], dtype='<U16')
```

```python
df.sample(20)
```

<img width="181" alt="image" src="https://github.com/user-attachments/assets/8e2a7a9d-d95d-4a13-ad74-61813713a82c" />

<b>Örnek:</b>

[https://www.kaggle.com/code/erkanyildirim/bank-operation](https://www.kaggle.com/code/erkanyildirim/bank-operation)

```python
import numpy as np 
import pandas as pd 
```

```python
df=pd.read_csv('/kaggle/input/mobil-bankaclk-sesli-komut-veri-seti-trke/banka.csv')
df['metin']=df['metin'].str.lower()
```

```python
stopwords=['ye','mı','mi','rica','istiyorum','fakat','lakin','ancak','acaba', 'ama', 'aslında', 'az', 'bazı', 'belki', 'biri', 'birkaç', 'birşey', 'biz', 'bu', 'çok', 'çünkü', 'da', 'daha', 'de', 'defa', 'diye', 'eğer', 'en', 'gibi', 'hem', 'hep', 'hepsi', 'her', 'hiç', 'için', 'ile', 'ise', 'kez', 'ki', 'kim', 'mı', 'mu', 'mü', 'nasıl', 'ne', 'neden', 'nerde', 'nerede', 'nereye', 'niçin', 'niye', 'o', 'sanki', 'şey', 'siz', 'şu', 'tüm', 've', 'veya', 'ya', 'yani']
```

```python
def sw(metin):
    kelimeler=metin.split(" ")
    for s in stopwords:
        if s in kelimeler:
            kelimeler.remove(s)
    return " ".join(kelimeler)

df['metin']=df['metin'].apply(sw)
```

```python
df.head()
```
<img width="224" alt="image" src="https://github.com/user-attachments/assets/14f86de9-13a6-4417-80aa-a137975d7930" />

```python
df.sample()
```
<img width="263" alt="image" src="https://github.com/user-attachments/assets/2440ceae-8e01-4948-8cf8-05113dde508d" />

```python
from sklearn.feature_extraction.text import CountVectorizer

cv=CountVectorizer(max_features=250)
x=cv.fit_transform(df['metin']).toarray()
y=df['kategori']
```

```python
cv.get_feature_names_out()
```
<img width="244" alt="image" src="https://github.com/user-attachments/assets/07d63459-401b-43a0-8aa9-160e6c9684fe" />

```python
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
```

```python
x_train,x_test,y_train,y_test=train_test_split(x,y,train_size=0.75,random_state=42)
```

```python
rf=RandomForestClassifier()
model=rf.fit(x_train,y_train)
model.score(x_test,y_test) #0.9448275862068966
```

```python
cumle='kredi kartım kayıp'
tvektor=cv.transform([cumle]).toarray()
model.predict(tvektor) #array(['Kredi Başvurusu'], dtype=object)
```

### XGBClassifier

[https://www.kaggle.com/code/erkanyildirim/duygu-durum-test](https://www.kaggle.com/code/erkanyildirim/duygu-durum-test)

```python
import numpy as np 
import pandas as pd 
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.ensemble import RandomForestClassifier
from sklearn.model_selection import train_test_split
import xgboost as xgb
```

```python
df=pd.read_csv('/kaggle/input/duygu-analizi-icin-urun-yorumlari/magaza_yorumlari_duygu_analizi.csv',encoding="utf-16",on_bad_lines="skip")
```

```python
df['Görüş']=df['Görüş'].str.lower()
df['Görüş']=df['Görüş'].str.replace("."," ")
df['Görüş']=df['Görüş'].str.replace(","," ")
df['Görüş']=df['Görüş'].str.replace("?"," ")
df['Görüş']=df['Görüş'].str.replace("!"," ")
df['Görüş']=df['Görüş'].str.replace("   "," ")
df['Görüş']=df['Görüş'].str.replace("  "," ")
```

```python
print(df.shape) #(11429, 2)
df=df.dropna()
print(df.shape) #(11426, 2)
```

```python
df['Durum'].unique()

ceviri={
    "Olumsuz":0,
    "Tarafsız":1,
    "Olumlu":2
}

df['Durum']=df['Durum'].map(ceviri)
```

```python
cv=CountVectorizer(max_features=800)
x=cv.fit_transform(df['Görüş']).toarray()
y=df['Durum']
```

```python
x_train,x_test,y_train,y_test=train_test_split(x,y,random_state=61,train_size=0.85)
```

```python
rf=RandomForestClassifier(n_estimators=200) #en iyi ağaç dallarına alarak karar ağaçları oluşturur.
model=rf.fit(x_train,y_train)
```

```python
model.score(x_test,y_test) #0.662777129521587
```

```python
xg=xgb.XGBClassifier() #var olarak karar ağacının yenileyerek en iyi ağaca çevirir.
model=xg.fit(x_train,y_train)
model.score(x_test,y_test) #0.6837806301050176
```

```python
mesaj = "çok geç geldi çok kötü beğendim"
sonuc=cv.transform([mesaj]).toarray()
model.predict(sonuc) #array([0])
```

<b>Örnek:</b>

[https://www.kaggle.com/code/erkanyildirim/pokeman-xgb](https://www.kaggle.com/code/erkanyildirim/pokeman-xgb)

```python
import numpy as np a
import pandas as pd 
import xgboost as xgb
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier
```

```python
pokemon = pd.read_csv('/kaggle/input/pokemon-challenge/pokemon.csv')

def poke2id(name):
    return pokemon[pokemon['Name']==name].iloc[0]['#']

pokemon.sample(3)
```
<img width="565" alt="image" src="https://github.com/user-attachments/assets/52f3d995-2536-4105-90c0-39cc84b28854" />

```python
combats = pd.read_csv('/kaggle/input/pokemon-challenge/combats.csv')
combats['Winner']=np.where(combats['First_pokemon']==combats['Winner'],0,1)

combats.sample(3)
```
<img width="253" alt="image" src="https://github.com/user-attachments/assets/8808503f-6cd2-4b4f-8af4-349d4c70dc97" />

```python
x= combats[['First_pokemon','Second_pokemon']]
y = combats['Winner']
```

```python
x_train,x_test,y_train,y_test=train_test_split(x,y,random_state=42,train_size=0.7)
```

```python
rf=RandomForestClassifier()
model=rf.fit(x,y)
model.score(x,y) #1.0
```

```python
rf=RandomForestClassifier()
model=rf.fit(x_train,y_train)
model.score(x_test,y_test) #0.7174
```

```python
xg=xgb.XGBClassifier() 
model=xg.fit(x_train,y_train)
model.score(x_test,y_test) #0.7006
```

```python
combats.sample(3)
```
<img width="245" alt="image" src="https://github.com/user-attachments/assets/eafca619-6f10-48cf-886b-59ee669f0389" />

```python
isim1='Staraptor'
isim2='Bronzong'
p1=poke2id(isim1)
p2=poke2id(isim2)

sonuc = model.predict([[p1,p2]])[0]

if sonuc==0:
    print(isim1)
else:
    print(isim2)
```
<b>sonuc=</b> Staraptor

### Whisper

<p>Whisper, bir derin öğrenme (deep learning) modelidir.</p>

```python

# !pip install git+https://github.com/openai/whisper.git
# https://voice-recorder-online.com/
# https://github.com/openai/whisper

import whisper
model=whisper.load_model('large-v3-turbo')

sonuc=model.transcribe('/content/record.wav',language='tr',fp16=True) #GPU en küçük  16 bit işlem yapabilir demektir ne kadar bu hassaiyet küçükce sonuç o kdar iyi olur.
print(sonuc['text']) # Merhaba ben Erkan Yıldırım, nasılsın, neyimisin? Ben developerum.

#open id yapılan tüm işlemlerde GPU kullanılıyor buda çok masraflıdır, gpu ile işlemler parale yapılması sağlar vu şekilde binlerce işlem aynı anda yapılır, CPU da bu işlem yaktur.
#örnek ekran kartları h200, bu gpu lar server tipindedir.

```

<p>Ekran kartlarında "16 bit", "32 bit", "64 bit" dediğimiz şey,her sayının bellekte kaç bit ile temsil edildiğini gösterir.Bit sayısı arttıkça,hassasiyet (doğruluk) artar.Ama bellek kullanımı ve işlem süresi de artar.</p>

<img width="506" height="140" alt="image" src="https://github.com/user-attachments/assets/36807193-a6fa-45b8-9551-22cc98bc6ace" />

<p>Eğer RAM miktarı aynı ise (örneğin hepsinde 16 GB RAM varsa),16 bit ile daha çok veri aynı anda işlenebilir.Bu da eğitimi hızlandırır.
Ve çoğu yapay zeka uygulaması için 16 bit’in doğruluğu zaten yeterlidir.</p>

<b>Örnek:<b/>

Örnekteki data dosyası aşağıdaki linkden alınabilir.

[https://www.kaggle.com/datasets/aiwithcagri/mobil-bankaclk-sesli-komut-veri-seti-trke](https://www.kaggle.com/datasets/aiwithcagri/mobil-bankaclk-sesli-komut-veri-seti-trke)

```python
#pip install streamlit
#pip install -U scikit-learn

#streamlit run main.py

import streamlit as st
import pandas as pd
import numpy as np
from sklearn.feature_extraction.text import CountVectorizer
from sklearn.model_selection import train_test_split
from sklearn.ensemble import RandomForestClassifier

df= pd.read_csv('banka.csv')
df['metin']=df['metin'].str.lower()
stopwords=['ye','mı','mi','rica','istiyorum','fakat','lakin','ancak','acaba', 'ama', 'aslında', 'az', 'bazı', 'belki', 'biri', 'birkaç', 'birşey', 'biz', 'bu', 'çok', 'çünkü', 'da', 'daha', 'de', 'defa', 'diye', 'eğer', 'en', 'gibi', 'hem', 'hep', 'hepsi', 'her', 'hiç', 'için', 'ile', 'ise', 'kez', 'ki', 'kim', 'mı', 'mu', 'mü', 'nasıl', 'ne', 'neden', 'nerde', 'nerede', 'nereye', 'niçin', 'niye', 'o', 'sanki', 'şey', 'siz', 'şu', 'tüm', 've', 'veya', 'ya', 'yani']

def sw(metin):
    kelimeler=metin.split(" ")
    for s in stopwords:
        if s in kelimeler:
            kelimeler.remove(s)
    return " ".join(kelimeler)

df['metin']=df['metin'].apply(sw)

cv=CountVectorizer(max_features=250)
x=cv.fit_transform(df['metin']).toarray()
y=df['kategori']

x_train,x_test,y_train,y_test=train_test_split(x,y,train_size=0.75,random_state=42)

rf=RandomForestClassifier()
model=rf.fit(x_train,y_train)
model.score(x_test,y_test)

cumle=st.text_area("Yapmak işlemi yazınız")
ses=st.audio_input("Yapmak istediğiniz işlem")
if len(cumle)>1:
    tvektor = cv.transform([cumle]).toarray()
    sonuc = model.predict(tvektor)

    st.write(sonuc[0])
```

### Logistic Regression

<p>Logistic regression, bir olayın olma olasılığını tahmin etmek için kullanılan bir sınıflandırma algoritmasıdır. Çıktısı <b>0</b> ile <b>1</b> arasında bir değer verir ve genellikle <b>evet/hayır</b>, <b>doğru/yanlış</b>, <b>hasta/sağlıklı</b> gibi iki sınıfa ayırmak için kullanılır.<p>

<p>Lineer regression ile logistic regression arasında fark vardır.</p>

<pre>
<b>Linear Regression:</b>
Sürekli (sayısal) bir değeri tahmin eder.
👉 Örnek: Bir evin fiyatı ne olur?

<b>Logistic Regression:</b>
Sonucu sınıflandırır (genellikle evet/hayır, 0/1 gibi).
👉 Örnek: Bu e-posta spam mi, değil mi?
</pre>

<b>Çıktıları Farklıdır:</b>

<pre>
<b>Linear Regression:</b>
Herhangi bir sayı tahmin eder.
Örn: 55.3, 103.7 gibi.

<b>Logistic Regression:</b>
Sonuç 0 ile 1 arasında bir olasılık verir.
(Sonra bu değeri 0 mı 1 mi diye sınıfa ayırır.)
Örn: %80 ihtimalle "evet".
</pre>

<b>Kullandıkları Matematiksel Fonksiyonlar</b>

<pre>
<b>Linear Regression:</b>
Doğrusal bir denklem:
y = b0 + b1 * x

<b>Logistic Regression:</b>
Sigmoid (S-şekilli) fonksiyon kullanır:
y = 1 / (1 + e^-(b0 + b1 * x))
</pre>

<b>Uygulama Alanları</b>

<p><u>Linear:</u> Tahmin (forecasting), analiz.Örn: Satış tahmini, sıcaklık tahmini.</p>

<p><u>Logistic:</u> Sınıflandırma.</p>

<p>Örn: Hastalık var mı/yok mu, kredi onaylanır mı?</p>

<b>Özetle:</b>

| Özellik           | Linear Regression    | Logistic Regression          |
|-------------------|----------------------|------------------------------|
| Tahmin ettiği şey | Sayı (sürekli)       | Sınıf (kategori, 0 veya 1)   |
| Çıktı değeri      | Herhangi bir sayı    | 0 ile 1 arası olasılık       |
| Kullanım alanı    | Tahmin               | Sınıflandırma                |
| Fonksiyon tipi    | Doğrusal (linear)    | Sigmoid (S eğrisi)           |


<img width="523" height="237" alt="image" src="https://github.com/user-attachments/assets/0be0b76e-374a-41a3-9426-9b308f240c1b" />

<b>Sol Tarafta: Linear Regression</b>

* Siyah çizgi düz bir doğrudur.

* Bu yöntem sürekli (sayısal) bir değer tahmin eder.

* Ancak sınıflandırma problemlerinde (örneğin 0 mı 1 mi?) bu doğru, 0 ile 1 arası dışına taşabilir (örneğin -0.2 veya 1.3 gibi), bu da mantıksız sonuçlara yol açar.

* Yani sınıflandırma için uygun değildir.

<b>Sağ Tarafta: Logistic Regression</b>
* Eğri, sigmoid (S şeklinde) bir fonksiyondur.

* Yani sonuçlar her zaman 0 ile 1 arasında kalır.

* Bu sayede veriler daha mantıklı bir şekilde sınıflandırılır.

<b>Örneğin:</b>

* Değer 0.8 çıkarsa → 1 (Evet)

* Değer 0.2 çıkarsa → 0 (Hayır)

<b>Özet:</b>
* Linear Regression sürekli sayılar için,

* Logistic Regression ise sınıflandırma (0/1) problemleri için uygundur.

