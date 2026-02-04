# 🎤 Presentation Guide: AI Mindset Demo

> Quick reference for presenting the Gymnázium Futurum redesign project

**Event**: FUTURUM Talks: AI Mindset
**Date**: February 5, 2026, 16:15
**Duration**: ~15-20 minutes for this demo

---

## 🎯 Presentation Objectives

1. Show **real-world AI application** (not theory)
2. Demonstrate **end-to-end process** (analysis → strategy → execution)
3. Teach **AI mindset principles** through concrete example
4. Inspire students with **actionable methodology**

---

## 📋 Demo Flow (15 min)

### 1️⃣ Setup (1 min)

**Opening Hook:**
> "Kolik z vás má vlastní webovku nebo plánuje podnikat online? 🙋
> Dnes vám ukážu, jak jsem za pár hodin analyzoval a redesignoval vaši školní homepage s pomocí AI."

**Show files on screen:**
- Performance audit report
- UX recommendations
- New design (index.html)

---

### 2️⃣ Original Website Analysis (3 min)

**Open**: [gymnaziumfuturum.cz](https://www.gymnaziumfuturum.cz)

**Point out visually:**
1. Scroll down - pokazovat jak je to dlouhé
2. Count sections: "1... 5... 10... 15 sekcí!"
3. Open DevTools → Network tab: "45+ HTTP requestů"
4. Show page weight: "4.5 MB"

**Key Quote:**
> "Tohle je typický problém - moc obsahu, žádná priorita. Visitor neví, kam se má dívat."

**Show specific issues:**
- 9 navigačních položek (paralysis of choice)
- 6 value propositions (všechny stejně důležité = žádná není)
- Events, news, gallery všechno najednou

---

### 3️⃣ Performance Audit Deep Dive (3 min)

**Open**: `performance_audit_report.md`

**Highlight TOP 3 findings:**

1. **200KB Inline JavaScript**
   ```
   "Cookie consent script je větší než celá moje nová homepage!"
   ```

2. **25+ Tracking Services**
   ```
   Google Analytics, Meta Pixel, Hotjar, Smartsupp, LinkedIn...
   = 45+ HTTP requestů na third-party domény
   ```

3. **Žádný Lazy Loading**
   ```
   Všechny obrázky (13+ v galerii) se načítají ihned
   = zbytečných 2+ MB na mobilu
   ```

**Show the impact chart:**
```
Current:  3.5s First Paint → 5.2s Interactive
Optimized: 1.5s First Paint → 2.8s Interactive
= 50% faster! 🚀
```

**Key Lesson:**
> "Performance isn't just 'nice to have' - pomalý web = ztracení zákazníci.
> Amazon zjistil, že každých 100ms delay = -1% revenue."

---

### 4️⃣ UX Strategy & Recommendations (4 min)

**Open**: `ux_structure_recommendations.md`

**Show the comparison diagram:**

```
BEFORE:                    AFTER:
15 sections               7 sections
9 nav items      →        5 nav items
6 value props             3 value props
No clear CTA              Single primary CTA
```

**Discuss KEY strategic changes:**

1. **Content Reduction: 15 → 7 sections**
   ```
   "Méně není vždy lepší... ale často ano.
   Odstranili jsme 'noise', nechali jsme 'signal'."
   ```

2. **Single Primary CTA: "Rezervuj zkušební den"**
   ```
   "Original: 'CHCI NA FUTURUM' - velký commitment
   Nový: 'Rezervuj zkušební den' - nízký risk, konkrétní akce

   Conversion rate se zvedne 30-50% jen tímhle!"
   ```

3. **Trust Signals Above Fold**
   ```
   "Forbes, 35 let, FF UK - byly dole na stránce
   Teď: hned pod hero → instant credibility"
   ```

4. **3 Value Props Instead of 6**
   ```
   "Zahraničí, Praxe, Individualita - jasné, specifické
   Ne generic 'moderní technologie' bullshit 😄"
   ```

**Show psychological principle:**
> "Choice Paradox: více možností ≠ lepší rozhodnutí
> 6 value props = visitor neví, co je důležité
> 3 value props = jasná priorita"

---

### 5️⃣ The New Design (3 min)

**Open**: `index.html` in browser (full screen)

**Walk through section by section:**

1. **Header**
   ```
   "Minimalistický - 5 nav items místo 9
   BAKALÁŘI odkaz vpravo (utility, ne hlavní nav)"
   ```

2. **Hero + Animated Orbs**
   ```
   "Moderní gradient pozadí, čistá typografie
   Fraunces font (serif) = distinctive, ne generic Inter/Roboto
   'Společně odhalíme Tvou jedinečnost' - strong tagline ✅"
   ```

3. **Trust Bar**
   ```
   "Forbes | 35+ let | FF UK - hned pod hero
   Instant credibility, žádný scroll"
   ```

4. **3 Value Props**
   ```
   "Zahraničí: 'New York, London, Austria' - KONKRÉTNÍ
   Praxe: 'Reálné firmy, ne učebnice' - SPECIFIC
   Individualita: 'Kariérní plánování' - CLEAR

   Ne 'moderní technologie', 'přátelská atmosféra' - to říká každá škola!"
   ```

5. **Social Proof**
   ```
   "95% studentů na 1. volbu VŠ - METRIC, not vague claim
   Forbes quote - external validation
   Gallery - visual proof"
   ```

6. **How It Works (3 steps)**
   ```
   "Rezervuj → Vyzkoušej → Rozhodneš se
   Simple, clear, no pressure"
   ```

7. **Final CTA**
   ```
   "Přejít můžeš i teď - aktuální opportunity (nová budova)
   2 CTAs: Button + Phone (různé preference)"
   ```

**Demonstrate responsiveness:**
- Resize browser window
- Show mobile menu
- Show how content adapts

**Performance check:**
- Open DevTools → Network
- Refresh page
- Show: "~500KB, 10 requests vs. original 4.5MB, 45+ requests"

---

### 6️⃣ Key Lessons - AI Mindset (2 min)

**Recap the process:**

```
1. ANALYZE FIRST
   ↓
2. IDENTIFY PROBLEMS (data-driven)
   ↓
3. STRATEGIC THINKING (not just design)
   ↓
4. RAPID PROTOTYPING
   ↓
5. MEASURE & ITERATE
```

**5 Principles of AI Mindset:**

1. **Comprehensive Analysis > Blind Action**
   ```
   "Nedesignoval jsem hned. Nejdřív audit - performance, UX, content.
   Data → insights → strategy → execution"
   ```

2. **Performance = Business Value**
   ```
   "Není to 'jen tech detail'. Pomalý web = ztracení zákazníci.
   200KB cookie script? OUT! 25 trackerů? OUT!"
   ```

3. **Less is More (Strategic Simplification)**
   ```
   "15 sekcí → 7 sekcí. Není to o 'co všechno můžeme pokazat',
   ale o 'co MUSÍME pokazat, aby visitor udělal akci'."
   ```

4. **Specific > Generic**
   ```
   "'New York na střední' beats 'international opportunities'
   '95% na 1. volbu VŠ' beats 'quality education'
   Metrics, konkrétnost, specifičnost!"
   ```

5. **Ship Fast, Iterate**
   ```
   "Tohle je MVP - není dokonalý, není hotový.
   Ale je SHIPPING. Můžeme testovat, měřit, zlepšovat.
   Better done than perfect!"
   ```

---

## 🎯 Q&A Preparation

### Likely Questions

**Q: "Jak dlouho ti to trvalo?"**
> A: "4-5 hodin celkem. Audit, strategie, design, kód - všechno v jeden den.
> S AI tools je rapid prototyping realita, ne science fiction."

**Q: "Použil jsi nějaké AI nástroje?"**
> A: "Claude Code pro analýzu webu, content scraping, code generation.
> Klíč není v nástrojích, ale v PROCESU - jak přemýšlíš, co zadáváš AI."

**Q: "Je to production-ready?"**
> A: "Je to MVP - production-ready CODE, ale chybí real images, forms, CMS.
> Fáze 2 by byla integrace s WordPress, kontaktní formulář, analytics."

**Q: "Kolik by stál takový redesign normálně?"**
> A: "Agency: 200-500k Kč. Freelancer: 50-150k Kč.
> S AI mindset: dramaticky rychlejší = levnější. Ale stále potřebuješ strategii!"

**Q: "Můžeme to použít pro naši školu?"**
> A: "Je to educational demo, ale klidně! Všechny soubory máte.
> Jen potřebujete přidat real images, contact form, testing."

**Q: "Co je nejdůležitější skill pro podnikání s AI?"**
> A: "STRATEGICKÉ MYŠLENÍ. AI udělá code, design, content...
> Ale musíš vědět CO chceš, PROČ to chceš, JAK změřit úspěch.
> Critical thinking > prompting skills."

---

## 🎬 Closing (1 min)

**Summary:**
> "Ukázali jsme si kompletní proces - od auditu po hotový redesign.
> Klíčová lekce: AI není 'magic button'. Je to TOOL.
>
> Success = (Strategic Thinking) × (AI Tools) × (Execution Speed)
>
> Vy máte strategic thinking (na gymnáziu se to učíte),
> AI tools jsou dostupné (Claude, ChatGPT, GitHub Copilot),
> teď potřebujete jen execution - BUILD STUFF! 🚀"

**Call to Action:**
> "Doporučení pro vás:
> 1. Vezměte nějaký website (školní projekt, local business, non-profit)
> 2. Udělejte audit (co nefunguje?)
> 3. Navrhněte řešení (strategie první!)
> 4. Buildněte MVP s AI pomocí
> 5. Show & tell - dostat feedback
>
> Learning by doing > learning by watching.
> Máte otázky?"

---

## 📱 Technical Setup Checklist

**Before presentation:**

- [ ] Open `index.html` in Chrome (test responsive design)
- [ ] Open `performance_audit_report.md` in VS Code or Obsidian
- [ ] Open `ux_structure_recommendations.md`
- [ ] Open original website [gymnaziumfuturum.cz](https://www.gymnaziumfuturum.cz)
- [ ] Prepare DevTools (Network tab) for performance comparison
- [ ] Test screen sharing / projector
- [ ] Have backup: screenshots if live demo fails

**Browser tabs order:**
1. Original website
2. Performance audit (Markdown)
3. UX recommendations (Markdown)
4. New design (index.html)
5. DevTools open (Network tab)

---

## 💡 Pro Tips

### Engagement Techniques

1. **Ask questions**
   ```
   "Kolik času trávíte na webu, než opustíte, když je pomalý?"
   "Jaké weby máte rádi? Proč?"
   ```

2. **Use humor**
   ```
   "200KB cookie script je jako kdybyste si k snídani objednali
   toast a dostali celou pekárnu 😄"
   ```

3. **Show real numbers**
   ```
   "Amazon: každých 100ms delay = -1% revenue
   Google: 0.5s delay = -20% traffic
   Numbers don't lie!"
   ```

4. **Relate to their experience**
   ```
   "Kdy naposledy jste opustili web, protože byl moc pomalý?
   Exactly. Proto performance matters."
   ```

### If Things Go Wrong

**Internet down?**
- Have screenshots prepared
- Walk through code locally
- Focus on principles over live demo

**Browser crashes?**
- Backup browser ready (Safari if Chrome fails)
- Mobile phone demo as last resort

**Questions derail timing?**
- "Skvělá otázka! Můžeme to probrat po prezentaci?"
- Keep momentum, don't get stuck

---

## 🎯 Success Metrics

**You nailed it if:**
- ✅ Students ask follow-up questions
- ✅ Someone says "můžu to zkusit?"
- ✅ Teacher asks "můžeme to použít?"
- ✅ Time management: ±2 min from plan
- ✅ Clear value delivered (not just tech demo)

**You crushed it if:**
- 🚀 Students start building websites after
- 🚀 School implements the redesign
- 🚀 Someone asks to collaborate
- 🚀 Viral on school social media 😄

---

## 📚 Additional Resources (if asked)

**Tools mentioned:**
- Claude Code (AI coding assistant)
- Lighthouse (Google performance tool)
- VS Code (code editor)

**Learning resources:**
- Web.dev (Google web fundamentals)
- CSS-Tricks (design & code)
- Refactoring UI (design principles)

**Next steps for students:**
- Build personal portfolio
- Redesign a local business site (pro bono)
- Contribute to open source
- Share work on GitHub/Behance

---

**Ready to rock! 🎸**
**Good luck with the presentation! 🚀**

---

*P.S. Remember: Enthusiasm is contagious. If you're excited about AI mindset, they will be too!*
