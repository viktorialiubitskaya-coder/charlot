# Design Brief — Charlot Artigiani della Pizza

## 1. Project
One-page premium website for Charlot Artigiani della Pizza, gourmet pizzeria in Praia a Mare (Calabria, Italy). Single language: Italian (with EN fallback labels for tourists).

## 2. Business essence

| | |
|---|---|
| Name | Charlot Artigiani della Pizza |
| Tagline | *Tra tradizione e innovazione* |
| Location | Via C. Colombo 44-46, Praia a Mare (CS), 87028 |
| Phone | +39 340 829 2940 |
| Email | charlotartigianidellapizza@gmail.com |
| Online menu | https://qrmenu.amtdev.it/charlot |
| Instagram | @charlot_artigiani_della_pizza (9.9K) |
| Facebook | /PizzeriaCharlot (3.3K) |
| Awards | 50 Top Pizza (2022+), 98% recommend (233 reviews) |
| Founded | 2016 |
| Architect (2024 restyling) | Emanuele Tortorelli |

## 3. Brand DNA

**Promise:** A pizza *Gustosa, Digeribile e di Qualità* — born where Calabrian tradition meets contemporary technique.

**Personality:**
- Artigiani (artisans) — handcraft, mastery, hours of study behind each dough
- Calabrian roots — Pollino milk, Senise crusco peppers, Aieta porchetta, Spianata piccante
- Contemporary — bold flavor pairings, modern plating
- Cinematic — black-background brand photography, flour-in-motion shots

**Tone of voice:** Confident, sensual, terse Italian. Single-word capitalized pizza names (RE CHARLOT, ABRACALABRIA, SENISE, ASPARAGUS, CROCCOCHEDDAR, TONNESCA, BUFALA A MARE, CALABRESE).

## 4. Visual identity (extracted from real assets)

### Logo
Script "Charlot" (italic display serif/script) + small all-caps subline "artigiani della pizza". Monochrome (works in black on cream OR white on black).

### Color palette
| Token | Hex | Source | Usage |
|---|---|---|---|
| `--ink` | `#0B0B0B` | brand video bg | primary dark, hero bg |
| `--paper` | `#F5EFE3` | dough/flour cream | primary light bg |
| `--sage` | `#4A6960` | interior wallpaper | accent surfaces, dividers |
| `--oak` | `#C9A06B` | wood slats | warm accent |
| `--crust` | `#D4A75C` | pizza crust | highlight/CTA glow |
| `--ember` | `#B33A2A` | tomato/Calabrian heat | hot CTA, peppers |
| `--ash` | `#6F6A60` | shadow text | secondary text |

**Rule:** dark hero/footer (`--ink`), cream body (`--paper`), green/oak accents in dividers, ember reserved for one CTA only.

### Typography
- **Display:** `"Cormorant Garamond"` (or `"Playfair Display"`) — italic for the *Charlot* feel
- **Subhead:** `"Inter Tight"` UPPERCASE letter-spaced 0.18em
- **Body:** `"Inter"` 400/500, 16-18px, 1.65 line height
- **Numerals:** tabular for hours/prices

NOT allowed: rounded chunky sans (Poppins/Nunito), default Inter for headings, default Arial.

### Imagery rules
- Use real photos in `/assets/photos/`
- Mix moody dark food shots + interior + bright pizza top-downs
- Never crop wood-slat texture into squares smaller than 320px
- Pizza shots → circular masks or generous square crops

## 5. Information architecture (sections)

1. **Hero** — fullscreen `--ink`. Centered Charlot script logo (huge). Tagline. Two CTAs: `PRENOTA` (ember) + `MENÙ` (ghost). Subtle grain texture overlay. Phone number bottom-left, IG/FB bottom-right.

2. **Manifesto** — single oversized italic quote: *"Tra tradizione e innovazione"*. Small body paragraph. Asymmetric layout. Background `--paper`.

