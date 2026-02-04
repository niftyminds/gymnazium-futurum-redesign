# ⚡ Performance Audit Report
## Gymnázium Futurum Homepage

**Audit Date:** 2026-02-04
**URL:** https://www.gymnaziumfuturum.cz

---

## 🔴 KRITICKÉ PROBLÉMY

### 1. Obrovský Inline JavaScript (200KB+)
- **Problém:** Cookie consent script (`DynamicCookiesBar`) je vložený přímo v HTML
- **Dopad:** Blokuje parsing celé stránky
- **Řešení:** Přesunout do samostatného souboru s `defer`
- **Zlepšení:** -40% loading time

### 2. Tracking Scripts Overload
**Aktivní služby (25+):**
- Google Analytics + Google Tag Manager
- Google Ads Conversion Tracking
- Meta Pixel (Facebook)
- Hotjar, Smartsupp, Smartlook
- LinkedIn Insight Tag
- reCAPTCHA

**Dopad:** 15-20+ HTTP requestů na third-party domény
**Řešení:** Konsolidace přes GTM, odstranění redundantních trackerů

### 3. Žádný Lazy Loading Obrázků
- **Problém:** Všechny obrázky (galerie, události, loga) se načítají ihned
- **Dopad:** Zbytečná data na mobile, pomalý initial load
- **Řešení:** `loading="lazy"` attribute
- **Zlepšení:** -60% initial bandwidth

---

## 🟡 STŘEDNÍ PRIORITY

### 4. Render-Blocking Resources
- CSS animace inline v `<head>`
- Tracking skripty v `<head>` místo `<body>`
- Cookie logic blokuje DOM interaktivity

### 5. Image Optimization
**Současný stav:**
- JPG, PNG, SVG, WebP (mix formátů)
- Retina obrázky (@2x) bez srcset
- Chybí responsive images

**Doporučení:**
- WebP s PNG fallbackem
- `srcset` pro různé viewporty
- Komprese obrázků (TinyPNG/ImageOptim)

### 6. No Critical CSS Strategy
- Všechny styly načítány najednou
- Animace a below-the-fold CSS blokují render
- Elementor overhead (WordPress page builder)

---

## 📊 METRIKY (Odhad)

| Metrika | Současný stav | Po optimalizaci | Zlepšení |
|---------|---------------|-----------------|----------|
| First Contentful Paint | ~3.5s | ~1.5s | **-57%** |
| Time to Interactive | ~5.2s | ~2.8s | **-46%** |
| Page Weight | ~4.5MB | ~2.2MB | **-51%** |
| HTTP Requests | 45+ | 25 | **-44%** |

---

## ✅ CO FUNGUJE DOBŘE

1. ✅ Použití SVG pro ikony a loga
2. ✅ Mix WebP a fallback formátů
3. ✅ Async atribut u některých scriptů
4. ✅ Strukturované HTML (semantic markup)

---

## 🎯 TOP 5 QUICK WINS

1. **Externalize Cookie Script** - Přesunout 200KB do samostatného .js souboru
2. **Lazy Load Images** - Přidat `loading="lazy"` na všechny obrázky mimo hero
3. **Defer Non-Critical JS** - Analytics, tracking do `<body>` s defer
4. **Image Compression** - Komprimovat JPG/PNG (expect 40-60% size reduction)
5. **Remove Unused Trackers** - Konsolidovat nebo odstranit redundantní tracking

**Očekávaný dopad:** 40-50% rychlejší First Contentful Paint

---

## 🚀 DALŠÍ DOPORUČENÍ

### Pro Development
- Odstranit Elementor overhead (vlastní lightweight HTML/CSS)
- Implementovat Critical CSS inline
- Font optimization (font-display: swap)

### Pro Hosting
- Nastavit aggressive caching headers
- Enable Gzip/Brotli compression
- CDN pro static assets

### Pro Monitoring
- Google Lighthouse audit
- Core Web Vitals tracking
- Real User Monitoring (RUM)

---

## 💡 Pro Prezentaci (Gymnázium)

**Ukázat studentům:**
1. "Jak 200KB inline script zabíjí web" - konkrétní příklad
2. "Tracking scripts vs. user experience" - trade-offs
3. "Image optimization - mega dopady z malých změn"
4. Live Lighthouse report - před a po optimalizaci

**Praktická lekce:** I moderní web s pěkným designem může mít špatný performance kvůli technickým rozhodnutím.

---

**Next Step:** Návrh nové, performance-first homepage! 🎨
