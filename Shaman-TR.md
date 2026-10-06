# Shaman

[EN · English](Shaman) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Shaman** bölümünü aç. Bu sayfa, Water Shield dahil yayımlanan 1.19.4 davranışını açıklar.

## Elemental Shield

| Tercih | Anlamı |
|---|---|
| **Any learned shield** | Öğrenilmiş ve desteklenen Lightning / Water Shield etkilerinden birini kabul eder. Varsayılandır. |
| **Lightning Shield** | Lightning Shield grubunu takip eder. |
| **Water Shield** | Öğrenilmişse Water Shield grubunu takip eder. |
| **Off** | Kalkan takibini kapatır. |

Aktif gösterge; simge, ad, kalan süre ve üç yük noktası gösterebilir. Compact düzeninde noktalar simgenin yanında dikey yerleşir; son yük vurgulanır.

Bu sürümde **kalkan tercihini değiştirmek arayüzün yeniden yüklenmesini tetikler**. Değişiklik savaşta engellenir. Seçimini bir karşılaşma sırasında değil, savaş dışında yap.

## Silahlar

**Weapon imbues** ana eli kapsar. **Off-hand weapon imbue**, uygun bir ikinci el silahı için ayrı hatırlatmadır.

Desteklenen grup **Rockbiter, Flametongue, Frostbrand ve Windfury** içerir. Geçici silah büyüsü yuvasında başka bir etki bulunması, yuvanın boş olduğu şeklinde değerlendirilmez. Addon en iyi silah etkisini senin yerine seçmez veya büyüyü otomatik değiştirmez.

[Meslek kaynaklı silah güçlendirmeleri](Professions-and-Consumables-TR), çantadaki eşyalara bağlı ayrı kontrollerdir.

## Totemler

Yerleştirilmiş totemlerin ömür süreleri savaş dışında da gösterilir. Eksik totem hatırlatmaları savaş sırasında görünür.

Desteklenen buff totemleri, etkilerinin oyuncuya ulaşıp ulaşmadığını da kontrol eder. Totemin hâlâ aktif olması ile oyuncunun buff etkisinde olması farklı şeylerdir. Hasar ve temizleme totemleri, oyuncuya buff vermedikleri için eksik buff olarak değerlendirilmez.

Element renkleri totem gruplarını birbirinden ayırır.

## Kaynaklar ve DoT etkileri

Oyuncu sağlığı savaş dışında **%30'un altında** uyarı verir; mana, desteklenen savaş içi gösterim dahil **%30'un altında** uyarır. Yemek/içmek ilgili hazırlık uyarılarını bastırır.

**Flame Shock**, ayrı [Aktif DoT Takibi](Active-DoTs-TR) çubuğunda desteklenir. Buradaki hasar tahminleri kalkan veya totem mantığının parçası değildir.

Normal Shaman hatırlatma anahtarları başlangıçta açıktır. Karakterin ana anahtarını kapatmak yerine ilgili etki gruplarını tek tek kapatabilirsin.

[Görünüm ve Temalar](Appearance-and-Themes-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:61–65`; `Settings.lua:128–130`; `Settings.lua:335–349`; `ClassCatalog.lua:142–152`; `README.txt:59–67`; `DotCatalog.lua:64–64`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
