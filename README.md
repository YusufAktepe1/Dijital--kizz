# Dijital İkiz – Sanal Pompa Fabrikası

Bir pompa fabrikasının tarayıcıda çalışan, canlı ve tamamen sentetik veriyle beslenen dijital ikizi. Beş alan ve 15 hattan oluşan fabrikanın makineleri, sahadan geliyormuş gibi MQTT'ye veri yayınlar. Üretim, kalite, iş sağlığı ve güvenliği, bakım, enerji, bina yönetimi, depo, iç lojistik, sevkiyat, tedarik ve müşteri siparişleri aynı dünyadan beslenen ayrı ekranlarda izlenir.

![3D fabrika](ekranlar/fabrika.png)

> Bu depo projenin tanıtım sayfasıdır; kaynak kod ayrı bir özel depodadır. Fabrikadaki kişi, tedarikçi ve müşteri adlarının tamamı kurgusaldır, veriler simülatörden gelir.

## Temel fikir: tek dünya, tutarlı veri

Tüm modüller aynı tohumlu olay akışından beslenir, bu yüzden ekranlar birbirini doğrular. Bir makine arızalandığında sırasıyla şunlar görülür: titreşim ve güç değişir, alarm düşer, bakım iş emri açılır, ara stok erir, aşağı hat aç kalır, kameralar ve kalite ekranları da aynı olayı görür. Ticaret tarafında da zincir aynıdır: hammadde stoğu emniyet seviyesinin altına inince satın alma siparişi açılır, tedarikçinin tırı kantardan geçip rampaya yanaşır, depoya kabul edilir; stok biterse ilgili makineler kendiliğinden durur, mamul ise paletlenip müşteri siparişine ayrılır ve irsaliyeyle çıkar. Arayüz makinenin gerçek durumunu değil sensörün ölçtüğünü görür; gürültü, kayma, donma ve eksik paket bu yüzden vardır.

```
Fabrika simülatörü (SimPy) ─► Sanal saha (Modbus PLC'ler, uç ağ geçidi) ─► MQTT (ISA-95 / UNS)
                                                                              │
  Bakım · Kalite · Tesis · Lojistik · Kamera/güvenlik · Platform servisleri ◄─┤
                                                                              ▼
                                                        Sunucu (ASP.NET Core) ─► Tarayıcı (Three.js)
```

## Öne çıkanlar

- **Şablonlu fabrika tanımı:** Hatlar bir JSON dosyasında şablon olarak yazılır. Hat sayısını değiştirmek tek bir sayıyı değiştirmektir; yerleşim, bağlantılar ve ideal hız otomatik çıkar.
- **Ağ tabanlı olay simülasyonu:** Paralel makineler, partili fırın, reçeteli montaj, ara stok geri basıncı, AGV taşıma, rastgele arıza ve hurda.
- **Geleceği ileri sarma:** Fabrikanın anlık fotoğrafından 24 olası gelecek paralel simüle edilir. Vardiya sonu üretimi, hedefi tutturma olasılığı, "hayalet fabrika" ve "ya şöyle olsaydı" senaryoları elde edilir.
- **Kestirimci bakım:** Aşınma simülatörde gizlidir. Ayrı çalışan servis yalnızca telemetriden arızaya kalan süreyi belirsizlik aralığıyla tahmin eder.
- **Sanal saha:** Altı Modbus PLC, sensör kusurları ve uç ağ geçidi. SCADA ekranı ölçülen değeri ve kalitesini (iyi / bayat / şüpheli) gösterir.
- **32 sanal kamera:** Kameralar 3D sahneyi kendi bakış açısından görüntüler. Algılayıcı güven skoru üretir, ıskalar ve yanlış alarm verir.
- **17 tesis ve 13 tesisat katmanı:** Elektrik, basınçlı hava, su, doğalgaz, havalandırma, yangın, ağ ve daha fazlası 3D sahnede açılıp kapanır.
- **Akıcı 3D:** Yüzlerce nesne tip başına tek bir InstancedMesh ile çizilir; tümleşik ekran kartında bile akıcı çalışır.
- **Depodan müşteriye zincir:** Depo (WMS), iç lojistik filosu, sevkiyat ve kantar, tedarik ve MRP, müşteri siparişi ve çizelgeleme tek akışta bağlıdır. Stok bitince üretim durur, sevkiyat gecikince sipariş riski artar.
- **Çizelgeleme:** Açık siparişler üç montaj hattına dağıtılır; sürükle-bırak Gantt, optimizasyon, "Uygula" ve geri alma vardır.
- **88 alarm kuralı, 24 senaryo:** ISA-18.2 uyumlu alarm yönetimi. Senaryo enjektörüyle darboğazda arıza, gaz sızıntısı, yangın, tahliye tatbikatı, çit ihlali, kötü döküm lotu, tedarikçi gecikmesi, talep patlaması, kantar kayması gibi olaylar tetiklenir ve iptalde geri alınır.
- **Roller ve denetim izi:** Yetkiler sunucuda denetlenir, her komut denetim zincirine yazılır. Görevler ayrılığı vardır: satın alma siparişini açan kişi onaylayamaz, iş iznini isteyen kişi onaylayamaz.

