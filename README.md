# Yapı Harita — Web Sitesi

Harita mühendisliği ve ölçüm hizmetleri veren **Yapı Harita** için tek sayfalık (one-page) tanıtım sitesi.
Kurucu: Harita Mühendisi Gülce.

> "Yapı Harita" şu an çalışma adıdır; logo da geçici bir işarettir (üçgen nirengi + hedef artısı).
> Kesin isim ve logo belli olunca `index.html`, `favicon.svg` ve `logo.svg` güncellenmelidir.

## Bölümler

1. **Hero** — değer önermesi, "Ücretsiz Ön Görüşme" CTA, örnek parsel ölçüm kartı
2. **Ekipman & Yazılım** — GNSS/RTK, Total Station, İHA, NetCAD, AutoCAD Civil 3D
3. **Hizmetler** — Halihazır harita, parsel/yapı aplikasyonu, ifraz-tevhid, kot-kesit, İHA fotogrametri, hacim hesabı, imar & yol
4. **Süreç** — 4 adım
5. **Kimlerle çalışıyoruz**
6. **Hakkımızda** — Gülce
7. **SSS** — erişilebilir `<details>` akordeon
8. **İletişim** — form, mesajı WhatsApp veya e-posta ile gönderir (sunucu gerekmez)

## Yayına almadan önce doldurulacaklar

`index.html` içinde aranacak yer tutucular:

| Ne | Nerede |
|---|---|
| Telefon `+90 5XX XXX XX XX` / `tel:+905000000000` | İletişim bölümü ve sağ alttaki arama butonu |
| WhatsApp numarası `905000000000` | İletişim bölümü + script'teki `CONTACT.whatsapp` |
| E-posta `info@yapiharita.com` | İletişim bölümü + script'teki `CONTACT.email` |
| Adres | "Adres bilgisi eklenecek" |
| Gülce'nin soyadı / fotoğrafı | Hakkımızda bölümü |

## Tasarım sistemi

Tasarım kararları **UI UX Pro Max** skill'i ile üretildi (ayrıntılar `DESIGN.md`).

- Desen: *Trust & Authority + Conversion*
- Stil: *Accessible & Ethical* (4.5:1 kontrast, görünür odak halkası, 44px+ dokunma alanı, `prefers-reduced-motion`)
- Renk: lacivert `#0F172A` + ölçüm turuncusu `#C2410C` (yalnızca CTA)
- Yazı: Outfit (başlık) · Work Sans (metin) · JetBrains Mono (koordinat/etiket)
- İkon: Phosphor Icons

## Yerelde açma

Derleme gerekmez; `index.html` dosyasını tarayıcıda açmanız yeterli.

## GitHub Pages ile yayın

Repo → **Settings → Pages → Branch: `main` / root** → Save.
Birkaç dakika sonra site `https://<kullanıcı-adı>.github.io/yapiharita/` adresinde yayında olur.
Kendi alan adınızı (ör. Hostinger'dan) **Custom domain** kısmına ekleyebilirsiniz.
