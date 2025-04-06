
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

Örnek:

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

## For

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

