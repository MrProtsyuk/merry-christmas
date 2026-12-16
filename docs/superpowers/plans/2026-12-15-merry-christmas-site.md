# Merry Christmas Site Implementation Plan

> **For agentic workers:** REQUIRED SUB-SKILL: Use superpowers:subagent-driven-development (recommended) or superpowers:executing-plans to implement this plan task-by-task. Steps use checkbox (`- [ ]`) syntax for tracking.

**Goal:** A static site where a 6-digit code unlocks one recipient's 16-bit Christmas scene: greeting, their pixel character, twinkling tree, sleigh, countdown, and snow you can brush off.

**Architecture:** Single page with no per-person routes. A build script encrypts each recipient's config with AES-GCM under a key derived from their code (PBKDF2), producing `vault.json` (ciphertext only). The browser derives a key from the typed code and tries each blob. A successful decrypt swaps the intro view for a low-res `<canvas>` scene with DOM text boxes on top. One full-screen snow canvas draws falling flakes and the snow piles on the boxes.

**Tech Stack:** Vanilla JS (ES modules), Vite 6, Vitest + jsdom (unit), Playwright (`@playwright/test`, e2e), WebCrypto (`globalThis.crypto.subtle` in both browser and Node ≥20), `@fontsource/press-start-2p` + `@fontsource/pixelify-sans` (self-hosted OFL fonts).

**Spec:** [docs/superpowers/specs/2026-12-15-merry-christmas-site-design.md](../specs/2026-12-15-merry-christmas-site-design.md)

## Global Constraints

- Node ≥ 20 (local machine is v26.3.0). No runtime dependencies besides the two fontsource packages.
- **Never** use `innerHTML`, `outerHTML`, `insertAdjacentHTML` or `document.write` anywhere in `src/`. All data-driven text goes through `textContent`.
- No third-party network requests: no CDNs, no analytics.
- CSP (production build only, injected as a `<meta>` tag): `default-src 'self'; script-src 'self'; style-src 'self'; img-src 'self' data:; font-src 'self'; connect-src 'self'; object-src 'none'; base-uri 'none'; form-action 'none'`
- `recipients.json` (plaintext) is gitignored and never imported by `src/`. Only `src/data/vault.json` (ciphertext) is committed.
- Palette (CSS custom properties in `src/styles/base.css`): `--night-1:#0b1a3a; --night-2:#1c2f66; --snow:#f4f8ff; --snow-shadow:#b9c7e6; --gold-1:#ffd23f; --gold-2:#c99a1e; --gold-3:#7a5a0c; --tree-1:#1e6b3a; --tree-2:#2f9e54; --red:#d62839`
- Fonts: `Press Start 2P` for headings, buttons and countdown; `Pixelify Sans` for body and message text.
- Countdown target: **2026-12-25 00:00 in the viewer's local time**. At or after that moment show exactly `Merry Christmas!`. Never roll over to 2027.
- Wrong-code copy, exactly: `Hmm, that code isn't on Santa's list. Try again!`
- Hard pixel edges: `image-rendering: pixelated` on canvases. No blur and no soft shadows.
- Honour `prefers-reduced-motion: reduce`: fewer flakes, no shake, no typewriter, sleigh still passes but slower.
- **Memory:** after each task's commit, update the single progress memory file (`project-build-progress.md`) with one short line. Keep it minimal.

## Deviation from spec (intentional)

The spec gives each blob its own salt, which means one PBKDF2 run per blob on every attempt. That is slow on phones once there are 10+ recipients. This plan uses **one vault-wide salt**: one PBKDF2 run per attempt, then a cheap AES-GCM try on each blob. Codes are unique per recipient, so this gives up nothing that matters here.

## Review Focus

1. **Pasted or messy codes** like `123 456`, `123-456` or `１２３４５６`. Expected: whitespace and dashes are stripped and the code unlocks. Full-width digits count as wrong, which is fine. → test in Task 4.
2. **A refresh with a stale stored code** (the vault was rebuilt or the code removed). Expected: silently fall back to the intro with no error shown and nothing in the console. → test in Task 4.
3. **Double submit** (Enter pressed twice or the button tapped twice while decrypting). Expected: one unlock and one scene, never two canvases. → test in Task 4.
4. **A long, multi-line or emoji message.** Expected: it wraps, keeps its newlines (`white-space: pre-wrap`), scrolls inside the dialog box and never pushes the scene off-screen. A config too big for the padding fails the build loudly. → tests in Tasks 3 and 10.
5. **Phone rotation or window resize mid-scene.** Expected: the stage recomputes, the character is re-clamped into the ground band, and the piles follow their boxes. → test in Task 8.

---

## File Structure

