## Hafta 12 - Müşteri sitesinin denetimi

Bu bölümde Uludağ Kahve Durağı sitesine yapay zekâ yardımıyla yeni bir **İletişim** sayfası (`iletisim.html`) ekledim. Aynı iş için bir kötü, bir iyi istem yazdım, çıkan kodları denetim listesine göre puanladım ve iyi istemin kodundaki hataları bulup düzelttim.

### 1. İstem karşılaştırması

**Kötü istem**

```
iletişim formu yap
```

**İyi istem**

```
Uludağ Kahve Durağı adlı kafe sitesi için iletisim.html sayfası yaz.
- Saf HTML, CSS ve JavaScript kullan, kütüphane kullanma.
- Alanlar: ad, e-posta, konu (soru, öneri, rezervasyon, şikayet), mesaj.
- Gönder butonuna basınca JavaScript ile doğrulama yap: ad en az 2 harf,
  e-posta geçerli biçimde, konu seçilmiş, mesaj en az 10 karakter.
- Hataları her alanın altında kırmızı metinle göster.
- Müşterilerin çoğu telefondan baktığı için mobil uyumlu olsun,
  butonlar parmakla kolay basılsın.
- Etiketler label ile inputlara bağlı olsun, klavyeyle gezilebilsin.
- Menüde "Ana sayfa" ve "İletişim" bağlantıları olsun.
```

**Denetim listesine göre puanlama** (her madde 1 puan)

| Madde | Kötü istem | İyi istem |
|---|---|---|
| Form alanları eksiksiz mi | 0| 1|
| Doğrulama var mı |0 |1 |
| Hata mesajları anlaşılır mı |0 |1 |
| Telefonda düzgün görünüyor mu |0 | 0|
| Etiketler (label) bağlı mı |0 |1 |
| Siteyle aynı stil mi |1 |1 |
| Menüde bağlantı var mı |0 |1 |
| **Toplam** | 1/7| 6/7|

**Sonuç:** Kötü istem kısa ve belirsiz olduğu için yapay zekâ alanları, doğrulamayı ve mobil uyumu kendi tahminiyle seçti. İyi istemde bunları ben belirttiğim için çıktı siteye çok daha uygun oldu.

### 2. Denetim raporu

İyi istemin ürettiği kodu hem bilgisayarda hem telefonda deneyerek denetledim. Bulduğum hatalar ve düzeltmeler:

| # | Hata | Nerede | Düzeltme |
|---|---|---|---|
| 1 | Başarı mesajı ekranda kalıyordu, form tekrar gönderilince yanıltıcıydı | `iletisim.html` (script) | Gönderim başlarken mesajı gizledim |
| 2 | Hata mesajları ekran okuyucuya bağlı değildi | Form alanları | `aria-invalid` ve `aria-describedby` ekledim |
| 3 | `a@b.c` gibi sahte e-posta geçerli sayılıyordu | E-posta kontrolü | Alan adı uzantısını en az 2 harf yaptım |
| 4 | Ad alanına `12` yazınca geçiyordu | Ad kontrolü | Sadece harf kabul eden kural yazdım |
| 5 | 1000 karakter sınırı kullanıcıya gösterilmiyordu | Mesaj kutusu | Altına "0/1000" karakter sayacı ekledim |
| 6 | Siteler arası geçiş yapmıyordu | Bağlantı | Bağlantıları düzelttim geçiş yapılabiliyor. |

Hatalı ilk hâl ve düzeltilmiş hâl GitHub'da ayrı commit olarak görülebilir.

### 3. Bilinen eksik

Form şu an mesajı sunucuya göndermiyor, yalnızca ekranda "mesajınız alındı" gösteriyor. Mesajın kafeye ulaşması için PHP ile gönderme eklemek bir sonraki adım olarak kaldı.
