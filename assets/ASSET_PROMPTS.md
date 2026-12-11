# Watercolor cutout assets

> **Current set:** the `chN-*.webp` files in this folder were painted from frames of Sajal's own films (Unsettled, Degree, Bithoor, Check, Echo Frames, the Breakdown), using a watercolor filter with background removal. The page loads `.webp` first and falls back to a `.png` of the same name. To replace any painting, drop in a `chN-*.png` (or `.webp`) with the same name.

## Generation prompts (optional alternative)

Save each painting in this folder under the exact filename shown. `index.html` loads them as `assets/chN-bg.png`, `assets/chN-mid.png` and `assets/chN-fg.png`.

**Background removal is optional.**
- If a PNG already has transparency, the page uses its alpha exactly as painted.
- If you save the raw render on cream paper, the page removes the `#E7E7E0` paper itself when the image loads. It removes only paper that touches the image border, so paper-white highlights inside a painting stay opaque.
- Either way, empty margins are trimmed automatically, so every painting stands on the stage at `y = 0`.

**Preview over http, not file://.** Browsers block WebGL from reading local images on `file://` pages. Serve this folder from its parent (`POrtfolio/`):

```
npx serve .
# or
python -m http.server 8080   →  http://localhost:8080/
```

If a file is missing, that layer shows a placeholder painting, and the browser console names the missing file.

---

## Master Style Suffix (already appended to every prompt below)

