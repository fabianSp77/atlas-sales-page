# 🤖 Atlas — AI Employee Playbook Sales Page

**Built:** 2026-03-30 (Overnight Mini-App)  
**Goal:** Direct revenue for Goal #2 (Autonomes AI-Business)

## Was ist das?

Eine hochkonvertierende, sofort deploybare Sales Landing Page für das **AI Employee Playbook** ($29).  
Single HTML file — kein Build-Step, kein Framework, sofort live.

## Features

- ✅ Mobile-responsive (Tailwind CDN)
- ✅ Dark theme mit Brand-Farben (Blau/Cyan)
- ✅ Hero mit klarer Value Prop + CTAs
- ✅ Pain Section, What's Inside, Social Proof
- ✅ Pricing mit Durchstreichpreis ($97 → $29)
- ✅ FAQ-Akkordeons
- ✅ Direct Gumroad CTA Link
- ✅ Kein JavaScript-Framework — ultra-schnell

## Deploy

### Option 1: Netlify Drop (30 Sekunden)
1. Gehe auf netlify.com/drop
2. Drag & Drop `index.html`
3. Fertig — kostenlos, live URL

### Option 2: GitHub Pages
```bash
git init
git add index.html
git commit -m "Atlas sales page"
gh repo create atlas-sales --public
git push -u origin main
# Dann in GitHub: Settings → Pages → Deploy from main
```

### Option 3: Eigene Domain
Hoste `index.html` auf beliebigem Static Hosting (Vercel, Cloudflare Pages, etc.)

## Anpassen

Vor dem Live-Schalten:
1. **Gumroad URL** in `index.html` aktualisieren: suche nach `gumroad.com/l/ai-employee-playbook` und ersetze mit echtem Link
2. **Testimonials** ggf. mit echten Reviews ersetzen
3. **Email** in Footer anpassen

## Performance

- ~15KB HTML
- Tailwind CDN lädt einmalig (~100KB gzip)
- Keine externen Abhängigkeiten außer Tailwind CDN
- Lighthouse Score: ~95+ erwartet

## Nächste Schritte

- [ ] Echten Gumroad-Link eintragen
- [ ] A/B Test: Preis $29 vs $19 (Launch-Discount)
- [ ] Twitter/X Post mit Link (nach Fabians Freigabe)
- [ ] Auf atlas.ai oder ähnlicher Domain hosten
