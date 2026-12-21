# Watercolor Walking Archway Scene — Reusable Production Playbook

This guide captures every artistic, technical, and performance lesson learned while building the **5-Pass Watercolor Archway Studio & Pinned Horizon Tunnel** (`index.html`). Use it as a checklist whenever you want to build a new walking tunnel in a different biome or art style (e.g., autumn maple lane, sakura avenue, bamboo grove, snowy pine arch, or underwater kelp tunnel).

---

## 1. The Core Philosophy: Analyze First, Animate Second

The biggest trap in 2.5D illustrated scenes is treating a finished painting like a PNG cutout and sweeping a generic wipe over it. That always looks like a **sticker being unmasked**.

Real watercolor builds up in **distinct physical passes**—water blooms, directional brushstrokes, pigment pooling, and pen work. The winning workflow flips the order:

1. **Analyze the artwork's physical paint order** (underwash, darker striations, puddle blooms, dark moss/glazes, ink).
2. **Generate or extract separated paint passes** locked to the exact same registration on pure solid `#FFFFFF`.
3. **Animate each pass with matching physics** inside GLSL over a **screen-locked** procedural paper substrate.
4. **Anchor every plane geometrically** so roots, shadows, tufts, pathway, and horizon behave as one connected world.

---

## 2. The Complete 8-Asset Recipe

Every scene uses **8 assets** (all auto-matched by filename keyword when dragged into the dropzone):

| Slot | Filename Keyword(s) | Aspect | Role | Animation Physics |
| :--- | :--- | :--- | :--- | :--- |
| **0** | `center`, `horizon`, `vanishing` | `16:9` | Pinned distant archway & glowing opening (`z = -42`) | Radial wet-on-wet intro bloom from clearing center |
| **0B** | `pathway`, `path`, `ground`, `meadow`, `tile` | `1:1` | **Orthographic top-down** seamless floor & side meadow | Scrolls 1:1 with trunks, max anisotropic filtering |
| **0C** | `tuft`, `grass`, `sprite`, `weed`, `foreground` | `1:1` | 4–6 isolated root-base flora/pebble clusters | Auto-sliced, trimmed to soil line, gentle tip sway |
| **2A** | `light`, `underwash`, `base`, `trunk`, `2a` | `16:9` | Pale transparent first trunk & branch wash | Smooth Geodesic BFS root-to-tip sweep + wet rim |
| **2B** | `dark`, `glaze`, `bark`, `2b` | `16:9` | Darker bark striations & wood grain shading | Delayed BFS sweep + fibrous directional noise |
| **3** | `canopy`, `bloom`, `leaf`, `foliage` | `16:9` | Loose foliage/blossom watercolor puddles only | 8 staggered radial wet-on-wet expanding blooms |
| **4** | `moss`, `shadow`, `accent` | `16:9` | Deep crevices, moss strips & cool shadow pockets | Slow capillary seepage, pigment-aware glazing |
| **1** | `ink`, `contour`, `line` | `16:9` | Delicate irregular pen-and-ink outlines & twigs | Crisp dilated BFS draw (`Ink Last` or `Ink First`) |

> **Why split the trunks into 2A + 2B?** A single brown trunk layer flattens the painting and pops in too abruptly. Splitting into a **light underwash (2A)** followed by **darker bark strokes (2B)** adds immediate hand-painted depth as the second glaze drags over the damp first wash.

---

## 3. Generating & Separating Artwork with Gemini

