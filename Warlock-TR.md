# Warlock

[EN · English](Warlock) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Warlock** bölümünü aç.

| Ayar | Davranış | Yeni kurulum varsayılanı |
|---|---|---|
| Demon Skin / Armor | Öğrenildikten sonra desteklenen zırh grubundaki etkinin eksikliği. | Açık |
| Healthstone | Desteklenen bir Healthstone taşınmıyorsa uyarır. | Açık |
| Soul Shards | Taşınan envanterde Soul Shard kalmadığında uyarır. | Açık |
| Demon | Beklenen ve öğrenilmiş demon hazırlığı eksikse uyarır. | Açık |
| Low demon health | Ortak çekirdek yolunda savaş dışında, %40'ın altında pet sağlığı hazırlık uyarısı. | Açık |
| Soul Link | Öğrenilmiş Soul Link etkisini oyuncu/pet üzerinde kontrol eder. | Açık |
| Low health | Oyuncu sağlığı savaş dışında %30'un altında. | Açık |
| Low mana | Desteklenen savaş içi gösterim dahil %30'un altında. | Açık |

## Bilinçli olarak demonsız oynama

**Demon preference** başlangıçta **I use a demon** durumundadır. Demon, demon sağlığı ve Soul Link kontrollerini birlikte bastırmak için **I play without a demon** seç.

Soul Link yalnızca öğrenilmişse değerlendirilir. Addon petsiz oynamaya yönelik yetenekleri tahmin etmez, demon seçmez veya otomatik çağırma yapmaz.

## Envanter kuralları

Healthstone ve Soul Shard kontrolleri eksik malzeme uyarılarıdır. Bankadaki eşyalar yanında taşınan malzeme sayılmaz.

Shard hatırlatması **hiç shard kalmadığı** anlamına gelir; sağlanan ayarlarda kullanıcının belirleyebileceği minimum shard stok kaydırıcısı yoktur.

Tanınan yemek/içme durumları, savaş dışında ilgili oyuncu kaynak uyarılarını bastırır.

## DoT takibi

[Aktif DoT Takibi](Active-DoTs-TR) kataloğu **Corruption, Immolate, Bane of Agony, Siphon Life ve Wrack** içerir.

Bütün gruplar öğrenilen büyülere bağlıdır. Tahmin, doğrudan ilk vuruş hasarını değil kalan periyodik hasarı kapsar; her direnç, dispel, iyileştirme, yetenek veya başka değiştiriciyi güvenilir biçimde hesaba katmaz.

Oyunun yerel aktif simge/süre gösterimleri ile büyü kullanımına dayalı hasar tahminleri ayrıdır. Yeniden yükleme, aura süresinin bozulduğu anlamına gelmeden tahmin geçmişini temizleyebilir.

[Ayarlar Rehberi](Settings-Reference-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `ClassCatalog.lua:114–140`; `Settings.lua:133–134`; `Preferences.lua:72–76`; `ReminderCore.lua:141–151`; `ReminderCore.lua:359–403`; `DotCatalog.lua:56–60`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
