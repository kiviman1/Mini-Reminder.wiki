# Görünüm ve Temalar

[EN · English](Appearance-and-Themes) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## 1.19.4'teki görünüm seçenekleri

`/fsrsettings` içindeki **General** bölümünü aç.

| Seçenek | Davranış |
|---|---|
| **Large** | Büyü/eşya simgesi, başlık, ayrıntılar ve varsa kalan süreyi içeren yuvarlatılmış kartlar. |
| **Compact** | Simge odaklı daha küçük göstergeler; varsa kalan süre simgenin altında görünür. |
| **Size** | Ortak hatırlatma ölçeği: **%50–150**, **%5'lik adımlar**. Varsayılan: **%70**. |
| **Grouped** | İlgili hatırlatma gruplarını birlikte taşır. Varsayılan yerleşim modudur. |
| **Independent** | Desteklenen göstergeleri birbirinden bağımsız taşır. |
| **Move / Lock** | Yerleşimi açar; ardından konumları yanlışlıkla sürüklemeye karşı kilitler. |

Mevcut kayıtlı görünüm tercihleri korunur. Önizleme örnekleri düzenleri gösterir; ilgili büyünün veya eşyanın gerçek durumda kullanılabildiğini kanıtlamaz.

## Tema durumu

**Bu sürümde Modern / WoW Native tema seçicisi yoktur.**

Ayar penceresi ve hatırlatma kartları paketteki özel görünümü kullanır. Addonun bazı bölümlerinde oyunun yerel büyü simgeleri, harita görselleri ve yerel aura çizim API'leri kullanılır. Bunlar, bütünüyle WoW'un yerel pencere temasına geçildiği anlamına gelmez.

Large / Compact, **yerleşim düzenleridir**; Modern / WoW Native temaları değildir. Gelecekteki tema güncellemesi ancak yayımlanan pakete girdikten sonra belgelenmelidir.

## Yükler ve süreler

Lightning / Water Shield üç dairesel yük göstergesi kullanır. Compact düzeninde bunlar simgenin yanında dikey durur. Inner Fire'ın Compact düzeninde sayısal yük göstergesi vardır. Her ikisi de son yüke dikkat çeker.

Süreler yalnızca ilgili modül ve istemci bu veriyi sağladığında gösterilir.

## Yardımcı özelliklerin bağımsız boyutları

Ortak ölçek, DoT çubuğunu ve hedefin isim plakası göstergelerini de boyutlandırır. Hava ve su için **Environment** bölümünde ayrı boyut kontrolleri bulunur; ikisi de başlangıçta %70'tir.

Hava göstergesinin kendi Large / Compact düzeni vardır. Su göstergesi, kullanılabilir su/nefes bilgisine göre düzenini otomatik değiştirir; ayrı bir Large / Compact seçicisi yoktur.

Uçuş oyunu ve AFK pencereleri hatırlatma ölçeğini izlemek yerine kendi boyutlarını korur.

## Güvenli taşıma

Move seçeneğini savaş dışında kullan. DoT çubuğunun tutamacı içeriğin üstünde kalır. Hava ve su göstergelerinin ayrı Move/Lock kontrolleri vardır.

Bazı korumalı çerçeve güncellemeleri savaş bitene kadar bekler. Ayar penceresi tamamen ekran dışına taşındığında ayarları yeniden açarak geri getir.

[Çevre Göstergeleri](Environment-HUD-TR) · [Aktif DoT Takibi](Active-DoTs-TR) · [Komutlar ve Kontroller](Commands-and-Controls-TR)

---

**1.19.4 kaynak referansları:** `Appearance.lua:37–75`; `Settings.lua:515–553`; `Settings.lua:663–696`; `README.txt:59–64`; `WaterEnvironment.lua:63–92`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
