---
name: Directorio 3D
description: A warm, app-like 3D mall directory where the floor model itself answers the shopper's question.
colors:
  ground: "#fff4e6"
  surface: "#f7ebdd"
  card: "#ffffff"
  line: "#e7dacb"
  ink: "#2b241f"
  ink-soft: "#6f625a"
  signal-orange: "#ff5b2e"
  signal-orange-deep: "#bf3913"
  signal-orange-soft: "#ffe6dc"
  clay-sand: "#e4d0b9"
  clay-dim: "#efe4d6"
  clay-slab: "#fffaf4"
  clay-hall: "#f6e9d9"
  clay-planter: "#e7d6c1"
  sage-foliage: "#9bb58a"
typography:
  display:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "34px"
    fontWeight: 900
    lineHeight: 1.08
    letterSpacing: "-0.01em"
  headline:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "26px"
    fontWeight: 900
    lineHeight: 1.1
  title:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "20px"
    fontWeight: 900
    lineHeight: 1.15
  control:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "19px"
    fontWeight: 800
    lineHeight: 1
  body:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "16px"
    fontWeight: 600
    lineHeight: 1.45
  item:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "15px"
    fontWeight: 800
    lineHeight: 1.15
  label:
    fontFamily: "Nunito, system-ui, sans-serif"
    fontSize: "13px"
    fontWeight: 800
    lineHeight: 1.2
    fontFeature: "tnum"
rounded:
  link: "8px"
  button: "14px"
  row: "16px"
  control: "18px"
  card: "24px"
  stage: "32px"
  pill: "999px"
spacing:
  xs: "8px"
  sm: "12px"
  md: "16px"
  lg: "24px"
components:
  button-floor:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.control}"
    rounded: "{rounded.control}"
    height: "56px"
  button-floor-active:
    backgroundColor: "{colors.signal-orange}"
    textColor: "{colors.card}"
  category-card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.item}"
    rounded: "{rounded.control}"
    padding: "8px 12px 8px 8px"
    height: "60px"
  category-card-selected:
    backgroundColor: "#fffaf7"
    textColor: "{colors.ink}"
  button-primary:
    backgroundColor: "{colors.signal-orange}"
    textColor: "{colors.card}"
    typography: "{typography.control}"
    rounded: "{rounded.button}"
    height: "52px"
    width: "100%"
  button-text:
    textColor: "{colors.signal-orange-deep}"
    rounded: "{rounded.link}"
    padding: "6px 4px"
  lang-toggle:
    backgroundColor: "{colors.surface}"
    textColor: "{colors.ink-soft}"
    rounded: "{rounded.pill}"
    padding: "4px"
  lang-toggle-active:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
  search-input:
    backgroundColor: "{colors.ground}"
    textColor: "{colors.ink}"
    rounded: "{rounded.row}"
    height: "50px"
    padding: "0 14px 0 44px"
  search-input-focus:
    backgroundColor: "{colors.card}"
  result-row:
    textColor: "{colors.ink}"
    rounded: "{rounded.row}"
    padding: "10px"
  result-row-selected:
    backgroundColor: "{colors.signal-orange-soft}"
  results-card:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.card}"
    padding: "16px 8px 8px"
  stage-card:
    backgroundColor: "{colors.card}"
    rounded: "{rounded.stage}"
  detail-card:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    rounded: "{rounded.card}"
    padding: "18px"
    width: "340px"
  name-pill:
    backgroundColor: "{colors.card}"
    textColor: "{colors.ink}"
    typography: "{typography.label}"
    rounded: "{rounded.pill}"
    padding: "5px 10px 5px 7px"
  name-pill-selected:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.card}"
  hint-pill:
    backgroundColor: "{colors.ink}"
    textColor: "{colors.card}"
    rounded: "{rounded.pill}"
    padding: "10px 18px 10px 12px"
---

# Design System: Directorio 3D

## Overview

**Creative North Star: "The Mall That Answers"**

A warm consumer-app world: soft cream ground, white rounded cards that sit on it like trays, warm brown ink, and a single saturated orange that means two things only, "you can press this" and "this is your answer". The 3D floor model is made of warm clay in sand tones. When the shopper chooses a product type, the matching stores spring up out of the clay and turn orange, carrying floating name pills, while everything else settles back into pale warm grey. The model is the search result; the panels around it are the question.

