# Meslekler ve Tüketilebilirler

[EN · English](Professions-and-Consumables) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

**Ayarlar: Consumables**

Bunlar **çantadaki eşyalara göre çalışan hazırlık hatırlatmalarıdır**. Normal takipte, desteklenen kullanılabilir eşya yanında taşıdığın çantalarda bulunmalı; eşleşen veya eşit/daha iyi etkisi eksik olmalıdır.

Banka kapsam dışıdır. Addon eşyayı otomatik satın almaz, üretmez, kuşanmaz veya kullanmaz.

## Silah güçlendirmeleri

| Ayar | Açıklama |
|---|---|
| Sharpening Stones | Uyumlu silah için sahip olduğun en yüksek kullanılabilir seviye. |
| Weightstones | Uyumlu silah için sahip olduğun en yüksek kullanılabilir seviye. |
| Wizard Oils | Desteklenen kullanılabilir silah yağları. |
| Mana Oils | Desteklenen kullanılabilir silah yağları. |

Uygun olduğunda ana el ve ikinci el silah uyumluluğu kontrol edilir. Zehir veya Shaman silah etkisi dahil **geçici büyü yuvasının herhangi bir etkiyle dolu olması rakip güçlendirmeleri bastırır**. Kalıcı silah büyüsü tek başına geçici yuvanın dolu olduğu anlamına gelmez.

Bilinmeyen eşya/büyü durumu, yuvanın boş olduğunun kanıtı sayılmaz.

## İksirler, flasklar ve yiyecekler

**Elixirs**, eksik buff grupları için sahip olduğun kullanılabilir adayları seçer. **Flasks**, tanınan herhangi bir aktif flask etkisini yeterli kabul eder. **Well Fed foods**, tanınan bir Well Fed etkisini kabul eder.

Birden fazla uygun seçenek varsa hatırlatma seçenek sayısını gösterebilir. Seçenekleri incelemek için fareyi üzerine getir.

Addon, tahmin ettiği sınıf rolüne göre hangi yiyecek/flask niteliğinin en iyi olduğuna **karar vermez**. En yüksek seviye, bütün tüketilebilirler arasında genel sıralama değil, **desteklenen etki grubu içindeki** sahip olduğun en yüksek kullanılabilir seviyedir.

## Kamp etkileri

Kamp hazırlığı için ayrıca tanınan uygun kamp ateşi durumu ve okunabilir buff bilgisi gerekir.

| Ayar | Grup / tanınan sınıf buffı eşdeğeri |
|---|---|
| Mana Regen | Mana Well / Blessing of Wisdom |
| Strength | Sharpening Wheel / Strength of Earth |
| Intellect | Incense Candle / Arcane Intellect |
| Attack Power | Lodestone / Blessing of Might |
| Critical Strike | Camp Chair / Moonkin Aura |
| Spirit | Faction Banner / Divine Spirit |
| Stamina | First Aid Kit / Fortitude |
| All Stats | Fish Bowl / Enchanted Lute; eşleşen Kings / Mark karşılıkları |

Listelenen eşdeğerler katalog kurallarıdır; ortak bir niteliği olan ilgisiz buffların birbirinin yerine geçebileceği anlamına gelmez. Yalnızca kamp eşyasına sahip olmak, uygun kamp ateşi koşulu dışında bir hatırlatmayı zorla göstermez.

## Varsayılanlar ve karakter kapsamı

Dört silah güçlendirme anahtarı, iksirler, flasklar, yiyecekler ve sekiz kamp grubu başlangıçta **açıktır**. Aynı Consumables sayfasında yer alsalar da bu anahtarlar **karaktere özeldir**.

Hazırlık uyarıları savaşta, uçuş yolculuğunda ve ilgili General gizleme kurallarına göre bastırılır.

## Önizleme neden sahip olmadığım bir şeyi gösteriyor?

Taşıma modu ve sekiz saniyelik hatırlatma testi, çanta boş olsa bile tüketilebilirler dahil örnekler kullanır. Gerçek çanta kontrollerine dönmek için göstergeleri kilitle ve önizlemenin bitmesini bekle.

Zehir, rune veya shard kalmaması gibi sınıf malzemesi eksikliği uyarıları ayrıdır; eksik eşyanın çantada bulunmasını özellikle gerektirmez.

[Akıllı Hatırlatmalar](Smart-Reminders-TR) · [Ayarlar Rehberi](Settings-Reference-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:95–115`; `ProfessionConsumables.lua:94–160`; `WeaponConsumables.lua:69–121`; `WeaponConsumables.lua:197–237`; `Preferences.lua:72–96`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
