# Kurulum ve İlk Ayarlar

[EN · English](Installation-and-Setup) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## Desteklenen paket

Bu rehber, **WoW: Forever 1.60.1 / Interface 16001** için paketlenmiş **Forever Mini Reminder 1.19.4** sürümüne aittir. Diğer WoW sürümleri bu yayının hedefi değildir.

Görünen ad **Forever Mini Reminder** olsa da kurulum klasörü ve TOC dosyası eski **`ForeverShamanReminder`** adını korur.

## Elle kurulum

1. Sürüm ZIP dosyasından `ForeverShamanReminder` klasörünü çıkar.
2. Klasörü doğrudan **Forever istemcisinin** `Interface/AddOns` dizinine yerleştir.
3. Şu dosyanın bulunduğunu kontrol et:

   ```text
   Interface/AddOns/ForeverShamanReminder/ForeverShamanReminder.toc
   ```

4. İlk kurulumda istemciyi yeniden başlat. AddOns listesinde **Forever Mini Reminder** eklentisini etkinleştir.
5. Mevcut kurulumu güncelledikten sonra savaş dışında `/reload` kullan.

Klasörü `ForeverMiniReminder` olarak yeniden adlandırma; ZIP açılırken fazladan bir üst klasör oluşmamasına dikkat et. Bazı görseller sürüm paketindeki klasör yolunu kullanır.

Paket, **`Blizzard_AuraContainer`** bağımlılığını tanımlar. Bunu hedef istemci sağlar; başka bir WoW sürümü için hazırlanmış indirmeyle değiştirme.

## İlk açılış

Yeni hesap verilerinde **Settings** ve **Got it** düğmelerini içeren, bir kez gösterilen karşılama penceresi açılabilir. Mevcut kurulumlar bu pencereyle özellikle kesintiye uğratılmaz.

Bu, kısa bir karşılama ekranıdır; **çok adımlı kurulum sihirbazı değildir**.

Ayarları **`/fsrsettings`** veya minimap düğmesiyle aç. **General** bölümünde Large veya Compact seç; boyutu ve gruplu ya da bağımsız yerleşimi ayarla. Yeni kurulumlar **%70 boyutunda Large** ile başlar.

Sınıf sayfanı açıp kullandığın duruma özel beklentileri belirle. Genel bir Tank / Healer / DPS rol seçicisi yoktur.

## Yerleşim

**Move** seçeneğini aç, ilgili hatırlatma grubunu veya göstergeyi sürükle, ardından **Lock** kullan. DoT çubuğunun etiketli bir taşıma tutamacı vardır. Çevre göstergelerinin ayrı Move/Lock kontrolleri **Environment** bölümündedir.

Çerçeveleri savaş dışında düzenle. Bazı korumalı değişiklikler savaş bitene kadar ertelenir. Ayar penceresi tamamen ekran dışına taşındıysa ayarları yeniden açmak pencereyi geri getirir.

## Güncelleme ve kayıtlı ayarlar

Sürüm, uyumlu ayarları koruyacak şekilde tasarlanmıştır. Sınıf seçenekleri eski ortak depolamadan karakter başına bir kez taşınır. Ortak görünüm, dil ve yardımcı özellik tercihleri karakter tercihlerinden ayrı tutulur.

Geliştirme sürümündeki ayarlar yayımlanan sürüme aktarılmaz. Normal güncelleme sırasında SavedVariables verilerini silme; elle sıfırlama yapmadan önce mevcut verileri yedekle.

[Komutlar ve Kontroller](Commands-and-Controls-TR) · [Ayarlar Rehberi](Settings-Reference-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `ForeverShamanReminder.toc:1–9`; `README.txt:4–36`; `Welcome.lua:68–100`; `Preferences.lua:18–53`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
