# Ara Sokak

**Işığa takılmadan, paralel sokaklardan.**

Google Haritalar seni ana caddeye sokar, sen de o caddede dokuz ışık boyunca bekler, kırmızı çizginin içinde yavaşça erirsin. Ara Sokak bunu kabul etmeyen bir navigasyon uygulaması. Aynı yere trafik ışıklarına ve tıkalı ana caddelere en az takılarak, paralel sokaklardan nasıl gidebileceğini hesaplar. Bunu yaparken iki bağımsız canlı trafik kaynağına danışır ve ara sokak rotası gerçekten dakika kazandırmıyorsa bunu açıkça söyler.

Tek bir HTML dosyası. Sunucu yok, hesap yok, reklam yok, takip yok. Bütün rota motoru telefonunun içinde çalışır.

🔗 **Canlı sürüm:** https://berkanturemen.github.io/Rota/ara-sokak-rota.html

---

## Ekran görüntüleri

<p align="center">
  <img src="screenshots/04-navigasyon.png" width="100%" alt="Yatay navigasyon ekranı: haki rota çizgisi, dönüş kartı, Işıkta düğmesi, hız ve alttaki durum şeridi">
</p>

<p align="center">
  <img src="screenshots/01-ana-ekran.png" width="24%" alt="Ana ekran: başlangıç, varış, kayıtlı yerler ve harita linki">
  <img src="screenshots/02-rota-karakteri.png" width="24%" alt="Rota karakterleri ve her birinin süresi, pik saat, eşik, canlı trafik">
  <img src="screenshots/03-sonuc.png" width="24%" alt="Sonuç: önerilen rota ile standart rota karşılaştırması">
  <img src="screenshots/05-ayarlar.png" width="24%" alt="Ayarlar: her bölümde bilgi düğmesi">
</p>

<p align="center"><sub>Soldan: ana ekran · rota karakterleri (dört karakterin süresi aynı anda) · sonuç · ayarlar</sub></p>

---

## Neden var?

Büyük navigasyon uygulamaları "en hızlı rota"yı ararken iki şeyi hafife alır:

1. **Trafik ışıkları.** Haritada 400 metrelik bir cadde, gerçekte üç ışık ve iki dakika bekleme demektir.
2. **Sürücünün tercihi.** Bazı insanlar ana caddede durup kalkmaktansa biraz dolaşıp akmayı tercih eder.

Ara Sokak bu ikisini merkeze koyar. Ama romantik değildir: Ara sokak rotası, ayarladığın eşik kadar (1, 2, 3 ya da 5 dakika) **iki kaynakta da** kazanç göstermiyorsa standart rotayı önerir. Kaynaklar çelişirse garantici davranır.

---

## Öne çıkanlar

### Rota motoru
- **Kenar tabanlı Dijkstra.** Sadece kavşakları değil, kavşaktaki dönüşleri de maliyetlendirir. Sola dönüş, sağa dönüş, U dönüşü ve dönüş yasakları ayrı ayrı hesaplanır.
- **Trafik ışığı cezası.** Aynı kavşaktaki ışıklar kümelenir. Çift şeritli bir caddeden geçmek dört ışık değil, bir kavşak sayılır.
- **Olası ışıklar.** Haritada ışığı girilmemiş büyük cadde kesişimleri "olası ışık" sayılır. Bekleme cezası ışık olma ihtimaliyle çarpılır; bu ihtimaller de şehrin haritaya girilmiş kavşaklarından ölçülür.
- **Tek yön, giriş yasağı ve dönüş yasakları kesin kuraldır.** Hiçbir ayar bunları esnetmez.
- **Kapı, bariyer ve babalar** okunur. Site içlerinden kestirme yaptırılmaz.
- **Uydu yükseklik verisiyle eğim.** Her sokağın gidiş yönündeki eğimi hesaplanır; "Konforlu" karakter dik yokuşlardan kaçınır.
- **Yol yüzeyi.** Arnavut kaldırımı, bozuk yol ve stabilize yol bilgisi haritada varsa hesaba girer. Bilgi yoksa yol kötü sayılmaz.
- **Gün ve saat dilimi.** Pik saatte ana caddeler daha yavaş, ışıklar daha uzun hesaplanır.