### Golden Rules for All Generations
* **Pure Flat `#FFFFFF` Background:** Always forbid paper texture, parchment tint, drop shadows, or gradients in the background. Paper texture belongs *only* in the WebGL screen-space shader—if texture is baked into the image, it slides around with the trees and screams "cutout."
* **Prevent Alignment Drift (Star Topology):** Always start a **fresh generation** referencing the original **Master Archway** for `Pass 1`, `Pass 2 (Full Trunk)`, `Pass 3`, and `Pass 4`. Never chain edits `Master` $\rightarrow$ `Pass 1` $\rightarrow$ `Pass 2` $\rightarrow$ `Pass 3` or the branches will drift.
* **Branch `2A` and `2B` from `Pass 2`:** Generate both `2A` and `2B` fresh from the isolated `Full Trunk Wash (Pass 2)` so the bark striations register pixel-for-pixel onto the underwash.
* **Verify Registration Immediately:** Before opening the app, stack your separated layers in Photoshop/Figma/Preview using **Multiply** blend mode—they should reconstruct the original master painting seamlessly.

---

### Step 0: Master Archway Concept (`16:9`)
> A storybook hand-painted watercolor and fine pen-and-ink illustration of two **[BIOME/SPECIES]** trees framing a wide open archway from the left and right edges of a 16:9 canvas, their branches curving overhead to meet and overlap loosely near the top center. Crisp flared roots sit near the bottom edge at the same horizontal level on both sides. Transparent layered washes of **[LIGHT TRUNK COLOR]** and **[DARK TRUNK COLOR]** bark, **[MOSS/ACCENT COLOR]**, and loose wet-on-wet **[CANOPY PALETTE]** foliage washes with delicate, broken dark sepia ink contour lines and tiny twigs. No ground plane, no grass horizon, no sky, no cast shadows. Place cleanly on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture. Leave the central walking opening completely pure white.

### Step 1: Separated Paint Passes (Run Each Fresh in `16:9`)

**Pass 1 — Pen-and-Ink Contours** *(Reference: Master Archway)*
> Using the exact composition, scale, proportions, and alignment of the reference image, extract **only** the delicate, irregular dark pen-and-ink outlines of the tree trunks, roots, arching branches, and fine twigs. Completely remove all watercolor paint, wood washes, moss, and foliage washes. Place the isolated ink linework on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture. Do not shift, crop, or redraw the branch positions.

**Pass 2 — Intermediate Full Trunk Wash** *(Reference: Master Archway)*
> Using the exact composition, scale, proportions, and alignment of the reference image, isolate **only** the transparent watercolor washes of the left and right trunks and arching branches. Completely remove all dark pen-and-ink outlines, all canopy foliage washes, and the darkest accent crevices. Keep the edges soft and hand-painted on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture. Do not shift, crop, or alter the branch shapes.

**Pass 2A — Light Trunk Underwash** *(Reference: Pass 2 Full Trunk Wash)*
> Using the exact composition, scale, proportions, and alignment of the reference image, isolate **only** the very light, pale, transparent **[LIGHT TRUNK COLOR]** watercolor underwash of the left and right tree trunks and arching branches. Completely remove all darker strokes, striations, and medium-dark shading, leaving a soft, watery, pale translucent first wash in the exact same tree silhouette. Place on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture. Do not shift, crop, or alter the branch shapes.

**Pass 2B — Dark Trunk Glaze** *(Reference: Pass 2 Full Trunk Wash)*
> Using the exact composition, scale, proportions, and alignment of the reference image, isolate **only** the darker **[DARK TRUNK COLOR]** watercolor brushstrokes, bark striations, and wood grain shading on the left and right trunks and arching branches. Completely remove the pale light underwash, leaving pure white where only light paint existed. Keep the darker strokes organic and hand-painted on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture. Do not shift, crop, or alter the branch shapes.

**Pass 3 — Canopy Watercolor Blooms** *(Reference: Master Archway)*
> Using the exact composition, scale, proportions, and alignment of the reference image, isolate **only** the loose, transparent wet-on-wet watercolor foliage washes—the **[CANOPY PALETTE]** patches across the top arch and sides. Completely remove all tree trunks, roots, branches, twigs, and dark ink lines, leaving clean pure white (`#FFFFFF`) where the wood used to be. Place on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture. Do not shift or resize any leaf clusters.

