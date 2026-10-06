# Akıllı Hatırlatmalar

[EN · English](Smart-Reminders) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## İki tür gösterge

**Hazırlık uyarıları**, eksik bir etkiyi, malzemeyi veya beklenen durumu belirtir. **Aktif takip göstergeleri** ise Seal süresi, kalkan yükleri veya yerleştirilmiş totemler gibi devam eden yararlı bilgileri gösterir.

Bir kartın görünmesi her zaman bir sorun olduğu anlamına gelmez. Benzer şekilde hazırlık uyarılarını kapatmak bağımsız harita ve çanta yardımcılarını gizlemez.

## Bir hatırlatmayı ne belirler?

Kontroller; karakterin öğrendiği büyüleri, etkin etki gruplarını ve açıkça seçtiğin tercihleri kullanır. Addon, yeteneklerinden rol tahmin edip senin yerine bir karakter dizilimi seçmez.

Bazı buff gruplarında eşdeğer etkiler tanınır. Örneğin belgelenen Intellect, Fortitude ve Spirit alternatifleri ilgili kontrolleri karşılayabilir; herhangi bir nitelik artışı bütün sınıf bufflarıyla eşdeğer sayılmaz.

Okunamayan oyun verileri, bir etkinin eksik olduğunun kanıtı olarak değerlendirilmez.

## Sabit kaynak eşikleri

| Kontrol | Tetiklenme koşulu |
|---|---|
| Oyuncu sağlığı | %30'un altında; normalde savaş dışında. |
| Oyuncu manası | %30'un altında; destekleyen göstergeler savaşta da çalışır. |
| Pet sağlığı | %40'ın altında; Hunter'ın ayrı pet sağlığı göstergesi savaşta da çalışır. |
| Cephane | 100'ün altında ya da duruma göre takılmamış / tükenmiş / uyumsuz cephane. |

Bunlar kodda belirlenmiş eşiklerdir; 1.19.4'te **kullanıcının ayarlayabileceği yüzde kaydırıcıları değildir**. Pet ve kaynak desteği sınıfa göre değişir.

Yemek yemek veya içmek, savaş dışında ilgili oyuncu kaynak uyarılarını bastırır. Bütün özellikleri bastırmaz.

## Yolculukta, dinlenirken veya ölüyken gizleme

**General** bölümünde varsayılan olarak açık üç bağımsız anahtar bulunur:

- **Hide while mounted** — Binekteyken gizle.
- **Hide in cities / resting areas** — Şehirlerde / dinlenme alanlarında gizle.
- **Hide while dead / ghost** — Ölü / hayalet durumundayken gizle.

“Dinlenme”, hanlar dahil istemcinin dinlenme durumunu kullanır; yalnızca bölge adına bakılmaz. Ortak gizleme kuralları Aktif DoT Takibi ve combo puanları için de geçerlidir. Uçuş noktaları arası yolculukta ek gizleme uygulanır.

Diğer yardımcıların kendi görünürlük kuralları ve ayarları vardır.

## Savaş davranışı modüle göre değişir

Envanter, ekipman, tüketilebilir ve tercih edilen durumla ilgili hazırlık kontrollerinin çoğu savaş dışında çalışır. Desteklenen aktif aura göstergeleri, mana uyarıları, DoT takibi ve combo puanları savaşta da çalışabilir. Totemlerin özel bir kuralı vardır: yerleştirilmiş totemlerin süreleri savaş dışında kalabilirken eksik totem uyarıları savaşta çalışır.

Charge / Intercept / Feral Charge işaretleri **savaş dışı** özelliklerdir.

## Önizleme ile canlı takip arasındaki fark

Kısa önizleme için minimap düğmesine sağ tıkla veya `/fsr test` kullan. Çantalar boşken bile önizleme tüketilebilir örnekleri gösterebilir. Bu, gerçek takipte eşyanın çantada bulunması kuralını değiştirmez.

“Yiyecek üret” veya “Soul Shard kalmadı” gibi malzeme uyarıları, ilgili malzeme yokken özellikle görünür. Bunları, kullanılabilir bir eşyaya sahip olmayı gerektiren meslek/tüketilebilir hatırlatmalarıyla karıştırma.

[Sınıf Rehberleri](Class-Guides-TR) · [Tüketilebilirler](Professions-and-Consumables-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Context.lua:5–24`; `README.txt:52–67`; `ReminderCore.lua:226–307`; `ReminderCore.lua:359–404`; `ProfessionConsumables.lua:108–160`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