### İki bağımsız canlı trafik kaynağı
- **TomTom** ve **Mapbox** trafik karoları telefonda çözülür ve yol ağına eşlenir.
- İki rota, her kaynakla **ayrı ayrı** hesaplanır. Öneri, ancak iki kaynak da kazanç gösterirse yapılır.
- Kapalı yol bilgisi iki kaynaktan birinde varsa yol kapalı sayılır.

### TomTom yön kontrolü
OpenStreetMap'te bir sokak yanlışlıkla çift yön girilmiş olabilir. Bu yüzden ara sokak rotası, kendi haritasını kullanan TomTom'a gönderilir ve TomTom'dan aynı noktalardan geçmesi istenir. TomTom bir sokaktan geçemiyorsa o sokak çıkarılır ve rota yeniden hesaplanır. Sorunlu parça, rota ikiye bölünerek daraltılır.

### Rota karakterleri
- **Tek seferde dört karakter:** Hızlı, Dengeli, Ara sokak ve Konforlu birlikte hesaplanır; her düğmede süresi yazar, dokununca anında geçilir.
- **Hızlı karakter:** Ana caddeden gider; bir sokak arası gerçekten zaman kazandırıyorsa kestirme olarak kullanır.

### Navigasyon
- **Açılış ekranı:** Bordo zeminde logo, yaklaşık 1 saniye; dokununca geçer.
- **Sesli adım adım yönlendirme** (Türkçe), ekranın kapanmaması, rotadan çıkınca otomatik yeniden hesaplama.
- **3B sürüş ekranı:** Harita gidiş yönüne döner, binalar yükselir. İstersen tek dokunuşla 2B'ye geçilir.
- **Akıcı imleç:** GPS saniyede bir konum verir; aradaki hareket rota üzerinde saniyede 60 kare canlandırılır. Bordo ok, gidiş yönüne yumuşakça döner.
- **Mini rota haritası:** Yön barının altındaki yarı saydam küçük haritada rotanın tamamı ve konumun görünür; dokununca büyür.
- **Canlı durum şeridi:** Sürüşte altta GPS, sensör ve trafik verisinin gelip gelmediği görünür; uygulama arka plana geçtiyse ne kadar veri kaçtığı söylenir. Her sürüş kaydına bir teşhis özeti girer.
- **Gecikmesiz imleç:** GPS'in gecikmesi hıza göre telafi edilir; hareket sensörüyle frende/gazda anında tepki, jiroskopla dönüş tam kavşakta. Telefonun tutucudaki duruşu sürerken kendiliğinden öğrenilir; beklemek istemeyen 15 saniyelik elle kalibrasyonla hemen hazır eder.
- **Sokak süreleri:** Her sokak parçasının gerçek geçiş süresi gün/saat dilimine göre öğrenilir ve rota hesabına girer.
- **Kasis tespiti:** Sarsıntılar işaretlenir, iki ayrı günde tekrarlananlar kasis olarak kaydedilir; Konforlu karakter kaçınır.
- **Renkli rota:** Sürerken rota haki çizilir; canlı trafikte yavaş kısımlar sarı, sıkışık kısımlar kırmızı, geçtiğin kısım gri.
- **Hareketli kavşak görüntüsü:** Dönüşe 250 m kala sağ üstte gerçek kavşağın çizimi açılır, ok gideceğin yolu canlandırır; kavşağı geçince kapanır.
- **Sürerken daha hızlı rota:** Trafik 3 dakikada bir tazelenir. Eşik kadar daha hızlı bir yol çıkarsa sesli sorulur ("Geç" / "Kalsın"); cevap vermezsen 12 saniye sonra mevcut rotada devam edilir.
- **Hıza göre yakınlık:** Hızlandıkça harita uzaklaşıp ileriyi gösterir, yavaşlayınca yaklaşır.
- **Serbest kaydırma:** Sürerken haritayı parmakla gezebilirsin; "Ortala" ile konumuna dönersin.
- **Dururken sabit imleç:** Işıkta beklerken GPS'in oynaması imleci titretmez.
- **Hava durumu:** Üst barda o anki hava ve sıcaklık görünür.
- **Hızlanma çizgisi:** Son bir dakikanın hızlanmaları yeşil, yavaşlamaları kırmızı çizilir. Sakin ve makul hızda gidiyorsan köşesinde "Eko" yazar.
- **GPS hız göstergesi.** Hız sıçramaları elenir; konum zayıfsa uydurma sayı yerine "—" gösterilir.
- **Hız sınırı:** Sadece haritada o yol için girilmişse gösterilir. Hız sınırı uydurulmaz.
- **Tahmini varış:** Kalan yolun her parçası için ayrı hesaplanır, tahminin güven düzeyi de yanında yazar. Anlık hızın kalan yolun tamamına uygulanmaz.
- **"Girilmez" düğmesi:** Uygulama seni girilmez bir sokağa döndürmek isterse tek dokunuş yeter. Sokak o yönde kapatılır, rota anında yenilenir.
- **"Işıkta bekliyorum" düğmesi:** Araç dururken çıkan büyük yuvarlak düğme. Basarsan önündeki kavşak ışık olarak kaydedilir.
- **Yatay ekran desteği:** Talimatlar solda dar bir sütunda durur, harita ve imleç sağda kalır.

