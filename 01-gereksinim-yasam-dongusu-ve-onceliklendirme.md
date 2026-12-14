# Gereksinim Yaşam Döngüsü ve Sürekli Önceliklendirme

## Gereksinim Yaşam Döngüsü

Bir gereksinimin yaşam döngüsü, çözümün canlıya alınması veya projenin kapanması ile sona ermez. Proje tamamlandıktan sonra da gereksinimler güncellenebilir, bakımlanabilir veya farklı çözümlerde yeniden kullanılabilir.

Yaşam döngüsü ancak ilgili çözüm ve bu çözümün karşıladığı gereksinim organizasyon içinde geçerliliğini yitirip **emekliye ayrıldığında** tamamlanır.

| Aşama | Açıklama | Örnek Durum |
| :--- | :--- | :--- |
| Tanımlı / Taslak | İhtiyaç ve gereksinim ilk kez kayıt altına alınır. | İade sürecinde otomatik durum bilgilendirmesi gereksinimi oluşturulur. |
| Onaylı | Kapsam ve paydaş mutabakatı ile onaylanır. | Gereksinim geliştirme ve test planına dahil edilir. |
| Canlıda ve Bakımda | Çözüm yayına alınır; değişen koşullara göre revize edilir. | Yeni ödeme kuruluşu eklendiğinde bildirim kuralı güncellenir. |
| Yeniden Kullanımda | Mevcut gereksinim veya iş kuralı başka bir üründe/projede değerlendirilir. | Benzer bildirim kuralı B2C panelden B2B operasyona taşınır. |
| Emekliye Ayrılmış | İhtiyaç ve ilgili çözüm kullanımı sonlanır; gereksinim kapatılır. | Kullanımdan kalkan eski ödeme modülüne ait gereksinim arşive çekilir. |

## Sürekli Önceliklendirme

Önceliklendirme tek seferlik yapılan sabit bir sıralama değildir. Yeni bilgiler, teknik kısıtlar ve maliyet/getiri verileri ortaya çıktıkça güncellenir. Ayrıca başlangıçta üst seviye gereksinimler üzerinden yapılan sıralama, gereksinimler detaylandıkça daha ayrıntılı hale gelir.

### Örnek Akış

1. **Fayda odaklı ilk sıralama:** Müşteri ve iş paydaşları, checkout adımında taksit seçeneklerinin net gösterilmesini yüksek kullanıcı faydası nedeniyle ilk sıraya alır.
2. **Teknik kısıt ve risk odaklı güncelleme:** Geliştirme ekibi, ilgili ödeme sağlayıcısı entegrasyonunda zaman aşımı riski olduğunu belirtir. Teknik olarak uygulanamama veya aksama riski taşıyan gereksinim, erken aşamada test edilip doğrulamak (ve üzerine fazla kurgu örmeden olası sorunu erken fark etmek) amacıyla öne çekilir.
3. **Maliyet ve getiri odaklı yeniden sıralama:** Tahmini geliştirme ve bakım maliyetleri netleştiğinde, getiri oranı düşük kalan ek raporlama kalemi daha alt sıraya taşınır.
