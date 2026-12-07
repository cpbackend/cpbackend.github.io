# 数据自动化 · 监控 / 清洗 / 日报 — DESIGN.md

> Design system for a single-file freelance service page.
> Extracted from `index.html` (hand-written CSS, no framework, no CDN, no webfont).
> Format: [Stitch DESIGN.md](https://stitch.withgoogle.com/docs/design-md/specification/) with extended sections, following [awesome-design-md](https://github.com/VoltAgent/awesome-design-md).
> Last extracted: 2026-12-07

Give this file to an agent before asking it to add a section, restyle a block, or build a
matching page. Every value below is taken from the live CSS, not invented.

---

## 1. Visual Theme & Atmosphere

**"Graph paper, ballpoint ink, two accent inks."**

The page reads like a printed spec sheet that a developer annotated by hand: warm ivory paper,
a faint 48px grid, monospaced micro-labels, hairline rules instead of boxes. It is deliberately
*not* a SaaS landing page — no glassmorphism, no purple gradients, no floating 3D blobs.

| Axis | Setting |
|---|---|
| Mood | Sober, technical, slightly retro, anti-hype |
| Density | Medium. Generous air around headlines; tight, tabular rhythm inside data rows |
| Temperature | Warm (paper cream) with cold accents (deep teal) and one hot accent (vermilion) |
| Material | Matte paper + hard offset shadows ("sticker" / letterpress), never glossy |
| Energy | Quiet. Motion is a 16px rise on scroll and a 2px button lift on hover |

**Signature moves** (keep these or the page stops looking like itself):

1. **Dual accent, strict division of labour** — teal for structure (rules, links, checkmarks,
   icons), vermilion for money and action (prices, primary CTA, section numbers).
2. **Graph-paper hairlines** — two 1px repeating gradients, 48px pitch, ink at 3.5% opacity.
3. **Hard offset shadows** — `0 5px 0` under the primary CTA and `3px 3px 0` behind the logo
   mark. These read as print misregistration, not elevation.
4. **Mono micro-labels** — eyebrows, section numbers, stats, captions, fineprint. 11–12px,
   letter-spacing 0.12–0.16em, uppercase Latin.
5. **One tilted artifact** — the hero screenshot sits in a dark bezel rotated `1.3deg`,
   straightening to `0` on hover. Never tilt anything else.
6. **Marker underline** — the last two words of H1 get a `rotate(-1.2deg)` vermilion block at
   22% opacity, 11px tall, sitting behind the glyphs (`z-index:-1`).

The overall promise is *honesty*: prices with 起, an explicit "we don't do" list, FAQ titled
「先把丑话说前面」. The visual language must never contradict that — no badges, no award seals,
no fake logos.

---

## 2. Color Palette & Roles

All colours are CSS custom properties on `:root`. Do not introduce new hues.

| Token | Hex | Role | Where it may appear |
|---|---|---|---|
| `--paper` | `#F5F1E8` | Page canvas | `body` background |
| `--paper-2` | `#EFE9DC` | Recessed band | Case-study section, between hairlines |
| `--card` | `#FFFDF7` | Raised paper | Cards, shot notes, feature pricing tier, ghost-button hover |
| `--ink` | `#12171C` | Primary text, inverted button fill | H1/H2/H3, `.nav-cta`, card `h3` |
| `--ink-2` | `#2A333B` | Secondary text | Lede, card body, FAQ answers inside `.checks` |
| `--muted` | `#5E6A72` | Meta, captions, supporting copy | `.trust`, `.stat span`, `.sec-head p`, footer |
| `--line` | `#D8D0C0` | Hairline divider | Section borders, card border, dashed price rule |
| `--line-2` | `#C8BFAD` | Emphasised border | Ghost button, status pill, card hover border |
| `--teal` | `#0B6B5C` | **Structure accent** | Eyebrow, links, `✓`, icon fill, card top rule on hover, `.textlink` |
| `--teal-2` | `#0E8573` | Live / bullet dot | Status dot, tier bullets, dark-surface bullets |
| `--orange` | `#D9552F` | **Brand vermilion** — large text & decoration only | 30px+ tier amounts, 6px bullet dots, the marker wash |
| `--orange-2` | `#B23F1E` | **Orange text & CTA shadow** | Section numbers, prices, step numbers, feature tag, `box-shadow` under `.btn-primary` |
| `--orange-cta` | `#C24A26` | **Primary CTA fill** | `.btn-primary` background only (white text on it measures 4.88:1) |
| `--dark` | `#101820` | Night surface | Pricing section, contact box, logo mark |

### Alpha recipes (these exact values, not new greys)

| Purpose | Value |
|---|---|
| Teal icon wash | `rgba(11,107,92,.09)` |
| Teal halo (eyebrow dot, check) | `rgba(11,107,92,.13)` / `.12` |
| Teal link underline | `rgba(11,107,92,.35)` |
| Vermilion marker | `rgba(217,85,47,.22)` |
| Grid hairlines | `rgba(18,23,28,.035)` |
| Nav glass | `rgba(245,241,232,.86)` + `blur(12px)` |
| Dark-surface border | `rgba(255,255,255,.13)` |
| Dark-surface fill | `rgba(255,255,255,.035)` |
| Dark-body text | `#A9B8C3` |
| Dark-meta text | `#8EA1AE` |
| Dark eyebrow / mint | `#7DD3C4` |

### Background composition (`body`)

```css
background-image:
  radial-gradient(900px 500px at 12% -8%, rgba(11,107,92,.10), transparent 62%),
  radial-gradient(700px 420px at 98% 8%, rgba(217,85,47,.07), transparent 60%),
  repeating-linear-gradient(0deg, transparent 0 47px, rgba(18,23,28,.035) 47px 48px),
  repeating-linear-gradient(90deg, transparent 0 47px, rgba(18,23,28,.035) 47px 48px);
```

Two washes only — one teal top-left, one vermilion top-right. Turning this into a three-stop
gradient or adding a third wash breaks the paper illusion.

### Colour rules

- Maximum **two** accent hues visible in one viewport.
- **Three orange tokens, three jobs.** `--orange` never carries small text; anything ≤18px uses
  `--orange-2`; the primary button fill is `--orange-cta`. Vermilion still never appears in body
  copy, borders, or icons.
- On dark surfaces `--orange-2` is re-declared as `#E8835F` (6.68:1 on `--dark`) inside
  `.pricing` and `.contact-box`; the inverted `.feature` tier re-declares it back to `#B23F1E`
  because that card is paper again. Teal is swapped for mint `#7DD3C4` at the same scopes.
- `#FFFFFF` is never a page background. Pure white exists only as text on `.btn-primary`.
- Do not tint the paper. A cooler or greyer paper immediately reads as generic SaaS.

---

## 3. Typography Rules

**No webfonts.** The page must open offline; only system stacks are allowed.

```css
--sans: "Segoe UI","PingFang SC","Microsoft YaHei",system-ui,sans-serif;
--mono: ui-monospace,"Cascadia Mono","SFMono-Regular",Consolas,monospace;
```

`sans` is for prose and headlines; `mono` is a *voice* — labels, numbers, prices, metadata,
fineprint, the shot caption. Never set a paragraph in mono.

| Role | Size | Weight | Line-height | Tracking | Notes |
|---|---|---|---|---|---|
| H1 | `clamp(2.55rem, 5.2vw, 4.35rem)` → 40.8–69.6px | 800 | 1.06 | −0.045em | Two `<br>` make a deliberate 3-line stack in Chinese |
| H1 accent words | inherit | 800 | — | — | `.teal` colour + marker underline, `white-space:nowrap` |
| H2 | `clamp(1.8rem, 3vw, 2.55rem)` → 28.8–40.8px | 800 | 1.15 | −0.035em | One per section, always preceded by `.num` |
| H3 (card) | 18px | 700 (inherited) | 1.7 | −0.01em | Short noun phrase, ≤ 6 Chinese chars preferred |
| H3 (step, tier) | 16–18px | 700 | 1.7 | 0 | Step titles are verbs |
| Lede | 17.5px (16px ≤560) | 400 | 1.7 | 0 | `max-width:32em`; `<b>` jumps to `--ink` |
| Body | 16px | 400 | 1.7 | 0 | Card body drops to 13.8px, lists to 13px |
| Eyebrow | 11.5px mono | 700 | 1.7 | 0.16em | Uppercase Latin, teal, preceded by 7px dot |
| Section number | 12px mono | 400 | 1.7 | 0.12em | Vermilion, format `01 — SERVICES` |
| Stat value | 26px mono | 400 | 1.2 | 0 | 22px ≤560 |
| Price | 18px mono | 700 | 1.7 | 0 | `<b>` inside `.price`; unit suffix stays 13px |
| Tier amount | 30px mono | 700 | 1.7 | −0.03em | `<small>` at 12px, 60% opacity |
| Button | 14.5px (13px tier) | 700 | 1.7 | 0 | — |
| Caption / fineprint | 11.5–12px mono | 400 | 1.7 | 0 | Muted, or `#8EA1AE` on dark |

**Chinese typesetting rules**

- Never add letter-spacing to Chinese body text; tracking is a Latin/mono device only.
- Control line breaks with `<br>` in H1/H2 — do not rely on width. The hero is intentionally
  three lines: 「把重复的检查，／变成一条／自动提醒。」
- Keep punctuation full-width (`，。：、`) and leave no space before it.
- Numbers inside Chinese prose stay half-width and may use mono only in tabular contexts
  (stats, prices, metadata), never mid-sentence.

---

## 4. Component Stylings

### 4.1 Navigation

- Sticky, 66px tall, `rgba(paper,.86)` + `blur(12px)`, 1px bottom hairline at 65% opacity.
- Brand: 30px dark rounded square (`8px` radius) with a mono `M`, hard shadow
  `3px 3px 0 rgba(11,107,92,.28)`, label + 10px mono sublabel `MONITOR · CLEAN · AUTOMATE`.
- Links: 14px, `--ink-2`, 1px teal underline that scales from `0` to `1` over 220ms from the left.
- CTA: dark pill (`999px`), 13px/650, turns teal and lifts 1px on hover.
- ≤900px: links hidden. ≤560px: CTA hidden, sublabel hidden — logo + wordmark only.

### 4.2 Status pill

`inline-flex`, 12px text, 1px `--line-2`, `rgba(card,.6)`, `999px`, 5px/12px padding.
7px teal-2 dot with a 2.2s expanding-halo pulse. Only one per page (hero).

### 4.3 Eyebrow

11.5px mono, 700, 0.16em, uppercase, teal, 7px dot before, 9px gap.
On dark surfaces the dot and text flip to `#7DD3C4`.

### 4.4 Buttons

| Variant | Fill | Text | Border | Shadow | Hover |
|---|---|---|---|---|---|
| Primary | `--orange-cta` | `#fff` | none | `0 5px 0 var(--orange-2)` | `translateY(-2px)`, `0 7px 0` |
| Ghost | `rgba(card,.55)` | `--ink` | 1px `--line-2` | none | border → `--ink`, fill → `--card` |
| Ghost on dark | transparent | `#E9EEF2` | `rgba(255,255,255,.22)` | none | fill 8% white, border white |

Radius `10px`, padding `13px 20px` (tier buttons `11px 14px`, full width), gap `9px` when an icon
follows. Minimum rendered height ≈ 46px — do not shrink below 44px on touch.

The hard shadow is *not* elevation: it never blurs, never grows on hover beyond +2px, and is
removed entirely in `.contact-actions` (replaced with `0 5px 0 #8F341A`).

### 4.5 Service cards

`--card` fill, 1px `--line`, 14px radius, `26px 24px`, `min-height:270px`, flex column.
A 3px top rule spans the card and is `--line` at rest, `--teal` on hover. Hover also lifts 4px
and adds `0 16px 34px rgba(18,23,28,.08)`.

Internal order: 38px icon tile (10px radius, 9% teal wash, teal stroke 1.8) → H3 → body
(13.8px, flex:1 so prices align) → feature list → dashed-top price line.

Feature list bullets are 7px × 1px teal dashes, not discs.

### 4.6 Stats band

Full-bleed band between two hairlines, `rgba(card,.42)`, 4 equal columns, 20px vertical padding.
Values in mono 26px; labels 12px muted. Divider = `border-left` 1px `--line` on columns 2–4.
Never put units in the value; put them in the label.

### 4.7 Process steps

4 columns separated by `border-left` hairlines, each with a 26px × 3px teal bar sitting on the
top border (flush left for the first step). Numbers `STEP 01` in vermilion mono 12px.
At ≤900px it becomes 2 columns with top hairlines; at ≤560px, 1 column.

### 4.8 Pricing tiers

Section background `--dark`, text `#E9EEF2`. Tiers are 1px `rgba(255,255,255,.13)` cards with a
3.5% white wash; the middle tier `.feature` **inverts to `--card` paper**, lifts `-6px`, and
casts `0 24px 50px rgba(0,0,0,.22)`. Bullets: 6px mint dots on dark, 6px vermilion dots on paper.
Dividers between rows in the list, never between the amount and the description.

Secondary tier buttons use the **ghost-on-dark** recipe (transparent fill, `#E9EEF2` text, 22%
white border, 8% white on hover) — identical to the contact box. Never drop the paper ghost fill
onto a dark tier: the 55% paper over `--dark` turns into a grey pill that reads disabled.

### 4.9 FAQ

Native `<details>`/`<summary>`, 14.5px/650, 1px bottom hairline, 17px vertical rhythm.
The marker is a mono `+` (20px, teal) that becomes `–` when open. First item ships `open`.
Answers are 13.5px muted, `max-width:54em`.

### 4.10 Contact box

`--dark` panel, 18px radius, `48px` padding, grid `1.2fr .8fr`. A single mint radial glow
(300px, 22%, top-right, off-canvas) is the only decoration. Left: eyebrow, 2-line H2, one
paragraph, 4-item numbered requirement list (`01`–`04`, mint mono, hairline separated).
Right: primary mailto + ghost repo button, then an 11.5px mono compliance note.

### 4.11 Footer

1px top hairline, 12px muted, flex space-between, © year + name on the left, mono build line
on the right.

### 4.12 Text link

13.5px/700 teal, 1px underline at 35% opacity, 2px bottom padding, 7px gap before a 14px
diagonal-arrow icon. Hover flips both colour and underline to `--orange-2`.

### 4.13 Focus ring

Every focusable element gets a 2px `--teal-2` outline at 3px offset, with a 4px radius so the
ring hugs the pill/rect edge instead of drawing a square around it:

```css
a:focus-visible, summary:focus-visible, button:focus-visible {
  outline: 2px solid var(--teal-2);
  outline-offset: 3px;
  border-radius: 4px;
}
.pricing a:focus-visible, .contact-box a:focus-visible { outline-color: #7DD3C4; }
```

The dark sections swap to mint (`#7DD3C4`, 10.21:1 on `--dark`); `--teal-2` on `--dark` is only
3.94:1, which clears the 3:1 non-text minimum but reads muddy, so don't rely on it there.
Never remove the ring with `outline:none` — restyle it instead.

---

## 5. Layout Principles

| Token | Value |
|---|---|
| Container | `width: min(1120px, calc(100% - 44px))` → 30px gutters ≤560px |
| Section padding | `78px 0` → `56px 0` ≤560px |
| Hero padding | `74px 0 58px` → `46px 0 40px` ≤560px |
| Grid gaps | 56 / 48 / 34 / 30 / 18 / 16 / 14 / 12 / 10 / 9 / 8 |
| Vertical rhythm inside cards | 18 / 16 / 14 / 8 / 5 |

**Spacing scale** (only these values): 4, 5, 6, 7, 8, 9, 10, 12, 14, 16, 17, 18, 20, 22, 24,
26, 34, 40, 48, 56, 74, 78, 90. Do not invent 13/15/19/23.

**Grids**

| Block | Columns |
|---|---|
| Hero | `1.05fr .95fr`, items centred, gap 56 |
| Case study | `1.02fr .98fr`, gap 48 |
| FAQ | `.8fr 1.2fr`, items start, gap 48 |
| Cards / tiers | `repeat(3, 1fr)`, gap 18 / 16 |
| Steps / stats | `repeat(4, 1fr)`, dividers instead of gap |
| Contact | `1.2fr .8fr`, gap 40 |

**Whitespace philosophy**

- Separation is done with **hairline rules and bands**, not with boxes or extra shadows.
- A section header is a two-column row: left = number + H2, right = one 33em paragraph pinned
  to the baseline. If a section has no right-hand paragraph, don't fake one.
- Never nest a card inside a card, and never put a card on the dark surfaces except on the
  inverted `.feature` tier.
- Between two stacked blocks inside a card: minimum 14px; between card and price rule: 18px.

**Reading measure**: lede 32em, section intro 33em, FAQ answer 54em, contact paragraph 32em.

---

## 6. Depth & Elevation

| Level | Use | Recipe |
|---|---|---|
| 0 Flat | Paper, bands, cards at rest | 1px `--line` border, no shadow |
| 1 Float | Hovered card, shot note | `0 10px 24px rgba(18,23,28,.12)` |
| 2 Raised | Case-study screenshot | `0 20px 44px rgba(18,23,28,.09)` |
| 3 Hero | Tilted browser frame | `0 28px 60px rgba(18,23,28,.22)` + `inset 0 2px 0 rgba(255,255,255,.08)` |
| 4 Feature | Inverted pricing tier | `0 24px 50px rgba(0,0,0,.22)` |
| Decorative | Logo mark, primary CTA | Hard offsets `3px 3px 0` / `0 5px 0` — no blur |

Rules: shadows are warm-tinted ink (`18,23,28`), never neutral black, except on the dark section
where pure black is acceptable. Blur radius ≥ 10px doubles as "this floats"; anything smaller is
noise. Glass blur exists **only** in the sticky nav.

---

## 7. Do's and Don'ts

**Do**

- Reach for a hairline before you reach for a border-radius.
- Label with mono, explain with sans.
- Keep the hero to one headline, one paragraph, two buttons, three trust chips.
- Put the number in the copy ("20 项单元测试", "3 条告警", "¥399 起").
- State the boundary in the same breath as the offer ("公开数据 · 平台内成交 · 不接登录/验证码").
- Use `translateY` ≤ 4px for hover, 16px for scroll reveal, 600ms ease.
- Keep one tilted element per page.

**Don't**

- Don't add decorative gradients beyond the two radial washes.
- Don't use a radius above 18px, or pills for anything except nav CTA, status, and tags.
- Don't set Chinese copy in mono, or uppercase Chinese.
- Don't use pure `#FFF` as a surface, or a cool grey as paper.
- Don't use emoji as icons; icons are 1.8px-stroke line SVGs at 16–24px.
- Don't use stock photography, avatars, or fabricated testimonials/logos.
- Don't write 最专业 / 第一 / 保证 / 100% — the page's credibility depends on not doing this.
- Don't put a second hard-shadow button in the same viewport as the hero CTA.
- Don't set orange text below 24px with `--orange`; use `--orange-2` (light) / `#E8835F` (dark).
- Don't animate colour on the paper background.

---

## 8. Responsive Behavior

**Breakpoints: 900px and 560px.** No others.

| ≤900px | Change |
|---|---|
| Hero / case / FAQ | single column, gap 34; hero screenshot moves above the copy (`order:-1`) |
| Cards, pricing | 1 column; `.feature` loses its `-6px` lift |
| Steps | 2 columns, top hairlines replace left hairlines |
| Stats | 2 × 2, 16px row gap, 3rd item drops its left divider |
| Contact box | 1 column, padding `34px 26px` |
| Nav | text links hidden |

| ≤560px | Change |
|---|---|
| Gutters | 15px each side |
| H1 | fixed `2.35rem`; lede 16px |
| Section padding | 56px |
| Nav | CTA hidden, sublabel hidden |
| Hero screenshot | un-tilted, `max-width: calc(100vw - 30px)`, centred |
| Shot note | re-anchored to `right:6px; bottom:-14px`, 10.5px |
| Steps | 1 column |
| Section header | stacks, paragraph gets `margin-top:10px` |

**Touch & motion**

- Minimum target 44px; buttons are ≈46px tall and use 12px gaps in `.actions`.
- `prefers-reduced-motion: reduce` disables smooth scroll, reveal transforms, the status pulse,
  and the screenshot tilt. Any new animation must be added to that block.
- Body text never drops below 16px; the 13–13.8px sizes are reserved for card interiors and
  meta, which is acceptable because they are short fragments.

---

## 9. Agent Prompt Guide

### 9.1 Paste-ready tokens

```css
:root{
  --paper:#f5f1e8; --paper-2:#efe9dc; --card:#fffdf7;
  --ink:#12171c; --ink-2:#2a333b; --muted:#5e6a72;
  --line:#d8d0c0; --line-2:#c8bfad;
  --teal:#0b6b5c; --teal-2:#0e8573;
  --orange:#d9552f; --orange-2:#b23f1e; --orange-cta:#c24a26;
  --dark:#101820; --radius:14px;
  --sans:"Segoe UI","PingFang SC","Microsoft YaHei",system-ui,sans-serif;
  --mono:ui-monospace,"Cascadia Mono","SFMono-Regular",Consolas,monospace;
}
```

### 9.2 Prompt: add a new section

> Add a section to `E:\AI\portfolio\site\index.html` between 案例 and 流程.
> Follow `DESIGN.md` exactly: `--paper` background, `.wrap` container, `.sec-head` with a
> vermilion mono number `03 — …` and an H2 at weight 800 / −0.035em, one 33em paragraph on the
> right. Body copy in `--ink-2` at 14.5px, meta in `--muted`. Use hairline dividers, no cards on
> the dark surface. Add `data-reveal` to the two top-level blocks. Do not add new colours, fonts,
> or a `<script>`.

### 9.3 Prompt: restyle a component

> Restyle `.card` using only the tokens in `DESIGN.md` §2. Keep the 3px top rule behaviour
> (line → teal on hover), the 4px lift, and the 14px radius. Keep the price line's dashed
> 1px `--line` top border. If a value is not in the token list, ask instead of inventing one.

### 9.4 Prompt: build a matching page

> Build a second page with the same design language as `index.html`: ivory paper + 48px grid,
> teal structure accent, vermilion money accent, mono micro-labels, hard-offset primary CTA.
> Single file, inline CSS, zero external requests, Chinese copy, no emoji, no stock photos.

### 9.5 Change the accent safely

Only two knobs are safe to turn: `--teal` (structure) and the orange family (action). The family
has three members and a fixed division of labour:

| Token | Job | Must satisfy |
|---|---|---|
| `--orange` | 30px+ amounts, 6px dots, marker wash | ≥3:1 (large text) |
| `--orange-2` | any orange text ≤18px + CTA shadow | ≥4.5:1 on paper / paper-2 / card |
| `--orange-cta` | `.btn-primary` fill | white text on it ≥4.5:1 |

If you move the hue, move all three together and re-check these four pairs: orange-2 on
`--paper`, on `--paper-2`, on `--card`, and white on `--orange-cta`. Also update the marker wash
`rgba(217,85,47,.22)` so it stays the same hue. Dark scopes re-declare `--orange-2` as
`#E8835F`; the inverted feature tier re-declares it back.

### 9.6 Copy voice

Short declarative sentences. Numbers over adjectives. Boundaries stated up front.
Second person, no exclamation marks, no superlatives.

| Slot | Pattern | Live example |
|---|---|---|
| H1 | Verb the repeated thing, then the relief | 把重复的检查，变成一条自动提醒。 |
| H2 | Concrete promise, not a category | 三个小服务，解决具体的重复劳动 |
| Card body | What is checked → when → where it goes | 每 5–10 分钟检查一次，变化后发邮件或 Webhook。 |
| Price | Number + 起 + unit | ¥399 起 / 单站 |
| Disclaimer | What is excluded, in one line | * 不含登录后数据、验证码、付费墙、隐私数据 |

Forbidden: 最 / 第一 / 保证 / 100% / 永久 / 稳赚 / 独家. No invented client names.

---

## 10. Site Configuration

All externally visible identity lives in **one object** at the bottom of `index.html`:

```js
var SITE = {
  name:  "独立开发者",
  email: "cp8886669991@gmail.com",
  repo:  "https://github.com/cpbackend/monitor-kit"
};
```

Elements bind via `data-site-text="name"`, `data-site-href="repo"`, `data-site-mailto`.
The static HTML mirrors the same values as a no-JS fallback, so changing identity means editing
`SITE` **and** the five static copies; a grep for the old address catches drift. If `email` or
`repo` is empty, the footer logs a console warning instead of shipping a dead link.

Imagery: `assets/preview.png` (1600×1120) and `assets/terminal.png` (1600×930) are real
terminal captures from `monitor-kit`'s offline demo. They must be regenerated from an actual run,
never mocked up, and must keep the `PASS` line visible.

---

## 11. Known Gaps (honest list)

Fixed on 2026-12-07: keyboard focus ring (§4.13), small orange text, and the CTA fill. The two
contrast items now measure:

| Pair | Before | After |
|---|---|---|
| Section numbers / prices on `--paper` | 3.52:1 ❌ | `--orange-2` **4.82:1** ✅ |
| Same text on `--paper-2` (case band) | 3.28:1 ❌ | **4.79:1** ✅ |
| White on primary CTA | 3.97:1 ❌ | `--orange-cta` **4.88:1** ✅ |
| Orange text on `--dark` | 3.52:1 ❌ | `#E8835F` **6.68:1** ✅ |

Remaining:

1. **Nav CTA and text links disappear ≤560/900px** — acceptable today (contact section is the
   conversion path), but there is no mobile menu.
2. **Link previews** — `assets/og.png` (1200×630) plus OG/Twitter tags were added on
   2026-12-07; re-render from `og.html` whenever the headline or price changes. Favicon ships as
   `favicon.svg` + `favicon-32.png` + `apple-touch-icon.png`, copied from the `.mark` tile.
3. **Reveal depends on JS** — with JS off everything still renders (the `.js` class is only
   added by script), which is intentional; keep it that way.
4. **`preview.html` is a manual mirror** — it copies the tokens rather than importing them. If
   you edit `index.html`'s `:root`, edit the preview too, or it starts lying.

Everything else in the palette, measured on the real pairs (WCAG 2.1 formula):

| Pair | Ratio |
|---|---|
| `--teal` on `--paper` | 5.69:1 |
| `--muted` on `--paper` | 4.93:1 |
| `--muted` on `--card` | 5.46:1 |
| `--ink-2` on `--paper` | 11.39:1 |
| `#7DD3C4` on `--dark` | 10.21:1 |
| `#A9B8C3` on `--dark` | 8.80:1 |
| `#8EA1AE` on `--dark` | 6.70:1 |
| `--teal-2` on `--dark` | 3.94:1 (focus ring only, ≥3:1 OK) |
