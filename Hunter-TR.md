# Hunter

[EN · English](Hunter) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Hunter** bölümünü aç.

| Ayar | Davranış | Yeni kurulum varsayılanı |
|---|---|---|
| Ammunition | 100'ün altında, bitmiş/takılmamış veya takılı menzilli silahla uyumsuz cephane. | Açık |
| Call / revive pet | Beklenen pet yoksa veya ölüyse savaş dışında uyarır. | Açık |
| Aspect | Desteklenen bir Aspect aktif değilse savaş dışında uyarır. | Açık |
| Low health | Oyuncu sağlığı savaş dışında %30'un altında. | Açık |
| Low mana | Oyuncu manası savaş dahil %30'un altında. | Açık |
| Pet health | Pet sağlığı savaş dahil %40'ın altında. | Açık |
| Pet happiness / Feed Pet | İlgili yetenek öğrenilmişse mutsuz pet için uyarır. | Kapalı |

## Bilinçli olarak petsiz oynama

**Pet preference** başlangıçta **I use a pet** durumundadır. Pet, pet sağlığı ve mutluluk kontrollerini birlikte kapatmak için **I play without a pet** seç.

İlgili kontroller soluk görünür. Bu beklenen davranıştır; addonun pet verilerini kaybettiği anlamına gelmez.

Mutluluk kontrolü, en yüksek mutluluğun altındaki her değere değil, istemcinin **unhappy** durumuna tepki verir. Peti otomatik beslemez.

## Kaynak uyarılarının bastırılması

Yemek ve içmek, savaş dışında ilgili oyuncu kaynak uyarılarını bastırır. Pet kaynaklarının ayrı kontrolleri vardır.

## Çanta düğmelerinde cephane

Ayrı **Bag Bar → Hunter ammunition counters** seçeneği, her quiver/ammo pouch içindeki cephane miktarını gösterir. 100'ün altındaki sayılar kırmızı olur.

Bu özellik hem Hunter düşük cephane hatırlatmasından hem boş yuva sayacı anahtarından bağımsızdır.

[Çanta Çubuğu](Bag-Bar-TR)

## DoT takibi

[Aktif DoT Takibi](Active-DoTs-TR) kataloğu **Serpent Sting** ve koşullu bir **Lacerate** grubu içerir. Lacerate için desteklenen büyünün gerçekten öğrenilmiş olması gerekir; her Hunter'ın buna sahip olduğu varsayılmaz.

Bu sürümde tuzaklar genel DoT takibi kapsamında değildir.

`/fhr`, Hunter sınıf kontrollerinin alternatif komutudur.

[Komutlar ve Kontroller](Commands-and-Controls-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:87–94`; `Settings.lua:131–132`; `ClassCatalog.lua:193–196`; `Preferences.lua:72–76`; `ReminderCore.lua:303–307`; `BagSpace.lua:114–123`; `DotCatalog.lua:75–76`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