```
package.json, vite.config.js, playwright.config.js, .gitignore
index.html                       intro + scene containers (no inline script/style)
recipients.example.json          committed fixtures (Alex 123456, Sam 654321 w/ XSS + long message)
scripts/encrypt-recipients.mjs   CLI: --in <json> --out <json> [--iterations N]
src/main.js                      boot: session check → intro or scene
src/styles/base.css              palette, fonts, .pixel-frame, layout
src/lib/code.js                  sanitizeCode, isCompleteCode
src/lib/recipient.js             normalizeRecipient, validateRecipient
src/lib/countdown.js             getCountdown, formatCountdown
src/lib/motion.js                prefersReducedMotion()
src/crypto/vault.js              buildVault, openVault
src/data/vault.json              generated, committed
src/ui/codeInput.js              6-box input component
src/ui/intro.js                  intro view + unlock flow
src/ui/session.js                sessionStorage helpers
src/ui/dialog.js                 typewriter text box
src/ui/countdownView.js          ticking countdown element
src/snow/snowPile.js             pure heightmap
src/snow/snowLayer.js            full-screen canvas: flakes, piles, brush
src/pixel/sprite.js              parseSprite, drawSprite
src/pixel/stage.js               computeStage, createStage (loop, resize)
src/scene/sky.js, ground.js, tree.js, props.js, sleigh.js
src/scene/character.js           buildCharacterFrames(look), Character class
src/scene/walker.js              stepToward, clampToGround, screenToScene
src/scene/scene.js               mounts the stage + all scene parts for a recipient
tests/unit/*.test.js             Vitest
tests/e2e/*.spec.js              Playwright
```

---

### Task 1: Project scaffold

**Files:**
- Create: `package.json`, `vite.config.js`, `playwright.config.js`, `.gitignore`, `index.html`, `src/main.js`, `src/styles/base.css`, `src/lib/motion.js`, `tests/unit/smoke.test.js`

**Interfaces:**
- Produces: `npm run dev | build | preview | test | test:e2e | vault`. Vite alias `@vault` → `process.env.VAULT_FILE ?? 'src/data/vault.json'`. `prefersReducedMotion(): boolean`. CSS class `.pixel-frame` (gold three-tone stepped border made with `box-shadow` and a stepped `clip-path`, no images).

- [ ] **Step 1:** `npm init -y`, then set `"type": "module"` and add these scripts: `dev: vite`, `build: vite build`, `preview: vite preview`, `test: vitest run`, `test:e2e: playwright test`, `vault: node scripts/encrypt-recipients.mjs --in recipients.json --out src/data/vault.json`.
- [ ] **Step 2:** `npm i -D vite vitest jsdom @playwright/test && npm i @fontsource/press-start-2p @fontsource/pixelify-sans && npx playwright install chromium webkit`
- [ ] **Step 3:** In `vite.config.js`, set the `@vault` alias and add an inline plugin `{ name: 'csp', apply: 'build', transformIndexHtml }` that injects the Global Constraints CSP `<meta>` as the first child of `<head>`. It is build-only because Vite dev injects `<style>` tags. Set the Vitest config to `environment: 'jsdom'` and `include: ['tests/unit/**/*.test.js']`.
- [ ] **Step 4:** In `playwright.config.js`, set `testDir: tests/e2e` and projects `chromium-desktop` (1280×800) and `webkit-phone` (`devices['iPhone 13']`). The webServer command is `node scripts/encrypt-recipients.mjs --in recipients.example.json --out .e2e/vault.json --iterations 1000 && VAULT_FILE=.e2e/vault.json vite build --outDir .e2e/dist && vite preview --outDir .e2e/dist --port 5199`, with `baseURL http://localhost:5199`. Testing against the built output exercises the CSP.
- [ ] **Step 5:** In `.gitignore`, list `node_modules/`, `dist/`, `.e2e/`, `recipients.json`, `test-results/`, `playwright-report/`.
- [ ] **Step 6:** In `index.html`, add `<main id="intro">` and `<main id="scene" hidden>`, a `<canvas id="snow" aria-hidden="true">`, and one module script `src/main.js`. In `base.css`, set up the palette variables, font imports, `.pixel-frame`, and the night gradient body background (`--night-1` → `--night-2`).
- [ ] **Step 7:** Write `tests/unit/smoke.test.js`: `expect(typeof prefersReducedMotion()).toBe('boolean')` (stub `matchMedia` in jsdom). Run `npm test` and expect PASS.
- [ ] **Step 8:** Run `npm run build`. Expected: it succeeds, `dist/index.html` contains `Content-Security-Policy`, and `grep -ri "fonts.googleapis" dist` finds nothing.
- [ ] **Step 9:** Commit with `Scaffold vite project with csp and test tooling`.

---

### Task 2: Code sanitizing and recipient normalizing

**Files:**
- Create: `src/lib/code.js`, `src/lib/recipient.js`
- Test: `tests/unit/code.test.js`, `tests/unit/recipient.test.js`

