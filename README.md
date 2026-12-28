# Cam Yeni Sekme

Chrome ve Edge için **Liquid Glass** tarzı özel yeni sekme sayfası. Cam görünümlü, hafif kabartmalı bir saat, genişleyen arama çubuğu ve her şeyin ayarlanabildiği bir panel içerir.

> **English:** A custom new-tab page extension for Chrome/Edge with an embossed "Liquid Glass" clock, an expanding search bar with search history, and a customizable Google wordmark. No build step, no dependencies, no tracking.

<!-- Ekran görüntüsü eklemek için: screenshots/preview.png dosyasını koyup alttaki satırı aç -->
<!-- ![Önizleme](screenshots/preview.png) -->

## Özellikler

### Saat
- **Liquid Glass malzeme:** Rakamlar gerçek cam gibi görünür. Arkadaki görüntü rakamların içinden bulanık geçer, kenarlar hafif 3B kabartmalıdır (ışık sol-üstten gelir).
- **Font ve malzeme ayrı seçilir:** Modern, İnce, Dijital Mono, Klasik Serif, Uzun (iOS kilit ekranı tarzı) fontlarını Düz veya Liquid Glass malzemeyle istediğin gibi eşleştir.
- **Cam Seviyesi:** Kabartmanın ve yansımaların şiddeti.
- **Saat Cam Saydamlığı:** Arkanın ne kadar görüneceği.
- İsteğe bağlı saniye göstergesi.

### Arama çubuğu
- Google araması yapar.
- Tıklayınca **aşağı doğru uzar** ve son aramaları gösterir. Yazdıkça filtreler, ok tuşlarıyla seçilir, tek tek ya da toplu silinebilir.
- Arama geçmişi sadece tarayıcında saklanır.
- **Arama Çubuğu Cam Saydamlığı** ayarı vardır.

### Google yazısı
- Saatin yerine **sabit konumda** Google yazısı gösterebilirsin.
- Stil: **Yeni logo** veya **Eski logo (serif)**
- Renk: **Renkli**, **Beyaz** veya **Siyah**

### Düzen
- Saat ve arama çubuğu **sürüklenerek** taşınır, **fare tekerleği** veya kaydırıcıyla büyütülür (saat %50–%600, arama çubuğu %60–%400).
- **Kilit:** Açıkken öğeler sürüklenemez ve tekerlekle büyütülemez.
- **Arka plan:** "Resim Yükle" ile ya da panoya kopyaladığın görseli `Ctrl+V` ile yapıştırarak değiştir.
- Tüm ayarlar otomatik kaydedilir.

## Kurulum

Eklenti henüz Chrome Web Mağazası'nda değil, elle yüklenir.

1. Bu depoyu indir (**Code → Download ZIP**) ya da klonla:
   ```bash
   git clone https://github.com/KULLANICI_ADIN/DEPO_ADI.git
   ```
2. Chrome'da `chrome://extensions` adresini aç (Edge için `edge://extensions`).
3. Sağ üstten **Geliştirici modu**'nu aç.
4. **Paketlenmemiş öğe yükle**'ye tıkla ve bu klasörü (içinde `manifest.json` olan klasör) seç.
5. Yeni bir sekme aç. Tarayıcı "Yeni sekme sayfasını değiştirdi" diye sorarsa **Değişikliği koru**'yu seç.

Klasörü sildiğinde ya da taşıdığında eklenti çalışmayı bırakır, kalıcı bir yerde dursun.

## Kullanım

| Ne yapmak istiyorsun? | Nasıl? |
| --- | --- |
| Ayarları aç | Sağ üstteki dişli simgesi |
| Saati / arama çubuğunu taşı | Sürükle (kilit kapalıyken) |
| Büyüt / küçült | Fare tekerleği ya da ayarlardaki kaydırıcı |
| Arama geçmişini aç | Arama kutusuna tıkla |
| Geçmişte gez | `↑` / `↓`, kapatmak için `Esc` |
| Arka planı değiştir | Ayarlardan "Resim Yükle" ya da `Ctrl+V` |
| Her şeyi yerinde sabitle | Ayarlardan "Kilit" |
| Konumları sıfırla | Ayarlardan "Konum ve Boyutları Sıfırla" |

## Dosya yapısı

```
├── manifest.json   # Eklenti tanımı (Manifest V3, yeni sekme sayfasını değiştirir)
├── newtab.html     # Sayfa ve stiller
├── newtab.js       # Saat, cam efekti, arama, ayarlar
├── icon16.png
├── icon48.png
├── icon128.png
└── README.md
```

Derleme, paket yöneticisi ya da harici kütüphane gerekmez. Tek dış istek Google Fonts yazı tipleri ve varsayılan arka plan resmidir.

## Cam efekti nasıl çalışıyor?

Her dakikada (saniye açıksa her saniyede) rakamların silueti bir `canvas` üzerine çizilir. Bu silüet bulanıklaştırılıp bir yükseklik haritasına çevrilir. Her pikselin eğimi hesaplanır ve sol-üstten gelen ışıkla aydınlatılır. Sonuç hem bir maske (`mask-image` + `backdrop-filter`, içten görünen bulanık arka plan için) hem de üstüne binen kabartma katmanı olarak kullanılır.

## Bilinen sınırlamalar

- **Cam efekti en iyi Chrome ve Edge'de çalışır.** Safari ve eski tarayıcılarda `canvas` bulanıklaştırması (`ctx.filter`) desteklenmediği için kabartma görünmez, düz cam kalır.
- Rakamların içinden görünen arka plan bulanık ve parlaktır ama **kırılma (bükülme) yoktur.**
- Yüklenen arka plan resmi `localStorage` içinde saklanır (yaklaşık 5 MB sınır). Çok büyük resimler kaydedilemeyebilir.
- Chrome yeni sekmede imleci adres çubuğuna verir. Arama kutusuna önce tıklaman gerekebilir.
- Ayarlar eklentiye özeldir, daha önce tek HTML dosyası olarak kullandıysan oradaki ayarlar taşınmaz.
- "Eski logo" seçeneği orijinal logoyla birebir aynı değil, benzer bir serif yazı tipiyle yapılmıştır.

## Yasal not

Bu proje Google LLC ile bağlantılı değildir ve onun tarafından onaylanmamıştır. "Google" bir Google LLC ticari markasıdır. Google yazısı yalnızca kişisel kullanım için taklit edilmiştir. Projeyi herkese açık yayınlarken bu noktayı göz önünde bulundur.

## Lisans

Lisansı sen seç (örneğin [MIT](https://choosealicense.com/licenses/mit/)) ve depoya bir `LICENSE` dosyası ekle.
