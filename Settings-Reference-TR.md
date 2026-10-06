# Ayarlar Rehberi

[EN · English](Settings-Reference) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

Ayarları **`/fsrsettings`** ile aç. Ayarlar otomatik kaydedilir. Bu rehber geliştirme planlarını değil, 1.19.4 paketindeki kontrolleri açıklar.

## Genel görünüm

| Kontrol | Değerler / yeni kurulum varsayılanı | Kapsam |
|---|---|---|
| Hatırlatma düzeni | Large / Compact; **Large**. | Ortak |
| Boyut | %50–150, %5'lik adımlar; **%70**. | Ortak |
| Yerleşim | Grouped / Independent; **Grouped**. | Ortak |
| Binekteyken gizle | **Açık**. | Ortak |
| Şehirlerde / dinlenme alanlarında gizle | **Açık**. | Ortak |
| Ölü / hayalet durumundayken gizle | **Açık**. | Ortak |

Large/Compact bir tema seçicisi değildir. Bu sürümde Modern/WoW Native seçeneği yoktur.

Karakterin ana hatırlatma anahtarı `/fsr on` ve `/fsr off` gibi komutlarla yönetilir; bütün yardımcı özellikleri kapsayan genel bir aç/kapat düğmesi değildir.

## Yardımcı özellik sayfaları

| Sayfa | Anahtarlar | Yeni kurulum varsayılanları |
|---|---|---|
| Active DoTs | Aktif DoT düşman çubuğu; tahmini kalan DoT hasarı. | İkisi de açık |
| Bag Bar | Çanta yuva sayaçları; Hunter cephane sayaçları. | İkisi de açık |
| Environment | Oyun saati ve hava durumu; 24 saatlik zaman çubuğu; su ve nefes. | Açık |
| Environment | Hava durumu değişince bildirim. | **Kapalı** |
| Mini games | Azeroth Air Mail; Azeroth Shooting Gallery; AFK adventures. | Hepsi açık |

Bu yardımcı özellik anahtarları **ortaktır**. Karakter durumu, ana hatırlatma anahtarı veya özelliğin kullanılabilirliği, açık bir özelliği yine de gizleyebilir.

**Environment** bölümünde ayrıca hava ve su için bağımsız %50–150 boyut kontrolleri bulunur; başlangıç değeri %70'tir. Önizleme ve Move/Lock kontrolleri de ayrıdır. **Clock layout**, Large/Compact düzenini bağımsız seçer; su göstergesinin düzeni otomatik uyarlanır.

**Mini games**, 20 saniyelik AFK önizlemesi içerir.

## Harita sayfası

Şu ortak seçenekler başlangıçta **açıktır**: Map guide; keşfedilmemiş araziyi gösterme; keşfedilmemiş alanlarda sis; harita seviyeleri; komşu bölge geçişleri; gemiler ve zeplinler; uçuş noktaları; zindan ve raid girişleri; zindan ve raid haritaları.

Harita rehberinin ana anahtarı alt özellikleri de sınırlar.

[Dünya Haritası Rehberi](World-Map-Guide-TR)

## Tüketilebilirler sayfası

Şu **karaktere özel** seçenekler başlangıçta **açıktır**: Sharpening Stones; Weightstones; Wizard Oils; Mana Oils; Elixirs; Flasks; Well Fed yiyecekleri ve sekiz kamp grubu: Mana Regen, Strength, Intellect, Attack Power, Critical Strike, Spirit, Stamina ve All Stats.

Gerçek takipte hatırlatmaların görünmesi için kullanılabilir eşyaya sahip olman ve desteklenen etkinin eksik olması gerekir.

[Meslekler ve Tüketilebilirler](Professions-and-Consumables-TR)

## Sınıf tercihleri

| Sınıf | Seçici | Yeni kurulum varsayılanı |
|---|---|---|
| Shaman | Öğrenilmiş herhangi bir kalkan / Lightning Shield / Water Shield / Off. | Öğrenilmiş herhangi bir kalkan |
| Hunter | Pet kullanıyorum / Petsiz oynuyorum. | Pet kullanıyorum |
| Warlock | Demon kullanıyorum / Demonsız oynuyorum. | Demon kullanıyorum |
| Paladin | Righteous Fury: Takip etme / Aktif olmasını bekle / Kapalı olmasını bekle. | Takip etme |
| Priest | Shadowform: Takip etme / Aktif olmasını bekle. | Takip etme |
| Warrior | Beklenen duruş: Takip etme / Battle / Defensive / Berserker. | Takip etme |
| Warrior | Kalkan ekipmanı: Takip etme / Kalkan takılı olmasını bekle. | Takip etme |
| Druid | Beklenen form: Takip etme / Bear–Dire Bear / Cat / Moonkin. | Takip etme |

Bu seçiciler ve sınıf hatırlatma anahtarları **karaktere özeldir**. Genel bir rol seçicisi veya belirli bir kişisel Blessing seçicisi yoktur.

Shaman kalkan seçimini savaşta değiştirmek engellenir; seçim başarıyla değiştiğinde arayüz yeniden yüklenir.

Normal sınıf anahtarları başlangıçta açıktır. Açıkça isteğe bağlı olan malzeme kontrolleri, Priest Shadow Protection, Druid Thorns ve Hunter Feed Pet başlangıçta kapalıdır. Charge / Intercept / Feral Charge ve combo puanı anahtarları ilgili sınıflarda başlangıçta açıktır.

Diğer anahtarlar ilgili [sınıf rehberinde](Class-Guides-TR) listelenir.

## Alt bölüm ve komutlar

Ayar penceresinin altında **English**, **Türkçe**, **Report bug** ve **Move / Lock** bulunur. Minimap düğmesine Shift + sağ tıklamak da dil menüsünü açar.

Sağlık, mana, pet sağlığı ve cephane eşikleri kodda sabittir; yüzde veya stok kaydırıcıları yoktur. Yerleşik minimap düğmesini gizleme anahtarı bulunmaz.

[Komutlar ve Kontroller](Commands-and-Controls-TR) · [Hata Bildirimi](Reporting-Bugs-TR)

## Ayarların saklanma kapsamı

| Veri | Saklanma biçimi |
|---|---|
| Genel anahtarlar, görünüm, dil, minimap açısı ve yardımcı özellik seçenekleri | Ortak ayarlar. |
| Sınıf/tüketilebilir anahtarları, beklentiler ve ana hatırlatma anahtarı | Karaktere özel. |
| DoT konumu, çevre göstergelerinin konumları, oyun/AFK konumları ve seçilen harita yol noktası | Karaktere özel. |
| Uçuş oyunlarındaki en iyi skorlar | Ortak yerel ayarlar. |
| Eski sınıf çerçevesi konumları | Bazı eski sınıf veritabanları hesap genelindedir; geçmişten kalan her konumun karaktere özel olduğunu varsayma. |
| Hata raporu taslakları | Yalnızca bellekte; yeniden yüklemede korunmaz. |

Eski sınıf anahtarları uygun olduğunda karakter depolamasına bir kez taşınır. TOC, `ForeverReminderCharacter` yanında eski ortak sınıf veritabanlarını da listeler; bu nedenle Wiki bütün ayarların aynı kapsamda saklandığını söylemez.

---

**1.19.4 kaynak referansları:** `Settings.lua:15–148`; `Settings.lua:194–204`; `Settings.lua:238–289`; `Settings.lua:335–349`; `Settings.lua:645–696`; `Preferences.lua:18–53`; `Preferences.lua:72–96`; `ForeverShamanReminder.toc:8–9`; `README.txt:154–160`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