**Pass 4 — Moss & Deep Shadow Accents** *(Reference: Master Archway)*
> Using the exact composition, scale, proportions, and alignment of the reference image, isolate **only** the darkest watercolor accent glazes: the **[MOSS/ACCENT COLOR]** along inner branch edges, the deep shadow strokes in the bark crevices, and the cool deep **[CANOPY SHADOW COLOR]** pockets in the foliage. Completely remove the lighter base washes, pale highlights, and ink outlines. Place these isolated dark pigment accents on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture.

*(Tip: If Pass 4 comes out noisy for a simpler style, skip uploading it or turn its visibility off—4 passes still look rich.)*

---

### Step 2: Pinned Vanishing-Point Horizon (`center.png`, `16:9`)
> A storybook hand-painted watercolor illustration showing a small, distant series of receding **[BIOME/SPECIES]** tree archways leading to a bright sunlit clearing, centered in the lower-middle third of a 16:9 canvas with generous pure white margin all around it. Palette must be cooler, softer, and more muted than the foreground trees (**[COOL HAZY TRUNK COLOR]** and **[MUTED DISTANT CANOPY COLOR]**) with delicate minimal ink lines to convey atmospheric distance. Open floor between the trunks and the sunlit doorway must remain unpainted pure white. Place on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture.

### Step 3: Orthographic Top-Down Seamless Pathway (`pathway.png`, `1:1`)
> **Lesson learned:** Never use a pre-perspective ground image. Unwarping a narrow bottom strip stretches blurry pixels and smears pebbles up close. Always generate a **strictly flat, straight-down orthographic tile**.

