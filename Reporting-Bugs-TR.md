# Hata ve Öneri Bildirimi

[EN · English](Reporting-Bugs) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

**Ayar penceresinin altı: Report bug**

Yerleşik form, senin göndereceğin bir rapor hazırlar. **Otomatik e-posta göndermez veya rapor yüklemez.**

## Yararlı bir rapor gönderme

1. `/fsrsettings` açıp **Report bug** seç.
2. **Bug report** veya **Suggestion** seç.
3. Sorunu veya isteği açıkla. Hata için ne beklediğini, ne olduğunu ve nasıl tekrarlandığını yaz.
4. İlgiliyse Lua hatasının tamamını yapıştır.
5. İlgili durum/ayarlar geçerliyken **Prepare & select report** seç.
6. **Ctrl+C** kullan; ardından metni **`miniremindersupport@gmail.com`** adresine göndereceğin e-postaya yapıştır.

Rapor metin alanı kaydırma ve metin seçimi destekler. Taslaklar yalnızca bellekte kalır; yeniden yüklemeden önce raporu kopyala.

## Otomatik olarak neler eklenir?

Oluşturulan rapor; addon adı/sürümü, oyun/build/interface, istemci/addon dili, sınıf/seviye, düzen/ölçek/yerleşim, etkin/kilitli durumu, mevcut savaş/binek/dinlenme/ölü/uçuş/grup durumu, seçili API kullanılabilirliği kontrolleri ve mevcut sınıfla ilgili bilinen takip/tercih bilgilerini içerir.

Bu, rapor oluşturulduğu andaki durumun özetidir; kesintisiz kayıt veya otomatik hata günlüğü değildir.

## Gizlilik

Otomatik tanılama; karakter adı, sunucu, kesin çerçeve koordinatları, diğer karakterlerin ayarları veya sınırsız SavedVariables dökümü eklemeyi amaçlamaz.

Kendi açıklaman, yapıştırdığın hata ve ekran görüntülerin yine de kimlik belirten bilgiler içerebilir. Herkese açık paylaşmadan veya göndermeden önce incele.

Şifre, giriş belirteci veya hesap erişim bilgisi gerekmez.

## Yararlı ek bilgiler

İsim plakası sorunu için düşman isim plakalarının görünür olup olmadığını ve kullandığın hedef/form/duruşu belirt. Harita sorunu için haritayı, varış yerini ve tıklama işlemini ekle. Yerleşim sorunu için gerçek ekran görüntüsü ve düzeni/ölçeği savaş sırasında değiştirip değiştirmediğin bilgisini ekle.

Rapor, projenin destek kanallarında da paylaşılabilir; ancak Wiki doğrulanmamış bir sorun takip adresi varsaymaz.

[Özellik Önerileri](Feature-Requests-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Support.lua:43–89`; `Support.lua:168–205`; `Settings.lua:212–235`; `README.txt:154–160`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
