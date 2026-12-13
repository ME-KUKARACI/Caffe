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
