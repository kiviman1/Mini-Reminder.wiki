# Paladin

[EN · English](Paladin) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Paladin** bölümünü aç.

## Seal ve kişisel Aura

**Seal**, desteklenen aktif veya eksik Seal etkisini ve kalan süresini takip eder; savaşta da gösterilir.

**Aura**, kendi desteklenen Paladin aura'n kapalıysa savaş dışında uyarır. Bu, grup genelinde aura görevlendirmesi değil, kişisel hazırlıktır.

## Kişisel Blessing

**Personal Blessing**, tanınan greater/alternatif etkiler dahil desteklenen kişisel Blessing grubunu kontrol eder.

1.19.4'te **belirli bir tercih edilen Blessing seçicisi yoktur**. Ayar, etki grubunun kontrolünü açar; Might ile Wisdom arasında seçim yaptırmaz veya grubun buff dağılımını yönetmez.

Kabul edilen grup, belgelenen kamp karşılıklarını da içerir. Hiçbir Blessing otomatik kullanılmaz.

## Righteous Fury

| Tercih | Davranış |
|---|---|
| **Do not track** | Righteous Fury beklentisi yoktur. Varsayılandır. |
| **Expect active** | Öğrenilmiş etkinin aktif olması beklenirken eksikse uyarır. |
| **Expect inactive** | Etki aktifse ve kaldırılması bekleniyorsa uyarır. |

Bunlar hazırlık beklentileridir. Rolünü tahmin etmez veya buffı senin yerine açıp kapatmaz.

## Kaynaklar ve büyü malzemesi stoku

Oyuncu sağlığı **savaş dışında %30'un altında** uyarır. Mana, savaş içi gösterim dahil **%30'un altında** uyarır. İlgili yemek/içme durumları, kaynak hazırlık uyarılarını bastırır.

**Greater Blessing reagents**, desteklenen bir Greater Blessing öğrenilmişse eksik **Symbols of Kings** malzemesini bildirir. Bu malzeme kontrolü varsayılan olarak **kapalıdır**.

Seal, Aura, kişisel Blessing, sağlık ve mana anahtarları normalde başlangıçta açıktır.

## DoT kapsamı

1.19.4 DoT kataloğunda Paladin grubu yoktur. Özellikle Consecration/zemin etkilerinin Aktif DoT Takibi çubuğunda izleneceği söylenmez.

`/fpr`, Paladin sınıf kontrollerinin alternatif komutudur.

[Ayarlar Rehberi](Settings-Reference-TR) · [Uyumluluk ve Sınırlamalar](Compatibility-and-Limitations-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:81–86`; `Settings.lua:135–136`; `ClassCatalog.lua:35–46`; `ClassCatalog.lua:169–180`; `DotCatalog.lua:1–9`; `DotCatalog.lua:37–43`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
