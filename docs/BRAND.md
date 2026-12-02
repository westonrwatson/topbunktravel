# Top Bunk Travel — Brand guidelines

Living reference for voice, visual identity, and digital standards. Values on the marketing site are implemented in [`src/styles/global.css`](../src/styles/global.css) and [`src/content/site.ts`](../src/content/site.ts).

---

## 1. Brand essence

**Name:** Top Bunk Travel  
**Legal name:** Top Bunk Travel  

**One-liner:** One pass. Hand-picked hostels.

**What we are:** A prepaid pass for a hand-picked network of hostels in Spain and Portugal. Travelers buy credits upfront and spend them over a year; each night costs 1–3 credits depending on city and season.

**What we stand for:**

- Hostels we’ve actually stayed in — not aggregators or anonymous ratings.
- Community and trip-making, not just a booking confirmation.
- Founding members get early access, founding pricing, and a voice in what we build.

**Launch geography:** Spain and Portugal — Lisbon, Madrid, Porto, Seville, Granada, Barcelona.

---

## 2. Audiences

| Audience | What they need from us |
|----------|-------------------------|
| **Travelers (Founding 500)** | Trust, simplicity, price clarity, “people like me” energy, early-access perks. |
| **Independent hostels** | Prepaid guests, no OTA commission, control of inventory, marketing support. |
| **Social / press** | Clear hook, human photography, bold color, Spain & Portugal focus. |

---

## 3. Positioning & key messages

**Primary message:** One pass. Hand-picked hostels — credits last a year.

**Supporting messages:**

- Hand-picked by us; if we wouldn’t stay there, it’s not on the pass.
- Rebooking guarantee if a stay falls through.
- **Starter Pass (example):** ~$150 for 10 credits (about 4–10 nights).
- **Founding 500:** Bonus credit, free t-shirt, first access; price shared before public sale.

**Micro-labels (marketing chips):** Curated Hostels · One Pass · Budget Friendly · See the World  
*(On small screens the site may show a shortened set — keep labels short and parallel.)*

**Avoid:** Sounding like a generic booking app, overpromising launch dates, or hiding that pricing is still being finalized for founders.

---

## 4. Voice & tone

**Character:** Direct, warm, experienced traveler — not corporate, not bro-y hostel cliché.

**Principles:**

| Do | Don’t |
|----|--------|
| Write like you’ve slept in the top bunk and the bottom bunk | Use jargon (“synergy,” “platform,” “ecosystem”) |
| Be specific (cities, credits, year-long validity) | Vague “coming soon” without a next step |
| Short sentences for UI; story beats for “How it works” | ALL CAPS in long paragraphs (site UI uppercase is a design choice, not permission for shouty copy in email) |
| “We” when it’s the team’s judgment; “you” for the traveler | Overhype or faux urgency |

**Signature lines (on-brand):**

- “We’ll save you the top bunk.” (waitlist success)
- “Join The Founding 500”
- “Save my spot” / “You’re on the list”

**Form & error tone:** Plain, accountable (“Something went wrong on our side”), never blaming the user.

---

## 5. Naming & capitalization

- **Brand:** Top Bunk Travel (full name in legal/footer/OG).
- **Short:** Top Bunk is fine in casual social and in-product moments (`site.share`, dialogs).
- **Product:** “the pass,” “Starter Pass,” “Founding 500,” “credits.”
- **Wordmark styling:** Title case in Gasoek One — *Top Bunk Travel* (not forced uppercase; the wordmark component uses `text-transform: none`).

---

## 6. Logo & mark

**Wordmark:** “Top Bunk Travel” set in **Gasoek One**, brand red (`#c33a29`), tight letterspacing (`about -0.035em`).

**Nav accent:** Spark/star image behind the wordmark (`nav-star.png`) — decorative only, no color filter.

**Favicon / app icon:** Red rounded square (`#C33A29`) with white line-art bunk beds (`public/favicon.svg`). Use the same red field for small icons and browser chrome.

**Clear space:** Keep the wordmark free of busy photography; on the site it sits on white with optional spark behind.

**Don’t:** Stretch Gasoek One, outline the wordmark, place red wordmark on orange/yellow without checking contrast, or replace the bunk pictogram with unrelated travel clip-art.

---

## 7. Color palette

### Core tokens

| Name | Hex | CSS variable | Role |
|------|-----|----------------|------|
| White | `#ffffff` | `--white` | Page background, cards, fields |
| Black | `#111111` | `--black` | Body text, borders, primary buttons on waitlist |
| Red | `#c33a29` | `--red` | Brand, links, section titles, red bands, focus ring |
| Red deep | `#a83224` | `--red-deep` | Red button hover |
| Orange | `#e87e26` | `--orange` | Founding offer band, carousel accents |
| Yellow | `#f1bb51` | `--yellow` | Why section, success/waitlist dialogs, text selection fill |

### Secondary (UI only)

| Hex | Use |
|-----|-----|
| `#efe8dc` | Image loading placeholder |
| `#5c5c5c` | Input placeholder text |

### Section mapping (website)

