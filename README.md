# Cumalıkızık Konukevi — Web Tasarımının Temelleri (Takım Leylak)

- **Öğrenci:** Arda Kaçmaz (`222503074`)
- **Rol:** Tasarımcı (`odalar.html` sayfası ve ortak stil rehberi)
- **Canlı Site (GitHub Pages):** https://ardakcz.github.io/cumalikizik-konukevi/
- **Odalar Sayfası:** https://ardakcz.github.io/cumalikizik-konukevi/odalar.html
- **Hafta 7 Flexbox İskeleti:** https://ardakcz.github.io/cumalikizik-konukevi/hafta7-iskelet.html

---

## Hafta 7 — 5 Kutuluk Flexbox İskeleti
- `hafta7-iskelet.html` dosyasında üst bant, kahraman, oda kartları, içerik + yan sütun ve alt bilgi bölümleri `display: flex; flex-wrap: wrap` ile kodlandı.
- Dar ekranda yatay taşma olmaması için tüm kapsayıcılarda `box-sizing: border-box` ve esnek `flex: 1 1 240px` kullanıldı.

## Hafta 9 — CSS Grid Kart Yerleşimi
- `index.html` içindeki `.grid-kartlar` sınıfı `grid-template-columns: repeat(auto-fit, minmax(220px, 1fr))` ile oluşturuldu (telefonda 1 sütun, masaüstünde 3–4 sütun).
- `odalar.html` sayfasında ise hocanın notu gereği oda kartları Flexbox (`display: flex; flex-wrap: wrap`) ile sarmalandı.

## Hafta 10 — Müşterinin Stil Rehberi ve Erişilebilirlik Raporu
`stil.css` içinde 5 renk değişkeni (`--ana: #2f4f3e`, `--ikincil: #8c3b2b`, `--vurgu: #c58b2a`, `--zemin: #faf6f0`, `--metin: #231f1c`) ve 2 yazı tipi (`Playfair Display` + `Plus Jakarta Sans`) tanımlandı.

**Yapılan 3 Erişilebilirlik Düzeltmesi:**
1. **Simge + Zorunlu Metin:** Tüm emoji/simgelere `aria-hidden="true"` eklendi ve yanlarına ekran okuyucu ile okunabilir metinler yazıldı (`🍳 Kahvaltı dahil`, `📶 Ücretsiz Wi-Fi`, `🅿️ Otopark`).
2. **Klavye Gezinmesi ve Odak Göstergesi:** Sayfa başına `Ana içeriğe geç` bağlantısı ve belirgin `:focus-visible` (3px `#8c3b2b`) odak çerçevesi eklendi.
3. **Kontrast ve Semantik Etiketleme:** Fiyat ve alt metin kontrastları WCAG AA+ seviyesine çıkarıldı; tabloda `<caption>`, `<th scope="col/row">`, formlarda `<label for="...">` eşleştirmeleri tamamlandı.

## Hafta 11 — Tasarım Kodu Eşleştirme
- Stil rehberindeki 5 renk paleti ve 2 yazı tipi, `index.html` ana sayfası ve `odalar.html` oda kartlarında birebir uygulandı (`tasarim-rehberi.md` içinde kroki/renk/tipografi eşleştirmesi belgelenmiştir).

## Hafta 12 — İstem Karşılaştırması ve Kod Denetim Raporu
### Kötü İstem vs İyi İstem (İletişim Formu)
- **Kötü İstem:** `"Bana pansiyon sitesi için iletişim formu yaz."` *(Sonuç: `label` eksik, sadece `placeholder` var, mobil genişlik taşması ve düşük kontrastlı buton üretildi.)*
- **İyi İstem:** `"Cumalıkızık Konukevi için stil.css değişkenlerini kullanan, her alanında <label for> ve autocomplete bulunan, oda seçimi <select> içeren, WCAG AA kontrastlı ve telefonda tek sütun çalışan semantik HTML5 rezervasyon formu yaz."`

### Denetim ve Düzeltme Tablosu
| # | Bulunan Hata | Etki | Yapılan Düzeltme |
| --- | --- | --- | --- |
| 1 | Sadece `placeholder` kullanımı (`<label>` eksikti) | Ekran okuyucular alanı tanıyamıyordu | Her form elemanına `<label for="...">` eklendi |
| 2 | Simgelerin yanında metin eksikliği | Yabancı turistler ve ekran okuyucular için belirsizlik | `aria-hidden="true"` + açık metin eklendi |
| 3 | Oda görsellerinde `width`/`height` eksikliği | Sayfa yüklenirken düzen kayması (CLS) | Tüm `<img>` etiketlerine `width="800" height="500"` ve betimleyici `alt` eklendi |
| 4 | Dar ekranda karşılaştırma tablosunun taşması | Yatay kaydırma çubuğu oluşuyordu | `.tablo-kapsayici { overflow-x: auto; }` ile sarıldı |

## Hafta 13 — Dönem Projesi Yayında
- 5 zorunlu bölüm (`header/nav`, `kahraman`, `kartlar`, `main/aside`, `form/footer`), 5 özgün oda görseli (`img/`), göreli yollar, `<title>`, `<meta name="description">` ve favicon ile GitHub Pages üzerinden yayına alındı.
