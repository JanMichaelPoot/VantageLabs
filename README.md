# vantagelabs.nl

Statische website voor VantageLabs. Klaar voor Vercel.

## Inhoud
- `index.html` — de volledige site (logo's, lettertypes en foto's zitten erin)
- `favicon.png` — icoon
- `vercel.json` — Vercel-instellingen

## Deployen
1. Zet deze map in een GitHub-repository (of gebruik `vercel` via de CLI in deze map).
2. In Vercel: Add New → Project → importeer de repo.
3. Framework Preset: **Other**. Build Command: leeg. Output Directory: leeg.
4. Deploy.

## Domein koppelen
Vercel → Project → Settings → Domains → voeg `vantagelabs.nl` en `www.vantagelabs.nl` toe.
Zet bij je registrar de DNS-records die Vercel toont (meestal A `@` → 76.76.21.21 en CNAME `www` → cname.vercel-dns.com).
