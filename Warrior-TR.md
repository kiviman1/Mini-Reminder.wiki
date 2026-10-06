# Warrior

[EN · English](Warrior) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Warrior** bölümünü aç.

## Temel hatırlatmalar

**Battle Shout**; buff durumunu, kullanılabilir rage miktarını ve kalan süreyi takip eder. **Low health**, sağlık **savaş dışında %30'un altına** düştüğünde uyarır.

**Ammunition**, uygun menzilli silah düzeninde **100'ün altındaki** stoku, bitmiş/takılmamış cephaneyi ve cephane uyumsuzluğunu kontrol eder. Bunlar hazırlık kontrolleridir; menzilli saldırı rotasyonu değildir.

Üç normal anahtar da başlangıçta açıktır.

## Tercih edilen duruş ve kalkan ekipmanı

| Tercih | Seçenekler | Varsayılan |
|---|---|---|
| Expected stance | Do not track; Battle Stance; Defensive Stance; Berserker Stance. | Do not track |
| Shield equipment | Do not track; Expect a shield. | Do not track |

Bunlar açıkça belirlenen hazırlık beklentileridir. Defensive Stance seçmek; tank rolü tahmin etmez, kalkan takmaz veya aksiyon çubuklarını değiştirmez.

Oynayışına uygun beklentiyi seç. Duruş veya ekipman değişikliği otomatik yapılmaz.

## İsim plakası işaretleri

**Charge on target nameplate** ve **Intercept on target nameplate**, başlangıçta açık iki bağımsız anahtardır.

İşaret, yalnızca **savaş dışında**, desteklenen yetenek öğrenilmiş, kullanılabilir, menzilde ve bekleme süresi bitmişse mevcut düşman hedefin görünür isim plakasında yanıp söner. Belirli bir aksiyon çubuğu yuvasına ihtiyaç duymaz.

Büyü menzilinde olmak, görüş hattının veya ulaşılabilir bir yolun bulunduğunu kanıtlamaz.

[Charge ve Intercept](Charge-and-Intercept-TR)

## Rend takibi

**Rend**, [Aktif DoT Takibi](Active-DoTs-TR) kapsamındadır. Bu ayrı çubuk aktif süreyi ve isteğe bağlı periyodik hasar tahminini gösterebilir.

`/fwr`, Warrior sınıf kontrollerinin alternatif komutudur. `/fsr charge` veya `/fsr status`, isim plakası işaretleri için tanılama bilgileri sağlayabilir.

[Komutlar ve Kontroller](Commands-and-Controls-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:74–80`; `Settings.lua:139–144`; `ClassCatalog.lua:182–191`; `ChargeReminder.lua:137–175`; `WarriorReminder.lua:427–429`; `DotCatalog.lua:65–65`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
