# Gülce Harita — Tasarım Sistemi

UI UX Pro Max (`search.py --design-system`, variance 5 · motion 4 · density 4) çıktısı ve projeye uyarlanması.

## Desen — Trust & Authority + Conversion
Bölüm sırası: Hero (güven) → Kanıt (ekipman/yetkinlik) → Çözüm (hizmetler, süreç) → Net CTA yolu (iletişim).
Birincil CTA: "Teklif Al / Ücretsiz Ön Görüşme" — menüde ve hero'da.
Not: Uydurma istatistik veya müşteri yorumu kullanılmadı; kanıt bölümü gerçek ekipman/yazılımdan oluşur.
Gerçek referanslar/projeler oldukça eklenmelidir.

## Stil — Accessible & Ethical
- Normal metinde en az 4.5:1 kontrast
- 3px görünür odak halkası (`:focus-visible`)
- 44×44px+ dokunma hedefleri, 48px form alanları
- "İçeriğe geç" bağlantısı, semantik başlıklar, `aria-*` etiketleri
- `prefers-reduced-motion` ile tüm animasyonlar kapanır

## Renkler
| Token | Değer | Kullanım |
|---|---|---|
| `--color-primary` | `#0F172A` | Lacivert — hero, footer, koyu kartlar |
| `--color-secondary` | `#334155` | İkincil metin |
| `--color-accent` | `#C2410C` | CTA butonları (beyaz metin 5.2:1) |
| `--color-accent-bright` | `#EA580C` | Yalnızca dekoratif çizgi / odak halkası |
| `--color-background` | `#F8FAFC` | Sayfa zemini |
| `--color-muted-foreground` | `#475569` | Açıklama metni |
| `--color-border` | `#E2E8F0` | Kenarlıklar |

Skill'in önerdiği "Construction/Architecture" paletindeki güvenlik turuncusu, profesyonel lacivertle birleştirildi;
turuncu, saha ekipmanlarındaki (jalon, sehpa) rengi çağrıştırır.

## Tipografi
Skill'in ilk önerisi (EB Garamond / Lato) hukuk sektörüne yönelik olduğu için, aynı aramadaki
**Geometric Modern** eşleşmesi seçildi ve teknik his için mono font eklendi:
- Başlık: Outfit 500–700
- Metin: Work Sans 400–600
- Teknik etiketler: JetBrains Mono

## Hareket — Stagger List (Standard)
Kaydırmada 300–450ms, 60ms kademeli görünme. GSAP yerine bağımlılıksız CSS + IntersectionObserver.

## İkonlar
Phosphor Icons (regular). Emoji kullanılmaz.

## Teslim öncesi kontrol listesi
- [x] Emoji yerine SVG/ikon font
- [x] Tıklanabilir öğelerde `cursor:pointer`
- [x] 150–300ms hover geçişleri
- [x] 4.5:1 kontrast
- [x] Klavyeyle gezinme ve görünür odak
- [x] `prefers-reduced-motion`
- [x] 375 / 768 / 1024 / 1440px duyarlı