Density is kiosk-generous: large touch targets (56-60px controls), 15-19px heavy labels, plain-language copy, and one question per screen region. Everything is rounded and friendly without becoming a toy: shapes are soft, type is heavy and humanist, colour stays restrained. The world deliberately refuses the dark "smart kiosk" look and the white admin sidebar.

**Key Characteristics:**
- Warm tinted ground with white cards and hairline warm borders; no cold greys anywhere.
- One action colour (Signal Orange) for pressable state and for the answer; nothing else is saturated.
- The model is warm clay: sand stores, cream slabs, never a category rainbow.
- Nunito at heavy weights (800-900) for every label; line icons inside soft tinted circles.
- Spring motion: the answer rise in the model and a spring press on every control.

## Colors

A cream-and-clay palette with warm brown ink and a single hot orange held in reserve.

### Primary
- **Signal Orange** (signal-orange): the one saturated colour. Fills the active floor pill, the selected category's icon circle and ring, the primary "go" button, the icon circle of the detail card and of matching result rows, the dot on every name pill, the focus ring, and the risen stores in the model.
- **Deep Signal** (signal-orange-deep): orange for text on white, where Signal Orange would be too light to read: the "clear filter" text button, the selected category's count, the matching-count number in the stage header.
- **Signal Blush** (signal-orange-soft): the selected result row and text selection.

### Neutral
- **Cream Ground** (ground): page background, list-row hover, search field at rest, round close button.
- **Warm Tray** (surface): soft inset fills: language toggle track, icon circles at rest, the small sample-content pill.
- **Card White** (card): every card and control face; also the text colour on Signal Orange and on Warm Ink.
- **Hairline Clay** (line): 1px borders on cards and controls, 2px search border, scrollbar thumb.
- **Warm Ink** (ink): all primary text and icon strokes; inverted pills (selected name pill, "you are here" pill, hint pill); the 3D "you are here" pin.
- **Soft Ink** (ink-soft): secondary text, counts, metadata, placeholders, the inactive language option.

### Model clay (Three.js scene)
- **Clay Sand** (clay-sand): resting store blocks.
- **Clay Dim** (clay-dim): stores that are faded (non-matching or on another floor) shift to this paler tone as they become transparent.
- **Clay Slab** (clay-slab): floor slabs. **Clay Hall** (clay-hall): the central walkway inlay. **Clay Planter** (clay-planter): planter pots.
- **Sage Foliage** (sage-foliage): planter shrubs only; the one muted non-warm note, decorative, never used for meaning.

### Named Rules
**The One Voice Rule.** Signal Orange appears only on what can be pressed and on the answer that was pressed. Never decorate with it, never introduce a second accent.

**The No Rainbow Rule.** Stores are never colour-coded by category. Category lives in the icon and the label; colour only says "match" or "not a match".

**The Large-White-On-Orange Rule.** White text on Signal Orange (about 3.1:1) is allowed only at 19px weight 800 or larger, or for icon strokes. Smaller orange text on white uses Deep Signal.

## Typography

**Display Font:** Nunito (with system-ui, sans-serif)
**Body Font:** Nunito (same family; weights 500-900 loaded)

**Character:** A rounded humanist sans used heavy. Weight, not size, carries hierarchy: almost every label is 800, headings are 900, and body text never drops below 600 so it reads from a standing distance.

### Hierarchy
- **Display** (900, 34px, 1.08, -0.01em; 28px under 980px): the single question that opens the panel. Balanced wrap.
- **Headline** (900, 26px, 1.1; 22px under 420px): the stage header naming the current floor.
- **Title** (900, 20px, 1.15): the store name in the detail card. The brand wordmark uses 800 at 20px.
- **Control** (800, 19px): floor pills and the primary button.
- **Body** (600, 16px, 1.45): default text, stage subline, search input (700).
- **Item** (800, 15px, 1.15-1.2): category names and result row names. Section heading in the results card is 800 at 17px.
- **Label** (800, 13-14px, tabular numerals): counts, unit numbers, name pills, metadata (metadata at 600, 14px).

### Named Rules
**The Heavy Kiosk Rule.** Interface labels are 800 or heavier; nothing interactive is set lighter than 700.

**The Tabular Count Rule.** Every number that changes with a filter (counts, "4 of 14", unit numbers) uses tabular numerals so it does not jitter.

## Layout