## Ekranlar

### Komuta merkezi
Tüm fabrika tek ekranda: saatlik çıktı, OEE, vardiya ilerlemesi, aktif alarmlar, darboğaz ve canlı kat planı. Bir öğeye tıklamak 3D sahnede ilgili yere götürür.

![Komuta merkezi](ekranlar/komuta.png)

### Makine ikizi
Makinenin kimliği, canlı sensörleri, titreşim spektrumu (FFT), hata kodları ve onaylı setpoint değişikliği.

![Makine ikizi](ekranlar/makine.png)

### Kalite, uygunsuzluk ve izlenebilirlik
Görsel kontrol istasyonları, SPC, Cpk, ölçüm laboratuvarı ve hammadde lotları. Uygunsuzluk tarafında 8D raporları ve kök neden analizi vardır. İzlenebilirlikte bir seri numarasından hammadde lotuna, tedarikçiye, makinelere, operatörlere ve ölçümlere kadar soy ağacı çıkar; geri çağırma simülasyonu yapılabilir.

![Kalite kontrol](ekranlar/kalite.png)
![Uygunsuzluk ve DÖF](ekranlar/dof.png)
![İzlenebilirlik](ekranlar/izlenebilirlik.png)

### İş sağlığı, güvenlik ve acil durum
İSG kamera ekranında KKD uyumu, yasak bölge girişi, forklift–yaya yakınlaşması, hız ihlali, düşen kişi ve duman tespiti ihlal kaydı olarak görünür. İSG yönetimi risk haritasını, ramak kala kayıtlarını ve iş izinlerini; yangın ekranı dedektörleri, sprinkler ve tahliye yoklamasını; fiziksel güvenlik ekranı kartlı geçişleri ve bekçi turlarını içerir.

![İSG kamera ekranı](ekranlar/isg-kamera.png)
![İSG yönetimi](ekranlar/isg.png)
![Yangın ve acil durum](ekranlar/yangin.png)
![Fiziksel güvenlik](ekranlar/guvenlik.png)

### Bakım, enerji ve tesisler
Bakım iş emirleri ve yedek parça stoğu, elektrik tek hat şeması ve güç kalitesi, kompresör ve kazan gibi yardımcı tesisler, bölge bazlı bina yönetimi, emisyon ve atık takibi.

![Bakım](ekranlar/bakim.png)
![Enerji](ekranlar/enerji.png)
![Yardımcı tesisler](ekranlar/yardimci.png)
![Bina yönetimi](ekranlar/bms.png)
![Çevre ve sürdürülebilirlik](ekranlar/cevre.png)

### Depo, iç lojistik ve sevkiyat
- **Depo (WMS):** Malzeme bazında serbest stok, emniyet seviyesi, kapsama günü ve günlük tüketim. Lot izleme (FIFO/FEFO, raf ömrü, karantina), raf haritası, döngüsel sayım ve sayım farkı düzeltme, stok hareketleri, mamul paletleri.
- **İç lojistik filosu:** 3 forklift ve 4 AGV. En yakın boşta araca görev atama, batarya ve şarj yönetimi, öncelikli (acil) görev, trafik ısı haritası, çarpışmaya yakın olaylar (araç–yaya, araç–araç).
- **Sevkiyat ve kantar:** Gelen ve giden tırlar için randevu ve rampa atama, kantarda brüt–dara–net tartım ve beyanla karşılaştırma, aşırı yük ve kalibrasyon kayması, bekleme ücreti, irsaliye.

![Depo](ekranlar/depo.png)
![İç lojistik filosu](ekranlar/filo.png)
![Sevkiyat ve kantar](ekranlar/sevkiyat.png)

### Tedarik, sipariş ve planlama
- **Tedarik ve satın alma:** MRP ihtiyaç planı ve kapsama riski, satın alma siparişleri (belirli tutarın üzerinde onay, süresi dolunca otomatik yükselme, acil sipariş), tedarikçi puan kartı (zamanında teslim, kalite ppm, ödeme vadesi). Gelen kontrolde ppm'e göre lot reddi.
- **Sipariş ve müşteri:** Müşteri segmentleri, kredi limiti ve onayı, teslim sözü, OTIF, ciro. Stoktan tahsis ve sevk; sipariş ilerlemesi üretimden canlı beslenir.
- **Planlama ve çizelgeleme:** Kalan işler montaj hatlarına dizilir; hedef, segment ağırlıklı gecikmeyi en aza indirmektir. Çizelge kurgusal günlerle gösterilir, elle değiştirilebilir ve uygulanınca siparişlerin üretim sırasını belirler.