> Traditional fine-art architectural and editorial watercolor painting on cold-pressed warm cream paper (#E7E7E0), realistic proportions, delicate wet-on-wet pigment washes, subtle granulation and dry-brush detail, muted naturalistic palette, soft feathered hand-painted outer edges, isolated cleanly on a solid uniform #E7E7E0 cream background with generous whitespace around the edges for clean cutout extraction. No cartoon outlines, no digital gradients, no frames, no text, no watermarks.

Suggested aspect ratios: **bg** wide 16:9 or 2:1 · **mid** 3:2 · **fg** 1:1 or 4:5 (subject should touch the lower third so it grounds well).

### Make them read like the reference (pop-up paper cutouts)

The reference scenes are built from **one large painted landscape strip** at the back plus **many small standalone cutouts** at different depths: sheep, cows, a walking figure, heather, grass tussocks. Each looks like a piece of watercolor paper cut out and stood upright on the stage. To get that look, add this **Cutout Suffix** to every `fg` and `prop` prompt (and optionally `mid`):

> The subject stands on a small, thin strip of painted ground (grass, earth or stone, matching the scene) whose bottom edge is cut perfectly straight and horizontal, like a paper cutout standing on a table; the top and side edges are organic and hand-cut, following the painted silhouette, with a few soft white paper-margin edges showing. Single subject, centred, full body visible, nothing cropped.

- **Why the straight bottom edge matters:** the page puts that edge exactly on the ground line and casts the shadow wedge from it. A ragged bottom makes cutouts look like they float.
- **bg strips:** let the left/right ends fade or tear raggedly into paper, and keep the bottom edge straight too.
- **Keep the palette naturalistic and a little muted.** The site lays a light mist over everything at rest; the cursor brushes it away to reveal deeper pigment.

---

## Chapter I: UNSETTLED (Village Yellow → City Red)

**ch1-bg.png — Lucknow city skyline**
Realistic watercolor painting of a wide horizontal slice of Lucknow urban buildings—sandstone Hazratganj facades, apartment rooftops, distant streetlights, and evening haze in muted slate-blue, cool grey, and warm ochre washes, fading softly at the top into #E7E7E0 cream sky. *+ Master Style Suffix*

**ch1-mid.png — Sarso ka khet (mustard field)**
Realistic watercolor painting of a gently sloping Uttar Pradesh yellow mustard field (sarso ka khet) stretching horizontally with delicate golden-yellow and olive-green brushwork, soft earthy ground shadow at the base, feathered naturally into #E7E7E0 cream paper. *+ Master Style Suffix*

**ch1-fg.png — The boy, red rose & balloon**
Realistic watercolor cutout of a young Indian man seen from a quiet three-quarter rear angle in a muted charcoal shirt, with a small street boy beside him extending a single vivid crimson red rose—the only saturated red focal point in the scene—and a faint, delicate red balloon floating slightly above on a thin thread. *+ Master Style Suffix*

## Chapter II: DEGREE (Weight of Expectations)

**ch2-bg.png — Old Lucknow street**
Realistic watercolor painting of historic Lucknow street facades and a soft silhouette of Rumi Darwaza in dusty sepia, warm sandstone, and muted twilight mist. *+ Master Style Suffix*

**ch2-mid.png — The samosa stall**
Realistic watercolor painting of a humble Indian roadside samosa shop with a weathered wooden counter, dark iron kadhai, soft rising steam, and warm amber afternoon light. *+ Master Style Suffix*

**ch2-fg.png — Hostel study desk**
Realistic watercolor cutout of a cluttered college hostel wooden desk with stacked engineering textbooks, scattered handwritten exam sheets, and a warm glowing tungsten desk lamp casting soft ochre light. *+ Master Style Suffix*

## Chapter III: BITHOOR (Stillness & Movement)

**ch3-bg.png — Bithoor Ganga ghats**
Realistic watercolor painting of historic sandstone steps and quiet riverside temple domes along the Ganga at Bithoor in misty cerulean, dusty slate, and warm stone washes. *+ Master Style Suffix*

**ch3-mid.png — Calm river horizon**
Realistic watercolor strip of calm river water with pale reflections of morning clouds and distant riverbank fog, feathering smoothly into #E7E7E0 paper. *+ Master Style Suffix*

**ch3-fg.png — Moored wooden boat**
Realistic watercolor cutout of a weathered traditional wooden rowboat resting at the edge of stone ghat steps with delicate rippling shadow underneath. *+ Master Style Suffix*

## Chapter IV: ECHO FRAMES & CHECK (Silence & Subtext)

**ch4-bg.png — Quiet twilight window**
Realistic watercolor wash of an understated moody interior window at dusk with soft indigo-grey curtain shadows and pale evening light. *+ Master Style Suffix*

**ch4-mid.png — Chessboard mid-match**
Realistic watercolor cutout of a wooden chessboard viewed from a slight 45° angle with carved wooden king and knight pieces mid-game casting crisp diagonal shadows. *+ Master Style Suffix*

**ch4-fg.png — Candle & forgotten toy**
Realistic watercolor cutout of a half-melted cream wax candle with a soft warm amber flame beside a small weathered childhood wooden toy horse. *+ Master Style Suffix*

## Chapter V: ARCHITECTURE & CODE (Engineering & Systems)

**ch5-bg.png — Stone viaduct bridge**
Realistic watercolor painting of a grand multi-arch stone railway viaduct stretching across a misty valley, painted in cool slate grey, raw umber, and pale misty blue. *+ Master Style Suffix*

**ch5-mid.png — Modern city structures**
Realistic watercolor silhouette of clean contemporary glass-and-concrete buildings emerging softly through pale morning fog—representing scalable cloud architecture in an understated fine-art aesthetic. *+ Master Style Suffix*

**ch5-fg.png — Cinema camera & laptop**
Realistic watercolor cutout of a matte-black cinema camera on a tripod resting beside a minimal open laptop on a wooden studio table—visually uniting filmmaking and full-stack engineering. *+ Master Style Suffix*

---

## Optional props (small standalone cutouts, like the reference's sheep, cows and heather)

These are optional. If a prop file is present, it appears in the scene at its own depth with its own shadow. If it is missing, it is skipped silently (no placeholder). Append the **Master Style Suffix** and the **Cutout Suffix** to each prompt below. Suggested aspect ratio is 1:1 or 4:3, with the subject small and centred.

| File | Prompt (subject) |
|---|---|
| `ch1-prop1.png` | A small clump of flowering yellow mustard plants with a few olive-green leaves. |
| `ch1-prop2.png` | A grey Indian water buffalo grazing, seen side-on, head lowered to the grass. |
| `ch1-prop3.png` | A slender old city street lamp post with a warm amber lamp. |
| `ch2-prop1.png` | A weathered cycle rickshaw parked side-on with a faded canopy. |
| `ch2-prop2.png` | A low wooden stool holding a dented steel chai kettle and two small glass cups. |
| `ch3-prop1.png` | A row of small clay diyas with marigold petals on a single stone ghat step. |
| `ch3-prop2.png` | A white Indian cow resting on the ground, legs folded, seen three-quarter. |
| `ch4-prop1.png` | A modern smartphone mounted on a small mini tripod, filming. |
| `ch4-prop2.png` | A fallen wooden chess knight and pawn lying on their sides. |
| `ch5-prop1.png` | A tussock of wild moorland grass with rust-orange and olive-green blades. |
| `ch5-prop2.png` | A wooden folding director's chair with a canvas seat. |
