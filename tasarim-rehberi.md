# Cumalıkızık Konukevi — Tasarım Rehberi ve Sunum Notları

- **Ders:** Web Tasarımının Temelleri (2026-2027 Güz)
- **Takım:** Leylak (Başkan: Asya Güleryüz)
- **Rol ve Sorumlu:** Tasarımcı — Arda Kaçmaz (`222503074`)
- **Görev:** `odalar.html` sayfasının ve ortak `stil.css` stil rehberinin hazırlanması

---

## 1. Müşteri Dosyasına Uyum Özeti
- **Müşteri:** Cumalıkızık Konukevi (Fatma ve Osman Erdem) — 700 yıllık Osmanlı köyünde 5 odalı tarihi pansiyon.
- **Hedef Kitle:** Yabancı turistler, hafta sonu kaçamağı yapan çiftler, fotoğrafçılar.
- **Karşılanan Müşteri İstekleri:**
  1. **Her odanın fotoğrafı, kapasitesi ve fiyatı:** 5 oda (`Ihlamur`, `Ceviz`, `Kızık Süiti`, `Ahududu`, `Çınar`) yüksek kaliteli görseller, kişi sayısı ve gecelik fiyatlarla birlikte sunulmuştur.
  2. **Az yazı, çok görsel ve simgelerle anlatım:** Kısa cümleler, rozetli özellik listeleri ve karşılaştırma tablosu kullanılmıştır.
  3. **Hocanın Notu (Erişilebilirlik & Flexbox):**
     - Her simgenin (`🍳`, `📶`, `🅿️`, `👥`, `🔥`, `🌿`) yanında açık metin yer alır ve simgeler ekran okuyucular için `aria-hidden="true"` ile işaretlenmiştir.
     - `.oda-listesi` kapsayıcısı `display: flex; flex-wrap: wrap;` ile sarmalanmıştır.

---

## 2. Stil Rehberi (5 Renk + 2 Yazı Tipi)

`stil.css` içinde `:root` CSS değişkenleri olarak tanımlanmıştır:

| Değişken | Renk Kodu | Kullanım Amacı |
| --- | --- | --- |
| `--ana` | `#2f4f3e` | Uludağ/Ihlamur yeşili — başlık bandı, aktif menü, ana butonlar |
| `--ikincil` | `#8c3b2b` | Cumalıkızık kiremit kırmızısı — fiyat vurgusu, özel oda etiketi, odak halkası |
| `--vurgu` | `#c58b2a` | Osmanlı altını — bilgilendirme kenarlığı ve vurgu detayları |
| `--zemin` | `#faf6f0` | Kireç badana sıcak krem — sayfa ana zemini |
| `--metin` | `#231f1c` | Koyu ceviz — yüksek kontrastlı ana metin |

- **Başlık Yazı Tipi (`--font-baslik`):** `Playfair Display` (tarihi konukevi kimliği)
- **Gövde Yazı Tipi (`--font-govde`):** `Plus Jakarta Sans` (yüksek okunabilirlik, yabancı ve yerli ziyaretçiler için modern netlik)

---

## 3. Duyarlı Tasarım (Responsive) Kırılım Noktaları
- **Masaüstü (> 1024px):** Flexbox satırında 3 oda kartı yan yana, karşılaştırma tablosu + yan sütun iki sütunlu yerleşim.
- **Tablet (681px – 1024px):** Flexbox satırında 2 oda kartı yan yana.
- **Telefon (≤ 680px):** Tek sütun (`100%`), üst menü ve filtreler dikey hizalı, tablo yatay kaydırılabilir (`overflow-x: auto`).

---

## 4. Erişilebilirlik Kontrol Listesi (Lighthouse 90+ Hedefi)
- `lang="tr"` ve geçerli başlık hiyerarşisi (`h1` → `h2` → `h3`).
- Klavye kullanıcıları için `Ana içeriğe geç` bağlantısı ve belirgin `:focus-visible` çerçevesi.
- Tüm oda görsellerinde betimleyici `alt`, `width`, `height` nitelikleri.
- Simgelerde `aria-hidden="true"` + yanında görünür Türkçe metin.
- `<details>` / `<summary>` ile klavyeyle açılıp kapanabilen oda detayları.
- Tabloda `<caption>`, `<th scope="col">` ve `<th scope="row">` semantik etiketleri.

---

## 5. Takım Entegrasyonu ve Sunum Notları
- **Diğer Sayfalarla Bağlantı:** Menü `index.html` (Asya), `odalar.html` (Arda), `kahvalti.html` (Ayşe), `kesfet.html` (Nisa) ve `iletisim.html` (Nisa) dosyalarına göreli yollarla bağlanmıştır.
- **Sunumda Arda'nın Anlatacağı 3 Nokta:**
  1. 5 renkli CSS değişkeni ve 2 fontlu stil rehberi seçimi.
  2. Oda kartlarının `display: flex; flex-wrap: wrap` ile masaüstü/tablet/telefonda nasıl sarmalandığı.
  3. Yabancı turistler için görsel ağırlıklı anlatım yapılırken simge + metin erişilebilirlik kuralının nasıl uygulandığı.
