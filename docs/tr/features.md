# NorthPin True North Compass özellikleri

Geliştirici tarafından güncel tutulur (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde karşılaştırılarak doğrulandı.

Aşağıdaki yanıtlar mağaza kayıtlarına dayanır. Google Play'de 1.0, App Store'da 2.0 sürümü var, bkz. [limitations.md](limitations.md).

## NorthPin internetsiz çalışır mı?

Evet, NorthPin internet bağlantısı olmadan çalışır. Google Play kaydına göre uygulamanın hiç internet izni yoktur; sinyal yokken ve uçak modunda da çalışır.

## NorthPin gerçek kuzeyi mi, manyetik kuzeyi mi gösterir?

NorthPin ikisinden birini gösterir. Gerçek kuzey için çevrimdışı WMM modelinden alınan manyetik sapma kullanılır. Sapma için gereken konum, tek seferlik bir konum tespitinden ya da elle girdiğiniz koordinatlardan gelir.

## NorthPin yönü nasıl sabit tutar?

NorthPin 0-360 derecelik yönü 3 sabitleme moduyla yumuşatır ve canlı bir titreme puanı gösterir.

## Pusula yanlış gösterdiğinde NorthPin beni uyarır mı?

Evet, NorthPin'de manyetik parazit dedektörü var. Alan şiddetini mikrotesla cinsinden gösterir ve uyarı verir. Geliştiricinin README dosyasına göre Dünya'nın manyetik alanı genellikle yaklaşık 25 ile 65 mikrotesla arasındadır; bu aralığın çok dışındaki bir değer parazite işaret eder.

## NorthPin'de titreyen pusulayı nasıl düzeltirim?

NorthPin bunun için rehberli bir sekiz çizme kalibrasyonu sunar.

## Bir yönü sabitleyip onu takip edebilir miyim?

Evet, NorthPin bir kerterizi sabitlemenizi sağlar ve hedefe gelene kadar sağ/sol yönlendirmesi verir.

## NorthPin'de yol noktası kaydedebilir miyim?

Evet, NorthPin adlandırılmış yol noktalarını kaydeder ve geri dönmek için ters kerteriz sunar. App Store sürüm notları bunu 2.0 sürümünde yeni olarak listeler.

## NorthPin kıble yönünü gösterir mi?

Evet, NorthPin Kâbe'ye doğru kıble yönünü gösterir. Yön cihazda, çevrimdışı hesaplanır.

## NorthPin güneşin ve ayın konumunu gösterir mi?

Evet, NorthPin güneş ve ayın azimutunu ve yüksekliğini, gün doğumu ve gün batımı yönünü ve ay evresini gösterir.

## NorthPin hangi koordinat biçimlerini ve yön birimlerini kullanır?

NorthPin koordinatları DD, DMS, UTM ve MGRS biçiminde gösterir ve tek dokunuşla kopyalamaya izin verir. Yön derece, NATO mil (6400) veya grad olarak gösterilebilir.

## NorthPin'de gece modu ve widget var mı?

Evet, NorthPin'de gece görüşünü korumak için kırmızı gece modu, yüksek kontrastlı dış mekân modu ve ana ekran pusula widget'ı var.

## NorthPin'de reklam veya ücretli sürüm var mı?

Hayır, NorthPin'de reklam ve uygulama içi satın alma yok.

Bu işlevlerin nasıl kullanılacağı [guide.md](guide.md) sayfasında.