![Tedarik ve satın alma](ekranlar/tedarik.png)
![Sipariş ve müşteri](ekranlar/siparis.png)
![Planlama ve çizelgeleme](ekranlar/planlama.png)

### SCADA, alarm ve platform
Klasik HMI mimikleri ve sanal PLC etiketleri, ISA-18.2 uyumlu alarm yönetimi, senaryo enjektörü, MQTT veri ağacı ve geçmiş, denetim izi ve kullanıcılar.

![SCADA ve PLC](ekranlar/scada.png)
![Alarm yönetimi](ekranlar/alarmlar.png)
![Senaryo enjektörü](ekranlar/senaryolar.png)
![Veri ağacı ve geçmiş](ekranlar/veri.png)
![Denetim izi](ekranlar/denetim.png)
![Kullanıcılar ve kimlikler](ekranlar/kullanicilar.png)

### İnsan, finans, uygunluk ve siber güvenlik
- **İK ve vardiya, finans ve maliyet:** 14 günlük çizelge, yetkinlik matrisi, pompa başına maliyet ve yatırım senaryosu.
- **Denetim ve uygunluk:** ISO 9001/14001/45001 maddeleri canlı kayıtlardan değerlendirilir.
- **OT ağı:** IEC 62443 bölgeleri, kurgusal saldırı senaryoları ve müdahale; etkisi üretimde görülür.

### Akıllı katman
MES, KPI ve raporlar, senaryo laboratuvarı, dijital ikiz sağlığı ve zaman makinesi, Türkçe soruları canlı veriden yanıtlayan asistan.

### Çoklu tesis ve eğitim
- **İkinci fabrika:** aynı şablonlardan üretilir, aynı anda simüle edilir ve ana tesisle karşılaştırılır.
- **Eğitim modu:** yatak arızası, pano yangını ve hava kaçağı senaryoları; güvenli çalışma sırası puanlanır. Fareyle ya da VR başlığıyla (WebXR) oynanacak biçimde yazılmıştır.
- **ISO 23247:** referans mimari ve imalat öğeleri için öz değerlendirme eşlemesi.

## Teknoloji

| Katman | Kullanılanlar |
|---|---|
| Simülasyon | Python, SimPy, pymodbus, sqlite (geçmiş ve alarm kaydı) |
| Mesajlaşma | MQTT (MQTTnet gömülü aracı, mqtt.js), ISA-95 / Unified Namespace konu yapısı |
| Sunucu | ASP.NET Core, SQLite geçmiş kaydı |
| Arayüz | Three.js, düz JavaScript modülleri |

Kullanılan her bileşen açık kaynaktır ve ücretsizdir; Docker ya da ayrı bir MQTT sunucusu gerekmez. Simülatör, gerçek PLC'lerle ya da bir veri geçidiyle aynı konulara yayın yapacak biçimde değiştirilebilir ve arayüz buna dokunmadan çalışır.

## Test

Simülatör tarafında 172, eğitim kuralları için 6 otomatik test vardır. Fabrikanın ağ simülasyonu, parça korunumu, tahmin motoru, kestirimci bakım, kalite hesapları, güvenlik ve tesis çekirdekleri ile depo, sevkiyat, tedarik, sipariş ve planlama mantığı testlerle doğrulanır.

## Yol haritası

- ✅ Canlı 3D fabrika, şablonlu model, ağ simülasyonu
- ✅ Geleceği ileri sarma ve kestirimci bakım
- ✅ Uygulama kabuğu, alarm, roller, denetim izi, senaryo enjektörü
- ✅ Sanal saha, SCADA, makine ikizi
- ✅ Sanal kamera, İSG, yangın, fiziksel güvenlik
- ✅ Kalite, uygunsuzluk, izlenebilirlik
- ✅ Bakım, enerji, yardımcı tesisler, bina yönetimi, çevre
- ✅ Depo, iç lojistik, sevkiyat ve kantar, tedarik, sipariş, planlama
- ✅ İnsan kaynakları, finans ve denetim uygunluğu
- ✅ OT ağı ve siber güvenlik
- ✅ Akıllı katman: MES, raporlar, zaman makinesi, asistan
- ✅ İkinci fabrika, VR eğitim ve ISO 23247 eşleme belgesi

Ekran görüntüleri 1600×900 çözünürlükte, simülatör gerçek zamanlı hızda çalışırken alınmıştır.
