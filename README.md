# FM Academy

Een DX7-stijl FM-synthesizer (2 operators: carrier + modulator) als web-app in één `index.html`, met een leerprogramma van drie Nederlandse lessen. Installeerbaar als PWA en volledig offline te gebruiken.

## Functionaliteit

- **FM-synthese** via de Web Audio API: sine-carrier met ADSR-envelop, gemoduleerd door een sine-modulator met eigen ADSR-envelop, instelbare **ratio**, **FM-index** en **feedback** (de modulator moduleert zichzelf).
- **Meertonig toetsenbord**: bespeelbaar met muis/touch (inclusief glissando) en computertoetsen `A S D F G H J K L` (wit) / `W E T Y U` (zwart), `Z`/`X` voor octaafwissel.
- **Presets**: Zuivere Sine, FM Bass, E-Piano, Bel.
- **Leerprogramma**: drie lessen (carrier/ratio, enveloppen, feedback & inharmonische klanken) met theorie, opdrachten met een **"Toon instelling"**-knop en een quiz met nakijken.

## PWA

- `manifest.webmanifest` — installeerbaar via "Toevoegen aan startscherm" (Android/Chrome).
- `sw.js` — service worker met cache-first-strategie; na het eerste bezoek werkt de app offline.
- `icon.svg` — app-icoon (any + maskable).

## Lokaal testen

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

Gebruik `localhost` of HTTPS — een service worker vereist een beveiligde context.

## Live

https://lucgeurts.github.io/fm-academy/ (GitHub Pages, Deploy from a branch: `main` / root)
