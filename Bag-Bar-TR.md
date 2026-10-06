# Çanta Çubuğu

[EN · English](Bag-Bar) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

**Ayarlar: Bag Bar**

Çanta Çubuğu, oyunun mevcut çanta düğmelerine sayaçlar ekler. Envanterini yeni bir çanta yönetimi penceresiyle **değiştirmez**.

## Boş / toplam yuva

**Bag space counters** varsayılan olarak açıktır ve karakterler arasında ortaktır.

Örneğin **`3/16`, on altı yuvadan üçünün boş olduğunu** söyler; üç yuvanın dolu olduğunu değil. Dolu çanta kırmızıyla vurgulanır. Erişilemeyen değerler boş veya dolu sayılmak yerine `?` olarak görünebilir.

Boş/takılmamış çanta yerlerine anlamlı bir kapasite sayacı eklenmesi amaçlanmaz.

Addon, boş yuva katmanı etkinken onunla çakışan yerel sayaç metnini geçici olarak gizler; katman kapatılınca yerel metni geri getirir.

## Hunter cephane göstergesi

**Hunter ammunition counters**, başlangıçta açık başka bir hesap geneli anahtardır. Hunter karakterlerde desteklenen her quiver veya ammo pouch içindeki cephaneyi gösterir.

**100'ün altındaki** cephane kırmızıdır; normal okunabilir sayılar standart vurgu rengini kullanır. Bu, cephane sayısıdır; çantanın boş yuva sayısı değildir.

Bu anahtar boş yuva göstergesinden bağımsızdır. Boş yuvaları kapatmak, cephane sayılarını otomatik **kapatmaz**.

## Komutlar

```text
/fsrbags on
/fsrbags off
/fsrbags status
```

Bu komutlar boş yuva sayacı yolunu yönetir/raporlar. Ayrı cephane göstergesini kapatmak için **Hunter ammunition counters** ayarını kullan.

Çanta modülü, karakterin ana hatırlatma anahtarından bağımsızdır.

## Uyumluluk

Uygulama, desteklenen yerel sırt çantası/çanta düğmelerine bağlanır. Başka bir addon bu düğmeleri gizliyor veya değiştiriyorsa göstergeler için eşdeğer bir alan sağladığını varsayma.

Mevcut etiketler savaşta güncellenebilir; yeni etiketlerin bulunması/oluşturulması savaş dışına ertelenir.

[Hunter](Hunter-TR) · [Komutlar ve Kontroller](Commands-and-Controls-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `BagSpace.lua:20–95`; `BagSpace.lua:108–163`; `Settings.lua:28–32`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
