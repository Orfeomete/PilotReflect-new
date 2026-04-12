# PilotReflect EFB

> **CDSA Projesi — Uçuş Sonrası Kişisel Biyometrik Refleksiyon**
> EFB Tip B · FAA AC 120-76E · EASA AMC 20-25 uyumlu

🔗 **Canlı Demo:** [orfeomete.github.io/PilotReflect-new](https://orfeomete.github.io/PilotReflect-new)

---

## Hakkında

PilotReflect, akıllı pilot saatlerinin biyometrik veri toplama kapasitesini uçuş sonrası kişisel refleksiyon sürecine bağlayan bir **Elektronik Uçuş Çantası (EFB)** uygulamasıdır. FAA AC 120-76E ve EASA AMC 20-25 standartlarında tanımlanan **Tip B EFB** gereklilikleri temel alınarak geliştirilmiştir.

Uygulamanın temel felsefesi **Privacy by Design** ilkesiyle örtüşmektedir: tüm biyometrik ve refleksiyon verileri yalnızca pilotun kişisel cihazında saklanır, hiçbir koşulda paylaşılmaz.

Bu uygulama, **Tamamlayıcı Tanısal Emniyet Yaklaşımı (CDSA)** çerçevesinde yürütülen araştırmanın uçuş sonrası değerlendirme katmanını oluşturur.

---

## Özellikler

- 🌐 **TR/EN dil desteği** — tam arayüz dil değişimi
- 📊 **5 sekme** — Uçuş Kaydı · Biyometrik · Faz Analizi · Değerlendirme · Geçmiş
- 🔒 **Yerel depolama** — veriler cihazdan çıkmaz, AES-256 şifreli
- 🤖 **AI Öngörüleri** — pattern tespiti, trend uyarısı, eğitim önerisi
- 📱 **Responsive** — tablet ve masaüstü uyumlu

**Dashboard:** Uçuş bandı (rota, saat, skor) · 4 stat kartı · Kişisel emniyet skoru halkası · Aylık trend barları · Biyometrik olay kaydı

---

## İzlenen Parametreler

- **Kalp Atış Hızı (KA)** — Uçuş fazlarına göre kronoloji
- **SpO₂** — Oksijen doygunluğu trend analizi
- **HRV** — Kişisel baz değeriyle karşılaştırmalı analiz
- **Stres İndeksi** — Faz bazlı profil (kalkış → iniş)
- **Uyku Kalitesi** — Uçuş öncesi dinlenme kalitesi

---

## Sekme İçerikleri

| Sekme | İçerik |
|-------|--------|
| **Uçuş Kaydı** | Uçuş özeti, emniyet skoru, biyometrik olaylar |
| **Biyometrik** | Sensör parametreleri, faz bazlı stres profili, KA kronolojisi |
| **Faz Analizi** | Zaman çizelgesi, AI öngörü modülü |
| **Değerlendirme** | Yapılandırılmış öz değerlendirme soruları, memnuniyet puanı |
| **Geçmiş** | Uçuş geçmişi ve aylık skor trendi |

---

## Düzenleyici Uyumluluk

| Standart | Kapsam |
|----------|--------|
| **FAA AC 120-76E** | EFB Tip B sertifikasyon gereklilikleri |
| **EASA AMC 20-25** | Avrupa operasyonel gereklilikleri |
| **ICAO DOC 10020** | EFB operasyonel rehberi |
| **GDPR Madde 9** | Biyometrik veri işleme |

---

## CDSA Ekosistemi

```
PilotO2          →  Hipoksi ve risk tahmini
PilotGuard       →  Uçuş öncesi hazırlık ve stres izleme
PilotReflect EFB →  Uçuş sonrası kişisel değerlendirme (bu repo)
PilotSense AUTH  →  Kriptografik çoklu imza (Aşama 1)
PilotSense OPS   →  Anonim filo izleme (Aşama 2)
```

---

## Teknik Altyapı

- Saf HTML/CSS/JS — harici framework yok
- IBM Plex Mono & IBM Plex Sans tipografisi
- **GitHub Pages** — Statik hosting
- Tek dosya (`index.html`)

---

## Kaynak

- Cantekin, M. (2025). *PilotReflect: Elektronik Uçuş Çantası (EFB) Çerçevesinde Uçuş Sonrası Kişisel Biyometrik Refleksiyon Sistemi*. İnsan-Bilgisayar Arayüzü Tasarımı Dersi.
- Cantekin, M. (2025). *Mekanikten Yapay Zekaya Evrilen Pilot Saatlerinin Uçuş Emniyetindeki Yeni Rolü*. ATAConf'25, Yayın No: 10232620.
- Cantekin, M. (2025). *Tamamlayıcı Tanısal Emniyet Yaklaşımı (CDSA) Kapsamında Giyilebilir Teknolojiler ve Uçuş Emniyeti Optimizasyonu*.

---

> ⚠️ **Sadece eğitim ve araştırma amaçlıdır.** Tüm veriler sentetiktir.

*CDSA Projesi · EFB Tip B · ICAO Ek-13 · GDPR Madde 9*