### Google, Apple ve Yandex ile birlikte çalışma
- **Link içe aktarma:** Google Haritalar, Apple Haritalar ya da Yandex linkini yapıştır; başlangıç, varış ve duraklar okunur.
- **Navigasyonda aç:** Hesaplanan rota en fazla 9 ara noktayla sabitlenip Google, Apple ya da Yandex'e aktarılır. Noktalar önce dönüşlere konur ki uygulama kendi kafasına göre yol çizmesin.

### Senden öğrenir
- **Işık beklemeleri:** Her ışıkta gerçekte kaç saniye beklediğin, gün ve saat dilimine göre ölçülür. Hafta içi sabah, gündüz, akşam, gece ve hafta sonu ayrı tutulur.
- **Gerçek hızın:** Her yol türünde gerçekte ne hızla gittiğin varsayılan hızın yerine geçer.
- **Haritada olmayan ışıklar:** İki farklı günde durduğun ve ışığı bilinmeyen kavşaklar ışık kabul edilir. Sürüş sonrasında "ışık var mıydı?" diye de sorulur; "Göster" ile kavşağın yeri haritada açılır.
- **Alışkanlıklar:** Sürerken defalarca terk ettiğin ara sokaklar hafifçe daha az tercih edilir. Seçtiğin ayarlar kendiliğinden değiştirilmez.
- **Hatalı ölçümler ayıklanır.** Zayıf GPS, kesintili takip ve uzun duruşlar ölçüme katılmaz. Tek sürüşten sonuç çıkarılmaz.

### Sürüş raporu ve geçmiş
Her sürüşün sonunda şunlar raporlanır:
- süre, mesafe, ortalama ve en yüksek hız
- ışıklarda bekleme ve ana cadde payı
- tahmin ile gerçek sürenin karşılaştırması
- tahmini rota kazancı
- **tahmini yakıt ve maliyeti:** Petrol Ofisi'nin il fiyatı otomatik alınır, istersen elle girilir.

Geçmiş, JSON ya da CSV olarak indirilebilir. Ölçülmeyen her değer "tahmini" diye işaretlenir.

### Kişiselleştirme
- **Rota karakteri:** Ara sokak, Dengeli ya da Konforlu.
- **Önerme eşiği:** 1, 2, 3 ya da 5 dakika.
- **Kayıtlı yerler:** Ev, ofis, adliye gibi yerler kaydedilir; dokununca o anki konumundan rota hesaplanır.
- **Harita düzeltmeleri:** Eksik ya da yanlış ışığı ekleyip kaldırabilir, sokağı tek yön ya da kapalı işaretleyebilirsin.

---

## Kurulum

Kurulacak bir şey yok. Linki iPhone'da Safari ile aç:

1. https://berkanturemen.github.io/Rota/ara-sokak-rota.html
2. Paylaş → **Ana Ekrana Ekle**
3. Ana ekrandaki simgeden aç. Uygulama gibi tam ekran çalışır.

