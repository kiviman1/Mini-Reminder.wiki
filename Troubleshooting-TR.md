# Sorun Giderme

[EN · English](Troubleshooting) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## İlk kontroller

Hedef **Forever 1.60.1** istemcisini ve doğru adlandırılmış sürüm klasörünü kullan. Ayarları **`/fsrsettings`** ile aç. Güncellemeden sonra **savaş dışında** `/reload` dene.

Karakterin ana anahtarını, ilgili özellik anahtarını, öğrenilmiş büyü/eşya gereksinimlerini ve General bölümündeki binekte/dinlenirken/ölüyken gizlemeyi kontrol et. Önizleme görünüm için yararlıdır; gerçek tespitin çalıştığını kanıtlamaz.

## Yaygın belirtiler

| Belirti | Kontrol / açıklama |
|---|---|
| Addon listelenmiyor | `Interface/AddOns/ForeverShamanReminder/ForeverShamanReminder.toc` bulunmalı; ilk kurulumdan sonra yeniden başlat. |
| Blizzard_AuraContainer bağımlılığı eksik | Hedef istemciyi/WoW sürümünü doğrula. Bağımlılık o istemciye aittir. |
| Handa/şehirde hatırlatma yok | Dinlenme alanında gizleme varsayılan olarak açıktır. |
| Savaşta hazırlık uyarısı yok | Malzeme/ekipman/tüketilebilir kontrollerinin çoğu bilerek savaş dışında çalışır. |
| Kaynak eşiği tercihinden farklı | 1.19.4'te eşikler sabittir; ayarlanabilir yüzdeler yoktur. |
| Pet ayarları soluk | Petsiz oynama tercihi ilgili kontrolleri bilerek kapatır. |
| Kalkan seçimi yeniden yüklemeye neden oluyor | Bu sürümde Shaman tercih değişikliğinin beklenen davranışıdır. |
| `/fmr` Mage'de ayarları açmıyor | `/fsrsettings` kullan; kaynakta `/fmr` iki kez kaydedilir. |
| Eşya yokken tüketilebilir örneği görünüyor | Move/Preview modundan çık. Normal takip, taşınan kullanılabilir eşya gerektirir. |
| Kamp eşyası için hatırlatma yok | Tanınan kamp ateşi ve eşdeğer buff koşullarını kontrol et. |
| DoT çubuğu yok | Anahtarını, ana hatırlatma/gizleme kurallarını, desteklenen büyüyü, uygun hedef/isim plakalarını ve gerçek aktif etkiyi kontrol et. |
| DoT simgeleri var ama hasar `—` | Büyü kullanımına dayalı tahmin yok olabilir; yeniden yüklemeden sonra etkiyi tekrar uygula. |
| Ekran dışındaki yaratık DoT çubuğundan kayboluyor | Aktif doğrulama, erişilebilir hedef/isim plakası birimlerine bağlıdır. |
| “May finish” yanlış çıktı | Bu bir tahmindir; kesin sonuç değildir. |
| DoT kartına tıklamak bir şey yapmıyor | Kartlar pasiftir. |
| Combo sayısı yok | Rogue veya Cat Form Druid; düşman hedef, görünür isim plakası, ilgili puanlar ve açık anahtar gerekir. |
| Charge işareti yok | Savaş dışı durum, öğrenilmiş kullanılabilir büyü, doğru form/duruş, menzil, bekleme süresi ve görünür isim plakası gerekir. |
| Boyut/konum değişikliği savaş sonunu bekliyor | Korumalı yerleşim değişiklikleri ertelenebilir. |
| Ayar penceresi ekran dışında kayboldu | Kurtarma davranışını tetiklemek için `/fsrsettings` ile kapatıp yeniden aç. |
| Hava kullanılamıyor diyor veya sıcaklık `—` | Gerekli erişime açık girdi/profil olmayabilir; değer uydurulmaz. |
| Su panelinde nefes geri sayımı yok | İstemci kullanılabilir aktif nefes süresi sağlamıyor olabilir. |
| Aynı uçuşta oyun yeniden açılmıyor | Kapatmak, yolculuk bitene kadar bütün uçuş oyunu oturumunu sonlandırır. |
| AFK sahnesi yok | AFK adventures/ana anahtar açık, AFK durumu doğrulanmış olmalı; savaşta, ölü veya uçuşta olmamalısın. |
| `/fsr off` sonrasında çanta sayıları kalıyor | Çanta sayaçları bağımsızdır. Bag Bar veya `/fsrbags off` kullan; Hunter cephanesinin ayrı anahtarı vardır. |

## Lua hataları veya taint / forbidden-frame hataları

Yalnızca ilk satırı değil, **hatanın ve çağrı yığınının tamamını** kopyala. Savaş sırasında, hedef değiştirirken, taşıma/ölçekleme yaparken veya başka addon açarken oluşup oluşmadığını belirt.

İlgili ayarlar/durum geçerliyken yerleşik raporu oluştur. Görsel sorunlarda gerçek ekran görüntüsü ekle.

1.19.4 değişiklik notları DoT forbidden-frame ve yerleşim sorunları için düzeltmeler listeler. Bu Wiki, düzeltmelerin canlı istemcide bağımsız doğrulandığını söylemez. Sorun yeniden oluşursa yine bildirilmelidir.

## Üçüncü taraf arayüz çakışmaları

Tekrarlanabilen görsel sorunlarda, arayüzü değiştiren diğer addonları bir test oturumu için kapatarak karşılaştır. Sonrasında eski durumlarına getir. Bu, yerel çanta/isim plakası değişikliğini normal hatırlatma ayarından ayırmaya yardımcı olur.

Her üçüncü taraf addonun uyumluluk testinden geçtiğini varsayma.

## Verilerini koru

İlk sorun giderme adımı olarak SavedVariables verilerini silme. Sıfırlamadan önce yedek al; mevcut veri, ayar taşıma hatasını yeniden üretmek için yararlı olabilir.

`/fsr reset`, bütün ayarlar yerine modül konumlarını sıfırlar. Bağımsız bir gösterge hâlâ yanlış yerdeyse kendi Move kontrolünü kullan.

Destek formu taslakları `/reload` sonrasında korunmaz. Önce raporu kopyala.

[Hata Bildirimi](Reporting-Bugs-TR) · [Uyumluluk ve Sınırlamalar](Compatibility-and-Limitations-TR)

---

**1.19.4 kaynak referansları:** `README.txt:4–36`; `README.txt:79–97`; `README.txt:132–160`; `CHANGELOG.md:14–24`; `Settings.lua:335–349`; `Settings.lua:836–838`; `MageReminder.lua:340–342`; `BagSpace.lua:114–151`; `ReminderCore.lua:419–435`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
