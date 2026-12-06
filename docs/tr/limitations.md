# NorthPin True North Compass neleri yapmaz

Geliştirici tarafından güncel tutulur (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde karşılaştırılarak doğrulandı.

## NorthPin ölçümü ne zaman güvenilmez olur?

Telefonun yakınındaki bir şey manyetik alanı bozduğunda NorthPin ölçümü güvenilmez olur. Geliştiricinin README dosyası mıknatıslı telefon kılıflarını, metal masaları, araç tutucularını, hoparlörleri, elektronik cihazları ve binalardaki yapısal çeliği sayar. NorthPin alan şiddetini mikrotesla cinsinden gösterir ve parazit konusunda uyarır. README, Dünya'nın normal aralığını yaklaşık 25 ile 65 mikrotesla olarak verir.

## NorthPin ne kadar doğru?

Doğruluk telefonun manyetometresine ve çevreye bağlıdır. Geliştiricinin README dosyasına göre çoğu modern telefon, metal ve elektronikten uzak, açık bir dış mekânda 1 ile 3 derece doğruluğa ulaşır. Mağaza kayıtlarında doğruluk değeri belirtilmez.

## NorthPin manyetometresi olmayan bir telefonda çalışır mı?

Hayır, NorthPin yön göstermek için telefonun manyetometresine ihtiyaç duyar.

## Android sürümü iPhone sürümüyle aynı mı?

Kaynaklar bunu doğrulamıyor. App Store'da 2.0 sürümü var. Google Play'de 1.0 sürümü var, en son "Mar 2, 2026" (2 Mart 2026) tarihinde güncellendi. Yol noktaları, ters kerteriz, kıble, güneş ve ay verileri ve ek koordinat biçimleri App Store 2.0 sürüm notlarında yeni olarak listelenir. Google Play kaydının metni de bunları anlatır, ancak kaynaklar Android 1.0 sürümünün bunları içerdiğini göstermiyor.

## NorthPin bir harita veya rota planlayıcı mı?

Kaynaklar harita, rota veya adım adım navigasyon tanımlamıyor. NorthPin yön, sabitlenmiş kerteriz, kaydedilmiş yol noktası yönleri ve koordinatlar gösterir. Harita üzerinde bir rota için harita uygulaması veya kâğıt harita daha iyi bir seçimdir.

## Gerçek kuzey hiç konum olmadan çalışır mı?

Hayır, NorthPin manyetik sapmayı hesaplamak için bir konuma ihtiyaç duyar. Konumu tek seferlik bir konum tespitinden ya da elle girdiğiniz koordinatlardan alır.

## NorthPin yol noktalarını yedekler veya eşitler mi?

Kaynaklar yedekleme, eşitleme veya hesap tanımlamıyor.

## Mağaza kayıtlarında hangi ayrıntılar belirtilmemiş?

- En düşük iOS ve Android sürümleri.
- İndirme boyutu.
- Google Play sürümünün yenilikler metni.
- Derece cinsinden bir doğruluk değeri.

## Issız arazide yalnızca NorthPin'e güvenebilir miyim?

Kaynaklar hiçbir güvenlik garantisi vermiyor. Doğruluk telefonun manyetometresine ve çevreye bağlıdır; bu yüzden bir yöne güvenmeden önce parazit uyarısını kontrol edin ve kalibrasyon yapın.

## NorthPin ile ilgili bir sorunu nereye bildirebilirim?

App Store kaydı şu destek sayfasını veriyor: https://lapnito.cz/northpin_compass/support.html

NorthPin'in neler yaptığı için [features.md](features.md) sayfasına bakın.
