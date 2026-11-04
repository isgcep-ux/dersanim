# DersAnim

> **Anime + Ders** — Hayal et. Yaz. Canlandır.

İSG (İş Sağlığı ve Güvenliği) konularını anime tarzı animasyonlu eğitim videolarına dönüştüren AI destekli platform. İlk sürüm İSG ile başladı; aynı motor matematik, fen, tarih, dil ve trafik derslerine genişletilecek.

## Özellikler (v0.1)

- 🦺 **8 hazır İSG kategorisi** (yüksekte çalışma, kimyasal, yangın, KKD, elektrik, ilk yardım, inşaat, 5S)
- ✍️ **Serbest metin girişi** — kendi cümlenle konu yaz
- 🎯 **Hedef kitle seçimi** (saha çalışanı / uzman / yönetici / stajyer)
- ⏱️ **Süre seçimi** (3 / 5 / 7 sahne)
- 🤖 **Senaryo üretimi simülasyonu** (gerçek AI bir sonraki sürümde)
- 📱 **Mobil uyumlu**, tek dosya, sıfır bağımlılık
- 🎨 **Inline SVG logo** — harici dosya gerekmez

## 📱 İSG Cep (Alt Uygulama)

Sahada tek elle kullanılan hızlı başvuru aracı. `isgcep.html` dosyası.

- 🚨 **Acil durum kartı** — 112, zehir danışma, kaza adımları
- ✅ **KKD kontrol listesi** — 8 maddelik başlangıç kontrolü, localStorage'da saklanır
- ⚠️ **Risk sorgula** — 6 konu, risk + doğru davranış
- 📞 **İSG sorumlusu** — işyerine özel kişi/telefon kaydı

Erişim: `dersanim.pages.dev/isgcep.html`

## Yol Haritası

| Sürüm | İçerik | Durum |
|-------|--------|-------|
| v0.1 | Tıklanabilir tasarım + senaryo simülasyonu | ✅ Tamam |
| v0.2 | Gerçek LLM ile senaryo üretimi (Groq/Gemini) | 🔜 |
| v0.3 | Anime tarzı görsel + video üretimi | 🔜 |
| v0.4 | Seslendirme (Edge-TTS / ElevenLabs) | 🔜 |
| v0.5 | Üyelik + kredi sistemi | 🔜 |
| v1.0 | Diğer dersler (matematik, fen, tarih, dil) | 🔜 |

## Teknoloji

- **Frontend:** Saf HTML/CSS/JS (framework yok, tek dosya)
- **Hosting:** Cloudflare Pages (ücretsiz, sınırsız bant)
- **Domain:** `dersanim.pages.dev` (ücretsiz) → lansmanda `dersanim.com`
- **Logo:** Inline SVG (kodla üretildi, ölçeklenebilir)

## Yerel Çalıştırma

`index.html`'i tarayıcıda açman yeterli. İstersen basit bir sunucu:

```bash
python3 -m http.server 8000
# → http://localhost:8000# dersanim