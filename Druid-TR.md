# Druid

[EN · English](Druid) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

`/fsrsettings` içindeki **Druid** bölümünü aç.

| Ayar | Davranış | Yeni kurulum varsayılanı |
|---|---|---|
| Mark / Gift of the Wild | Desteklenen Mark/Gift grubu ve tanınan eşdeğer kamp etkisi için hazırlık kontrolü. | Açık |
| Low health | Savaş dışında %30'un altında. | Açık |
| Low mana | Desteklenen savaş içi gösterim dahil %30'un altında. | Açık |
| Thorns | Öğrenilmiş buff için isteğe bağlı hazırlık kontrolü. | Kapalı |
| Expected form | Do not track; Bear / Dire Bear; Cat Form; Moonkin Form. | Do not track |
| Feral Charge on target nameplate | Mevcut forma uygun, öğrenilmiş Charge için savaş dışı işaret. | Açık |
| Combo points on target nameplate | Cat Form'dayken mevcut hedefteki 1–5 puan; savaş dahil. | Açık |

## Form beklentileri

Seçilen form, açıkça belirlenen bir hazırlık tercihidir. Addon Feral/Balance/restoration rolü tahmin etmez veya seni otomatik olarak başka forma geçirmez.

Mana mantığı formu dikkate alır. Enerji çubuğu görünmesinin manayı her durumda önemsiz kıldığını varsaymak yerine, uygun olduğunda Cat Form'da mana bilgisini destekler.

## Feral Charge

İsim plakası işareti, öğrenilmiş ve desteklenen **mevcut forma uygun Bear/Cat çeşidini** kullanır. Düşman hedefin görünür isim plakası, kullanılabilirlik, menzil ve hazır olma koşulları gerekir.

Petin Charge yeteneğini takip etmez, görüş hattını garanti etmez ve genel bir savaş içi rotasyon işareti olarak görünmez.

[Charge ve Intercept](Charge-and-Intercept-TR)

## Combo puanları

Combo göstergesi **Feral Charge'dan ayrıdır** ve mevcut hedefin isim plakası üstünde kendi alanında durur. Yalnızca Cat Form'da geçerlidir; uygun hedef/puan durumu yoksa gizlenir.

[Combo Puanları](Combo-Points-TR)

## DoT grupları

Katalog; öğrenilmiş büyülere ve desteklenen aktif auralara bağlı olarak **Moonfire, Entangling Roots, Insect Swarm, Rake, Rip, Pounce ve Lacerate** içerir.

Bitirici hareketlere veya birikme sayısına bağlı hasar yine bir tahmindir. Periyodik bölümler ilk vuruştan veya sersemletmeden ayrı takip edilir.

[Aktif DoT Takibi](Active-DoTs-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `ClassCatalog.lua:94–112`; `Settings.lua:120–123`; `Settings.lua:146–148`; `ReminderCore.lua:226–243`; `ChargeReminder.lua:64–78`; `DotCatalog.lua:68–74`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
