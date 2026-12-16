# Merry Christmas Site: Design

Date: 2026-12-15 · Source: [README.md](../../../README.md) · Status: draft, awaiting approval

Marks used below: **[README]** means the requirement comes from the README. **[my call]** means I filled the gap myself and it can be overruled.

---

## 1. Intent

A small personal website, made as a Christmas gift. Each recipient enters a 6-digit code and gets their own page: a greeting from the author, a 16-bit version of themselves standing by a decorated tree under a starry night sky, Santa's sleigh going by, and a countdown to Christmas. **[README]**

The point is warmth and delight, not security or utility. It should feel handmade and personal and be fun to poke at: brushing off snow, making your character walk around.

**Deadline:** Christmas Day 2026, which is 10 days from today. The countdown is pointless after the 25th, so scope must fit that window. **[my call]**

## 2. Goals, non-goals, anti-goals

**Goals**
- Code entry page that sends each person only to their own page. **[README]**
- A clear, friendly message when the code is wrong. **[README]**
- A per-person page: greeting textbox, 16-bit character, tree with twinkling lights, sleigh, countdown. **[README]**
- Snow piles up on the code box and on the greeting textbox, and the mouse or a finger can brush it off. **[README]**
- Click or tap the ground and the character walks there. **[README]**
- No XSS, and no way to reach someone else's page by editing an ID. **[README]**
- Works on phones, since most people will open the link there. **[my call]**

**Non-goals**
- Real security. The pages hold no private information. **[README]**
- A database, accounts, or an admin panel. Content is hard-coded. **[README]**
- A CMS or any editing after launch beyond changing the recipients file and rebuilding.

**Anti-goals** (failures even if everything technically works)
- It looks like a generic template with a Christmas skin. It should look like early-2000s pixel art made with care.
- The text is hard to read. The font is "retro arcade but still legible". **[README]**
- It's slow or janky on a mid-range phone, or the snow eats the battery.
- One recipient can see another's name or message by reading the page source.

## 3. Constraints

- HTML, CSS and JS, with another stack allowed if it's genuinely better. **[README]**
- Static hosting with no backend. **[my call, following the "no database" line]**
- All art is original and made in code (pixel sprites defined as data). No copied sprites or characters from existing games.
- Fonts must be self-hosted under an open license (OFL).

## 4. Approaches considered

The one real decision is how "only see your own page" works, since everything ships to the browser.

| | Approach | Trade-off |
|---|---|---|
| A | **Plain lookup table in JS** (`code → person`) | Simplest. But every name, code and message is visible in the page source, so anyone can see everyone's page. That breaks a README requirement. |
| B | **Static site + encrypted per-person content** *(recommended)* | Each person's content is encrypted with a key derived from their code (WebCrypto PBKDF2 → AES-GCM). The site holds only ciphertext blobs. A wrong code fails to decrypt, which is the "wrong code" signal. There are no page IDs or URLs to tamper with. It can still be brute-forced offline (there are only 10⁶ codes), which is acceptable per the README. Needs a small Node build script. |
| C | **Serverless function checks the code** (Netlify or Vercel function) | Truly server-side, and attempts can be rate-limited. But it adds a host dependency, deploy config and a network round trip, which is more than this needs. |

**Pick: B. [my call, pending approval]** It meets the "can't visit other pages" requirement with no server, and it fits plain static hosting (GitHub Pages, Netlify or Cloudflare Pages).

**Framework:** vanilla JS with ES modules, plus **Vite** for the dev server and bundling. No React: the scene is a `<canvas>` and the UI is two text boxes. **[my call]**

## 5. Design

### 5.1 Architecture

```
recipients.json        (plaintext, GITIGNORED: names, codes, messages, looks)
        │  npm run build → scripts/encrypt-recipients.mjs
        ▼
src/data/vault.json    (generated: [{salt, iv, ciphertext}] ×N, shuffled, padded)
        │
index.html ─ src/main.js
   ├─ unlock.js     code input → try decrypt each blob → person config or "wrong code"
   ├─ scene/        canvas renderer: sky, stars, snow, ground, tree, sleigh, character
   ├─ snowpile.js   snow build-up on DOM boxes + brush-off
   ├─ countdown.js  pure function: now → {days,h,m,s} | "Merry Christmas!"
   └─ sprites/      pixel art as palette + string grids
```

- **Single page.** After unlocking, the same page swaps from the intro view to the scene. There are no per-person URLs, so there is no ID to change. **[my call]**
- **Unlock:** for each blob, derive a key with PBKDF2(code, salt, ~200k iterations, SHA-256) and try AES-GCM decrypt. A failed GCM auth tag means it's not that blob. With fewer than 20 recipients this takes well under a second. Show a small "checking Santa's list…" state while it runs.
- **Vault hygiene:** shuffle the blob order and pad the plaintext to a fixed length so blob size doesn't hint at whose is whose. **[my call]**
- **Session:** keep the unlocked code in `sessionStorage` so a refresh doesn't log the person out, and offer a small "lock" button. **[my call]**
- **Plaintext codes stay out of git.** `recipients.json` is gitignored and `recipients.example.json` is committed. If the repo is public, codes never leak.

