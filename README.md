# Türkbox · Windows

**Oyunun altyazısını ekrandan okur, Türkçesini oyunun üstüne yazar, istersen seslendirir.**

Türkbox, bilgisayarda oynadığın oyunlarda altyazıyı ekrandan (OCR ile) okuyup saniyeler içinde
Türkçeye çeviren bir masaüstü uygulamasıdır. Oyun dosyalarına dokunmaz, oyunun dilini değiştirmez,
mod kurmaz. Telefon, TV, eşleştirme kodu veya aynı Wi-Fi'de ikinci bir cihaz gerekmez: ekran
yakalama, OCR, çeviri, altyazı katmanı ve dublaj tamamen kendi bilgisayarında çalışır.

> PlayStation ve Xbox için geliştirilen mobil sürüm ayrı depoda: [Turkbox-for-PS-XBOX](https://github.com/posmakinesi/Turkbox-for-PS-XBOX).
-**itch.io sayfası:** https://yarrockgames.itch.io/turkbox

## Neden Türkbox?

Türkçe altyazı desteği olmayan bir oyunu oynamanın iki yolu vardır: ya oyunu anlamadan geçmek,
ya da sürekli ekran görüntüsü alıp bir çeviri sitesine yapıştırmak. Türkbox ikisini de ortadan
kaldırır: altyazının göründüğü bandı bir kez işaretlersin, gerisini uygulama yapar. Yeni replik
ekrana geldiği anda Türkçesi aynı yerde belirir.

## Öne çıkanlar

- **Tek tıkla başla:** Oyun kaynağını seç, altyazı bandını işaretle, `F8`. Altyazı katmanı oyunun
  üstüne açılır.
- **Saniyelerin altında tepki:** Yakalama döngüsü 250 ms'de bir çalışır ve çeviriyi beklemez;
  ekranda yeni bir satır belirdiğinde henüz bitmemiş çeviri iptal edilip en son satır çevrilir.
- **Akıcı Türkçe:** İstersen DeepL anahtarını gir, istemezsen hiçbir şey ayarlamadan Google
  çevirisiyle başla. DeepL kotası bittiğinde veya hata verdiğinde uygulama otomatik olarak Google
  yedeğine geçer ve bunu arayüzde gösterir.
- **Türkçe dublaj:** ElevenLabs anahtarın varsa seçtiğin yapay sesle, yoksa Windows'un Türkçe
  sesiyle replikleri seslendirir. Doğal / Hızlı-parlak / Yavaş-net profilleriyle ton ve hız ayarı.
- **Tekrar eden diyaloglar bedava:** Çevrilen her satır kalıcı belleğe yazılır; aynı replik tekrar
  geçtiğinde ağa gitmeden **Önbellek** etiketiyle anında gelir. Tekrar oynanan sahnelerde gecikme
  neredeyse sıfırdır.
- **Kendi kendini temizleyen OCR:** Bant kenarındaki simgeler, düşük güvenli kelimeler ve yarım
  kalan harfler çeviriye gitmeden ayıklanır; melez okumalar ("We los Atlan", "The gjde.") ekrana
  çöp çeviri olarak düşmez.
- **Oyunu bozmayan katman:** Altyazı penceresi fare tıklamalarını geçirir, odak almaz, görev
  çubuğunda görünmez; oyunun tam ekranından çıkmadan oynarsın.
- **Arayüz Türkçe:** Çeviri/Dublaj, API anahtarları, altyazı ayarları, tema (karanlık/açık ve dört
  vurgu rengi), test araçları, yedi adımlık rehber ve SSS — hepsi tek pencerede, Android sürümüyle
  aynı düzen.

## Nasıl kullanılır?

1. **İndir:** [Releases](https://github.com/posmakinesi/Turkbox-for-Windows/releases) sekmesinden
   en son setup dosyasını (`Turkbox.Setup.*.exe`) indir ve kur. Kurulum istemezsen paket içindeki
   `win-unpacked` klasörünü kopyalayıp `Türkbox.exe` ile doğrudan çalıştırabilirsin.
2. **Altyazı alanını seç:** **Çeviri / Dublaj** bölümünde oyunun penceresini ya da ekranı seç,
   **Ekranda seç** (oyun açıkken `Ctrl+Alt+S`) ile yalnızca altyazının göründüğü bandı sürükle.
   `Enter` onaylar, `Esc` iptal eder; **Önizleme al** seçilen bandı gösterir.
3. **Başlat:** **Çeviriyi başlat** ya da `F8`. Oyunun üstünde şeffaf altyazı katmanı açılır;
   ayarlardan yazı boyutu, renk, opaklık ve konumu canlı önizlemeyle değiştirebilirsin.

DeepL ve ElevenLabs anahtarları isteğe bağlıdır. Anahtar girmeden de uygulama çalışır.

## Gereksinimler

| | |
|---|---|
| İşletim sistemi | Windows 10 veya Windows 11 (64 bit) |
| Ekran modu | Çerçevesiz tam ekran veya pencereli oyunlar |
| İnternet | Yalnızca çeviri ve dublaj istekleri için (OCR dil verisi uygulamayla birlikte gelir) |
| API anahtarı | Zorunlu değil; DeepL akıcılık, ElevenLabs yapay dublaj için |

## Çeviri ve dublaj nasıl çalışıyor?

- **DeepL önce:** Anahtar kaydedilmeden önce doğrulanır, kalan kota anahtar kartında ve durum
  satırında görünür. Kota aşımı, kimlik doğrulama veya ağ hatasında DeepL kısa süre devre dışı
  kalır ve Google yedeği devreye girer.
- **Google yedeği:** Üç ücretsiz uç sırayla denenir; sorunlu uç kısa bir süre atlanır, böylece her
  satırda aynı hata tekrar edilmez. Ölçülen gecikme satır başına ~0,13–0,45 sn.
- **Dublaj:** Otomatik seslendirme açıksa her yeni çeviri okunur; ElevenLabs varsa seçili yapay
  ses, yoksa Windows SAPI Türkçe ses kullanılır. Aynı çeviri ikinci kez okunmaz.

## Gizlilik ve anahtarlar

- Anahtarlar `%APPDATA%\Türkbox\secrets.json` içinde **Windows DPAPI** ile şifrelenir ve arayüzde
  bir daha gösterilmez.
- OCR ve arayüz verileri bilgisayarında kalır. Yalnızca çevrilecek metin seçtiğin çeviri servisine,
  dublaj metni ElevenLabs'e gönderilir.
- Hesap açman gerekmez; tanılama raporunda anahtar, altyazı metni veya ses örneği bulunmaz.

## Sık sorulanlar

**Oyun tam ekranda siyah görüntü veriyor.**
Ekran görüntüsü masaüstü kompozisyonundan alınır. Oyunun görüntü ayarından **çerçevesiz tam ekran**
(borderless) seç; özel (exclusive) tam ekran modunda yakalama siyah kalabilir.

**Çeviri gelmiyor.**
Bandın yalnızca altyazıyı kapsadığından emin ol (**Önizleme al**), oyunun altyazıları açık olsun ve
DeepL anahtarın varsa kotasını kontrol et. Google yedeği devreye girdiğinde durum satırında
**Google yedek** yazar.

**Aynı satır tekrar çevriliyor mu?**
Hayır. Kare değişmediyse OCR hiç çalışmaz; değişse bile satır kelime düzeyinde karşılaştırılır ve
çeviri belleği aynı repliği ağa göndermeden yanıtlar.

**İkinci ekranda oynuyorum.**
Altyazı katmanı kaynağın bulunduğu ekranı kaplar; hizalama için oyunu ana ekranda çalıştırmak en
kolayıdır.

## Bilinen sınırlar

- OCR doğruluğu yazı boyutuna, kontrasta ve bandın doğru seçilmesine bağlıdır; çok geniş bantta HUD
  yazıları da okunur.
- Altyazı katmanı bandın içine çizildiği için uygulama kendi Türkçe satırını geri okuyabilir; yankı
  filtresi ve katmanı geçici olarak çekme bu durumu engeller, yine de çok düşük kontrastlı
  altyazılarda okuma kalitesi düşebilir.
- Google çevirisi resmî olmayan ücretsiz uçları kullanır ve zaman zaman sınırlanabilir; yoğun
  kullanım için DeepL anahtarı önerilir.
- ElevenLabs kotası ve ses erişimi plana göre değişir; Türkçe SAPI sesi yüklü değilse yerel dublaj
  varsayılan sesle okur.

## Bağlantılar

- **İndirme:** [Releases](https://github.com/posmakinesi/Turkbox-for-Windows/releases)
- **PlayStation / Xbox sürümü:** [Turkbox-for-PS-XBOX](https://github.com/posmakinesi/Turkbox-for-PS-XBOX)
- **Web sayfası (mobil sürüm):** [posmakinesi.github.io/Turkbox-for-PS-XBOX](https://posmakinesi.github.io/Turkbox-for-PS-XBOX/)

Türkbox bağımsız bir yardımcı uygulamadır; Microsoft, Sony, Samsung veya LG ile resmî bir bağı
yoktur. Oyunların kendi altyazıları okunur, oyun dosyaları değiştirilmez.
