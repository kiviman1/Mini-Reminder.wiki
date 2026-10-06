# Çevre Göstergeleri

[EN · English](Environment-HUD) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

**Ayarlar: Environment**

Hava/saat ve su/nefes **iki ayrı göstergedir**. Suya girmek ana hava panelinin yerini değiştirmez.

## Hava durumu ve saat

| Ayar | Davranış | Yeni kurulum varsayılanı |
|---|---|---|
| Game clock & weather | Sunucu saati, konum, erişilebilir hava durumu ve modellenen hava sıcaklığı. | Açık |
| 24-hour time bar | Large düzeninde gece/şafak/gündüz/alacakaranlık renk rehberi ve saat işareti. | Açık |
| Notify when weather changes | Yaklaşık dört saniye süren kısa hava değişimi mesajı. | Kapalı |
| Clock layout | Ayarlandıktan sonra hatırlatma düzeninden bağımsız Large / Compact. | Yeni kurulumda Large |
| Widget size | Bağımsız %50–150 ölçek. | %70 |

Saat, bilgisayarının yerel saatini değil **sunucu/oyun saatini** okur.

Hava durumu, istemcinin erişime açık hava API'sinden okunur. Desteklenen durumlar arasında açık hava, yağmur, kar, kum fırtınası ve diğer hava durumları bulunur. Eksik/okunamayan hava verisi sessizce “Clear” yapılmaz; kullanılamıyor olarak gösterilir.

Hava değişimi bildirimlerini kapatmak, hava kartının güncellenmesini durdurmaz. 24 saatlik renk çubuğu Compact düzeninde gösterilmez.

## Sıcaklık ne anlama gelir?

**Hava ve su sıcaklıkları addon tarafından modellenir; oyun istemcisinin sağladığı sıcaklık değerleri değildir.**

Model; paketteki bölge/alt bölge iklim profillerini, günün saatini, tarihe bağlı günlük değişimi ve erişilebilir mevcut hava durumunu birleştirir. Değişimleri yumuşatır; desteklenen yerlerde özel konum/su kuralları uygular.

Değerler **°C** olarak gösterilir. 1.19.4 ayarlarında Fahrenheit seçicisi yoktur.

Desteklenmeyen konumlar, instance alanları veya erişilemeyen girdiler **—** gösterebilir. Model, boşlukları resmî ölçümmüş gibi doldurmaz veya gözlenmemiş hava geçmişi uydurmaz.

## Su ve nefes

**Water & breath** bağımsızdır ve varsayılan olarak açıktır. Addon suyla temas bilgisine sahip olduğunda panel açılır.

Yüzme/suda olma durumunu, modellenen su sıcaklığını ve istemci kullanılabilir bir nefes süresi sağladığında ilerleme çubuğuyla **kalan nefesi** gösterebilir. Panel, erişilebilir bilgiye göre otomatik genişler.

Uygulama, “Submerged” etiketi için azalan nefes süresini kanıt olarak kullanır. Suda nefes alma etkileri veya eksik nefes bilgisi varsa daha genel yüzme/suda olma durumu gösterebilir.

Karaya dönüldüğü doğrulandıktan sonra kısa süre kalır; normalde yaklaşık **iki saniye** sonra gizlenir.

**Derinlik, rakım, dikey hız veya geçen dalış süresi göstergesi yoktur.** Nefes verisinin kullanılamaması, addonun sınırsız nefesi doğruladığı anlamına gelmez.

## Yerleşim ve kapsam

Hava ve su için ayrı **boyut, Preview, Move ve Lock** kontrolleri vardır. Bunları savaş dışında taşı. Önizlemeler mevcut konumunun ölçümleri değil, kısa gösterimlerdir.

Gösterge anahtarları, boyutlar ve hava düzeni tercihleri ortak ayarlardır. Gösterge konumları karaktere özeldir; Large ve Compact hava konumları ayrı saklanabilir.

Karakterin ana hatırlatma anahtarı bu göstergeleri de sınırlar. Normal binekte/dinlenirken gizleme seçenekleri, göstergelerin kendi Environment kontrollerinin yerine geçmez.

[Görünüm ve Temalar](Appearance-and-Themes-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:40–47`; `Settings.lua:238–289`; `Settings.lua:663–696`; `EnvironmentAPI.lua:20–40`; `ClimateModel.lua:36–76`; `ClimateModel.lua:85–122`; `ClockWeather.lua:139–195`; `WaterState.lua:4–20`; `WaterEnvironment.lua:63–113`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