Desktop (the 1440x900 kiosk/pitch view) is a two-column grid: a fixed 400px control column and a fluid stage, 24px outer padding and 24px gutter, full viewport height with no page scroll. The control column stacks with 16px gaps: brand row, question, floor pills (three equal columns, 8px gap), category cards (two columns, 8px gap), and a results card that grows to fill. The stage card holds a header row (floor title left, search field right, capped at 340px or 40%), the 3D canvas filling the rest, a centred hint pill 24px from the bottom, and the detail card docked 20px from the bottom-right.

Spacing steps are 8 / 12 / 16 / 24px. Inner padding of compact items sits at 8-12px; cards at 16-18px.

Responsive: under 980px the grid becomes one column, the stage moves first at 64vh (min 420px) with a 26px radius, the page scrolls, padding and gap drop to 14px, and search goes full width. Under 600px the detail card spans the stage width minus 12px margins and hides its product line. Under 420px category cards go single-column.

## Elevation & Depth

Soft, warm, ambient. Every shadow is tinted with Warm Ink (or Signal Orange for active state), low-opacity, and blurred; surfaces read as white trays resting on cream. Elevation rises with importance and with state: controls barely lift, floating overlays lift most. The 3D scene shares the same light: a warm hemisphere light plus one warm sun casting soft-edged shadows.

### Shadow Vocabulary
- **Rest** (`0 2px 6px #2b241f0f`): floor pills, category cards, results card.
- **Toggle thumb** (`0 2px 6px #2b241f1a`): the active language option; logo tile uses `#2b241f12`.
- **Stage** (`0 2px 6px #2b241f0d, 0 18px 40px #2b241f0f`): the large model card.
- **Name pill** (`0 4px 12px #2b241f24`): floating labels over the model.
- **Overlay** (`0 12px 36px #2b241f2e`): the store detail card.
- **Active glow** (`0 6px 16px #ff5b2e40`): the pressed floor pill.
- **Selected ring** (`0 0 0 1px #ff5b2e, 0 4px 12px #ff5b2e26`): the selected category card, doubling its border.

### Named Rules
**The Warm Shadow Rule.** Shadows are always tinted with Warm Ink or Signal Orange, soft and blurred. No neutral black, no hard offsets.

## Shapes

Generously rounded, tiered by size: 32px for the stage card, 24px for cards and the detail card, 18px for floor and category controls, 16px for result rows and the search field, 14px for the primary button and logo tile, 8px for the text button, full pills for the language toggle, name pills, hint and sample tag, and perfect circles for every icon holder. Borders are 1px Hairline Clay (2px on the search field). The 3D model follows the same language: store blocks, slabs and walkway are extruded rounded rectangles with a small bevel, planters are cylinders topped with spheres.

**The Soft Tray Rule.** Every container is a rounded rectangle or a pill; no sharp corners in the interface or in the model.

## Components

### Buttons
Tactile and springy.
- **Floor pill:** 56px tall, white with hairline border, 18px radius, Control type. Active fills Signal Orange with white text and the active glow.
- **Primary ("go to that floor"):** full width, 52px, Signal Orange, white Control type, 14px radius, no border.
- **Text button ("clear filter"):** no fill, Deep Signal text at 800/14px.
- **Round close:** 44px circle in Cream Ground with an ink line icon.
- **Press feedback:** every pressable carries the press behaviour: on `:active` it scales to 0.96 in 120ms, then springs back over 500ms on `cubic-bezier(.16,1,.3,1)`. Colour and shadow changes run 200ms. Transitions are enabled only after first paint (a ready class added ~300ms after load) so nothing animates on arrival.
- **Focus:** 3px Signal Orange outline at 3px offset on every focusable element.

### Chips (language toggle)
- **Style:** Warm Tray pill track with 4px inset; options 44px tall, 800/14px, Soft Ink.
- **State:** the active option becomes a white thumb with Warm Ink text and the toggle-thumb shadow.