- **Default:** White + black text, red for brand emphasis.
- **How It Works / Hostel CTA / FAQ accents / footer top:** Red backgrounds with white type where used.
- **Why Top Bunk:** Yellow background, black type.
- **Founding offer strip:** Orange background, black type.
- **Waitlist modal intro / survey header:** Yellow background, black display type.

### Accessibility (required on site)

Small text **must** use only these foreground/background pairs:

- Black on white  
- Red on white  
- White on red  
- Black on orange  
- Black on yellow  

**Never:**

- Orange or yellow as small text on white  
- White text on orange or yellow  

Orange may be used for **large display type** (roughly 48px+) on white. Red deep is for interaction states, not body copy.

**Focus:** 2px red outline, 3px offset (black outline on red buttons). **Selection:** yellow highlight, black text.

**Mobile browser UI:** `theme-color` = `#c33a29`.

---

## 8. Typography

| Role | Family | Usage |
|------|--------|--------|
| **Wordmark & section titles** | Gasoek One (+ Impact / Arial Black fallback) | Logo, H2-style section titles, large success headlines |
| **UI & body** | Helvetica Neue, Helvetica, Arial (`--font-sans`) | Nav (desktop caps), buttons, forms, most paragraphs |
| **Accent display** | Italic serif (`--font-serif` in components — define explicitly for off-site assets; on site it inherits system serif) | Founding offer headline, some FAQ questions, Why Top Bunk hero line |

### Scale (site)

| Token | Size | Typical use |
|-------|------|-------------|
| `--text-sm` | 0.85rem | Nav (desktop), labels, fine print |
| `--text-md` | 1.05rem | Default body |
| `--text-lg` | 1.4rem (1.15rem on narrow mobile) | Intro lines, dialog body |
| `--step-h2` | clamp ~2.75–5.6rem | Section titles |
| `--step-display` | clamp ~3.5–10rem | Large display moments |

**Case:** Default site body is **uppercase** for sans UI; **headings and wordmark keep natural title/sentence case** (`text-transform: none` on `h1–h3` and `.wordmark`).

**Buttons:** Uppercase, medium weight (500), min height 48px, 18px corner radius (`--radius`).

### Webfont

Load Gasoek One from Google Fonts (see `BaseLayout.astro`). For PDFs or slide decks, export outlines or embed Gasoek One; use Helvetica Neue or Arial for body.

---

## 9. Layout & UI patterns

- **Max page width:** 1600px (`--page`), content often `min(100% - gutters, 1120px)` wide.
- **Gutters:** Fluid clamp ~1.15–3.25rem.
- **Section spacing:** Fluid vertical rhythm (`--section`).
- **Corners:** 18px radius on cards, buttons, dialogs, images in frames.
- **Buttons:** Solid fills (red, black, white outline on black); waitlist CTA uses black with red “reveal” hover fill on pointer devices.
- **Forms:** White fields, black 1px borders, red border on invalid/focus; checkboxes use orange accent on waitlist, red elsewhere.
- **Motion:** Dialog intro (yellow flash → survey), carousel, staggered mobile nav; respect `prefers-reduced-motion`.

---

## 10. Imagery & texture

**Photography:** Real travel — hostels, cities, people. Warm light, candid energy (hero, routes, waitlist). Alt text should describe place and mood, not “stock photo.”

**Treatment:** “Film” framing on key photos (rounded container, subtle border), duotone or halftone decorative assets (waitlist stars, how-it-works lot) — decorative, not logos.

**Illustration / mascots:** Footer cat, bunk favicon — playful but minimal; don’t overcrowd layouts.

**Iconography:** Simple geometric shapes in Why Top Bunk (circle, square, pill, arch) — black outlines on yellow.

---

## 11. Digital & social

| Channel | URL |
|---------|-----|
| Instagram | https://www.instagram.com/topbunktravel/ |
| TikTok | https://www.tiktok.com/@topbunktravel |
| Email | topbunktravel@gmail.com |

**Share copy defaults** (`site.share`):

- **Title:** Top Bunk Travel  
- **Description:** One prepaid pass for hand-picked hostels in Spain and Portugal. Founding 500 for early access.  
- **Waitlist share line:** “Join the Founding 500 waitlist for Top Bunk — one pass for hand-picked hostels in Spain and Portugal.”

**OG image:** `/og.jpg` on the live domain (see deploy README).

---

## 12. Quick do / don’t

**Do**

- Lead with vetting, credits, and community.  
- Use the palette tokens and contrast rules.  
- Keep CTAs action-shaped: “Save my spot,” “Let’s talk,” “Join Waitlist.”  

**Don’t**

- Promise a public launch date we haven’t set.  
- Use competitor names in hero copy (commission comparison in hostel section is factual, not attack ads).  
- Put yellow or orange small type on white.  
- Swap Gasoek One for generic “display” fonts in the wordmark.

---

## 13. File reference

| Asset / source | Location |
|----------------|----------|
| Color & type tokens | `src/styles/global.css` |
| Copy & messaging | `src/content/site.ts` |
| Favicon | `public/favicon.svg` |
| Nav spark | `src/assets/images/nav-star.png` |
| OG image | `public/og.jpg` (deployed) |

---

*Last aligned with the marketing site codebase, March 2026. Update this doc when palette or positioning changes in `global.css` or `site.ts`.*
