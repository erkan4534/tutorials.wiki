
 [session-01.pdf](https://github.com/user-attachments/files/24455000/session-01.pdf) &nbsp;&nbsp;&nbsp;
 [session-02.pdf](https://github.com/user-attachments/files/24455004/session-02.pdf) &nbsp;&nbsp;&nbsp;
 [session-03.pdf](https://github.com/user-attachments/files/24455005/session-03.pdf) &nbsp;&nbsp;&nbsp;
 [session-04.pdf](https://github.com/user-attachments/files/24495046/session-04.pdf) &nbsp;&nbsp;&nbsp;
 [session-05.pdf](https://github.com/user-attachments/files/24753866/session-05.pdf) &nbsp;&nbsp;&nbsp;



## Core Security Concepts
<img width="260" height="113" alt="image" src="https://github.com/user-attachments/assets/6111d9d9-2e38-4f59-9776-324ea41f308e" />

**Confidentiality (Gizlilik)** <br/>
Yetkisiz kişilerin veriye erişememesi

**Integrity (Bütünlük)** <br/>
Verinin izinsiz veya beklenmedik şekilde değiştirilmemesi

**Availability (Erişilebilirlik)** <br/>
Sistemin ihtiyaç duyulduğunda çalışır olması

**Non-repudiation (İnkâr Edememe)** <br/>
Yapılan bir işlemin sonradan inkâr edilememesi

## Authentication vs Authorization
<img width="453" height="151" alt="image" src="https://github.com/user-attachments/assets/2f4b1640-0caa-4a3f-8df8-fb38e5faa844" />

**Authentication (Kimlik Doğrulama)**<br/>
Soru: "Sen kimsin?"

Kullanıcının gerçekten söylediği kişi olup olmadığını doğrular
Login sürecidir

**Hata Kodu:**<br/>
401 Unauthorized → Kimlik doğrulama yok veya geçersiz

**Authorization (Yetkilendirme)**<br/>
Soru: "Ne yapabilirsin?"

Kimliği doğrulanmış kullanıcının izinlerini kontrol eder
Rol / yetki bazlı erişimdir

**Hata Kodu:**<br/>
403 Forbidden → Kimlik var ama yetki yok

```javascript
Request → Authenticate → Authorize → Access Resource
```
1. İstek gelir
2. Kimlik doğrulanır
3. Yetki kontrol edilir
4. Kaynağa erişilir

## Spring Security Architecture
<img width="239" height="135" alt="image" src="https://github.com/user-attachments/assets/d82ae8e9-8614-41da-ada4-148a761a7497" />

**1️⃣ HTTP Request**
* Client’tan gelen istek
* Controller’a gitmeden önce security’den geçer

**2️⃣ Security Filter Chain**

* Spring Security’nin en önemli kısmı.
* Tüm güvenlik kontrolleri burada yapılır.

İçinde temel olarak:

**🔹 Authentication Filter**
* Kimlik doğrulama yapar (Who are you?)
* Username/password veya JWT alır
* AuthenticationManager’ı çağırır

**🔹 Authorization Filter**
* Yetki kontrolü yapar (What can you do?)
* SecurityContextHolder içinden kullanıcıyı alır
* Role / authority kontrol eder

**🔹 Exception Translation Filter**
* Security hatalarını HTTP cevabına çevirir
* Authentication hatası → 401
* Authorization hatası → 403

**3️⃣ Authentication Manager**

* Kimlik doğrulamanın yöneticisi
* Kendisi doğrulamaz, AuthenticationProvider’a delegasyon yapar

**4️⃣ DaoAuthenticationProvider**

* En yaygın provider
* Username & password doğrular
* UserDetailsService kullanır

**5️⃣ UserDetailsService**

* Kullanıcıyı yükler
* Genelde database’ten alır

**6️⃣ Database**

* Kullanıcı bilgileri
* Rol ve yetkiler

## Security Filter Chain

<img width="392" height="167" alt="image" src="https://github.com/user-attachments/assets/2ee7c413-c158-48f6-96e3-77065208079d" />

<p>Spring Security, gelen her HTTP request’i bir Filter Chain üzerinden işler.Her filter’ın tek ve net bir görevi vardır.</p>

**1️⃣ SecurityContextPersistenceFilter**

**Görev:** SecurityContext’i yönetir

* Kullanıcının Authentication bilgisini tutar
* Request başında SecurityContextHolder’ı doldurur
* Request sonunda temizler

📌 Kısaca:"Kullanıcı bilgisi request boyunca taşınır".

**2️⃣ UsernamePasswordAuthenticationFilter**

**Görev:** Login işlemi

Username & password alır
AuthenticationManager’a gönderir
Doğruysa kullanıcı authenticate edilir

📌 Kısaca: "Login filter’ı"

```javascript
UsernamePasswordAuthenticationFilter
 → AuthenticationManager.authenticate()
   → AuthenticationProvider
     → UserDetailsService
     → PasswordEncoder
```

**3️⃣ BasicAuthenticationFilter**

**Görev:** HTTP Basic Authentication

* Authorization: Basic xxx header’ını kontrol eder
* Genelde REST / test ortamlarında kullanılır

📌 Kısaca: "HTTP Basic auth kontrolü"

**4️⃣ AuthorizationFilter**

**Görev:** Yetki kontrolü

* Kullanıcının role / authority bilgisine bakar
* Endpoint’e erişim izni var mı kontrol eder
* SecurityContextHolder içindeki Authentication kullanılır

📌 Hata durumu:

* Yetki yok → 403 Forbidden

📌 Kısaca: "Bu kullanıcı bunu yapabilir mi?"

**5️⃣ ExceptionTranslationFilter**

**Görev:** Security hatalarını HTTP cevabına çevirir

* AuthenticationException → 401
* AccessDeniedException → 403

📌 Kısaca: "Security exception → HTTP status"


### DelegatingFilterProxy

Spring, HttpServlet Filter mekanizmasını kullanır.
DelegatingFilterProxy, Servlet Container ile Spring Security Filter Chain arasında köprü (proxy) görevi görür.

Biraz daha teknik ifade:

Tomcat → DelegatingFilterProxy’yi çağırır
DelegatingFilterProxy
Spring context içindeki springSecurityFilterChain bean’ini bulur

İşi ona delegate eder

📌 Kendisi security logic içermez, sadece yönlendirir

```javascript

Client
 → HttpServletRequest
 → Servlet Container (Tomcat)
   → DelegatingFilterProxy   ✅ (pre-request filter diyebiliriz)
     → Spring Security Filter Chain
       → SecurityContextPersistenceFilter
       → UsernamePasswordAuthenticationFilter
       → Authorization Filter
       → ExceptionTranslationFilter
 → DispatcherServlet
 → Controller
```

**Filter akışı aşağıdaki gibidir:**

```javascript
SecurityContextPersistenceFilter
   ↓
Authentication Filter
   (UsernamePasswordAuthenticationFilter / BasicAuthenticationFilter)
   ↓
AuthenticationManager
   ↓
AuthorizationFilter
   ↓
ExceptionTranslationFilter

Authentication Filter’lar

UsernamePasswordAuthenticationFilter
→ Form login / username–password ile kimlik doğrulama

BasicAuthenticationFilter
→ HTTP Basic Auth ile kimlik doğrulama
```

❌ Authentication Filter olmayanlar

**SecurityContextPersistenceFilter**

Kimlik doğrulamaz ❌

Sadece SecurityContext’i yükler / kaydeder

**AuthorizationFilter**

Kimlik doğrulamaz ❌

Yetki kontrolü yapar (ROLE, authority)

**ExceptionTranslationFilter**

Kimlik doğrulamaz ❌

401 / 403 üretir



## Authentication Manager

<img width="346" height="138" alt="image" src="https://github.com/user-attachments/assets/82c5b4ee-5dac-4cd6-a157-1fed043c228b" />

* Kimlik doğrulama isteğini (Authentication request) alır.
* Doğrulama işini AuthenticationProvider’lara devreder.
* En yaygın olarak DaoAuthenticationProvider kullanılır.
* DaoAuthenticationProvider, kullanıcı bilgilerini almak için UserDetailsService’i kullanır.
* **Kimlik doğrulama başarılıysa:**
* Authenticated Authentication Token döner.
* **Kimlik doğrulama başarısızsa:**
* Exception fırlatır (ör. BadCredentialsException)

## UserDetailsService

<img width="355" height="140" alt="image" src="https://github.com/user-attachments/assets/e9159468-c4c4-436d-a1a7-71d2fa9abbac" />


Kullanıcıya ait bilgileri veri kaynağından (DB) yükler

Tek bir metodu vardır:

```java
loadUserByUsername(String username)
```
UserDetails nesnesi döner

UserDetails içinde:

* username
* password
* authorities (roller / yetkiler)
* account status (enabled, locked, expired vs.)

📌 Özet: UserDetailsService, Spring Security ile kullanıcı verisinin buluştuğu yerdir.

**loadUserByUsername** şifreyi doğrulamaz, sadece kullanıcıyı ve hash’lenmiş şifreyi getirir; şifre kontrolünü **AuthenticationProvider** yapar.

1. UserDetailsService → DB’den user + hash’li şifre
2. AuthenticationProvider
3. PasswordEncoder.matches(rawPassword, encodedPassword)

```java
passwordEncoder.matches(gelenSifre, dbdekiHash)
```

## Password Encoding

<img width="461" height="299" alt="image" src="https://github.com/user-attachments/assets/ef339c5b-c78b-4802-9250-a956cdd5d510" />

<p>MD5 ve SHA-1 her seferinde farklı hash üretmez.</p>

Saldırgan şunu yapar,milyonlarca yaygın şifre alır,bunların hash’lerini önceden hesaplar,büyük bir tabloya koyar → Rainbow Table sonra
senin veritabanından bir hash çalar,tabloya bakar,hash eşleşirse şifreyi direkt bulur.

**örnek:**
```java
MD5("password") = 5f4dcc3b5aa765d61d8327deb882cf99
```
Bu değer her zaman aynıdır.

## Role-Based Access Control(RBAC)

<img width="194" height="128" alt="image" src="https://github.com/user-attachments/assets/77dcc7bb-c577-4b89-9dee-a2a8f6434f88" />

<p>RBAC, endpoint’lere erişimi kullanıcıların rollerine göre kontrol eden yetkilendirme yaklaşımıdır.</p>

<p><b>/api/public/**</b>  <b>permitAll</b> yaparsak authenticate olmadan herkes erişebilir.</p>

<p>Kullanıcı authenticate olduktan sonra SecurityContext içindeki roller kontrol edilir.Rol yoksa → 403 Forbidden hatası spring tarafından fırlatılır.</p>

## Method-Level Security

<img width="278" height="124" alt="image" src="https://github.com/user-attachments/assets/b804e13c-3160-4037-9a95-8decfe7458a4" />

<p>Method-level security, URL’den bağımsız olarak servis/metot bazında yetkilendirme yapmamızı sağlar.</p>

## Sample security projesi

<img width="910" height="167" alt="image" src="https://github.com/user-attachments/assets/0a9c9905-476e-4667-9606-7d0a6d4cbbef" />

## X-Frame-Options

X-Frame-Options HTTP header’ını ayarlar.Bu header şunu kontrol eder: "Bu sayfa başka bir sayfanın içinde iframe olarak açılabilir mi?".**X-Frame-Options**, bir web sayfasının **iframe (frame)** içinde açılıp açılamayacağını tarayıcıya söyleyen **HTTP header**’dır.

#### X-Frame-Options Seçenekleri

| Değer        | Anlamı                                      |
|--------------|---------------------------------------------|
| `DENY`       | Hiçbir yerde iframe içinde açılamaz        |
| `SAMEORIGIN` | Aynı origin (host + port) ise açılabilir   |
| `ALLOW-FROM` | (Deprecated) belirli domain                |


Spring Security default olarak:

```java
X-Frame-Options: DENY
```

**sameOrigin ne demek?**

```java
frameOptions().sameOrigin()
```
Sadece aynı origin’den gelen iframe’lere izin ver.

**örnek:**
http://localhost:8080/h2-console

iframe → aynı origin → ✅ izinli

## RESET API Security Challenges

<img width="578" height="273" alt="image" src="https://github.com/user-attachments/assets/a0e04d22-0525-4dc0-8303-bf16b11a577d" />

**1️⃣ Stateless (Durumsuzluk)**

REST API’ler server-side session tutmaz

Her istek bağımsızdır

Kimlik bilgisi her istekte tekrar gönderilmelidir

_Çözüm:_

JWT / Token tabanlı kimlik doğrulama

Session yerine token kullanımı

**2️⃣ Multiple Clients (Birden Fazla İstemci)**

Aynı API’ye:

Web

Mobile

Third-party client’lar erişebilir

_Çözüm:_

Client bağımsız, tutarlı (consistent) API response’ları

Standart HTTP status code’ları

**3️⃣ Credential Handling (Kimlik Bilgilerinin Yönetimi)**

Username / password gibi hassas veriler API üzerinden taşınır

Yanlış tasarım güvenlik açığına yol açar

_Çözüm:_

Güvenli authentication endpoint’leri

HTTPS zorunluluğu

Password hashing (BCrypt, Argon2)

**4️⃣ Error Communication (Hata İletişimi)**

Hatalar client tarafından programatik olarak işlenmelidir

Farklı formatlar client’ı zorlaştırır.Client'ın anlayacağı mesajlar basılmalı.

_Çözüm:_

Standart hata formatı

Net HTTP status code’ları (401, 403, 400, 500)


## Stateless Authentication

<img width="321" height="233" alt="image" src="https://github.com/user-attachments/assets/fb6aa511-afc2-4c36-aa54-450db05a914b" />

<p>Token-based(REST API) de token bilgisi header tutulur, böylece token bilgisi access loglarında görünmez, çünkü header bilgisi access loglara genelde basılmaz, böylece uluslar arası güvenlik sertifikası alınabilir.</p>

**1️⃣ Session-based Authentication (Geleneksel Web)**

Sunucu session bilgisini saklar

Kimlik bilgisi cookie ile taşınır

Stateful (sunucu kullanıcı durumunu bilir)

Ölçeklenmesi zordur (çok sunucu → session paylaşımı gerekir)

**_Özet:_**

<p>Session-based authentication’da kullanıcı login olduğunda backend kullanıcıyı doğrular ve sunucu tarafında bir session oluşturur. Bu session içinde userId, roller, yetkiler, geçici mesajlar gibi bilgiler tutulabilir. Backend, frontend’e yalnızca sessionId içeren bir cookie gönderir. Tarayıcı bu cookie’yi otomatik olarak saklar ve her request’te backend’e geri gönderir. Backend gelen request’te cookie içindeki sessionId ile kendi session storage’ına bakar, kullanıcıyı tanır ve yetkisini kontrol eder. Kullanıcı bilgileri (kimlik, roller, yetkiler) her request’te tekrar gönderilmez, backend zaten session’dan okur. Eğer frontend bu bilgilere (örneğin roller veya hoş geldin mesajı) ihtiyaç duyuyorsa, backend bunları login response’unda bir kere gönderir; frontend bunları kendi memory’sinde (state/store) tutar. Güvenlik backend’dedir; biri sahte bir cookie üretse bile backend’te karşılığı yoksa session geçersiz sayılır.</p>

**2️⃣ Token-based Authentication (REST API)**

Token client tarafında saklanır

Token her istekte HTTP Header ile gönderilir

Sunucu session tutmaz

Stateless ✅

Microservice ve cloud için uygundur

**_Özet:_**

Sunucu kullanıcıyı hatırlamaz, token’a bakar

#### CSRF

CSRF, kullanıcının login olduğu bir sistemde, başka bir sitenin kullanıcı adına istek yaptırmasıdır. Cookie’ler otomatik gönderildiği için backend isteğin gerçekten kullanıcıdan gelip gelmediğini ayırt edemez. CSRF token ile bu saldırı engellenir.

**CSRF nasıl önlenir?**

✅ CSRF Token (en yaygın çözüm) <br>

Backend login sonrası gizli bir token üretir

Frontend her önemli istekte bu token’ı ekler

Kötü site bu token’ı bilemez

➡️ Token yoksa → istek reddedilir

#### XSS NE İŞE YARAR

<p>CSRF token çalınabiliyorsa bu bir CSRF problemi değil, XSS problemidir.XSS, saldırganın senin sitende kendi JavaScript kodunu çalıştırabilmesidir.</p>

<p>XSS varsa saldırgan şunları yapabilir:</p>

🍪 Cookie çalabilir

🔑 CSRF token çalabilir

👤 Kullanıcı gibi işlem yapabilir

📤 Form verilerini başka yere gönderebilir

👉 O yüzden şu cümle çok doğrudur:

CSRF token çalındıysa problem CSRF değil, XSS’tir

#### Peki XSS nasıl "kapatılır / önlenir"?

**1️⃣ Output Encoding (EN ÖNEMLİSİ)**

Kullanıcıdan gelen veriyi HTML olarak çalıştırma.

❌ Kötü:

```html
<div>${username}</div>
```

✅ Doğru:

```html
<div th:text="${username}"></div>  // Spring / Thymeleaf
```

**2️⃣ HttpOnly Cookie**

```html
Set-Cookie: JSESSIONID=abc; HttpOnly
```

✔ JavaScript cookie’ye erişemez
✔ XSS olsa bile session çalınamaz

**3️⃣ Content Security Policy (CSP)**

Tarayıcıya dersin ki:

"Sadece izin verdiğim JS çalışsın"

```html
Content-Security-Policy: script-src 'self'
```

**4️⃣ Input Validation (yardımcı)**

<p><script> gibi şeyleri kabul etme</p>

## Custom Auth Endpoints

<img width="550" height="278" alt="image" src="https://github.com/user-attachments/assets/bafd6e7a-052b-4c98-b54e-a45c6bfb2110" />

## Authentication Flow

<img width="887" height="355" alt="image" src="https://github.com/user-attachments/assets/4506835d-d07f-4b57-8dcf-d189ffc2b590" />

## DTOs - Data Transfer Objects

<img width="491" height="362" alt="image" src="https://github.com/user-attachments/assets/afb6d923-7e84-4993-8e0a-2c958634880e" />

## Bean Validation

<img width="541" height="315" alt="image" src="https://github.com/user-attachments/assets/c17bded2-e28d-4aa2-8726-39fa6a6445d7" />

## Global Exception Handler

<img width="615" height="325" alt="image" src="https://github.com/user-attachments/assets/a7fbc950-2feb-4308-bfe7-cd3760b0dca6" />

## Error Response Format

<img width="892" height="322" alt="image" src="https://github.com/user-attachments/assets/9a17696b-cdc7-40f7-8cc4-c2783b6f3002" />

## Demo:Project Changes

<img width="885" height="320" alt="image" src="https://github.com/user-attachments/assets/33a98978-7497-4f1c-add1-c26562db4015" />

### Curl

<p><b>Cmd</b> veya <b>powershell</b> de <b>curl</b> sorgularında <b>curl</b>'ü alias olarak kullanmak için aşağıdaki sorgu kullanılır.</p>

```cmd
Remove-Item Alias:curl -ErrorAction SilentlyContinue
```
<p><b>curl</b> de kullanılan <b>-I</b> parameteresi header bilgisini döndürür.<p/>

```cmd
curl  http://localhost:8090/actuator/health -I
```

```cmd
HTTP/1.1 200 
X-Content-Type-Options: nosniff
X-XSS-Protection: 0
Cache-Control: no-cache, no-store, max-age=0, must-revalidate
Pragma: no-cache
Expires: 0
Content-Type: application/vnd.spring-boot.actuator.v3+json
```

<p><b>curl</b> de kullanılan <b>jq</b>, JSON verisini okumak, filtrelemek ve dönüştürmek için kullanılan bir komut satırı aracıdır. <b>-r</b> JSON çıktısını tırnaksız ham metin olarak verir. </p>

```cmd
curl  http://localhost:8090/api/user/profile | jq -r
```
<b>Örnek:<b>

```cmd
curl.exe -X POST http://localhost:8090/api/auth/register `
  -H "Content-Type: application/json" `
  -d '{"username":"newuser","password":"password123","email":"newuser@example.com","firstName":"New","lastName":"User"}'
```

## JWT Basics - Token-Based Authentication

### What is JWT

<img width="340" height="164" alt="image" src="https://github.com/user-attachments/assets/7b2134d3-aaba-4f47-9df2-d6ac09bfbd97" />

**JSON Web Token (JWT)** – Küçük boyutlu, URL’de taşınabilen token formatı

**🔐 Digitally signed (integrity)**
→ Token imzalıdır, değiştirildiği hemen anlaşılır.

**📦 Self-contained (carries user info)**
→ Kullanıcı bilgilerini kendi içinde taşır.Token açıldığında kullanıcı bilgisi doğrudan okunur.

**⚡ Stateless (no server storage)**
→ Sunucuda session tutulmaz, token yeterlidir.

**🌐 Cross-platform (JSON format)**
→ JSON olduğu için her platformda kullanılabilir.

**Pronounced:** "jot"
→ Okunuşu "jot" şeklindedir.

### Why Token-Based Auth?

<img width="284" height="179" alt="image" src="https://github.com/user-attachments/assets/3ea5c63d-33af-4778-83a4-7653656fb051" />

**Session-Based**

* _**Server stores session**_
 → Kullanıcı bilgisi sunucuda tutulur.

* _**Stateful**_
 → Sunucu kullanıcı durumunu hatırlamak zorundadır.

* _**Cookie-based**_
 → Tarayıcı cookie ile session id gönderir.

* _**Limited scalability**_
 → Sunucu arttıkça session yönetimi zorlaşır.

* _**CSRF vulnerable**_
 → Cookie otomatik gittiği için CSRF saldırılarına açıktır.

**Token-Based (JWT)**

* _**Client stores token**_
 → Token istemci tarafında tutulur (localStorage, memory vb.).

* _**Stateless**_
 → Sunucu kullanıcı durumunu tutmaz.

* _**Header-based**_
 → Token her istekte Authorization header ile gönderilir.

* _**Highly scalable**_
 → Sunucu bağımsız olduğu için kolay ölçeklenir.

* _**CSRF safe**_
 → Token manuel gönderildiği için CSRF riski düşüktür.


#### Limited scalability = Sticky Session problemi

Session-based sistemlerde session sunucunun RAM’inde tutulur.Load balancer isteği aynı sunucuya göndermek zorunda kalır buna Sticky Session denir.
Bu bir problemdir buna sticky Session (Session Affinity) problemi denir.

**📌 Problem nerede?**

Sunucu sayısı artınca yük dağılımı bozulur,bir sunucu çok yük alabilir,sunucu düşerse session’lar kaybolur

**Neden ölçeklenmesi zor?**

Yeni sunucu eklemek yetmez.Ya sticky session kullanılır.Ya da session’lar Redis / DB’ye taşınır (ek maliyet).

### JWT Structure

<img width="580" height="220" alt="image" src="https://github.com/user-attachments/assets/03072374-310b-4edf-829c-fb3f07870938" />


<p>JWT, Header (algoritma), Payload (kullanıcı verisi) ve Signature (değiştirilmediğini kanıtlama) olmak üzere üç parçadan oluşur ve nokta ile ayrılır.</p>

```css
HEADER.PAYLOAD.SIGNATURE
```
<u>**HEADER**</u>

**Algorithm & Token Type**
→ Hangi imza algoritması kullanılıyor (HS256, RS256 vb.) ve token türü (JWT) bilgisi vardır.

**📝 Not:**

Token nasıl imzalanacağını söyler.

<u>**PAYLOAD**</u>

**Claims (user data, expiration)**
→ Kullanıcı bilgileri ve token süresi burada bulunur.

Örnek bilgiler:

* userId
* role
* exp (bitiş zamanı)

**⚠️ Not:**

Payload okunabilir ama güvenli değildir.

<u>**SIGNATURE**</u>

**Verification (prevents tampering)**

→ Token’ın değiştirilmediğini doğrular.

**📝 Not:**
Header + Payload gizli anahtar ile imzalanır.

<u>**JWT Signature – Not**</u>

* Signature, token’ın değiştirilmediğini doğrular.
* Header ve Payload, secret key ile imzalanır.
* Token sunucuya geldiğinde signature yeniden hesaplanır.
* Hesaplanan signature ile token’daki signature karşılaştırılır.
* Aynıysa token geçerli, farklıysa token geçersizdir.
* Payload okunabilir ama signature olmadan değiştirilemez.

**Not:** JWT signature, secret key ile tekrar hesaplanarak token’ın değiştirilip değiştirilmediğini kontrol eder.

### JWT Claims

<img width="259" height="185" alt="image" src="https://github.com/user-attachments/assets/1a9838ac-f7fd-4253-83c7-4e3a2bdc3136" />

* <b>sub (Subject) →</b> Token’ın ait olduğu kullanıcı (genelde username veya userId).

* <b>iat (Issued At) →</b> Token’ın oluşturulduğu zaman.

* <b>exp (Expiration Time) →</b> Token’ın geçerlilik bitiş zamanı.

* <b>authorities (custom) →</b> Kullanıcının rol ve yetkileri (ROLE_USER, ROLE_ADMIN).

<p>JWT claims, kullanıcı bilgileri ve token süresini taşıyan payload verileridir.</p>

### Token Lifecycle

<img width="569" height="225" alt="image" src="https://github.com/user-attachments/assets/2ef87bb7-b948-4c6e-abda-b13a7116966c" />

### Access vs Refresh Token

<img width="398" height="152" alt="image" src="https://github.com/user-attachments/assets/75ec4c0d-c90a-4d01-a439-e3a551553d06" />

### JWT Authentication Filter

<img width="385" height="215" alt="image" src="https://github.com/user-attachments/assets/5a59edbb-deb9-4761-80e8-d8ecb6f9687a" />


JWT Authentication Filter, her korumalı HTTP isteğinde çalışır ve kullanıcının kimliğini doğrular.

<u>**1. Token Authorization Header’dan alınır**</u>

İstek Authorization: Bearer <token> header’ı ile gelir.

Filter bu header’dan JWT’yi ayıklar.

Header yoksa veya format yanlışsa işlem yapılmaz.

**📝 Not:**

Login isteğinde genelde token olmadığı için bu adım atlanır.

<u>**2. Token doğrulanır (signature + expiration)**</u>

Token’ın signature’ı kontrol edilir.

Token’ın süresi dolmuş mu (exp) bakılır.

Geçersiz token varsa istek reddedilir.

**📝 Not:**

Payload decode edilir ama güvenlik signature doğrulamasıyla sağlanır.

<u>**3. Kullanıcı bilgisi token’dan alınır**</u>

Payload içindeki sub (username) claim okunur.

Bu bilgi, sistemdeki kullanıcıyı bulmak için kullanılır.

**📝 Not:**

Username genelde token’ın kimliğidir.

<u>**4. Kullanıcı detayları yüklenir**</u>

Username ile veritabanından kullanıcı bilgileri çekilir.

Roller ve yetkiler (authorities) alınır.

**📝 Not:**

Yetkiler her request’te tekrar kontrol edilir.

<u>**5. Authentication oluşturulur**</u>

Kullanıcı için Authentication nesnesi oluşturulur.

Bu nesne SecurityContext içine yerleştirilir.

**📝 Not:**

Bu noktadan sonra kullanıcı authenticated kabul edilir.

<u>**6. Filter chain devam eder**</u>

Request controller’a doğru ilerler.

**@PreAuthorize**, **@RolesAllowed** gibi kontroller çalışır.

Genel akış özeti

JWT Filter, token’ı doğrular, kullanıcıyı tanır ve SecurityContext’e yerleştirerek isteğin devam etmesini sağlar.

**Mini sınav / mülakat cümlesi**

JWT Authentication Filter, her istekte token doğrulaması yaparak stateless authentication sağlar.

### Login Response with JWT

<img width="569" height="167" alt="image" src="https://github.com/user-attachments/assets/0d2714d6-155e-46bb-86d7-df63ea05a1ff" />

### Using JWT in Requests

<img width="577" height="97" alt="image" src="https://github.com/user-attachments/assets/e0e32873-8fa9-4d13-a5a3-3a1a9df43617" />

### Demo:Project Changes

<img width="569" height="139" alt="image" src="https://github.com/user-attachments/assets/47c651f1-d2f3-4cc8-9134-0569eb6c0748" />

### Configuration

<img width="577" height="193" alt="image" src="https://github.com/user-attachments/assets/3b4373bb-84dd-44fe-a469-67500affdeb5" />

<u>**secret**</u>

JWT imzası oluşturmak için kullanılan gizli anahtar.

Signature doğrulaması bu anahtar ile yapılır.

Base64 encoded olması önerilir.

**📝 Not:**

Secret ele geçirilirse sahte token üretilebilir.

<u>**expiration**</u>

Access token’ın geçerlilik süresidir.

Süre dolunca token geçersiz olur.

86400000 ms = 24 saat

**📝 Not:**

Kısa tutulması güvenliği artırır.

<u>**refresh-expiration**</u>

Refresh token’ın geçerlilik süresidir.

Access token süresi dolunca yeni token almak için kullanılır.

604800000 ms = 7 gün

**📝 Not:**

Refresh token daha uzun ömürlüdür.

<u>**Security Tips – Not**</u>

* **Secret’ı environment variable olarak tut**
→ application.yml içine açıkça yazma.

* **HS256 için minimum 256-bit key kullan**
→ Kısa key güvenli değildir.

* **Secret’ı asla git’e commit etme**
→ Repo sızarsa tüm güvenlik düşer.

<u>**Tek cümlelik genel özet**</u>

JWT secret imza için kullanılır, access token kısa ömürlüdür, refresh token yeni token üretmek için kullanılır.

### Key Takeaways

<img width="332" height="173" alt="image" src="https://github.com/user-attachments/assets/f1c828ec-9169-4cf8-9290-9736b813aa8a" />

### JwtAuthenticationFilter

📌Aşağıdaki code'un anlamı:

Her HTTP request için,UsernamePasswordAuthenticationFilter çalışmadan önce jwtAuthFilter çalışsın demektir.

```java
.addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)
```

```java
Request
  ↓
SecurityContextPersistenceFilter
  ↓
CORS / CSRF / Headers
  ↓
JwtAuthenticationFilter  
  ↓
UsernamePasswordAuthenticationFilter
  ↓
AuthorizationFilter
  ↓
Controller
```

<p><b>addFilterBefore(jwtAuthFilter, UsernamePasswordAuthenticationFilter.class)</b> Her request’te JWT varsa önce doğrulanır, SecurityContext doldurulur; yoksa filter pas geçer.BasicAuthenticationFilter sadece <b>Authorization: Basic</b> header varsa devreye girer, aksi halde pasiftir.</p>

<u><b>JWT Request Akışı (3 Senaryo)</b></u>


<u><b>✅ 1️⃣ Geçerli JWT ile request</u></b>

```java
Authorization: Bearer xxx.yyy.zzz
```

```powershell
SecurityContextPersistenceFilter
↓
JwtAuthenticationFilter ✅
  → Token doğrulanır
  → SecurityContext set edilir
↓
UsernamePasswordAuthenticationFilter ❌ (pas)
↓
BasicAuthenticationFilter ❌ (pas)
↓
AuthorizationFilter ✅
```

📌 AuthenticationManager yok

<u><b>❌ 2️⃣ JWT var ama GEÇERSİZ</u></b>

```powershell
JwtAuthenticationFilter
  → Token invalid
  → SecurityContext set edilmez
```

```powershell
UsernamePasswordAuthenticationFilter ❌
BasicAuthenticationFilter ❌
AuthorizationFilter ❌ → 401 / 403
```

📌 AuthenticationManager yine yok

<u><b>❌ 3️⃣ JWT YOK</u></b>

```powershell
JwtAuthenticationFilter ❌
UsernamePasswordAuthenticationFilter ❌
BasicAuthenticationFilter ❌
AuthorizationFilter ❌ → 401
```
### buildToken

```java
    private String buildToken(Map<String, Object> extraClaims, UserDetails userDetails, long expiration) {
        var authorities = userDetails.getAuthorities().stream().map(GrantedAuthority::getAuthority).toList();
        return Jwts.builder()
                .claims(extraClaims)
                .subject(userDetails.getUsername())
                .claim("authorities", authorities)
                .issuedAt(new Date(System.currentTimeMillis()))
                .expiration(new Date(System.currentTimeMillis() + expiration))
                .signWith(Keys.hmacShaKeyFor(Decoders.BASE64.decode(secret)))
                .compact();
    }
```
<u><b>PAYLOAD</u></b>

Bunların tamamı PAYLOAD’dur

```java
.claims(extraClaims)
.subject(userDetails.getUsername())
.claim("authorities", authorities)
.issuedAt(...)
.expiration(...)
```
Örnek payload:

```json
{
  "sub": "ahmet",
  "authorities": ["ROLE_USER"],
  "iat": 1700000000,
  "exp": 1700003600
}
```

<u><b>SIGNATURE</u></b>

```java
.signWith(
    Keys.hmacShaKeyFor(
        Decoders.BASE64.decode(secret)
    )
)
```
BURASI SIGNATURE’ı üretir.

```java
SecretKey key = Keys.hmacShaKeyFor(bytes);
```

Keys.hmacShaKeyFor, ham byte dizisini değiştirmeden HMAC algoritmasına uygun bir SecretKey nesnesine sarar (wrap eder).Secret key aşağıdaki üç yapıyı içerir.

```java
key.getAlgorithm(); // "HmacSHA256"
key.getFormat();    // "RAW"
key.getEncoded();   // byte[]
```


<u><b>Header</u></b>

Header otomatik oluşur, şunları içerir.

```json
{
  "alg": "HS256",
  "typ": "JWT"
}
```
#### JWT de akış

<p>JWT signature, Base64URL encode edilmiş header ve payload’ın, secret key ile HMAC-SHA256 kullanılarak imzalanmasıyla oluşturulur.</p>

```scss
Header (JSON)
↓
Base64UrlEncode
↓
headerPart

Payload (JSON)
↓
Base64UrlEncode
↓
payloadPart

headerPart + "." + payloadPart
↓
HMAC-SHA256(secretKey)
↓
signatureBytes
↓
Base64UrlEncode
↓
signaturePart
```
son hali

```scss
headerPart.payloadPart.signaturePart
```

<p>Base64UrlEncode, binary veriyi (byte[]) URL ve HTTP header’larında güvenle taşınabilecek bir string’e çevirme yöntemidir.</p>

JWT’de:

* Header

* Payload

* Signature

hepsi Base64URL encode edilir

#### JWT doğrulama

<p>Bu metot JWT’nin signature’ını ve süresini doğrular, geçerliyse payload içindeki claim’leri döner.</p>

```java
  private Claims extractAllClaims(String token) {
        return Jwts
                .parser()
                .verifyWith(Keys.hmacShaKeyFor(Decoders.BASE64.decode(secret)))
                .build()
                .parseSignedClaims(token)
                .getPayload();
    }
```

<p>Code açıklaması aşağıdaki gibidir.</p>

```java
private Claims extractAllClaims(String token) {

    return Jwts
            .parser() 
            // JWT'yi okumak ve doğrulamak için parser oluşturur

            .verifyWith(
                Keys.hmacShaKeyFor(
                    Decoders.BASE64.decode(secret)
                )
            )
            // Base64 encoded secret -> byte[]
            // byte[] -> HmacSHA256 için SecretKey
            // Bu key ile JWT signature doğrulanacak

            .build()
            // Parser konfigürasyonu tamamlanır

            .parseSignedClaims(token)
            // Token 3 parçaya ayrılır: header.payload.signature
            // Header ve payload Base64URL decode edilir
            // Signature yeniden hesaplanır ve doğrulanır
            // exp (expiration) kontrolü yapılır
            // Geçersizse exception fırlatılır

            .getPayload();
            // Token geçerliyse payload (Claims) döndürülür
    }
```
## OAuth2

### What is OAuth2?

<img width="250" height="122" alt="image" src="https://github.com/user-attachments/assets/ff7b3d9e-275b-4261-b77f-6f46ce3c429e" />

<br/>

### What is OIDC?

<img width="243" height="128" alt="image" src="https://github.com/user-attachments/assets/4364da29-119f-4c08-b034-f7fd8144eb26" />

OIDC, OAuth2’nin üzerine eklenen bir authentication katmanıdır.

<b>Authentication → OIDC</b><br/>
<b>Authorization → OAuth2</b>

<u><b>OAuth2:</u></b>

* Yetkilendirme yapar
* Access Token üretir
* "Bu uygulama neye erişebilir?" sorusunu cevaplar

<u><b>OIDC:</u></b>

* OAuth2 akışlarını kullanır
* Kimlik doğrulamayı ekler
* ID Token üretir
* "Bu kullanıcı kim?" sorusunu cevapla

<p>ID Token,OIDC ile yapılan authentication (login) sonucunda üretilen,kullanıcının kimliğini temsil eden tokendır.</p>

### OAuth2 Actors

<img width="418" height="137" alt="image" src="https://github.com/user-attachments/assets/ca969008-c460-4716-856b-f58fd1d77922" />

<u><b>OAuth2 AKIŞI</u></b> 

<b>1️⃣ Uygulama (Client)</b> → Kullanıcıyı Authorization Server’a yönlendirir

<b>2️⃣ Authorization Server</b> → Kullanıcıya sorar: "Bu uygulamaya izin veriyor musun?"

<p>OAuth2’de izin (consent), Authorization Server tarafından Resource Owner olan kullanıcıdan alınır.</p>

<b>3️⃣ Kullanıcı (Resource Owner)</b> → Evet / Hayır der

<b>4️⃣ Authorization Server</b> → Token üretir

<b>5️⃣ Uygulama (Client)</b> → Token ile API’ye gider

<b>6️⃣ API (Resource Server)</b> → Token geçerliyse cevap verir

### OAuth2 Grant Types

<img width="233" height="112" alt="image" src="https://github.com/user-attachments/assets/ab725e0d-45ec-4c61-bfd8-c0f496322a35" />

<p>OAuth2 grant types, access token’ın hangi akışla alındığını tanımlar.</p>

<u><b>Authorization Code</u></b>

→ Access token doğrudan kullanıcıya verilmez, backend üzerinden alınır.

→ Client secret backend’te saklandığı için güvenlidir.

→ Web uygulamalarında standart ve önerilen yöntemdir.

<u><b>Authorization Code + PKCE</u></b>

→ Mobil ve SPA uygulamalar için, client secret olmadan kullanılan güvenli yöntemdir.

<u><b>Client Credentials</u></b>

→ Kullanıcı olmadan, servislerin kendi adına token aldığı yöntemdir.

<u><b>Refresh Token</u></b>

→ Kullanıcıyı tekrar login etmeden yeni access token almak için kullanılır.

### Authorization Code Flow

<img width="406" height="132" alt="image" src="https://github.com/user-attachments/assets/eb4ab6d0-71f1-47eb-a928-1e5b2535330a" />

<b>1.</b> Kullanıcı "Login"e tıklar.<br/>
→ Uygulama giriş başlatır

<b>2.</b> Uygulama kullanıcıyı Authorization Server’a yönlendirir.<br/>
→ Login ekranı açılır

<b>3.</b> Kullanıcı login olur ve izin verir.<br/>
→ "Bu uygulamaya izin veriyor musun?"

<b>4.</b> Authorization Server, uygulamaya geçici bir code gönderir.<br/>
→ Token değil, code

<b>5.</b> Uygulamanın backend’i bu code’u token’a çevirir.<br/>
→ Güvenli sunucu tarafında

<b>6.</b> Uygulama token’ları alır.<br/>
→ Access Token <br/>
→ Refresh Token <br/>
→ (OIDC varsa) ID Token

### Client Credentials Flow

<img width="411" height="134" alt="image" src="https://github.com/user-attachments/assets/cca725fa-13c0-480d-89dd-ce7e6cd56c79" />

**1.** Service sends client_id + client_secret

* Servis, kendi kimliğiyle token ister<br/>
* Kullanıcı yok

**2.** Authorization Server validates

* Authorization Server servisin gerçekten o servis olduğunu doğrular

**3.** Returns access_token

* Servise bir access token verilir<br/>
* Sadece servis adına

**4.** Service uses token for API calls

* Servis, API çağrılarını bu token ile yapar

❗ ÖNEMLİ NOT

* Bu akışta kullanıcı yoktur (No user involvement)
* Client Credentials Flow, servislerin kullanıcı olmadan token aldığı akıştır.

<p>client_id uygulamanın ID’si, client_secret uygulamanın şifresidir.client_id ve client_secret, OAuth2’de uygulamanın Authorization Server’a kendini tanıtmak için kullandığı kimlik bilgileridir.</p>

### Spring Authorization Server

<img width="224" height="123" alt="image" src="https://github.com/user-attachments/assets/5408898c-c9b0-48cc-9c0f-3794f03b2d6a" />


**Spring Authorization Server**,Spring’in OAuth2 ve OIDC Authorization Server geliştirmek için sunduğu resmi projedir.

**OAuth2 authorization endpoints:** Login, authorize, token gibi OAuth2 endpoint’lerini sağlar.

**Token issuance (JWT)**, Access Token (genelde JWT) üretir.

**OIDC support**,Authentication (login) için OIDC desteği sağlar.ID Token üretir.

**JWK (JSON Web Key) endpoint**,Token imzalama anahtarlarını dışarı açar,Resource Server’lar token’ı buradan doğrular.

**Client registration**,client_id ve client_secret tanımlamayı sağlar,hangi uygulama token alabilir belirlenir.

### Registered Clients

<img width="191" height="158" alt="image" src="https://github.com/user-attachments/assets/8b1b21b9-5eaf-4b17-9a35-04c4de8e9b83" />

<p>Registered Client, client_id ve (varsa) client_secret ile tanımlanan; hangi uygulamanın, hangi yöntemle token alabileceğini belirleyen kayıttır.</p>

<u><b>Public Client (SPA, Mobile)</u></b>

* Client secret YOKTUR
* PKCE zorunludur
* Kod kullanıcı cihazında çalışır
* Örnek: public-client

<p>Public client’larda (SPA, Mobile) client secret yok dolayısıyla code çalınırsa saldırgan token alabilir.PKCE, çalınan authorization code’un işe yaramasını engeller.</p>

<u><b>Confidential Client (Backend)</u></b>

* Client secret VARDIR
* Server-to-server çalışır
* Secret güvenli şekilde saklanabilir
* Örnek: confidential-client

<b>Secret yoksa → Public Client <br/>
Secret varsa → Confidential Client</b>

OAuth2’de client’lar, secret saklayabilme durumuna göre public ve confidential olarak ayrılır.

### OAuth2/OIDC Endpoints

<img width="299" height="176" alt="image" src="https://github.com/user-attachments/assets/de35dd6e-7afb-4283-9ed3-dc1a0614522e" />


**/oauth2/authorize** → Kullanıcı login olur ve uygulamaya izin verir.

**/oauth2/token** → Authorization code veya credentials token’a çevrilir.

**/oauth2/introspect** → Token geçerli mi, süresi dolmuş mu kontrol edilir.

**/oauth2/revoke** → Access veya refresh token iptal edilir.

**/oauth2/jwks** → Token imzasını doğrulamak için public key’ler yayınlanır.

**/userinfo** → OIDC ile giriş yapan kullanıcının bilgileri alınır.

**/.well-known/openid-configuration** → OIDC endpoint’lerinin otomatik keşfi için kullanılır.

### Token Types

<img width="195" height="110" alt="image" src="https://github.com/user-attachments/assets/caf8b403-94a3-4580-970c-f34536bf7b04" />

<u><b>Access Token</u></b>

API’ye erişmek için kullanılır.Yetkilendirme (authorization) içindir.

<u><b>Refresh Token</u></b>

Yeni access token almak için kullanılır.Kullanıcıyı tekrar login etmez.

<u><b>ID Token</u></b>

Kullanıcının kimliğini temsil eder.Sadece OIDC ile gelir.

### Authorization Server Security Chain

```java
@Bean
@Order(1)
public SecurityFilterChain authorizationServerSecurityFilterChain(HttpSecurity http) throws Exception {

    // Spring Authorization Server için konfigürasyon objesi
    OAuth2AuthorizationServerConfigurer authorizationServerConfigurer =
            new OAuth2AuthorizationServerConfigurer();

    http
        // SADECE OAuth2 Authorization Server endpoint'leri bu chain'e girer
        // (/oauth2/authorize, /oauth2/token, /.well-known/* vb.)
        .securityMatcher(authorizationServerConfigurer.getEndpointsMatcher())

        // Authorization Server özelliklerini aktif eder (OIDC dahil)
        .with(authorizationServerConfigurer, authorizationServer ->
                authorizationServer.oidc(Customizer.withDefaults()))
                // oidc() -> openid, profile, email, id_token, userinfo

        // HTML isteklerinde authentication yoksa /login'e yönlendir
        .exceptionHandling((exceptions) -> exceptions
                .defaultAuthenticationEntryPointFor(
                        new LoginUrlAuthenticationEntryPoint("/login"),
                        // Sadece browser (text/html) istekleri için
                        new MediaTypeRequestMatcher(MediaType.TEXT_HTML)
                )
        )

        // Authorization Server endpoint'leri JWT kullanır
        // (ör. userinfo, introspection, jwks erişimleri)
        .oauth2ResourceServer((resourceServer) ->
                resourceServer.jwt(Customizer.withDefaults()));

    // Filter chain'i oluşturur
    return http.build();
}
```


### RegisterdClient

```java
  public RegisteredClientRepository registeredClientRepository() {

    RegisteredClient publicClient = RegisteredClient.withId(UUID.randomUUID().toString())
            // RegisteredClient için benzersiz internal id (DB primary key gibi)
            .withId(UUID.randomUUID().toString())

            .clientId("public-client") 
            // Client = token isteyen uygulamanın kimliği

            .clientSecret("{noop}")
            // ❌ Public client için KULLANILMAZ (secret yok)
            // Sadece confidential client'larda olur

            .clientAuthenticationMethod(ClientAuthenticationMethod.NONE)
            // Client kendini secret ile doğrulamaz (public client)

            .authorizationGrantType(AuthorizationGrantType.AUTHORIZATION_CODE)
            // Kullanıcı login olur, authorization code alınır

            .authorizationGrantType(AuthorizationGrantType.REFRESH_TOKEN)
            // Refresh token ile yeni access token alınabilir

            .redirectUri("http://localhost:8090/authorized")
            // Login & consent sonrası kullanıcı buraya yönlendirilir

            .redirectUri("http://localhost:8090/login/oauth2/code/public-client")
            // Spring OAuth2 Client default redirect URI

            .scope("read") 
            // API okuma izni

            .scope("write") 
            // API yazma izni

            .scope("offline_access")
            // Refresh token alabilmek için

            .scope("openid") 
            // OpenID Connect → login + ID Token

            .scope("profile") 
            // Kullanıcının temel profil bilgileri

            .scope("email") 
            // Kullanıcının email adresi

            .clientSettings(ClientSettings.builder()
                    .requireAuthorizationConsent(true)
                    // Kullanıcıya consent (izin) ekranı gösterilir

                    .requireProofKey(true)
                    // PKCE zorunlu (public client güvenliği)
                    .build())

            .tokenSettings(TokenSettings.builder()

                    .accessTokenFormat(OAuth2TokenFormat.SELF_CONTAINED)
                    // JWT access token (opaque değil)

                    .accessTokenTimeToLive(Duration.ofHours(1))
                    // Access token 1 saat geçerli

                    .refreshTokenTimeToLive(Duration.ofDays(7))
                    // Refresh token 7 gün geçerli

                    .reuseRefreshTokens(false)
                    // Refresh token tek kullanımlık (güvenli)
                    .build())

            .build();

    return new InMemoryRegisteredClientRepository(publicClient);
}

```

### OAuth2 / OIDC – Scope Notları

 <b>Scope Tanımları</b>

| Scope | Açıklama | Detaylar |
|------|----------|----------|
| **read** | API okuma izni | Genelde **GET** istekleri<br>API kontrolü:<br>`hasAuthority("SCOPE_read")` |
| **write** | API yazma izni | **POST / PUT / DELETE**<br>API kontrolü:<br>`hasAuthority("SCOPE_write")` |
| **openid** | Login isteği anlamına gelir | OpenID Connect aktif olur<br>ID Token üretilir<br>Kullanıcının kim olduğu anlaşılır |
| **profile** | Kullanıcının temel profil bilgileri | name<br>username<br>surname |
| **email** | Kullanıcının e-posta bilgileri | email<br>email_verified |
| **offline_access** | Refresh Token almak için kullanılır | Kullanıcı offline olsa bile erişim<br>Token süresi bitince sessiz yenileme<br>Uzun süreli login |

<b>offline_access Nasıl Çalışır?</b>

| Adım | Açıklama |
|-----:|----------|
| 1 | Access Token süresi biter |
| 2 | Refresh Token kullanılır |
| 3 | Yeni Access Token alınır |
| 4 | Kullanıcı tekrar login olmaz |

<b>Örnek:</b>

<p>Web uygulaması (Google gibi),login olursun,günlerce çıkmaz,sekmeyi kapatsan bile tekrar açınca login istemez.</p>


<u><b>JWT vs Opaque Token</u></b>

<u>JWT (SELF_CONTAINED)</u>

* Decode edilebilir
* İçinde kullanıcı ve scope bilgileri vardır
* Resource Server token’ı tek başına doğrular
* Anında iptal edilemez
* Microservice ve stateless sistemler için uygundur

<u>Opaque (REFERENCE)</u>

* Decode edilemez (anlamsız string)
* Token bilgisi Authorization Server’dadır
* Resource Server introspection ile doğrular
* Anında iptal edilebilir
* Merkezi kontrol gereken sistemler için uygundur

### private key ve public key

Aşağıdaki kod JWT’lerin imzalanması (private key) ve doğrulanması (public key) için anahtar üretir ve yayınlar.Bu kod olmadan JWT üretilemez ve doğrulanamaz.

```java
@Bean
public JWKSource<SecurityContext> jwkSource() {

    // JWT imzalama ve doğrulama için RSA public + private key üretir
    KeyPair keyPair = generateRsaKey();

    // JWT doğrulamada kullanılan public key
    RSAPublicKey publicKey = (RSAPublicKey) keyPair.getPublic();

    // JWT imzalamada kullanılan private key
    RSAPrivateKey privateKey = (RSAPrivateKey) keyPair.getPrivate();

    // RSA key'i JWK (JSON Web Key) formatına çevirir
    RSAKey rsaKey = new RSAKey.Builder(publicKey)
            .privateKey(privateKey) // imzalama için private key
            .keyID(UUID.randomUUID().toString()) // JWT header'daki "kid"
            .build();

    // Bir veya daha fazla JWK tutabilen key set
    JWKSet jwkSet = new JWKSet(rsaKey);

    // Spring Security'nin kullanacağı değiştirilemez JWK kaynağı
    return new ImmutableJWKSet<>(jwkSet);
}
```
<p>generateRsaKey anahtarı üretir, jwkSource bu anahtarları JWT imzalama ve doğrulama için yayınlar.</p>

```java
    private static KeyPair generateRsaKey() {
        KeyPair keyPair;
        try {
            KeyPairGenerator keyPairGenerator = KeyPairGenerator.getInstance("RSA");
            keyPairGenerator.initialize(2048);
            keyPair = keyPairGenerator.generateKeyPair();
        } catch (Exception ex) {
            throw new IllegalStateException(ex);
        }
        return keyPair;
    }
```

### JWT imzasını doğrulama

Bu bean, gelen JWT’lerin imzasını ve geçerliliğini doğrular

```java
@Bean
public JwtDecoder jwtDecoder(JWKSource<SecurityContext> jwkSource) {

    // JWT'yi doğrulamak (verify etmek) için kullanılan decoder bean'i
    // Public key'i jwkSource üzerinden alır
    return OAuth2AuthorizationServerConfiguration.jwtDecoder(jwkSource);
}
```

### Authorization Server

<p>Issuer, token’ı üreten Authorization Server’ın adresidir.Bu Yml dosyasında da belirtilebilir bu şekilde coda da belirtilebilir.</p>

```java
    @Bean
    public AuthorizationServerSettings authorizationServerSettings() {
        return AuthorizationServerSettings.builder()
                .issuer("http://localhost:8090")
                .build();
    }
```
### Token Customizer

<p>Customizer, JWT’ye ekstra bilgi ekleme yeri</p>

```java
@Bean
public OAuth2TokenCustomizer<JwtEncodingContext> jwtTokenCustomizer() {

    // JWT üretilirken (encode edilirken) içeriğini özelleştirmek için kullanılır
    return (context) -> {

        // Token bir kullanıcıya aitse 
        if (context.getPrincipal() != null) {

            // JWT claim'lerine "roles" adında özel bir alan ekler
            context.getClaims().claims(claims -> claims.put(
                    "roles",

                    // Kullanıcının Spring Security yetkilerini alır
                    context.getPrincipal().getAuthorities().stream()

                            // GrantedAuthority -> String (ROLE_USER, ROLE_ADMIN)
                            .map(GrantedAuthority::getAuthority)

                            // Tekrarları önlemek için Set'e çevirir
                            .collect(Collectors.toSet())
            ));
        }
    };
}
```

```powershell
$bytes = New-Object byte[] 32
[System.Security.Cryptography.RandomNumberGenerator]::Create().GetBytes($bytes)

$code_verifier = [Convert]::ToBase64String($bytes) `
  -replace '=', '' `
  -replace '\+', '-' `
  -replace '/', '_'

$code_verifier

```

```powershell
$sha256 = [System.Security.Cryptography.SHA256]::Create()
$hash = $sha256.ComputeHash(
    [System.Text.Encoding]::ASCII.GetBytes($code_verifier)
)

$code_challenge = [Convert]::ToBase64String($hash) `
  -replace '=', '' `
  -replace '\+', '-' `
  -replace '/', '_'

$code_challenge

```

```powershell
http://localhost:8090/oauth2/authorize?response_type=code&client_id=public-client&scope=openid%20profile%20email%20offline_access&redirect_uri=http://localhost:8090/authorized&code_challenge=Wf05f6FPN4tJKjBLJn3XL-Ott3neKfBdDW65h50Zp9Q&code_challenge_method=S256

```

<img width="994" height="518" alt="image" src="https://github.com/user-attachments/assets/648d84fe-fedd-4ca3-b8aa-56a3d16adf8a" /><br/>

<img width="1022" height="539" alt="image" src="https://github.com/user-attachments/assets/8ddfd548-5cdc-48f6-b6c0-4f434b79d8bf" />

## Keycloak

### What is a Resource Server ? 

<img width="509" height="316" alt="image" src="https://github.com/user-attachments/assets/b49164a2-1ccf-4a8e-9b65-f2702ae82c94" />

<p>Resource Server, senin yazdığın token ile korunan API uygulamasıdır.Yani spring boot backend’in @RestController’ların verisi dönen endpoint’lerin hepsi birlikte Resource Server’dır.</p>

<p>Resource Server, access token ile korunan ve yetkili isteklere API erişimi veren backend uygulamadır.</p>

<b>Resource Server şunları yapar:</b>

* Token doğrular
* Token içinden claim okur
* Yetki kontrolü yapar (ROLE, SCOPE)

<b>Resource Server şunları yapmaz:</b>

* Token üretmez
* Login ekranı göstermez
* Kullanıcı yönetmez

### Architecture with Keycloak

<img width="659" height="412" alt="image" src="https://github.com/user-attachments/assets/9b4900c3-97b4-43ed-b214-9a6b371e2769" />

<p>Bu mimaride Keycloak, OAuth2/OIDC Authorization Server olarak çalışır; kullanıcıyı doğrular ve JWT token üretir. Client Application, Keycloak’ta tanımlı client_id’ye sahip uygulamadır ve kullanıcı adına token alır. Client, aldığı Bearer token ile Spring Boot Resource Server olan API’ye istek gönderir. Resource Server token’ı doğrular, claim’leri okur ve yetkilendirme yapar; login yapmaz ve token üretmez.</p>
