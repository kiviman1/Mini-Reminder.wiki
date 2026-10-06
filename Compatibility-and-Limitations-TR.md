# Uyumluluk ve Sınırlamalar

[EN · English](Compatibility-and-Limitations) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## Hedef sürüm

Bu belgeler, **Forever 1.60.1 / Interface 16001** için sağlanan **Forever Mini Reminder 1.19.4** paketine bağlıdır. Retail, Classic Era, Hardcore veya başka bir WoW sürümüyle uyumluluğu doğrulamaz.

**Blizzard_AuraContainer** bağımlılığını hedef istemci sağlar. Kurulum klasörü **`ForeverShamanReminder`** olarak korunmalıdır.

Paketin DoT kataloğu, kaynak veriyi **1.60.1.70205** olarak belirtir. Bu, katalog verisinin kökenidir; kullanıcının mevcut istemci build'inin bağımsız test edildiği anlamına gelmez.

## Bu sürümün sunmadıkları

| Sunulmayan / vaat edilmeyen | Gerçek kapsam |
|---|---|
| Modern / WoW Native tema geçişi | Large / Compact düzenleri ve paketteki özel görünüm. |
| Çok adımlı kurulum sihirbazı | Yeni hesap verileri için bir kez gösterilen karşılama paneli. |
| Genel Tank / Healer / DPS rol seçimi | Açıkça belirlenen sınıfa özel beklenti seçicileri. |
| Ayarlanabilir sağlık/mana/cephane eşikleri | Kodda sabit eşikler ve etki grubu aç/kapat anahtarları. |
| Yerleşik minimap gizleme ayarı | Düğme taşıma, ayarlar, önizleme ve dil kontrolleri. |
| Belirli kişisel Blessing seçicisi | Desteklenen Blessing grubu kontrolü. |
| DoT kartına tıklayıp hedef seçme veya büyü kullanma | Pasif düşman kartları. |
| Her sınıftaki bütün periyodik etkiler | Paketlenmiş öğrenilen büyü kataloğu; Paladin grubu yoktur. |
| Kesin DoT öldürme tahmini | Büyü kullanımına dayalı kalan hasar tahminleri. |
| Tam kalıcı ekran dışı aura takibi | Erişilebilir hedef/isim plakası gözlemleri. |
| Resmî oyun sıcaklıkları | Addonun modellediği hava/su değerleri. |
| Derinlik, rakım, dikey hız veya geçen dalış süresi | Su durumu ve kullanılabildiğinde kalan nefes. |
| Otomatik rapor gönderme | Kopyalanabilir e-posta metni. |
| Rotasyon, otomatik buff/büyü/eşya kullanımı | Bilgi ve hazırlık hatırlatmaları. |

## Kısıtlı veri ve savaş

Bazı bilgiler savaşta kullanılamaz veya kısıtlanır. Addon, ilgili aktif aura/kaynak göstergeleri için desteklenen yerel bağlantıları kullanır; okunamayan veriyi doğrulanmış eksik etki saymaktan kaçınır.

Hazırlık kontrolleri ve Charge işaretleri genel savaş içi özellikler değildir. Bazı korumalı konum/yerleşim güncellemeleri savaş sonuna ertelenir.

Bu belgeler addonun Lua/taint hatası içermediğini garanti etmez. Sürüm notları amaçlanan düzeltmeleri açıklar; sorunları yeniden üretmek için hedef istemci gerekir.

## Diğer addonlar ve haritalar

Harita görselleri, instance tarayıcısı ve yol noktası işlevleri için harici harita görseli veya yol noktası addonu gerekmez. İşaretçi ve harita kapsamı desteklenen veri ve mevcut istemci görselleriyle sınırlıdır; her rota veya özel katın eksiksiz olduğunu kanıtlamaz.

Çanta değiştiren veya isim plakalarını yeniden düzenleyen addonlar, erişilebilir yerel arayüz öğelerini değiştirebilir. Belirli bir üçüncü taraf addonla birlikte çalışma bu belge incelemesinde test edilmemiştir.

## Doğrulama kapsamı

Wiki, sağlanan TOC, Lua uygulaması, README ve değişiklik notlarıyla karşılaştırıldı. **Çalışan bir WoW istemcisinde test edilmedi.** Ekran görüntüsü veya performans ölçümü uydurulmadı.

[Kaynak Politikası](Credits-and-Sources-TR) · [Sorun Giderme](Troubleshooting-TR) · [Hata Bildirimi](Reporting-Bugs-TR)

---

**1.19.4 kaynak referansları:** `ForeverShamanReminder.toc:1–9`; `README.txt:4–10`; `README.txt:52–57`; `README.txt:79–97`; `README.txt:127–160`; `Settings.lua:15–148`; `DotCatalog.lua:1–12`; `DotTargeting.lua:1–10`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