3. **Le Pizze d'Autore** — bento grid (4-5-3 mixed) of 8 signature pizzas. Each tile: photo + name + 2-line description. On hover/tap: photo zoom 1.05, name slides up, ember underline.

4. **L'Atelier** — interior split layout: large photo of new design + 2-column text. Credit "Interior design @emanueletortorelli_architetto". Sage accent block.

5. **Riconoscimenti** — full-width dark band. 50 Top Pizza badge, 98% / 233 reviews stat, 9.9K IG stat. Counter animation on scroll.

6. **Vieni a Trovarci** — split: left = address + hours + phone + email (large typography), right = embedded Google Maps in rounded card. Background `--paper`.

7. **Footer** — dark. Logo. Social links. Copyright. Subtle "made by" line.

## 6. Motion & interaction

- Hero logo: subtle scale-in + flour-particle hint (CSS only)
- Scroll-linked: parallax on hero photo, sticky section headings
- Reveal: stagger fade-up on bento tiles (Motion-style, 80ms delta)
- Pizza tiles hover: image scale 1.05 + name reveal underline (200ms ease-out)
- CTAs: ember CTA → ember glow shadow on hover, ghost CTA → fill ink
- Scroll counter: numbers tick up for awards section
- Cursor: NOT a custom cursor — overkill

## 7. Anti-clichés
- ❌ Red checkered tablecloth pattern
- ❌ "Mamma mia" / clip-art Italian flag
- ❌ Generic stock pizza shots
- ❌ Yellow/red retro pizzeria palette
- ❌ Centered rounded corners everywhere
- ❌ "Best pizza in town" hero copy
- ❌ Sticky Aperol orange anywhere

## 8. Technical

- Single `index.html` + inline `<style>` (or single `style.css`)
- Pure HTML/CSS + minimal vanilla JS for scroll/observer
- Real assets from `/assets/photos/` and `/assets/logo/`
- Fonts via Google Fonts CDN
- Mobile-first; breakpoints 640 / 960 / 1280
- Lighthouse target ≥95 across the board
- Italian copy + EN labels in tooltips for menu/booking

## 9. Pizzas to feature (with real photos available)

| Name | Toppings (short IT) | Photo file |
|---|---|---|
| **ASPARAGUS** | Patate Silane, fior di latte del Pollino, speck IGP, asparagi, stracciatella, basilico | 01_asparagus_2025-04-09.jpg |
| **ABRACALABRIA** | Fior di latte del Pollino, porchetta di Aieta, Caciocavallo Silano, patate dolci, mayo nduja, mini burratina | 04_abracalabria_2023-12-03.jpg |
| **RE CHARLOT** | Fior di latte del Pollino, bacon croccante, cheddar fuso, polpettine fritte, mini burratina | 05_re_charlot_2023-12-01.jpg |
| **SENISE** | Crema di zucca, cuor di burrata, speck di montagna IGP, peperoni cruschi di Senise, EVO | 08_senise_2023-11-03.jpg |
| **CALABRESE** | Pomodoro pelato italiano, fior di latte del Pollino, Spianata Calabra piccante, basilico, EVO | 09_calabrese_2023-02-25.jpg |
| **CROCCOCHEDDAR** | Fior di latte del pollino, salsiccia fresca Calabrese, cheddar fuso, Crocché di patate | 10_croccocheddar_2023-02-24.jpg |
| **TONNESCA** | Pomodoro San Marzano DOP, tonno Callipo, capperi di Pantelleria, pomodorini gialli, olive nere, EVO | 11_tonnesca_2023-02-22.jpg |
| **BUFALA A MARE** | Pomodoro pelato italiano, mozzarella di Bufala Campana DOP, EVO di Calabria, basilico | 12_bufala_a_mare_2022-05-14.jpg |

## 10. Success criteria
- A visitor lands → reads tagline → sees signature pizzas → calls / clicks menu within 30s
- "Looks expensive" — design conveys premium 50 Top Pizza positioning
- Zero generic pizza-website energy
- Photography front-and-center
- Mobile experience equally cinematic