> Ana ekrandaki uygulama ile Safari ayrı veri tutar. Sürüşleri ve öğrenilen ışıkları tek yerde biriktirmek için hep ana ekrandaki uygulamayı kullan.

### Canlı trafik anahtarları (isteğe bağlı ama önerilir)
Ayarlar → **Canlı trafik anahtarları**:
- **TomTom:** developer.tomtom.com üzerinden ücretsiz anahtar. Trafik ve yön kontrolü için kullanılır.
- **Mapbox:** account.mapbox.com üzerinden ücretsiz anahtar. İkinci trafik kaynağıdır, yükseklik verisi için yedek olarak da kullanılır.

Anahtarlar **sadece telefonunda** saklanır. Bu depoda ya da kodda hiçbir anahtar yoktur, olmamalıdır.

Anahtar girmezsen uygulama yine çalışır. O durumda kararlar ışık beklemesi ve pik saat varsayımına göre tahmin edilir; ekranda da bu açıkça yazar.

### Şehir verisi (önerilir)
Ayarlar → **Şehir verisi** → indir. Bir kez Wi-Fi'de indirildiğinde rotalar çok daha hızlı hesaplanır.

### Google Haritalar'dan tek dokunuşla aktarma (Kestirme)
iOS Kestirmeler uygulamasında yeni bir kestirme oluştur:

