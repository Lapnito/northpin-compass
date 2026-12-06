# NorthPin True North Compass nasıl kullanılır

Geliştirici tarafından güncel tutulur (lapnito.cz s.r.o.). Mağazalarla 2026-11-27 tarihinde karşılaştırılarak doğrulandı.

## NorthPin'i kullanmak için neye ihtiyacım var?

Manyetometresi olan ve NorthPin yüklü bir iPhone veya Android telefona ihtiyacınız var. Hesaba veya internet bağlantısına gerek yok. Gerçek kuzey için ya tek seferlik bir konum tespiti ya da koordinatlarınız gerekir. Mağaza bağlantıları [availability.md](availability.md) sayfasında.

## NorthPin ile güvenilir bir yön nasıl alırım?

1. Mıknatıslardan, metal yüzeylerden, araç tutucularından ve elektronik cihazlardan uzaklaşın. Geliştiricinin README dosyası bunları yanlış ölçümün yaygın nedenleri olarak sayar.
2. NorthPin'i açın ve yönü derece olarak okuyun.
3. Manyetik alan şiddetini mikrotesla cinsinden kontrol edin. README, Dünya'nın alanı için normal aralığı yaklaşık 25 ile 65 mikrotesla olarak verir.
4. NorthPin parazit uyarısı verirse açık bir alana geçin ve yeniden kontrol edin.

## Pusulayı nasıl kalibre ederim?

1. NorthPin'de rehberli kalibrasyonu açın.
2. Telefonu tutun ve havada yavaşça sekiz rakamı çizin.
3. Uygulama sensörün kalibre edildiğini gösterene kadar devam edin.

## NorthPin'i gerçek kuzeye nasıl geçiririm?

1. Manyetik kuzeyden gerçek kuzeye geçin.
2. Tek seferlik konum tespitine izin verin ya da koordinatlarınızı elle girin.
3. NorthPin manyetik sapmayı çevrimdışı WMM modelinden uygular.

## Sabit bir kerterizi nasıl takip ederim?

1. İstediğiniz yöne dönün ya da kerterizi seçin.
2. Kerterizi sabitleyin.
3. Hedefe gelene kadar sağ/sol yönlendirmesini izleyin.

## Yol noktası kaydedip nasıl geri dönerim?

1. Yönü adlandırılmış bir yol noktası olarak kaydedin.
2. Geri dönmek için o yol noktasının ters kerterizini kullanın.

## Pusulayı gece veya güçlü güneşte nasıl okurum?

Karanlıkta kırmızı gece modunu açın. Parlak güneş ışığında dış mekân modunu kullanın.

## Konumumu belirli bir biçimde nasıl paylaşırım?

DD, DMS, UTM veya MGRS seçin ve koordinatları tek dokunuşla kopyalayın.

## Uygulama olmadan gerçek kuzeyi nasıl bulurum?

Geliştiricinin README dosyası ilkeyi açıklar. Manyetik pusula manyetik kuzeyi gösterir. Gerçek kuzey ondan, bulunduğunuz yere bağlı olan manyetik sapma kadar farklıdır. Metal ve elektronikten uzakta manyetik bir ölçüm alın, sonra bunu konumunuzdaki yerel sapmaya göre düzeltin.

Her işlevle ilgili daha fazla ayrıntı [features.md](features.md) sayfasında.
