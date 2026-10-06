# Mini Oyunlar ve AFK Maceraları

[EN · English](Mini-Games-and-AFK) | **TR · Türkçe**

[Ana sayfa](Home-TR) · [Sınıf rehberleri](Class-Guides-TR) · [Ayarlar](Settings-Reference-TR) · [Yardım](Troubleshooting-TR)

**Ayarlar: Mini games**

Başlangıçta **açık** üç bağımsız anahtar vardır: **Azeroth Air Mail**, **Azeroth Shooting Gallery** ve **AFK adventures**. Bunlar için karakterin ana hatırlatma anahtarı da açık olmalıdır.

## Uçuş yolculuğunda oyun seçimi

Desteklenen uçuş yolculuğunun başında addon, **açık olan uçuş oyunlarından birini** rastgele seçer. Yalnızca bir oyun açıksa onu seçer.

**Seçilen pencereyi kapatmak, o yolculuk için iki uçuş oyununu da kapatır.** Diğer oyun hemen açılmaz. Seçime girecek oyunları değiştirmek için bir sonraki yolculuktan önce ayarları düzenle.

Bunlar uçuş ustası/taksi yolculuğu oyunlarıdır; kara bineğine her bindiğinde açılan pencereler değildir. İnişte, savaşta, ölümde veya güvenli olmayan/kullanılamayan başka yolculuk durumlarında kapanırlar.

## Azeroth Air Mail

Tarafa özgü binekleri ve geçiş kapıları olan, tıklamayla kontrol edilen bir uçuş oyunudur.

**Take off** düğmesine tıkla; ardından kanat çırpmak ve yönlendirmek için oyun alanına sol tıkla. Pencere duraklatma/devam etme ve yeniden deneme destekler. Başlığı sürüklemek pencereyi taşır ve aktif oyunu duraklatır.

Teslimatlar yerel en iyi skora katkıda bulunur.

## Azeroth Shooting Gallery

Hareketli ahşap hedeflerle **60 saniyelik** bir denemedir. **Begin trial** düğmesine tıkla, fareyle nişan al ve hedeflere sol tıkla.

Skoru, isabet oranını ve ardışık isabetleri gösterir; duraklatma/devam etme ve yeniden denemeyi destekler, en iyi skoru saklar. Manzara ve hedefler canlı düşman birimleri değil, addonun kendi görselleridir.

İki oyun da pencere konumlarını karaktere özel kaydeder. Her oyunun en iyi skoru addonun yerel ayarlarında hesap genelinde saklanır; çevrimiçi liderlik tablosu değildir.

## AFK maceraları

Oyunun **AFK durumu** aktifken desteklenen sekiz Classic ırkından birine göre tasarlanmış, saydam arka planlı piksel maceracı kamp kurabilir, yürüyebilir, balık tutabilir, müzik çalabilir veya kurgusal savaşlar yapabilir.

Bu animasyonlar dekoratiftir. Gerçek karakteri hareket ettirmez; balık tutmaz, savaşmaz, büyü kullanmaz, ödül toplamaz ve AFK olmayı engellemez.

AFK sona erdiğinde veya savaş, ölüm ve uçuş yolculuğunda sahne gizlenir. Desteklenmeyen/okunamayan durumun AFK olduğu varsayılmaz.

**20 saniyelik** önizleme için **Preview AFK scene**, yerleştirmek için **Move** kullan. Önizleme için AFK adventures açık olmalıdır. Konum karaktere özeldir.

## Boyutlar

Oyun ve AFK pencereleri kendi boyutlarını korur. Ortak hatırlatma boyutu kaydırıcısını izlemezler.

[Komutlar ve Kontroller](Commands-and-Controls-TR) · [Sorun Giderme](Troubleshooting-TR)

---

**1.19.4 kaynak referansları:** `Settings.lua:33–39`; `TravelGames.lua:18–68`; `FlightGame.lua:20–25`; `FlightGame.lua:158–196`; `ShootingGameEngine.lua:1–17`; `ShootingGame.lua:26–32`; `AFKScene.lua:21–38`; `AFKScene.lua:129–154`; `README.txt:139–152`. [Kapsam ve kaynak politikasına bak](Credits-and-Sources-TR).