### 5.2 Recipient config (inside each encrypted blob)

```json
{
  "name": "Alex",
  "message": "Merry Christmas Alex! ...",
  "look": { "skin": "#e0ac69", "hair": "#3b2a1a", "hairStyle": "short|long|curly|bald|ponytail",
            "top": "#c0392b", "bottom": "#2c3e50", "accessory": "glasses|beanie|scarf|none" },
  "theme": { "accent": "#ffd700", "ornaments": ["#e74c3c","#3498db"], "extra": "dog|guitar|books|none" }
}
```

"Themed for the person" **[README]** is carried by the character's look, the ornament colors, the accent color, and one optional "extra" prop by the tree that hints at something they love. The recipient list and each person's theme are still needed from the author (see §7).

### 5.3 Intro page

```
 ·  *     ·        *    ·    *      ·
     ·        *         ·        *
        ╔══▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓══╗   ← snow piles on top edge
        ║  ENTER YOUR CODE   ║
        ║  [_][_][_][_][_][_]║   gold 16-bit border
        ║     [ OPEN ]       ║
        ╚════════════════════╝
   ❄        ❄       ❄        ❄     falling snow
```

- Background: night blue gradient (`#0b1a3a` → `#1c2f66`), with twinkling pixel stars on a canvas layer and falling snow. **[README]**
- Card: 16-bit gold border drawn as a 9-slice pixel frame (CSS `border-image` from a small generated PNG, or a canvas). Snow builds up on its top edge. **[README]**
- Input: six single-digit boxes with auto-advance, paste support, `inputmode="numeric"`, and Enter to submit. It's a real `<form>` with a `<label>` for accessibility. **[my call]**
- Wrong code: the card shakes, a puff of snow falls off, and the message reads *"Hmm, that code isn't on Santa's list. Try again!"* (`aria-live="polite"`). **[README → wording is my call]**
- Success: a short pixel "wipe" or fade into the scene.

### 5.4 Snow build-up and brush-off (shared by the code card and the greeting box)

- Each box gets a **heightmap**: an array of snow heights in 2–4 px columns along its top edge, drawn on an overlay canvas.
- Falling flakes that hit the box's top add to the column they land in, then smooth into their neighbors (a simple angle-of-repose rule) so the pile looks natural. Heights are capped, roughly 24 px.
- **Brush:** `pointermove` over the pile lowers the columns under the pointer, scaled by pointer speed, and spawns a few loose flakes that tumble off with velocity. On touch this works as a swipe. **[README]**
- The pile slowly regrows, so there's always something to brush.
- Performance: one shared full-screen canvas for all falling snow and piles, a flake count scaled by screen area, the loop paused when the tab is hidden, and particles reduced under `prefers-reduced-motion`.

### 5.5 Personal page scene

```
  *    ·   🛷~~~~~ (sleigh crosses every ~20–40 s)     ·    *
     ╔═▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓▓═╗
     ║ Merry Christmas Alex! ║   greeting textbox (with snow pile)
     ║ ...message...         ║
     ╚═══════════════════════╝
                 ★
                ▲▲▲        ← lights twinkle in random cycling colors
               ▲▲●▲▲
              ▲▲▲▲●▲▲
                ▐█▌     🐕(extra)
   ░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░░  snowy ground (walkable band)
        🧍 ← character idles and waves; click or tap the ground to walk
      ┌──────────────────────┐
      │  10d 04h 22m 51s     │  countdown, or "Merry Christmas!"
      └──────────────────────┘
```