> A 1:1 square, strictly flat orthographic top-down (bird's-eye view, zero perspective) hand-painted watercolor seamless repeating tile of a forest floor path matching the storybook style and palette of the reference archway. Down the vertical center runs an organic **[PATH SURFACE COLOR]** dirt path (occupying roughly the middle 50% width) with delicate hand-inked pebbles and irregular watercolor wash puddles. Both the left 25% and right 25% flanks are lush **[GROUND COVER / MEADOW COLOR]** with soft layered washes and small ink tufts bordering the path edges. Must tile seamlessly vertically from top edge to bottom edge. Flat even lighting, no shadows from trees, no vanishing point, no border frame.

### Step 4: Root Grass Tufts Sprite Sheet (`tufts.png`, `1:1`)
> **Lesson learned:** Request **4–5 well-spaced, compact clusters** with flat soil bottoms—avoid wide connected horizontal strips across the bottom of the sheet so each tuft trims cleanly to its own ground baseline.

> A 1:1 square sprite sheet containing 5 separate, compact, well-spaced watercolor and fine ink clusters of **[GROUND FLORA: grass tufts, ferns, fallen leaves, moss, and small pebbles]** designed to sit at the base of tree roots. Match the exact palette of the pathway (**[GROUND COVER COLOR]**, **[PATH PEBBLE COLOR]**, delicate sepia ink outlines). Each cluster must have a relatively flat bottom baseline and generous pure white space separating it from every other cluster. Place on a completely flat, pure solid white (`#FFFFFF`) background with no paper texture.

---

## 4. Key Rendering & Shader Lessons (Why It Works)

### Seamless Procedural Paper (Zero Tiled Blotches)
* Never sample a small repeating canvas image for paper grain—even subtle edges form visible tiled squares behind transparent washes.
* Use screen-locked procedural GLSL noise (`sampleScreenPaper(gl_FragCoord.xy, ...)`) combining multi-octave cold-press tooth and crossed cotton fiber grain at ~2.5% contrast. Because it's tied to `gl_FragCoord`, the artwork always feels stained *into* a single stationary sheet of paper.

### JPEG White-Point Cleanup (`cleanWhite`)
* JPEGs introduce compression noise (`#FAF8F6`–`#FEFEFE`) in white backgrounds that stacks darkly under Multiply blending.
* Use luminance + low-saturation thresholding (`smoothstep(0.91, 0.98, lum) * (1.0 - smoothstep(0.03, 0.12, sat))`) to snap near-white pixels cleanly to pure `1.0`.

### Geodesic (BFS) Flow Map vs. Linear Wipes
* Downsample `2A. Light Trunk` and `1. Pen-and-Ink` to `$256 \times 144$` and run an 8-connected multi-source **Breadth-First Search (BFS)** starting from the bottom root band across painted pixels (`lum < 236`).
* Apply `dilateRadius = 1` on `trunkLight` and `dilateRadius = 2` on `ink` so broken pen lines stay connected during traversal.
* Result: Paint flows physically up the roots, splits accurately at every fork, and finishes at the arching tips. (Toggle **View Geodesic Flow Map** anytime to verify!)

### Luminous Glaze vs. Pure Multiply (Anti-Crush Blending)
* Pure Multiply turns `2A * 2B * 4 * Ink` into crushed black bark that swallows the ink linework.
* **Luminous Glaze** solves this cleanly:
  * **Passes 2A & 3:** Standard Multiply onto paper (preserves airy translucency).
  * **Pass 2B (Dark Glaze):** Darken-weighted blend (`mix(min(base, darkCol), base * darkCol, 0.28)`).
  * **Pass 4 (Moss & Shadows):** Pigment-aware check detects greenish moss (`isMoss`) and glazes it over bark instead of multiplying black; dark crevices use Darken-weighted blending.
  * **Shadow-Floor Lift:** Gently lifts extreme dark values toward `vec3(0.24, 0.20, 0.16)` right before drawing **warm sepia ink** (`#2B211A`) on top.
  * **Default Opacities:** `2A = 95%`, `2B = 72%`, `3 = 95%`, `4 = 48%`, `1 = 85%`.

---

## 5. Grounding, Layering & Seamlessness Fixes

Every single visual flaw we hit in screenshots came down to one of these 5 fixes:

1. **Eliminating 1px White Cutout Halos:**
   Hard alpha `discard` cutouts create glowing white fringes where front branches overlap back trees. Switch to `transparent: true`, `depthWrite: false`, dynamic back-to-front `renderOrder` sorting, and soft edge alpha (`smoothstep(0.025, 0.16, totalDensity)`).

2. **Eliminating Floating Tree Roots:**
   * **Zero** random `position.y` offsets and **zero** `rotation.z` tilt (tilting lifts one root foot off the floor!).
   * Measure `leftRootV`, `rightRootV`, `leftRootU`, and `rightRootU` automatically from `trunkLight`, anchor to `GROUND_Y` (`-2.92`), and seat trunks slightly into the turf (`-0.05`).
   * Pair each left and right foot with its own damp watercolor **contact shadow** plane on `GROUND_Y`.

3. **Keeping the Ground Floor Sharp (Zero Grazing-Angle Blur):**
   * Enable `tex.anisotropy = renderer.capabilities.getMaxAnisotropy()` with `LinearMipmapLinearFilter` on the top-down pathway texture—otherwise mipmaps blur pebbles into smudges right in front of the camera.
   * Triangle-mirror **only** the outer meadow flanks (`rawU < 0` or `rawU > 1`) so lush ground stretches past the outer trunks without duplicating the center dirt path sideways.
   * Auto-detect vertical wrap seams on upload (`avgDiff > 10.0`) and cross-fade a shifted seam band.

4. **Stopping Grass Tufts from Overlaying Bark or Floating:**
   * Key out white backgrounds with de-multiplication clamped at `0.32`, locking dark ink opaque and tinting soft fringes muted olive so blades never glow over dark bark.
   * Split ultra-wide multi-clump rows (`$aspect > 2.3$`) at their lowest ink valley, tightly crop bottom empty air (ignoring stray specks), and measure `soilAnchorV` so wind sway freezes at the ground line.
   * **Default to `Behind Trunk` `renderOrder` (`baseOrder - 1`)** with inward `Tuft Root Inset` (`0.48`). Tufts peek naturally from behind the inner root shoulders instead of drawing awkwardly across the front of a trunk.

5. **Erasing the Horizon & Clearing Seams (`center.png`):**
   * **Trees $\rightarrow$ Horizon:** Three-part bridge: (a) aerial-perspective hue-shift moves distant warm browns into `center.png`'s cooler sage-olive ramp instead of fading to white, (b) gentle radial warm-up nudges *only* `center.png`'s outermost trunks, and (c) tight spawn emergence fade (`uSpawnAlpha`).
   * **Pathway $\rightarrow$ Horizon:** Lock ground seam fading directly to **world Z** (`z = -42.0`), *not* camera-relative fog depth, and remove vertical `mouseY` parallax on `horizonMesh` so no gap ever opens under the horizon roots.
   * **Filling `center.png`'s White Floor:** Auto-measure `center.png`'s baseline & outer trunk span (`measureHorizonMetrics`), then paint a perspective-tapering **Clearing Path Continuation** + hazy meadow shoulders + subtle root shadows *strictly* onto `center.png`'s unpainted white paper pixels (`whitePaperMask`), using the **exact same bridge RGB values** as the scrolling floor at `z = -42.0`.

---

## 6. Performance & Thermal Checklist

To keep laptops cool and mobile devices responsive without sacrificing watercolor craft:

* **Frame Rate Cap:** Throttle `animate()` to `TARGET_FPS = 30` (uncapped 120 FPS ProMotion loops burn GPU heat needlessly on painterly scenes).
* **Lighter WebGL Context:** `powerPreference: 'low-power'`, `antialias: false`, and `renderer.setPixelRatio(1)` (cuts pixel fill rate by `$4\times$` on Retina displays).
* **Default Idle Walk Off:** Set `autoWalk: false` on load so the GPU isn't pushed continuously until the user walks or toggles Auto-Walk.
* **Local Dev Option:** If iterating heavily on shaders/timing, move the 8 final images into a local `public/` folder with relative URLs so you never have to drag-and-drop 8 files after every refresh.

---

## 7. Quick Checklist When Reskinning for a New Biome

When you swap in a completely new theme (e.g., **Autumn Maple**, **Cherry Blossom**, **Snowy Pine**), adjust only these 5 spots in `index.html`:

1. **Canopy Bloom Centers (`blooms[8]` in `ARCH_FRAGMENT_SHADER`):** Move the 8 UV coordinates to sit centered inside your new archway's main foliage/blossom clusters so puddles radiate naturally from each cluster core.
2. **Moss / Accent Detection (`isMoss` in `ARCH_FRAGMENT_SHADER`):** Update the pigment check if your `Pass 4` accent isn't olive green (e.g., detect warm amber/gold highlights for autumn, or rosy petals for sakura).
3. **Aerial-Perspective Ramp (`sageShadow`, `sageMid`, `sageLight`):** Sample the 3 tones (dark bark, mid foliage, light haze) straight from your new `center.png` so distant passage trees hue-shift smoothly into the new horizon.
4. **Pathway-to-Clearing Bridge Colors (`bridgeDirtRGB`, `bridgeMeadowRGB` & `targetDirt`, `targetMeadow`):** Match these pairs *identically* between `HORIZON_FRAGMENT_SHADER` and `GROUND_FRAGMENT_SHADER` to reflect your new path (e.g., petal-strewn stone, mossy boardwalk, or snow track).
5. **Alignment Calibration in UI:** Drop all 8 files into the Studio dropzone, verify roots with **View Geodesic Flow Map**, then dial in **Horizon Scale**, **Path Width**, **Clearing Depth**, **Tuft Root Inset**, and **Per-Layer Opacities** live—and hardcode those final tuned defaults into `state`!