**Interfaces:**
- Produces:
  - `sanitizeCode(input: string): string`: keeps ASCII digits `0-9` only, truncated to 6.
  - `isCompleteCode(code: string): boolean`: `/^\d{6}$/`.
  - `validateRecipient(raw: object): string[]`: error messages, empty if valid. Used by the build script.
  - `normalizeRecipient(raw: object): Recipient`: fills defaults and never throws. Used at runtime after decrypt.
  - `Recipient = { name: string, message: string, look: { skin, hair, hairStyle, top, bottom, accessory }, theme: { accent, ornaments: string[], extra } }`
  - Enums: `HAIR_STYLES = ['short','long','curly','bald','ponytail']`, `ACCESSORIES = ['glasses','beanie','scarf','none']`, `EXTRAS = ['dog','cat','guitar','books','gamepad','none']`.
  - Defaults: skin `#e0ac69`, hair `#3b2a1a`, hairStyle `short`, top `#d62839`, bottom `#1c2f66`, accessory `none`, accent `#ffd23f`, ornaments `['#d62839','#ffd23f','#3498db']`, extra `none`.

- [ ] **Step 1: Write failing tests**
  - `sanitizeCode('12a3 45-6') === '123456'`; `sanitizeCode('1234567') === '123456'`; `sanitizeCode('') === ''`; `sanitizeCode('１２３') === ''`.
  - `isCompleteCode('123456')` is true, `isCompleteCode('12345')` is false.
  - `validateRecipient({name:'A', message:'hi'})` deep-equals `[]`; a missing name gives an error containing `name`; `look.hair: 'red'` gives an error containing `look.hair`; `hairStyle: 'mohawk'` gives an error containing `hairStyle`.
  - `normalizeRecipient({name:'A', message:'hi', look:{hair:'nope'}}).look.hair === '#3b2a1a'`; `normalizeRecipient({name:'A', message:'<b>x</b>'}).message === '<b>x</b>'` (kept verbatim; escaping is the renderer's job).
- [ ] **Step 2:** Run `npx vitest run tests/unit/code.test.js tests/unit/recipient.test.js`. Expected: FAIL (module not found).
- [ ] **Step 3:** Implement both modules. Colors are valid only if they match `/^#[0-9a-f]{6}$/i`.
- [ ] **Step 4:** Run the same command. Expected: PASS.
- [ ] **Step 5:** Commit with `Add code sanitizer and recipient validation`.

---

### Task 3: Vault encryption and build script

**Files:**
- Create: `src/crypto/vault.js`, `scripts/encrypt-recipients.mjs`, `recipients.example.json`, `src/data/vault.json` (generated)
- Test: `tests/unit/vault.test.js`, `tests/unit/encrypt-script.test.js`

**Interfaces:**
- Consumes: `validateRecipient`, `isCompleteCode` (Task 2).
- Produces:
  - `buildVault(entries: {code: string, config: object}[], opts?: {iterations?: number = 200000, padTo?: number = 4096}): Promise<Vault>`
  - `openVault(vault: Vault, code: string): Promise<object | null>`. Returns the parsed config, or `null` if no blob decrypts. Never throws on a wrong code.
  - `Vault = { v: 1, kdf: { salt: string /*b64, 16 bytes*/, iterations: number }, items: { iv: string /*b64, 12 bytes*/, ct: string /*b64*/ }[] }`
  - CLI: `node scripts/encrypt-recipients.mjs --in <file> --out <file> [--iterations N]`. Input is a JSON array of `{ code, ...config }`. It exits 1 and prints the errors if any code is invalid or duplicated, any `validateRecipient` errors appear, or any padded plaintext would exceed `padTo`. On success it prints `Encrypted N recipients → <out>`.

- [ ] **Step 1: Write failing tests** (use `iterations: 1000` in tests)
  - `round trip`: build with two entries; `openVault(v,'123456')` deep-equals entry A's config, and `'654321'` gives B's.
  - `wrong code`: `openVault(v,'000000')` resolves to `null`.
  - `uniform size`: every `items[i].ct` has the same length.
  - `shuffled`: over 20 builds of 5 entries, the item order is not always the input order. Compare by decrypting with the first code and checking its index varies.
  - `oversize`: a config whose JSON is longer than `padTo` rejects with an error mentioning `padTo`.
  - `encrypt-script.test.js`: run the CLI with `execFileSync` on a temp file containing a duplicate code. Expect a non-zero exit and stderr containing `duplicate`.
- [ ] **Step 2:** Run `npx vitest run tests/unit/vault.test.js tests/unit/encrypt-script.test.js`. Expected: FAIL.
- [ ] **Step 3:** Implement `vault.js`. Key: `PBKDF2(SHA-256, salt, iterations)` → `AES-GCM 256`. Plaintext is `JSON.stringify(config).padEnd(padTo, ' ')`; `JSON.parse` tolerates the trailing spaces. Shuffle with Fisher–Yates using `crypto.getRandomValues`. Base64 helpers must work in both Node and the browser (`btoa`/`atob` over byte strings).
- [ ] **Step 4:** Implement the CLI on top of `buildVault`. It reads and writes with `node:fs` and parses args by hand (no deps).
- [ ] **Step 5:** Write `recipients.example.json`:
  - Alex, code `123456`, with a full `look` and `theme` and `extra: 'dog'`.
  - Sam, code `654321`, with message `<img src=x onerror="window.__xss=1">Hi Sam!\nLine two 🎄` followed by about 600 characters of filler text, and `hairStyle: 'ponytail'`.
- [ ] **Step 6:** Run the tests. Expected: PASS. Then run `node scripts/encrypt-recipients.mjs --in recipients.example.json --out src/data/vault.json`. Expected output: `Encrypted 2 recipients → src/data/vault.json`. Then `grep -c "Alex" src/data/vault.json` should print `0`.
- [ ] **Step 7:** Commit with `Encrypt recipient configs into a static vault`.

---

### Task 4: Intro view and unlock flow

**Files:**
- Create: `src/ui/codeInput.js`, `src/ui/intro.js`, `src/ui/session.js`
- Modify: `src/main.js`, `index.html`, `src/styles/base.css`
- Test: `tests/unit/codeInput.test.js`, `tests/e2e/unlock.spec.js`

**Interfaces:**
- Consumes: `sanitizeCode`, `isCompleteCode`, `normalizeRecipient`, `openVault`, and `@vault` (JSON import).
- Produces:
  - `createCodeInput(container: HTMLElement, onComplete: (code: string) => void): { clear(): void, focus(): void, setDisabled(b: boolean): void }`. It renders 6 `<input inputmode="numeric" autocomplete="one-time-code" maxlength="1" aria-label="Digit N of 6">` boxes inside a `<fieldset>` with a visible `<legend>ENTER YOUR CODE</legend>`. Typing auto-advances, Backspace moves back, and pasting into any box spreads `sanitizeCode(pasted)` across the boxes.
  - `mountIntro(root: HTMLElement, { onUnlock: (recipient: Recipient, code: string) => void }): { frameEl: HTMLElement }`. `frameEl` is the `.pixel-frame` card; Task 5 attaches a snow pile to it.
  - `session.js`: `saveCode(code)`, `loadCode(): string | null`, `clearCode()`, all using `sessionStorage` key `mc.code`.
  - `main.js`: on boot, if `loadCode()` decrypts, go straight to the scene; otherwise `clearCode()` and show the intro. The scene mount is a stub here (`#scene` unhidden, showing the `name` via `textContent`) and is replaced in Task 10.
- Behaviour: on submit, disable the input and button and show `Checking Santa's list…`. On `null`, show the Global Constraints wrong-code copy in an `aria-live="polite"` element, add the `.shake` class (skipped when motion is reduced), clear the boxes and refocus. An in-flight guard drops a second submit while one is running.

- [ ] **Step 1: Write failing tests**
  - Unit (jsdom): pasting `'123 456'` into box 3 fills all six boxes and calls `onComplete('123456')` once.
  - E2E `wrong code shows message`: type `000000` and press Enter. Expect the text `Hmm, that code isn't on Santa's list. Try again!` to be visible and `#scene` to be hidden.
  - E2E `right code opens scene`: type `123456`. Expect `#scene` to be visible and contain `Alex`, and `#intro` to be hidden.
  - E2E `paste with spaces`: paste `123 456` (via clipboard or `dispatchEvent` of a paste with `clipboardData`). Expect the scene to be visible.
  - E2E `refresh keeps scene`: unlock, `page.reload()`, and the scene is still visible.
  - E2E `stale session falls back`: before load, `addInitScript` sets `sessionStorage['mc.code']='999999'`. Expect the intro visible with no error text and `page.on('console')` collecting zero errors.
  - E2E `double submit`: type `123456`, press Enter twice quickly, and expect `page.locator('#scene canvas.stage')` to have a count ≤ 1. The canvas arrives in Task 10, so for now assert the stub's name appears once.
- [ ] **Step 2:** Run `npx vitest run tests/unit/codeInput.test.js && npx playwright test tests/e2e/unlock.spec.js`. Expected: FAIL.
- [ ] **Step 3:** Implement `codeInput.js`, `session.js`, `intro.js` and `main.js` with the interfaces above. Style the card as `.pixel-frame`, centered, with `Press Start 2P` text. The `.shake` keyframes use stepped motion (`steps(4)`).
- [ ] **Step 4:** Run the same commands. Expected: PASS.
- [ ] **Step 5:** Commit with `Add code entry and unlock flow`.

---

### Task 5: Snow, stars and brushable snow piles

**Files:**
- Create: `src/snow/snowPile.js`, `src/snow/snowLayer.js`
- Modify: `src/main.js` (start the layer and attach a pile to the intro `frameEl`), `index.html` (the stars canvas `#stars` behind everything)
- Test: `tests/unit/snowPile.test.js`

**Interfaces:**
- Produces:
  - `class SnowPile { constructor(widthPx: number, opts?: { colWidth = 3, maxHeight = 24, maxSlope = 2 }); columns: Float32Array; deposit(x: number, amount = 1): void; settle(): void; brush(x: number, radius: number, strength: number): number /*snow removed*/; regrow(dtSeconds: number, ratePerSec = 0.4): void; heightAt(x: number): number; resize(widthPx: number): void }`
  - `createSnowLayer(canvas: HTMLCanvasElement, { reducedMotion: boolean }): { attachPile(el: HTMLElement): SnowPile, detachPile(el: HTMLElement): void, knockOff(el: HTMLElement): void, start(): void, stop(): void }`. `knockOff` empties that element's pile and turns the snow into loose falling flakes. `main.js` passes `onWrongCode: () => snowLayer.knockOff(frameEl)` into `mountIntro`, so add `onWrongCode?: () => void` to Task 4's `mountIntro` options.
  - `createStarfield(canvas: HTMLCanvasElement): { start(), stop() }`. It can live in `snowLayer.js` or its own small file; either is fine.
- Behaviour (snowLayer): the canvas is fixed full-screen with `pointer-events: none` and DPR-aware sizing. Flakes are 2×2 px squares with drift. The flake count is `area / 9000` (divided by 4 if motion is reduced), capped at 250. Each frame, read each attached element's `getBoundingClientRect()`. A flake crossing `rect.top - heightAt(x)` within `[rect.left, rect.right]` deposits and respawns at the top. A window `pointermove` with the pointer inside `[rect.top - maxHeight - 8, rect.top + 8]` calls `brush(x - rect.left, 10, speed * 0.05)` and spawns `removed`-scaled loose flakes with outward velocity. `settle()` runs every frame and `regrow` runs continuously. Pause on `visibilitychange` hidden. Piles draw as `--snow` with a one-pixel `--snow-shadow` underside.

- [ ] **Step 1: Write failing tests** (`snowPile.test.js`)
  - `deposit raises column`: `p = new SnowPile(30)`; `p.deposit(4)` makes `p.heightAt(4)` equal 1 and `p.heightAt(20)` equal 0.
  - `capped`: 100 deposits at x=4 keep `p.heightAt(4) <= 24`.
  - `settle conserves and limits slope`: 20 deposits at x=15, then 50× `settle()`. The sum of columns is unchanged (±1e-6) and every adjacent difference is `<= 2 + 1e-6`.
  - `brush removes near pointer only`: fill all columns to 10, `brush(15, 4, 5)`. Columns within 4 px of x=15 are lower, columns beyond 4 px are unchanged, the return value equals the total removed, and no column is below 0.
  - `out of range ignored`: `deposit(-5)` and `deposit(999)` do not throw and change nothing.
  - `resize keeps profile`: `resize(60)` keeps column count at `ceil(60/3)` with no NaNs.
- [ ] **Step 2:** Run `npx vitest run tests/unit/snowPile.test.js`. Expected: FAIL.
- [ ] **Step 3:** Implement `SnowPile`. `settle` is one pass of angle-of-repose: for each `i`, if `h[i]-h[i+1] > maxSlope` move `(diff - maxSlope)/2` from i to i+1, and mirror that for the left neighbour. Brush falloff is linear, `strength * (1 - d/radius)`.
- [ ] **Step 4:** Run the test. Expected: PASS.
- [ ] **Step 5:** Implement `snowLayer.js` and the starfield (static random stars, each twinkling on its own phase), then wire both up in `main.js`.
- [ ] **Step 6:** Visual check: run `npm run dev` and use the Playwright MCP to screenshot the intro after 8 seconds. Expected: a visible white pile on the card's top edge. Sweep the mouse across the pile (`browser_hover` across points), screenshot again, and the pile should be lower.
- [ ] **Step 7:** Commit with `Add falling snow, stars and brushable snow piles`.

---

### Task 6: Pixel engine

**Files:**
- Create: `src/pixel/sprite.js`, `src/pixel/stage.js`
- Test: `tests/unit/sprite.test.js`, `tests/unit/stage.test.js`

**Interfaces:**
- Produces:
  - `parseSprite(rows: string[], palette: Record<string, string | null>): Sprite`, where `Sprite = { w: number, h: number, px: (string | null)[] }`. `'.'` always means transparent. It throws on ragged rows or a character missing from `palette`.
  - `drawSprite(ctx: CanvasRenderingContext2D, s: Sprite, x: number, y: number, opts?: { flip?: boolean }): void`. It uses `fillRect` per pixel at integer coordinates.
  - `computeStage(cssW: number, cssH: number): { scale: number, w: number, h: number }`, with `scale = max(2, min(floor(cssW/240), floor(cssH/180)))`, `w = ceil(cssW/scale)`, `h = ceil(cssH/scale)`.
  - `createStage(container: HTMLElement, draw: (ctx, t: number, dt: number, size: {w,h}) => void): { canvas: HTMLCanvasElement, size(): {w,h,scale}, onResize(fn: (size) => void): void, start(): void, stop(): void }`. The canvas has class `stage`, CSS size `w*scale × h*scale`, and `image-rendering: pixelated`. The loop runs on `requestAnimationFrame`, pauses when hidden, and recomputes on `resize`/`orientationchange`.

- [ ] **Step 1: Write failing tests**
  - `parseSprite(['.a','b.'], {a:'#fff', b:'#000'})` gives `w:2, h:2, px:[null,'#fff','#000',null]`.
  - Ragged rows throw `/ragged/`, and an unknown char throws `/unknown.*z/`.
  - `drawSprite` with a mock ctx (records `fillStyle` plus `fillRect` calls): flipping a 2×1 sprite `['ab']` at x=10 puts `b` at x=10 and `a` at x=11.
  - `computeStage(360, 740)` deep-equals `{scale:2, w:180, h:370}`; `computeStage(1440, 900)` deep-equals `{scale:5, w:288, h:180}`; `computeStage(200, 200)` has scale 2.
- [ ] **Step 2:** Run `npx vitest run tests/unit/sprite.test.js tests/unit/stage.test.js`. Expected: FAIL.
- [ ] **Step 3:** Implement both files.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit with `Add sprite parser and integer-scaled pixel stage`.

---

### Task 7: Static scene (sky, ground, tree, props)

**Files:**
- Create: `src/scene/sky.js`, `src/scene/ground.js`, `src/scene/tree.js`, `src/scene/props.js`
- Test: `tests/unit/tree.test.js`

**Interfaces:**
- Consumes: `parseSprite`, `drawSprite`, and `Recipient.theme`.
- Produces (each a factory returning `{ draw(ctx, t, size) }`):
  - `createSky(size)`: night gradient bands in 4 stepped colors between `--night-1` and `--night-2`, a pixel moon at top-right, and twinkling stars.
  - `createGround()`: snowy ground filling the bottom 32% of `h` with a bumpy pixel top edge. It also exports `groundBand(size): { top: number, bottom: number }` (top = `floor(h*0.68)+4`, bottom = `h-4`).
  - `createTree(theme)`: a tree sprite about 48×64 centered at `x = floor(w/2)`, with its base on `groundBand.top + 8`. It has ornaments in `theme.ornaments` order, 14 or more light pixels, and a star that sparkles every ~2 s. Also exports `lightColor(t: number, seed: number): string`, which cycles through `['#ff4d4d','#ffd23f','#4dd2ff','#7dff6a','#ff7ae0']` and returns a dim variant (`'#3a3a3a'`) for about 20% of each 1.2 s cycle offset by `seed`.
  - `createProp(extra, theme)`: a small (~16×16) sprite placed to the right of the tree for `dog | cat | guitar | books | gamepad`. For `none` it returns a no-op `draw`.
  - Each draw module exports `bounds(size): {x,y,w,h}` for its footprint; Task 8's depth sort uses it.

- [ ] **Step 1: Write failing tests**
  - `lightColor` is deterministic: `lightColor(0.5, 3) === lightColor(0.5, 3)`.
  - Over `t` from 0 to 1.2 s in 0.01 s steps, `lightColor(t, 0)` returns at least 3 distinct non-dim colors and includes `'#3a3a3a'` at least once.
  - `createTree({ornaments:['#111111','#222222']})` drawn into a mock ctx uses `fillStyle` values `#111111` and `#222222`.
- [ ] **Step 2:** Run `npx vitest run tests/unit/tree.test.js`. Expected: FAIL.
- [ ] **Step 3:** Implement the modules. All art must be original, drawn as palette-keyed row strings.
- [ ] **Step 4:** Run the test. Expected: PASS.
- [ ] **Step 5:** Commit with `Draw sky, ground, twinkling tree and themed props`.

---

### Task 8: Character and walk-to-click

**Files:**
- Create: `src/scene/character.js`, `src/scene/walker.js`
- Test: `tests/unit/walker.test.js`, `tests/unit/character.test.js`

**Interfaces:**
- Consumes: `parseSprite`, `drawSprite`, `groundBand`, and `Recipient.look`.
- Produces:
  - `stepToward(pos: {x,y}, target: {x,y}, speed: number /*px/s*/, dt: number): { x, y, arrived: boolean }`. It never overshoots.
  - `clampToGround(p: {x,y}, band: {top,bottom}, w: number, margin = 6): {x,y}`.
  - `screenToScene(clientX, clientY, rect: DOMRect, scale: number): {x,y}`. It floors to integer scene pixels.
  - `buildCharacterFrames(look): { idle: Sprite[2], walk: Sprite[4], wave: Sprite[2] }`. The sprites are 16×24 and built by layering base body rows (palette keys `S` skin, `T` top, `B` bottom, `K` outline `#1a1a2e`, `O` shoes `#2b2b2b`) with a hair overlay per `hairStyle` (key `H`) and an accessory overlay. An unknown `hairStyle` falls back to `short`.
  - `class Character { constructor(look, start: {x,y}); setTarget(p: {x,y}): void; nudge(dx: -1|0|1, dy: -1|0|1): void; update(dt: number, band, w): void; draw(ctx, t): void; get feetY(): number; onResize(band, w): void }`. States are `idle` (blinks every 3–5 s), `wave` (for 2 s on spawn, then every 12–20 s while idle) and `walk` (frames at 8 fps, speed 40 px/s). It flips to face its direction of travel.
  - Depth sort: Task 10's scene draws the tree, the prop and the character sorted by their bottom y.
- Input wiring (done in Task 10's `scene.js`, specified here): `pointerdown` on the stage canvas → `screenToScene` → if `y >= band.top` then `setTarget(clampToGround(...))`, otherwise show a 4-frame sparkle at that point. Arrow keys call `nudge` while held.

- [ ] **Step 1: Write failing tests**
  - `stepToward({x:0,y:0},{x:10,y:0},40,0.1)` deep-equals `{x:4,y:0,arrived:false}`, and `stepToward({x:0,y:0},{x:3,y:4},40,1)` deep-equals `{x:3,y:4,arrived:true}`.
  - `clampToGround({x:-50,y:0},{top:120,bottom:176},180)` deep-equals `{x:6,y:120}`.
  - `screenToScene(105, 47, {left:5, top:7}, 2)` deep-equals `{x:50, y:20}`.
  - `buildCharacterFrames({...defaults, top:'#abcdef'}).idle[0].px` includes `'#abcdef'`. `walk` has length 4, and every frame has `w===16 && h===24`. `hairStyle:'mohawk'` does not throw.
  - Resize (Review Focus 5): `c = new Character(look, {x:170,y:170})`, then `c.onResize({top:100,bottom:130}, 120)` leaves the position inside x ∈ [6,114] and y ∈ [100,130].
- [ ] **Step 2:** Run `npx vitest run tests/unit/walker.test.js tests/unit/character.test.js`. Expected: FAIL.
- [ ] **Step 3:** Implement `walker.js`, then `character.js`.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit with `Add layered pixel character with walk-to-click`.

---

### Task 9: Santa's sleigh

**Files:**
- Create: `src/scene/sleigh.js`
- Test: `tests/unit/sleigh.test.js`

**Interfaces:**
- Produces: `createSleigh({ reducedMotion: boolean, rng = Math.random }): { update(dt, size): void, draw(ctx, t): void, get active(): boolean }`. The sprite is Santa, sleigh and two reindeer, about 56×16, with a sparkle trail of fading gold pixels. The first pass starts 1.5 s after mount. Passes alternate direction, flying at a random y in the top 30% of `h` with a gentle sine bob. Speed is 60 px/s, or 25 px/s when motion is reduced. The next pass waits `20 + rng()*20` seconds after the last one exits.

- [ ] **Step 1: Write failing tests** (stepping `update` by 0.1 s, with a fixed `rng = () => 0.5`)
  - The sleigh is not active at 1.0 s and is active at 2.0 s.
  - The first pass moves left-to-right and the second right-to-left (check x deltas).
  - After the first pass exits, it is inactive until 30 s later (20 + 0.5×20), then active.
- [ ] **Step 2:** Run `npx vitest run tests/unit/sleigh.test.js`. Expected: FAIL.
- [ ] **Step 3:** Implement it.
- [ ] **Step 4:** Run the tests. Expected: PASS.
- [ ] **Step 5:** Commit with `Add sleigh flyovers`.

---

### Task 10: Personal page (scene, dialog, countdown)

**Files:**
- Create: `src/lib/countdown.js`, `src/ui/dialog.js`, `src/ui/countdownView.js`, `src/scene/scene.js`
- Modify: `src/main.js` (replace the Task 4 stub), `index.html`, `src/styles/base.css`
- Test: `tests/unit/countdown.test.js`, `tests/unit/dialog.test.js`, `tests/e2e/scene.spec.js`

**Interfaces:**
- Consumes: everything from Tasks 4–9.
- Produces:
  - `getCountdown(now: Date, target = new Date(2026, 11, 25, 0, 0, 0)): { done: true } | { done: false, days, hours, minutes, seconds }`.
  - `formatCountdown(c): string`. It returns `'Merry Christmas!'` when done, otherwise zero-padded `'09d 04h 07m 03s'`.
  - `createDialog(el: HTMLElement, text: string, { reducedMotion, cps = 40 }): { skip(): void, done: Promise<void> }`. It types by appending `textContent` one code point at a time (iterate with `Array.from(text)` so emoji stay whole). Clicking or pressing a key skips. When finished it shows a blinking `▼`.
  - `mountCountdown(el: HTMLElement, now = () => new Date()): { stop(): void }`. It ticks every second with `aria-live="off"` and a visually hidden label `Time until Christmas`.
  - `mountScene(root: HTMLElement, recipient: Recipient, snowLayer, { onLock: () => void }): { unmount(): void }`. It creates the stage (sky, ground, tree, prop, character, sleigh, with depth sort by bottom y), the dialog `.pixel-frame` above the tree, the countdown `.pixel-frame` at bottom-centre, and a small `LOCK` button at top-right. It attaches a snow pile to the dialog, wires pointer and arrow input as specified in Task 8, and is idempotent: a second call while mounted is a no-op. The intro-to-scene switch is a 400 ms `steps(6)` opacity wipe, or instant when motion is reduced.
  - Dialog box: `max-height: 38vh; overflow-y: auto; white-space: pre-wrap; font-family: 'Pixelify Sans'`. The heading line reads `Merry Christmas, {name}!` (set via `textContent`) and the message follows.

- [ ] **Step 1: Write failing tests**
  - `getCountdown(new Date(2026,11,24,23,59,59))` deep-equals `{done:false,days:0,hours:0,minutes:0,seconds:1}`.
  - `getCountdown(new Date(2026,11,25,0,0,0))` deep-equals `{done:true}`, and `new Date(2027,0,2)` also gives `{done:true}`.
  - `getCountdown(new Date(2026,11,15,12,0,0))` gives days 9 and hours 12.
  - `formatCountdown({done:false,days:9,hours:4,minutes:7,seconds:3}) === '09d 04h 07m 03s'`, and `formatCountdown({done:true}) === 'Merry Christmas!'`.
  - dialog (jsdom, fake timers): with text `'<b>x</b> 🎄'`, after `skip()` the element's `textContent` equals the text and `el.querySelector('b')` is null. Partway through typing, the `textContent` never ends in a lone surrogate.
  - e2e `scene renders`: unlock `123456`. Expect `canvas.stage` visible, the dialog containing `Merry Christmas, Alex!`, and the countdown matching `/\d{2}d \d{2}h \d{2}m \d{2}s|Merry Christmas!/`.
  - e2e `xss is inert`: unlock `654321`, wait 1 s, then `page.evaluate(() => window.__xss)` is undefined and the dialog text contains `<img src=x`.
  - e2e `long message contained`: unlock `654321`. The dialog's `boundingBox().height` is `<=` 0.4 × the viewport height, and `canvas.stage` stays visible.
  - e2e `walk on click`: unlock `123456`, read the character x via `window.__debug?.character.x` (exposed only when `import.meta.env.MODE !== 'production'`, so for e2e build with `--mode e2e`), click the ground at 80% width, wait 3 s, and the x has increased.
  - e2e `lock returns to intro`: click `LOCK`. The intro is visible and `sessionStorage['mc.code']` is cleared.
  - e2e `countdown after Christmas`: `page.clock.setFixedTime(new Date(2026,11,26))`, unlock, and the countdown text is `Merry Christmas!`.
- [ ] **Step 2:** Run `npx vitest run tests/unit/countdown.test.js tests/unit/dialog.test.js && npx playwright test tests/e2e/scene.spec.js`. Expected: FAIL.
- [ ] **Step 3:** Implement `countdown.js`, `dialog.js` and `countdownView.js`.
- [ ] **Step 4:** Implement `scene.js` and replace the stub in `main.js`. Update the Task 1 Playwright webServer build to `vite build --mode e2e`.
- [ ] **Step 5:** Run the same commands. Expected: PASS. The Task 4 `double submit` test now asserts `canvas.stage` count `=== 1`; update it and rerun.
- [ ] **Step 6:** Commit with `Assemble personal scene with greeting, countdown and lock`.

---

### Task 11: Hardening, polish and verification

**Files:**
- Modify: as findings require
- Test: `tests/e2e/quality.spec.js`, plus a new `README.md` section "Adding recipients & deploying"

**Interfaces:** none new.

- [ ] **Step 1: Write failing tests** (`quality.spec.js`)
  - `no console errors and no CSP violations`: complete the intro → scene → lock flow with zero `console` errors and zero `securitypolicyviolation` events (listen with `addInitScript`).
  - `no external requests`: every `page.on('request')` URL starts with `http://localhost:5199`.
  - `no innerHTML in source`: in a Node test, `grep -rE "innerHTML|outerHTML|insertAdjacentHTML|document\.write" src` returns nothing.
  - `reduced motion`: `page.emulateMedia({reducedMotion:'reduce'})`, unlock, and the full message is visible immediately (no typewriter).
  - `contrast`: the body text color against `--night-1` has a ratio ≥ 4.5. Compute it in the test from computed styles.
- [ ] **Step 2:** Run `npx playwright test tests/e2e/quality.spec.js`. Fix whatever fails until it all passes.
- [ ] **Step 3:** Screenshots with the Playwright MCP at 375×812, 768×1024 and 1440×900 for both the intro and the scene. Check that nothing overlaps, the dialog never covers the tree's star on desktop, and the text is readable.
- [ ] **Step 4:** Run the `security-review:security-review` and `design:accessibility-review` skills on the repo and fix any real findings.
- [ ] **Step 5:** Add the README section: copy `recipients.example.json` to `recipients.json`, edit it, run `npm run vault`, commit `src/data/vault.json`, run `npm run build`, and deploy `dist/` to any static host.
- [ ] **Step 6:** Run `npm test && npm run test:e2e && npm run build` and expect everything to pass. Run `grep -c "123456\|Alex" dist -r` and expect only `0` counts (the build uses the example vault, and plaintext must never appear).
- [ ] **Step 7:** Commit with `Harden csp, accessibility and docs`.

---

## Still needed from the author (does not block Tasks 1–11)

Real recipients (names, codes, messages, looks, themes) go into the gitignored `recipients.json`, followed by `npm run vault`. The hosting choice and the sign-off line are also still open; see spec §7.
