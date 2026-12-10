# Straipsniai – drenazoirengimas.lt

Kaip dedami informaciniai straipsniai (savaitinės užduoties ir žmonių darbui).

## Kur ir kokiu formatu

- Failas: `src/content/articles/<slug>.json` (laukai: `slug`, `title`, `description`, `intro`, `sections[{id?, title, text[], list?}]`, `enabled`).
- Puslapį generuoja `src/pages/[slug].astro`; sitemap ir canonical sudaromi automatiškai.
- Naują slug būtina įrašyti į `fixed` sąrašą `scripts/validate-cms-content.mjs`, kitaip build krenta.
- SEO title (≤60) ir description (140–160) – `src/content/seo.json`.
- Nuoroda į naują straipsnį iš esamų puslapių – per `src/content/faq.json` įrašo `link` (rodoma `/duk/`).
- `sources` lauko nenaudoti: šablonas jį rodo kaip išorines nuorodas. Šaltiniai – paskutinė skiltis „Šaltiniai“ tekstu.
- `service: true` – tik paslaugų puslapiams. `image` – tik esami paveikslai.

## Taisyklės

- Svetainė paslaugų neteikia: jokio „mes atliekame“, išgalvotų faktų, garantijų, terminų.
- Kiekvienas skaičius – iš patikimo šaltinio (teisės aktai, STR, standartai, gamintojų techniniai duomenys). Kainų eurais nerašyti.
- Jokių išorinių nuorodų; neminėti savininko vardo ir LeadHub.
- Dizaino, `packages/` ir kitų `sites/*` neliesti.

## Patikra (repo šaknyje)

```
npm ci
npm run build -w sites/drenazoirengimas
npm run test -w sites/drenazoirengimas
npm run audit:seo -w sites/drenazoirengimas
```

Prieš push: `git pull --rebase` (į šaką `monorepo` rašo ir kitos užduotys). Commit: `drenazoirengimas: straipsnis <pavadinimas>`.