### Category cards (signature control)
- 60px minimum, white, hairline border, 18px radius: a 40px tinted icon circle, the category name, and a tabular count pushed right.
- **Selected:** border and ring in Signal Orange, a faint warm-white face (#fffaf7), icon circle fills Signal Orange with white stroke, count turns Deep Signal.
- **Empty on this floor:** disabled at 45% opacity, flat, no shadow.

### Cards / Containers
- **Results card:** white, 24px radius, hairline border, rest shadow, 16px top / 8px side padding; grows to fill the column.
- **Result row:** 3-column grid (34px icon circle, name, unit), 10px padding, 16px radius. Hover Cream Ground, selected Signal Blush; when a filter is on, icon circles of matching rows fill Signal Orange.
- **Stage card:** white, 32px radius, stage shadow, clips the canvas.
- **Detail card:** white, 24px radius, hairline border, overlay shadow, 18px padding, max 340px wide, docked bottom-right. Enters with a 500ms pop (from 14px lower and 97% scale, fading in).

### Inputs / Fields
- **Search:** 50px tall, 16px radius, 2px Hairline Clay border on Cream Ground, leading 20px line icon in Soft Ink, 700/16px text.
- **Focus:** border turns Signal Orange and the field turns white; no outline ring.

### Name pills and hint (model overlays)
- **Name pill:** white pill, 800/13px ink, leading 8px Signal Orange dot, name-pill shadow, anchored above each risen store and de-overlapped vertically.
- **Selected / "you are here":** inverted to Warm Ink with white text ("you are here" uses a white dot and 14px).
- **Hint pill:** Warm Ink pill with a 28px Signal Orange icon circle; when a filter or selection is active it fades out (300ms) while dropping 12px (500ms, same spring ease).

### Icons
Single-weight line icons on a 24px grid: stroke 1.9, round caps and joins, no fill. Ink by default, white on orange. Always housed in a circle of Warm Tray or Signal Orange.

### The 3D model (signature)
- **Materials:** matte standard materials only. Stores roughness 0.75, slabs 0.9, walkway and foliage 1.0; all transparent-capable so they can fade.
- **Lighting:** hemisphere light (sky `#fff6ee`, ground `#b09a84`, 0.55) and one directional sun (`#fff1e2`, 0.62) from upper left-front, with 2048px soft shadows (radius 6).
- **Floors:** stacked with a fixed gap; floors above the current one are hidden, floors below fade to 16% opacity. The camera glides between floors with exponential easing (rate 7/s).
- **Answer rise:** matching stores lift 1.6 units (the selected store 2.4) on a spring (stiffness 170, damping 15), lerp their colour from Clay Sand to Signal Orange with a faint orange emissive (0.12), and show their name pill. Non-matching stores on the current floor fade to 38% opacity and shift to Clay Dim; stores on other floors sit at 10%.
- **"You are here" pin:** Warm Ink teardrop with a gentle bob and an expanding, fading ground ring (1.4s loop).
- **Reduced motion:** springs, easing, bob and ring are skipped; states snap to their targets. CSS press, hint and card animations are removed.

## Do's and Don'ts

### Do:
- **Do** keep Signal Orange for pressable state and the answer only (The One Voice Rule).
- **Do** set white text on Signal Orange only at 19px/800 or larger; use Deep Signal for smaller orange text on white.
- **Do** build every new container as a white rounded tray on Cream Ground with a 1px Hairline Clay border and the rest shadow.
- **Do** house every icon in a soft circle (Warm Tray at rest, Signal Orange when it is the answer).
- **Do** give every new pressable the spring press (scale 0.96, 120ms in, 500ms out on `cubic-bezier(.16,1,.3,1)`) and the 3px orange focus ring.
- **Do** keep the model in warm clay and let only matches rise and turn orange; respect reduced motion by snapping.
- **Do** use tabular numerals for every count and unit number.

### Don't:
- **Don't** colour stores by category; no rainbow legends.
- **Don't** introduce a dark kiosk theme, neon or game-like glow, or a cold white admin sidebar.
- **Don't** use neutral-black or hard-offset shadows; shadows stay warm and soft.
- **Don't** add a second accent colour; Sage Foliage is planter decoration, not a UI colour.
- **Don't** set interface labels lighter than 700 or introduce a second typeface.

## Estilos formales (Blanco, Negro, Azul)

Cada estilo formal define en `THEMES` el mapa, los colores de la página (`ui`) y los materiales (`m3`). El marco nunca se queda en crema y naranja.

- **Blanco:** maqueta de arquitectura en grises fríos. La selección va en grafito azulado `#2f3e50`.
- **Negro:** carbón neutro, no azul noche. El único acento es dorado mate `#c8a96a`, con texto oscuro encima.
- **Azul:** azules acero claros. La selección va en azul marino `#17407a`.

Reglas: un solo acento por estilo, reservado para selección, filtros y entradas; los locales se distinguen por claridad del mismo tono, no por colores distintos; todo texto cumple 4.5:1.
