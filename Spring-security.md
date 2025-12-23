[ders-1.pdf](https://github.com/user-attachments/files/24314975/ders-1.pdf)

### Core Security Concepts
<img width="260" height="113" alt="image" src="https://github.com/user-attachments/assets/6111d9d9-2e38-4f59-9776-324ea41f308e" />

**Confidentiality (Gizlilik)** <br/>
Yetkisiz kişilerin veriye erişememesi

**Integrity (Bütünlük)** <br/>
Verinin izinsiz veya beklenmedik şekilde değiştirilmemesi

**Availability (Erişilebilirlik)** <br/>
Sistemin ihtiyaç duyulduğunda çalışır olması

**Non-repudiation (İnkâr Edememe)** <br/>
Yapılan bir işlemin sonradan inkâr edilememesi

### Authentication vs Authorization
<img width="641" height="247" alt="image" src="https://github.com/user-attachments/assets/1e7fce45-ece9-48a5-9fb9-154c68ab4194" />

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