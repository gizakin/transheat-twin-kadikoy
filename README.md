# TRANSHEAT TWIN

**Kadıköy Meydanı Ulaşım ve Kentsel Isı Dijital İkizi**
Marmara Belediyeler Birliği · *Yer Gözlemden Dijital İkize* Programı

Ekip: Büşra Ertaş, Gizem Kaya, Meltem Özden, Bengüsu Turan, Yavuz Yalçın

**Canlı platform / Live app: https://gizakin.github.io/transheat-twin-kadikoy-web/**

**Sunum / Presentation:** [PDF](docs/TRANSHEAT_TWIN_Sunum.pdf)

**Tanıtım filmleri / Films:** [Releases → Tanıtım filmleri](https://github.com/gizakin/transheat-twin-kadikoy/releases/tag/v1.0-film)
— kısa film 1:11 (16:9), tanıtım filmi 3:27 (16:9), teaser 0:30 (9:16), İngilizce Instagram Reels/Story tanıtımı 0:45 (9:16) / *English Instagram Reels promo, 0:45*. Seslendirme: ElevenLabs (yalnızca ticari olmayan kullanım).

---

## Türkçe

TRANSHEAT TWIN, kentsel ısı adası etkisini ulaşım ve yaya hareketliliğiyle birlikte değerlendirmek için geliştirilen,
tarayıcıda çalışan bir dijital ikiz ve karar destek prototipidir. Uydu tabanlı yüzey sıcaklığını (Landsat), gölge
geometrisini, İBB canlı trafik, hava durumu ve hava kalitesi verilerini ve 24 saatlik yaya ajan simülasyonunu tek
ortamda birleştirir; ağaçlandırma, gölgelik ve zemin değişimi gibi müdahalelerin etkisini aynı yolcu hareketliliği
altında mevcut durum ve proje ile karşılaştırır.

### Neler var

| Modül | Açıklama |
|---|---|
| Isı | Landsat 2025 yüzey sıcaklığı, yerel kalibrasyonlu ve literatür tabanlı ısı simülasyonu |
| Gölge | Güneş konumu; bina ve ağaç gölgesi, 0,5 m ızgara, istenen tarih ve saat |
| Ulaşım | İETT, dolmuş, vapur, M4; İBB canlı trafik; aktarma güzergâhları, durağa erişim |
| Yaya | 24 saatlik talep modeli (İBB yolcu verisi + Şehir Hatları tarifesi), ajan simülasyonu, güneşte geçen süre |
| Senaryo | Ağaç, yeşil alan, gölgelik, zemin değişimi; mevcut / proje / senaryo karşılaştırması; hazır örnekler |
| Görselleştirme | 2B/3B harita, yaya gözü (1,7 m), bölünmüş ekran, yüksek çözünürlüklü görsel dışa aktarma |
| Dil | Türkçe ve İngilizce arayüz; sağ üstteki **TR \| EN** düğmesiyle sayfa yenilenmeden geçiş |

### Dil desteği

Platform **Türkçe ve İngilizce** kullanılabilir. Dil, sağ üstteki **TR | EN** düğmesiyle sayfa yeniden yüklenmeden
değiştirilir; harita, katmanlar ve senaryo olduğu gibi kalır. Varsayılan dil Türkçedir (tarayıcı dili İngilizceyse ilk
açılışta İngilizce gelir) ve seçim tarayıcıda saklanır. Göstergeler, hesap açıklamaları, senaryo sonuçları, yardım,
rapor ve dışa aktarılan görseller seçili dilde üretilir; sayı, tarih ve saat biçimleri de dile uyar.

Platformu ilk açtığınızda ekranı adım adım tanıtan bir tur başlar; istediğiniz zaman haritanın üstündeki
**Tanıtım turu** düğmesiyle yeniden açabilirsiniz.

### Sınırlar

Senaryo sıcaklıkları ve yaya sonuçları **simülasyondur, ölçüm değildir**. Yüzey sıcaklığı 30 m çözünürlüklü tek bir
Landsat bileşimidir; termal konfor (Tmrt, UTCI, PET) hesaplanmaz; gölgeler bulutsuz gökyüzü varsayımıyla hesaplanır;
yaya talebinin bir kısmı varsayımdır. Saha doğrulaması henüz yapılmamıştır. Sistem "en iyi senaryo" hükmü vermez.

### Kaynak kod

Kaynak kod herkese açık değildir. Kod, yöntem ya da iş birliği talepleri için LinkedIn üzerinden mesaj gönderebilirsiniz:
**[Gizem Kaya · LinkedIn](https://www.linkedin.com/in/gizemakin/)**

---

## English

TRANSHEAT TWIN is a browser-based digital twin and decision-support prototype that assesses the urban heat island
effect together with transport and pedestrian mobility at Kadıköy Square, Istanbul. It combines Landsat land surface
temperature, shadow geometry, live İBB traffic, weather and air-quality data and a 24-hour pedestrian agent simulation,
and compares interventions such as tree planting, shading and paving changes against the current state and the official
square design under the same passenger flows. Results are simulations, not measurements.

**Language support:** the platform is fully available in **Turkish and English**. Use the **TR | EN** switch at the top
right to change the language without reloading the page — the map, layers and scenario stay as they are. Turkish is the
default (an English-language browser opens it in English on the first visit) and the choice is remembered. Indicators,
calculation notes, scenario results, help, the report and exported images all follow the selected language, including
number, date and time formats.

The source code is not public. For code, method or collaboration requests, please send a message on
[LinkedIn](https://www.linkedin.com/in/gizemakin/).

---

## Lisans / License

- Yazılım: **Tüm hakları saklıdır / All rights reserved** ([LICENSE](LICENSE)).
- Sunum: [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/deed.tr) — kaynak gösterilerek paylaşılabilir.
- Filmler: yalnızca ticari olmayan amaçlarla, atıf korunarak paylaşılabilir (seslendirme: ElevenLabs).
- Üçüncü taraf veriler kendi lisanslarına tabidir.
