# Charge, Intercept ve Feral Charge

[EN · English](Charge-and-Intercept) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## Kullanılabilir işaretler

| Sınıf | Ayar |
|---|---|
| Warrior | **Charge on target nameplate** |
| Warrior | **Intercept on target nameplate** |
| Druid | **Feral Charge on target nameplate** |

Bunlar ayrı, karaktere özel ayarlardır. İlgili işaretler varsayılan olarak **açıktır**.

## İşaret ne zaman görünür?

Seçilen canlı düşman hedefin görünür isim plakası olmalıdır. Desteklenen yetenek öğrenilmiş, kullanılabilir, büyünün menzilinde ve bekleme süresi bitmiş olmalıdır.

İşaret **yalnızca savaş dışında** yanıp söner. Aksiyon çubuğunda bir yuvaya ihtiyaç duymaz.

Druid için mevcut forma uygun, desteklenen ve öğrenilmiş Bear/Cat Feral Charge çeşidi seçilir. Bu, pet Charge takibi değildir.

## Neyi kanıtlamaz?

Hazır/menzilde işareti, görüş hattını veya yürünebilir bir yolu doğrulamaz. Büyünün başarılı olacağını garanti etmez ve büyüyü kullanmaz.

İşaretin görünmemesi, mevcut duruş/formun veya kaynaklarının büyüyü kullanılabilir kılmadığı anlamına gelebilir. Ayrıca erişilebilir isim plakası olmayabilir veya istemci gerekli durumu sunmamış olabilir.

Karakterin ana anahtarı, General gizleme kuralları ve modülün yolculuk/ölüm kontrolleri uygulanmaya devam eder.

## Druid combo puanları ayrıdır

[Combo puanı sayısının](Combo-Points-TR) konumu farklıdır ve savaşta çalışabilir. Feral Charge ise savaş dışı hazır olma işaretidir. Birini kapatmak diğerini doğrudan kapatmaz.

## Tanılama

Savaş dışında ilgili hedefi seçip şu komutu çalıştır:

```text
/fsr charge
```

Charge modülünün yüklü olduğu sınıfta bu komut; erişilebilir büyü, hedef, bekleme süresi, menzil ve kullanılabilirlik bilgilerini yazdırır. `/fsr status` da işaretle ilgili tanılama bilgileri içerebilir.

Sonucu sınıfın, duruşun/formun, hedefin ve düşman isim plakalarının görünür olup olmadığıyla birlikte bildir.

[Warrior](Warrior-TR) · [Druid](Druid-TR) · [Hata Bildirimi](Reporting-Bugs-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:74–79`; `Settings.lua:120–123`; `ChargeReminder.lua:64–105`; `ChargeReminder.lua:137–217`; `ReminderCore.lua:419–423`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