- **Rendering:** a low-resolution canvas (around 320×180 logical pixels) scaled up by a whole-number factor with `image-rendering: pixelated`, which gives real 16-bit chunkiness. Text boxes are DOM elements laid over the canvas so the text stays crisp and readable by screen readers. **[my call]**
- **Sky:** the same stars as the intro, plus a moon.
- **Tree:** a pixel sprite with ornaments in the recipient's colors. The lights are separate pixels that cycle color and brightness on random offsets, and the star on top has a sparkle. **[README]**
- **Sleigh:** Santa, sleigh and reindeer sprites cross the sky at random intervals (20–40 s) with a sparkle trail, alternating direction. One pass also plays right after the page loads, so the sleigh is seen at least once. **[README → timing is my call]**
- **Character:** a sprite of about 16×24 px (32 px tall when scaled) built from layers (body, skin, hair style, clothes, accessory) and tinted from `look`.
  - Animations: idle (blink), wave (on load, then now and then), walk (4 frames), and flipping to face the walking direction.
  - Click or tap within the ground band and the character walks at a fixed speed to that point, in both x and y, so it can move in front of or behind the tree. Sprites are drawn in order of their y position (a painter's sort). Clicks in the sky are ignored, or show a small sparkle there. **[README]**
- **Greeting textbox:** gold-bordered like the intro card, with the same snow pile and brush-off. The message types itself out, letter by letter like early-2000s game dialog, and a click skips to the full text. **[README → typewriter is my call]**
- **Countdown:** counts down to **25 Dec 00:00 in the viewer's local time**. From that moment on it shows **"Merry Christmas!"** and does not roll over to next year. **[README → local time and no rollover are my calls]**

### 5.6 Visual language

- **Palette:** night blues `#0b1a3a`, `#1c2f66`; snow `#f4f8ff` with shadow `#b9c7e6`; gold `#ffd23f` / `#c99a1e` / `#7a5a0c` (three-tone border); tree greens `#1e6b3a` / `#2f9e54`; Christmas red `#d62839`.
- **Fonts:** **Press Start 2P** for headings, buttons and the countdown, and **Pixelify Sans** (or VT323) for the message body so longer text stays readable. Both are OFL and self-hosted. **[my call, meeting "retro arcade but legible"]**
- Hard pixel edges everywhere: no blur, no soft shadows, only stepped drop-shadows.
- Early-2000s touches: chunky bevelled buttons and a blinking `▼` "next" cursor in the dialog box. **[my call]**

### 5.7 Security

- **No `innerHTML`** for anything that comes from data or input. Messages render with `textContent`, so any markup in a message shows as literal text. **[README]**
- The code input accepts digits only, both while typing and when checked. It is never put into the DOM or a URL.
- A strict CSP via `<meta http-equiv="Content-Security-Policy">`: `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'`. No inline scripts and no third-party CDNs.
- There are no per-person routes or IDs. A page only exists after a successful decrypt.
- No analytics or third-party requests. **[my call]**

### 5.8 Accessibility and responsiveness

- Keyboard: the code input, the submit button, and Enter all work. In the scene, the arrow keys also move the character.
- `prefers-reduced-motion`: fewer snowflakes, no screen shake, the sleigh still passes (slowly), and the typewriter effect is off.
- Text contrast of at least 4.5:1 on the night blue.
- Layout from 360 px phones up to desktop. On narrow screens the scene canvas scales to fit and the greeting box sits above the tree without covering it.

### 5.9 Testing

- **Unit (Vitest):** countdown math (before, at and after midnight on the 25th, DST, the 31st, the new year); encrypt then decrypt round trip; wrong code rejected; vault padding and shuffling; snow heightmap deposit, smoothing and brush; pathing for walk-to-click.
- **Browser (Playwright):** wrong code shows the error; the right code shows the right name; XSS payload in a message renders as text; no console errors; screenshots at phone and desktop sizes.
- **Manual:** feel of the snow brushing on a real phone.

## 6. Left to the builder (me)

Exact sprite pixel layouts, animation frame timings, snow physics constants, file layout within `src/`, the 9-slice frame technique, and the build script's details.

## 7. Open questions for the author

1. **Recipients:** who are they, and for each person: their message, how they look (hair, clothes, glasses and so on), favorite colors, and one thing they love for the "extra" prop. *This is the biggest missing input.*
2. **Hosting:** GitHub Pages, Netlify, Cloudflare Pages, or something else? And will the repo be public?
3. **Codes:** should the author pick them, or should the build script generate random ones and print a list?
4. **Sign-off:** should the greeting be signed with a name, for example "— Mark"?
5. **Sound:** jingle bells, chiptune music or sound effects, muted by default? Not in the README, so it's left out unless wanted.

## 8. Skills and tools to use while building

| When | Skill or tool | Why |
|---|---|---|
| After this doc is approved | `superpowers:writing-plans` | Turn this design into a step-by-step build plan |
| Visual direction and polish | `frontend-design:frontend-design`, `impeccable:impeccable` | Keep it distinctive and crafted rather than templated; polish typography, motion and layout |
| Logic modules | `superpowers:test-driven-development` | Countdown, crypto, snow heightmap and pathing are pure and easy to test |
| Running and checking it | `run` + Playwright MCP | Launch the dev server, click through, and take phone and desktop screenshots |
| Before calling it done | `superpowers:verification-before-completion` | Evidence before saying it works |
| Security pass | `security-review:security-review` | Check for XSS and confirm that no plaintext recipient data ships |
| Accessibility pass | `design:accessibility-review` | Contrast, keyboard use, reduced motion |
| UI wording | `design:ux-copy` | Wrong-code message, button labels, empty states |
| Bugs | `superpowers:systematic-debugging` | If animation or crypto misbehaves |
| Committing | `commit-messages` | Consistent commit style |
