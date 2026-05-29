Sosyal Medya Verisi ile Duygu Analizi (Sentiment Analysis)

Bu proje, sosyal medya platformlarından toplanan Türkçe metin verileri üzerinden kullanıcı duygu eğilimlerini (pozitif, negatif, nötr) otomatik olarak analiz eden bir makine öğrenmesi modelinin geliştirilmesini içermektedir.

Proje Özeti ve Veri Toplama
Ekonomi gibi dinamik başlıklar altındaki kullanıcı eğilimlerini ölçmek amacıyla **Twitter/X** ve **Ekşi Sözlük** platformlarından Ntscraper ve çeşitli web scraping yöntemleri kullanılarak **6900+ adet** gerçek veri toplanmıştır. Toplanan ham veriler; Regex (Re) kütüphanesi kullanılarak gürültüden arındırılmış, özel karakter temizliği yapılmış ve manuel etiketleme süreciyle model eğitimine hazır hale getirilmiştir.

Proje Yapısı
* `data/`: Temizlenmiş ve etiketlenmiş son veri seti.
* `docs/`: Projenin tüm aşamalarını, veri temizleme mantığını ve analizleri anlatan detaylı proje bitirme raporu.
* `models/`: Çalıştırılmaya hazır, eğitilmiş `.joblib` formatındaki model ve vektörizer dosyaları.