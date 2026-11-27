# DESIGN.md — WP_Manger

Dienstensite voor WordPress-onderhoud: pakketten, uitleg, contact.
**Gevoel: rustig en betrouwbaar.** De bezoeker moet zien: hier wordt mijn site goed verzorgd, zonder gedoe.
De waarden staan in `tokens.css`. Pagina's gebruiken alleen tokennamen, geen losse hex- of px-waarden.

> Deze richting is niet gebaseerd op vergeleken voorbeeldsites (UXKIN was niet verbonden), alleen op de briefing en vaste regels.

## Kleur

Eén primaire kleur (diep petrolblauw), één accent (amber), verder neutraal. Petrol in plaats van het gebruikelijke "WordPress-blauw" of paars: het blijft serieus en valt toch op. Alle tekstcombinaties zijn gecontroleerd op minimaal 4,5:1.

| Token | Licht | Donker | Rol |
|---|---|---|---|
| `bg` | #FAFAF8 | #121614 | Paginaachtergrond |
| `surface` | #FFFFFF | #1A1F1D | Kaarten, header, inputs |
| `surface-muted` | #F1F2EF | #232926 | Afwisselende secties, codeblokken |
| `border` | #DCDED9 | #333A36 | Scheidingslijnen, kaartranden |
| `border-strong` | #858B86 | #5E6762 | Inputranden (≥3:1) |
| `text` | #1B1F1D | #E8EBE8 | Koppen en lopende tekst |
| `text-muted` | #545A56 | #A9B0AB | Intro's, beschrijvingen |
| `text-subtle` | #666C67 | #8C938E | Meta, labels, footer |
| `primary` | #0E5566 | #5FB3C4 | Primaire knoppen, links, actieve nav |
| `primary-hover` | #0A4351 | #7CC3D1 | Hover van primary |
| `primary-soft` | #E3EFF1 | #13323A | Geselecteerd pakket, info-blokken |
| `accent` | #F2B544 | — | Eén highlight per scherm ("Meest gekozen"-badge); altijd met `on-accent`-tekst |
| `accent-text` | #8A5A00 | #E8B45A | Accent als tekst |
| `success` / `warning` / `error` | #1E7A46 / #8A5A00 / #B42318 | #4CC38A / #E8B45A / #F2827A | Statusmeldingen, formuliervalidatie; elk met een `-soft`-achtergrond |

Donkere modus volgt `prefers-color-scheme`.

## Typografie

- **Familie:** Public Sans (400/500/600/700) voor alles: neutraal, goed leesbaar en betrouwbaar zonder stijf te worden. Monospace (systeemfont) alleen voor technische waarden zoals versienummers en domeinen.
- **Schaal** (grootte/regelhoogte): xs 13/20 · sm 15/24 · base **17/28** · lg 20/30 · xl 24/32 · 2xl 32/40 · 3xl 44/52.
- h1 = 3xl bold, h2 = 2xl semibold, h3 = xl semibold, body = base regular, knoppen = sm/base semibold.
- Koppen met `letter-spacing: -0.01em`; lopende tekst maximaal `--measure` (68ch) breed.
- Geen gradient-tekst, geen hoofdletterkoppen; alleen kleine labels mogen uppercase (xs, +0.04em).

## Spacing en layout

- 4px-schaal: 1, 2, 3, 4, 6, 8, 12, 16, 24 (`--space-*`).
- Secties: `--section-y` (64–96px verticaal). Container: 72rem, gutter 16–32px.
- Standaard links uitgelijnd. Alleen een korte afsluitende CTA mag gecentreerd. Wissel tekst/beeld-secties af in plaats van rijen identieke kaarten.

## Vorm en diepte

- Radius: sm 4px (inputs, badges), md 8px (knoppen, kaarten), lg 12px (panelen, afbeeldingen), full (pills/avatar).
- Schaduw: `shadow-sm` voor kaarten die boven de achtergrond liggen en `shadow-md` alleen voor dropdowns en het uitgelichte pakket. Verder randen in plaats van schaduw. Geen glassmorphism.

## Componenten

- **Knop primair:** `primary`-achtergrond, `on-primary`-tekst, radius md, padding 12×20, semibold. Hover `primary-hover`; focus `--focus-ring`; disabled 45% opacity zonder hover.
- **Knop secundair:** `surface`-achtergrond, 1px `border-strong`, `text`. Hover `surface-muted`.
- **Knop stil:** alleen tekst in `primary`; hover met onderstreping.
- Maximaal één primaire knop per sectie.
- **Link:** `primary`, onderstreept (offset 3px); hover `primary-hover`. In de navigatie zonder onderstreping.
- **Input:** `surface`, 1px `border-strong`, radius sm, hoogte 44px, label erboven (sm medium). Focus: rand `primary` + ring. Fout: rand `error` + melding eronder in `error`.
- **Kaart:** `surface`, 1px `border`, radius md, padding 24, `shadow-sm`. Een uitgelicht pakket krijgt een 2px `primary`-rand en een accent-badge.
- **Navigatie:** `surface` met onderrand `border`, hoogte 64px, logo links, links in `text-muted` (actief: `text` + 2px `primary`-onderlijn), één primaire knop "Contact" rechts. Op mobiel een menuknop met een volledige lijst.
- **Footer:** `surface-muted`, tekst sm `text-subtle`, kolommen met diensten / bedrijf / contact; KvK en adres onderaan.
- **Status/alert:** `*-soft`-achtergrond, 4px linkerrand in de statuskleur, icoon + tekst.

## Beeld en iconen

- **Iconen:** Lucide, 1,5px lijn, 20/24px, kleur `currentColor`. Geen emoji als icoon.
- **Beeld:** echte screenshots van dashboards/rapporten (radius lg, 1px `border`) en eventueel echte teamfoto's. Geen stockfoto's van handdrukken, geen 3D-illustraties, geen decoratieve gradients.
