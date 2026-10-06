# Priest

[EN · English](Priest) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Priest** bölümünü aç.

| Ayar | Davranış | Yeni kurulum varsayılanı |
|---|---|---|
| Fortitude | Power Word: Fortitude / Prayer grubu ve tanınan eşdeğerleri. | Açık |
| Inner Fire | Aktif/eksik etki; kullanılabildiğinde yerel süre ve yük gösterimi. | Açık |
| Divine Spirit | Öğrenilmiş Spirit grubu ve tanınan eşdeğerleri için hazırlık kontrolü. | Açık |
| Low health | Savaş dışında %30'un altında. | Açık |
| Low mana | Savaş dahil %30'un altında. | Açık |
| Shadow Protection | İlgili büyü öğrenildikten sonra isteğe bağlı hazırlık kontrolü. | Kapalı |
| Shadowform preference | Do not track veya Expect active. | Do not track |

## Inner Fire yükleri

Inner Fire, hazırlık hatırlatmasının yanında aktif takip göstergesidir. Compact düzeninde **sayısal yük sayacı** korunur. Son yük vurgulanır.

Aktif süre/kart görünmesi buffın eksik olduğu anlamına gelmez. Savaşta, oyunun yerel olumlu aura gösterimi ile eksik durum çıkarımı ayrı tutulur.

## Buff alternatifleri

Katalog; ilgili parşömen/kamp grupları dahil belirtilen Fortitude ve Spirit eşdeğerlerini kabul eder. Rastgele yiyecek, iksir veya ilgisiz nitelik artışları bu kontrollerin yerine geçmez.

Öğrenmediğin büyülerin kontrolleri gösterilmez.

## DoT takibi

[Aktif DoT Takibi](Active-DoTs-TR), **Shadow Word: Pain**, **Devouring Plague** ve **Holy Fire** büyüsünün periyodik bölümünü içerir.

Kullanılabilirlik öğrenilen büyülere bağlıdır; bir grubun listelenmesi her Priest'in onu kullanabileceği anlamına gelmez. Bu paketin kataloğunda Vampiric Touch **yoktur**.

Hasar tahminleri ilk doğrudan vuruşu içermez ve kesin öldürme tahmini değildir.

[Görünüm ve Temalar](Appearance-and-Themes-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `ClassCatalog.lua:35–73`; `Preferences.lua:5–15`; `ReminderCore.lua:359–403`; `README.txt:59–64`; `DotCatalog.lua:1–9`; `DotCatalog.lua:61–63`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
