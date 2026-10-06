# Komutlar ve Kontroller

[EN · English](Commands-and-Controls) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## Ana komutlar

| Komut | İşlev |
|---|---|
| `/fsrsettings` | Addonun kendi ayar penceresini açar veya kapatır. |
| `/fsr unlock` | Savaş dışında taşıma moduna geçer; karakterin ana hatırlatma anahtarını açar. |
| `/fsr lock` | Hatırlatma konumlarını kilitler ve normal önizlemeyi bitirir. |
| `/fsr test` | Savaş dışında **8 saniyelik** hatırlatma önizlemesi gösterir; ana hatırlatma anahtarını açar. |
| `/fsr reset` | Sınıf/hatırlatma modüllerinin yönettiği konumları sıfırlar. Kayıtlı bütün ayarları fabrika ayarlarına döndürmez. |
| `/fsr on` | Karakterin ana hatırlatma anahtarını açar. |
| `/fsr off` | Karakterin ana hatırlatma anahtarını kapatır. |
| `/fsr status` | Kullanılabilir sınıf/modül durum bilgilerini yazdırır. |
| `/fsrbags on` / `/fsrbags off` | Boş yuva sayaçlarını açar / kapatır. |
| `/fsrbags status` | Çanta sayaçlarının durumunu ve bulunan düğme sayısını yazdırır. |
| `/fsrlang en` / `/fsrlang tr` | Addon arayüzünü İngilizce / Türkçe yapar. |

`/fwr`, `/fhr` ve `/fpr`, ilgili sınıflarda Warrior, Hunter ve Paladin komutlarının alternatifleridir.

**Tüm sınıflarda ayarlar için `/fsrsettings` kullan.** Kaynak kodunda `/fmr` hem ayarlara hem Mage komutlarına atanır. Bu yüzden burada sınıflar arası, çakışmasız bir kısayol olarak önerilmez.

Warrior / Druid isim plakası işaretlerini incelerken Charge modülü yüklüyse `/fsr charge` ek tanılama bilgileri sunar.

## Minimap kontrolleri

| İşlem | Sonuç |
|---|---|
| Sol tık | Ayarları açar / kapatır. |
| Shift + sol tık | Hatırlatmalar için Move / Lock arasında geçiş yapar. |
| Sağ tık | Hatırlatmaları önizler. |
| Shift + sağ tık | Dil menüsünü açar. |
| Sol fare düğmesiyle sürükleme | Minimap düğmesini minimap çevresinde taşır. |

Sağlanan ayarlarda yerleşik “minimap düğmesini gizle” seçeneği yoktur. Önceki Wiki’de bu kontrolün bulunduğu açıklaması 1.19.4 için geçerli değildi.

## Ana anahtar neleri etkiler?

Karakterin ana anahtarı; Aktif DoT Takibi, combo puanları, çevre göstergeleri ve yolculuk/AFK göstergeleri gibi bağlı özellikleri de sınırlar. **Tüm addon yardımcıları için genel bir kapatma düğmesi değildir:** harita rehberi ve çanta sayaçları ayrı yollar kullanır.

Yalnızca bir özelliği gizlemek için `/fsr off` yerine ilgili ayar sayfasını kullan. Hunter cephane göstergelerinin anahtarı boş yuva sayaçlarından ayrıdır.

## Yerleşim ve önizleme

Taşıma, test ve sıfırlama işlemleri ana hatırlatma anahtarını açabilir; bunları bilinçli kullan. `/fsr reset`, bütün ayarları silmek anlamına gelmez.

Çevre önizlemeleri ve Move/Lock kontrolleri **Environment** bölümündedir. **Mini games** sayfasında ayrı bir **20 saniyelik AFK önizlemesi** bulunur.

[Ayarlar Rehberi](Settings-Reference-TR) · [Çanta Çubuğu](Bag-Bar-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `ForeverShamanReminder.lua:488–537`; `ReminderCore.lua:419–453`; `Controls.lua:187–209`; `Settings.lua:836–838`; `MageReminder.lua:340–342`; `BagSpace.lua:143–155`; `Locale.lua:244–247`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