1. **Paylaşım sayfasında göster** seçeneğini aç (girdi: URL'ler).
2. **URL'yi Genişlet:** Kestirme Girişi.
3. **Metin:** `webapp://berkanturemen.github.io/Rota/ara-sokak-rota.html`
4. **Panoya Kopyala:** Genişletilmiş URL.
5. **URL'leri Aç:** Metin.

Google Haritalar'da rotayı oluştur → Paylaş → kestirmeyi seç. Ara Sokak açılınca **"Harita linkini yapıştır"**a ve iOS'un "Yapıştır" baloncuğuna dokun. Rota hesaplanır.

---

## Nasıl çalışır (teknik)

```
Konum/adres ──► Yol ağı (OpenStreetMap, Overpass)
                   │  tek yön, dönüş yasakları, ışıklar, kapılar,
                   │  yüzey, hız sınırı
                   ▼
            Kenar tabanlı graf ──► Uydu yükseklik → kenar eğimleri
                   │
     TomTom + Mapbox trafik karoları (MVT, telefonda çözülür)
                   │
                   ▼
   Rota A (seçili karakter)        Rota B (standart, Google benzeri)
                   │                         │
                   └──── her kaynakla ayrı süre ────┘
                                 │
                 TomTom yön kontrolü (A için)
                                 │
                 Karar: iki kaynakta da ≥ eşik mi?
                                 │
           Sür · Google/Apple/Yandex'te aç (9 nokta)
```

- **Maliyetler saniye cinsindendir:** seyahat süresi, ışık beklemesi, dönüş süresi, ana cadde tercihi, yol yüzeyi ve eğim. Tercih cezaları seyahat süresine oran olarak eklenir, yani yolun uzunluğuyla orantılıdır.
- **Başlangıç ve varış noktası, yol ağının en büyük güçlü bağlantılı bileşenine yapıştırılır.** Böylece tek yön tuzağına düşmüş kopuk parçalara rota kurulmaz.
- **Uydu yükseklik verisinden eğim:** Kenarın ortasından iki yana en az 30 m'lik bir taban alınır; bu, SRTM gürültüsünü bastırır. OpenStreetMap'te eğim girilmişse o bilgi önceliklidir.
- **Depolama:** Ayarlar localStorage'da, şehir verisi ve sürüş verileri IndexedDB'de tutulur. Şemanın sürümü vardır; eski kayıtlar yeni şemaya otomatik taşınır.
- **Mimari:** Tek dosya. Leaflet (2B harita) ve MapLibre (3B, sadece Sür'de ve ilk kullanımda yüklenir) dışında dış kütüphane yok.

---

## Gizlilik

- **Hesap yok, sunucu yok, analitik yok.**
- **Sürüş geçmişi, öğrenilen ışıklar ve hızlar sadece telefonda tutulur.** Hiçbir yere gönderilmez.
- **Dış servislere sadece rota için gereken veri gider:** bölge sınırları (yol ağı, trafik ve yükseklik karoları), rota noktaları (TomTom yön kontrolü), aranan adres (Nominatim) ve yaklaşık 100 metreye yuvarlanmış konum (hava durumu).
- **Veriler senin kontrolünde:** Geçmişi istediğin zaman indirebilir ya da silebilirsin.

---

## Sınırlar (dürüst bölüm)

- **Veri kalitesi:** Kalite OpenStreetMap kadardır. Haritada eksik ışık ya da yanlış tek yön olabilir. Bunun için yön kontrolü, "Girilmez" düğmesi, ışık öğrenme ve harita düzeltmeleri var.
- **Ekran ve konum:** Bu bir web uygulaması; CarPlay'de çalışmaz. iPhone ekran kapanınca konum vermez, o yüzden Sür sırasında ekranın açık kalması gerekir.
- **Yakıt ve kazanç tahminidir.** Yakıt, gidilen mesafe ve girdiğin ortalama tüketimle hesaplanır; aracın gerçek tüketimi ölçülmez.
- **Eğim:** Yükseklik verisinin çözünürlüğü yaklaşık 30 metredir. Kısa sokaklarda eğim birkaç puan sapabilir.
- **Hız sınırı harita verisidir. Levhayı esas al.**

---

## Veri kaynakları ve teşekkür

| Kaynak | Ne için |
| --- | --- |
| [OpenStreetMap](https://www.openstreetmap.org/copyright) katkıcıları (ODbL) | Yol ağı, ışıklar, kısıtlar, harita karoları |
| [Overpass API](https://overpass-api.de/) | Yol ağı sorguları |
| [Nominatim](https://nominatim.org/) | Adres arama |
| [TomTom](https://developer.tomtom.com/) | Canlı trafik, yön kontrolü |
| [Mapbox](https://www.mapbox.com/) | Canlı trafik, yedek yükseklik verisi |
| [AWS Terrain Tiles](https://registry.opendata.aws/terrain-tiles/) (Mapzen) | Uydu yükseklik verisi (SRTM tabanlı) |
| [OpenFreeMap](https://openfreemap.org/) | 3B sürüş ekranı harita stili |
| [Depo Dolu](https://github.com/ozkurtomer/depo-dolu) (MIT) | Petrol Ofisi il akaryakıt fiyatları |
| [Open-Meteo](https://open-meteo.com/) (CC BY 4.0) | Hava durumu |
| [Leaflet](https://leafletjs.com/) · [MapLibre GL JS](https://maplibre.org/) | Harita çizimi |

Harita verileri © OpenStreetMap katkıcıları. Hava durumu verileri: Open-Meteo.com (CC BY 4.0).

---

## Yapanlar

**Fikir, ürün ve saha testleri:** Berkan Türemen. Bursa trafiğinde, gerçek sürüşlerle.

**Kod:** Claude (Anthropic) ile birlikte yazıldı. Rota motoru, trafik eşleme, öğrenme sistemi ve arayüzün tamamı bu iş birliğinin ürünü.

---

© 2026 Berkan Türemen. Tüm hakları saklıdır.

---

<details>
<summary><b>English summary</b></summary>

**Ara Sokak** ("side street") is a single-file, client-side navigation web app that routes around traffic lights and congested main roads through parallel side streets.

- An edge-based Dijkstra router runs on OpenStreetMap data, with turn costs, turn restrictions and clustered traffic-light penalties.
- It uses two independent live-traffic sources (TomTom and Mapbox) and recommends the side-street route only if both show a gain of at least a set number of minutes.
- TomTom route reconstruction cross-checks one-way streets that may be mapped wrongly in OpenStreetMap.
- Turn-by-turn voice guidance in Turkish, a 3D driving view (MapLibre), a smoothly animated cursor, a route overview mini map, weather, and a live acceleration strip.
- It learns from your drives: real wait time at each light by time of day, your real speeds, and traffic lights missing from the map.
- Trip reports with fuel estimates. No accounts, no server, no tracking; all personal data stays on the device.

</details>
