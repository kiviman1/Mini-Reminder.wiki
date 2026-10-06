# Combo Puanları

[EN · English](Combo-Points) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

## Ne gösterilir?

İsteğe bağlı **1–5 combo puanı sayısı**, **mevcut hedefin görünür isim plakasının** üzerinde durur. **Rogue** ve **Cat Form'daki Druid** için savaş dahil desteklenir.

Bu bir isim plakası özelliğidir; **sabit hedef portresine/birim çerçevesine bağlı bir gösterge değildir**.

## Açma veya kapatma

`/fsrsettings` içindeki **Rogue** veya **Druid** bölümünde **Combo points on target nameplate** seçeneğini değiştir. Anahtar karaktere özeldir ve başlangıçta **açıktır**.

Gösterge ortak hatırlatma görünümünü/ölçeğini izler. Druid'de Feral Charge işaretinden farklı bir alanda durur; ikisinin anahtarları bağımsızdır.

## Gerekli koşullar

Karakterin ana anahtarı açık olmalı; mevcut hedef uygun, canlı ve düşman olmalı; isim plakası erişilebilir ve görünür olmalıdır. Druid'in Cat Form'da olması gerekir.

General bölümündeki binekte/dinlenirken/ölüyken gizleme kuralları ve uçuş yolculuğunda gizleme de uygulanır.

Sıfır puanda kalıcı “0” işareti bırakılmaz. Puanları harcamak, hedefi değiştirmek veya isim plakasının kaybolması sayıyı değiştirebilir ya da kaldırabilir.

## Savaş ve yerleşim

Sayaç savaşta güncellenebilir. Bu, her çerçeveye yeniden bağlanma veya boyut/yerleşim değişikliğinin savaşta serbest olduğu anlamına gelmez; korumalı yerleşim değişiklikleri çerçeve güvenle değiştirilebilir olana kadar bekleyebilir.

Sorun giderirken önce düşman isim plakalarını aç, yakındaki bir düşman hedefi seç ve puan oluştur. Ardından Cat Form'u, karakter anahtarını ve General gizleme kurallarını kontrol et.

Sayı yalnızca bilgi verir. Bitirici hareket seçmez, büyü kullanmaz veya yeni hedef seçmez.

[Charge ve Intercept](Charge-and-Intercept-TR) · [Aktif DoT Takibi](Active-DoTs-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:117–123`; `ComboPointReminder.lua:73–115`; `ComboPointReminder.lua:130–168`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
