# Mage

[EN · English](Mage) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Mage** bölümünü aç.

| Ayar | Davranış | Yeni kurulum varsayılanı |
|---|---|---|
| Conjured food | İlgili büyü öğrenildikten sonra desteklenen üretilmiş yiyecek kalmadığında hatırlatır. | Açık |
| Conjured water | Desteklenen üretilmiş su kalmadığında hatırlatır. | Açık |
| Mana Gem | Desteklenen mana taşı kalmadığında hatırlatır. | Açık |
| Arcane Intellect | Desteklenen Intellect grubunu ve tanınan alternatiflerini kontrol eder. | Açık |
| Armor buff | Desteklenen Frost, Ice veya Mage Armor etkisini kabul eder. | Açık |
| Low mana | Savaş dahil %30'un altında. | Açık |
| Low health | Savaş dışında %30'un altında. | Açık |
| Teleport reagents | Desteklenen bir Teleport büyüsü öğrenildikten sonra Rune of Teleportation eksikliği. | Kapalı |
| Portal reagents | Desteklenen bir Portal büyüsü öğrenildikten sonra Rune of Portals eksikliği. | Kapalı |

## Malzeme uyarıları ile tüketilebilir buff önerileri farklıdır

Yiyecek, su, taş ve büyü malzemesi kontrolleri **envanterdeki eksikleri** özellikle bildirir. Ayrı [Tüketilebilirler](Professions-and-Consumables-TR) modülü ise çantanda zaten bulunan eşyalarla hazırlık önerir.

Tanınan yemek/içme durumları, savaş dışında ilgili kaynak hatırlatmalarını bastırır. Hiçbir eşya otomatik üretilmez veya tüketilmez.

## Buff alternatifleri

Intellect kontrolleri katalogdaki eşdeğer Intellect parşömeni/kamp etkilerini kabul eder. Addon, her yiyecek veya iksir kaynaklı nitelik artışını Intellect yerine saymaz. Armor ayrı bir buff grubudur.

## DoT takibi

Paketin [Aktif DoT Takibi](Active-DoTs-TR) kataloğu, öğrenilmiş büyülere ve görülebilen aura verilerine bağlı olarak **Fireball**, **Pyroblast** ve **Frostfire Bolt** büyülerinin zamanla hasar veren bölümlerini içerir.

Kalan hasar tahmini ilk doğrudan vuruşu değil, periyodik hasarı kapsar.

## Ayarlar kısayolu

Ayarları açmak için **`/fsrsettings`** kullan. `/fmr`, hem ayar modülü hem Mage komut modülü tarafından kaydedilir; çakışmasız bir ayar kısayolu olarak buna güvenme.

[Komutlar ve Kontroller](Commands-and-Controls-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:66–73`; `ClassCatalog.lua:35–46`; `ClassCatalog.lua:154–167`; `DotCatalog.lua:77–79`; `MageReminder.lua:340–342`; `Settings.lua:836–838`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
