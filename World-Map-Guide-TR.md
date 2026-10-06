# Dünya Haritası Rehberi

[EN · English](World-Map-Guide) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

**Ayarlar: Map**

Rehber, normal dünya haritasına keşif görselleri, önemli noktalar ve ulaşım bilgileri ekler. Kendi yol noktası ve instance haritası araçlarını içerir.

## Harita kontrolleri

| Ayar | Davranış |
|---|---|
| Map guide | Rehberin ve alt özelliklerinin ana anahtarı. |
| Reveal unexplored terrain | Kişisel keşiften önce mevcut oyun haritası görsellerini çizer. |
| Fog on unexplored areas | Gösterilen fakat ziyaret edilmemiş araziye hafif örtü ekler. |
| Map levels | Bölge ve instance önerilerini karakterine göre renklendirir. |
| Neighboring zone passages | Desteklenen yol/tünel/asansör/şehir bağlantıları için oklar. |
| Boats & zeppelins | Ulaşım noktaları ve varış yerleri. |
| Flight points | Desteklenen, tarafına uygun uçuş noktaları. |
| Dungeon & raid entrances | Giriş noktaları. |
| Dungeon & raid maps | Paketin desteklediği istemci instance görsellerini gezme. |

Bu anahtarlar hesap genelindedir ve başlangıçta **açıktır**. Alt özellikler için **Map guide** açık olmalıdır.

## Görsel açılma, keşfin tamamlanması değildir

Gösterilen harita görseli alanı ziyaret edilmiş yapmaz, keşif ilerlemesi kazandırmaz veya oraya gitmenin yerini tutmaz. İstemci keşfi kaydettiğinde örtü kaybolur.

## Geçiş oklarının renkleri

Renkler, **varış bölgesinin senin tarafına göre durumunu** belirtir:

| Renk | Anlamı |
|---|---|
| Yeşil | Dost bölge. |
| Kırmızı | Karşı tarafa ait bölge. |
| Sarı | Çekişmeli veya tarafsız bölge. |
| Gri | Taraf/bölge bilgisi kullanılamıyor. |

Bu oklar bilinen geçişleri işaretler. Otomatik rota planlamaz; yolculuğun güvenli veya seviyene uygun olduğunu garanti etmez.

## İşaretçi etkileşimleri

| İşlem | Sonuç |
|---|---|
| Üzerine gelme | Noktayı/varış yerini ve kullanılabilir ayrıntıları gösterir. |
| Desteklenen noktaya sol tık | Yol noktası belirler. |
| Seçili aynı noktaya tekrar sol tık | Yol noktasını temizler. |
| Ulaşım veya geçiş işaretçisine sağ tık | Destekleniyorsa varış haritasını açar. |
| Instance girişine sağ tık | Kullanılabilir ve açık olduğunda harita içinde kat önizlemesi açar. |

Ayrı **X** harita kontrolü mevcut yol noktasını temizleyebilir. Yol noktası, seçilen varış yeridir; otomatik yolculuk veya karakter hareketi değildir.

Seçilen yol noktası karaktere özel saklanır.

## Seviye renkleri

Seviye önerileri, aralığın **altındayken kırmızı**, **içindeyken yeşil**, **üstündeyken gri** görünür. Bölge aralıkları ile zindan önerileri ayrı veri kümeleridir.

Seviye önerisi, savaş zorluğunu garanti etmez.

## Zindan ve raid atlası

Haritanın instance haritası düğmesi, harita alanında bir atlas/tarayıcı açar. Diğer listelenen instance haritalarına ek olarak **City of Dalaran, Underbelly, Hall of Thanes, Ruins of Lordaeron ve Excavation Site: Wetlands** için paket desteği bulunur.

Kullanılabilen yerlerde kat/gezinme kontrollerini kullan. Görüntüleyiciyi **X**, **Escape** veya desteklenen arka plan sağ tıklamasıyla kapat.

Görseller istemciden gelir. Bazı özel katlar, yerel boş parçalar dahil minimap tarzı karolar kullanır. Böyle bir boş parça otomatik olarak addon doku hatası sayılmaz.

## Kapsam

Paketin bu işlevleri için harici harita görseli veya yol noktası addonu gerekmez. Kapsam, bilinen noktalar ve desteklenen haritalarla sınırlıdır; her rota, instance veya katın katalogda olduğunu varsayma.

Ulaşım noktaları canlı kalkış tarifesi vaat etmez. Rehber, görev sıralama veya seviye kasma rotası sistemi içerdiğini söylemez.

[Uyumluluk ve Sınırlamalar](Compatibility-and-Limitations-TR) · [Hata Bildirimi](Reporting-Bugs-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:48–60`; `MapGuideCore.lua:23–25`; `MapGuideCore.lua:179–204`; `MapGuideCore.lua:358–407`; `MapGuideWorldMap.lua:74–87`; `README.txt:107–130`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
