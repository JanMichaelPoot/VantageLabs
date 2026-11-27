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

## Structuur (sinds 27-11-2026)
De site is omgezet van één gebundeld bestand (2,5 MB, alleen zichtbaar na JavaScript) naar gewone statische HTML:
- `index.html` — alle tekst en opmaak, direct leesbaar voor Google en social media
- `assets/img/` — geoptimaliseerde WebP-foto's, logo's en `og-image.jpg` (deelafbeelding)
- `assets/fonts/` — zelf gehoste lettertypes (DM Serif Display, Manrope)
- `robots.txt`, `sitemap.xml` — voor zoekmachines
- `_origineel/` — de oude gebundelde versie (wordt niet gedeployed, zie `.vercelignore`)
