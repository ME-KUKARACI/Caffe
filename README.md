# Kahve Sitesi
# Uludağ Kahve Durağı (Caffe)

## Erişilebilirlik Raporu (Lighthouse)

* **Tasarım Zorluğu:** Yaşlı kullanıcı ve renk körlüğü uyumu (yüksek kontrastlı kahve/krema paleti, `18px` gövde yazı boyutu, `1.65` satır aralığı, belirgin klavye odağı ve kutu kenarlıkları).
* **Lighthouse Erişilebilirlik Puanı:** 94 / 100

### Düzelttiğimiz 3 Şey

1. **5 Renkli Kontrast Paleti ve Okunabilirlik:** Kafe temasına uygun `--ana` (`#2C1A16`), `--ikincil` (`#5D4037`), `--sutlu` (`#E6DDD8`), `--krema` (`#FAF7F5`) ve `--vurgu` (`#C65102`) değişkenlerini tanımladık; menü açıklamaları, fiyat etiketleri ve butonlarda metin-zemin kontrastını artırıp açık yüzeyleri kenarlıklarla belirginleştirdik.
2. **Tipografi Ölçeği ve Görsel `alt` Açıklamaları:** Başlıklarda `Playfair Display`, gövde ve menüde `18px` boyutlu `Nunito` yazı tipini uyguladık; hakkımızda bölümündeki görsel (`foto.jpeg`) dahil sayfadaki görsellere açıklayıcı `alt` metinleri ekledik.
3. **Klavye Odağı ve Erişilebilir Etiketler:** Bağlantı, buton ve form girişlerinde `:focus-visible` ile görünür odak çerçevesi sağladık; yönetici paneli (`<dialog>`) ve form alanlarında `<label>` eşleşmelerini koruyarak klavye ve ekran okuyucu kullanımını destekledik.
 son hali: https://xn--eminkukarac-9zb.com.tr/

## Grid Garden
![Grid Garden Tamamlandı](grid-garden-sevval.png)
![Grid Garden Tamamlandı - Naz](grid-garden-naz.png)
![Grid Garden Tamamlandı](grid-garden-emin.png)
![Grid Garden Tamamlandı](grid-garden-ibrahim.png)


---

## Şevval - Uludağ Kahve Durağı / Figma Ödevi

**Müşteri:** Selin Hanım / Uludağ Kahve Durağı - Kampüse 5 dk, 8 masalık kafe
**Hedef Kitle:** 18-25 yaş üniversite öğrencileri

**Figma Tasarımı:** https://www.figma.com/design/bkgrXCOpqpUVQoDFAGSNPU/uluda%C4%9F-kahve-dura%C4%9F%C4%B1-%C5%9Fevval?node-id=0-1&t=M6HbjtHm8grDRbPN-1

![Figma Tasarımı](figma-sevval.png)

**Kodlanan Bölüm:** Menü Kartları - Figma'daki kartlar kahve.html'de kodlandı.


## Hafta 12 - Şevval'in Denetim Raporu - Masa Rezervasyonu

| # | Bulunan Hata | Düzeltme |
|---|---|---|
| 1 | Label yoktu, sadece placeholder vardı | Her input'a label eklendi |
| 2 | Telefon alanında type=text idi | type=tel ve pattern="[0-9]{11}" yapıldı |
| 3 | Geçmiş tarih seçilebiliyordu | min="2026-12-18" eklendi |
| 4 | Kişi sayısında min-max yoktu | min="1" max="8" eklendi |
| 5 | Zorunlu alanlarda required yoktu | required eklendi |
| 6 | Butonda type yoktu | type="submit" eklendi |
| 7 | Inline style kullanılmış | CSS style etiketine taşındı |
| 8 | Hata mesajı İngilizceydi | Türkçe yapıldı |
| 9 | Autocomplete yoktu | autocomplete eklendi |
| 10 | Renkler siteye uymuyordu | Sitenin kiremit rengi #A0522D kullanıldı |

Kötü İstem Puanı: 10/100 - İyi İstem Puanı: 95/100
