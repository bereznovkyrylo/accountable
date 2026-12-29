---
name: ascii-ui
description: The look of the Accountable frontend, a retro ASCII terminal UI with a phosphor CRT palette in light and dark mode. Use for any UI work in `frontend/`, such as pages, components, styles, fonts, colors, tables, charts, copy and labels.
---

# ASCII terminal UI

The app looks like a good terminal program. The look must be sharp, modern and professional, not a joke. All text is monospace. Small controls use plain ASCII characters (`[ ] ( ) # . * > + - |`). Do not use emoji, icon fonts or Unicode box-drawing characters.

## Font

Use **JetBrains Mono** for all text. Add this to `<head>` in `frontend/index.html`, one time:

```html
<link rel="preconnect" href="https://fonts.googleapis.com" />
<link rel="preconnect" href="https://fonts.gstatic.com" crossorigin />
<link href="https://fonts.googleapis.com/css2?family=JetBrains+Mono:wght@400;700&display=swap" rel="stylesheet" />
```

```css
:root {
  --font-ui: "JetBrains Mono", ui-monospace, monospace;
}

html, body, button, input, select, textarea {
  font-family: var(--font-ui);
}
```

- Use weight 400 and 700 only. No italic.
- Sizes: 14px tables, 16px body, 20px page titles.
- Use `var(--font-ui)` in chart and table library options.

## Colors

Put each color in a CSS variable. Change the set with `prefers-color-scheme`. Each text color has contrast of 4.5:1 or more on the page and panel colors of its mode.

| Role | Dark | Light |
|---|---|---|
| Page | `#0A0F0B` | `#F2F0E6` |
| Panel | `#0F1711` | `#FFFFFF` |
| Text | `#B6F2C2` | `#10301A` |
| Dim text, lines | `#6B9C77` | `#4F6B57` |
| Primary: Green | `#33FF77` | `#0B7A3B` |
| Secondary: Amber | `#FFB000` | `#9A5A00` |
| Tertiary: Cyan | `#2EE6E6` | `#00707A` |
| Information: Magenta | `#FF6AD5` | `#A3237E` |
| Alert, error: Red | `#FF5C5C` | `#C0262D` |

- For three items together (stages, chart series), use Green, Amber, Cyan. Add Magenta, then Red.
- Color is on the text and lines. Selected items and primary buttons use inverted colors: accent as background, page color as text.
- Dark mode only: headings can have a small glow (`text-shadow: 0 0 6px`). Do not use other shadows, gradients or rounded corners.

## Build

Use libraries for tables, charts and drag-and-drop (see `docs/TECH_STACK.md`). Style them to match this look: monospace font, palette colors, square corners, 1px dashed or solid lines in the dim color.

- Draw panel and table frames with CSS borders. Do not build frames from text characters, because they break when the data or window size changes.
- Use text characters for small items only:
  - Buttons: `[ Save ]`. Primary button is inverted.
  - Checkbox: `[x]` `[ ]`. Radio: `(*)` `( )`.
  - Input: `>` before the field.
  - Status: `[ OK ]` green, `[WAIT]` amber, `[FAIL]` red.
  - Progress: `[########......] 57%`.
  - Empty state: `-- no leads yet --` in dim color.
  - Page title: upper case with prompt, such as `> PIPELINE`.
- Charts (line, bar, funnel): use the chart library. Use palette colors, monospace labels and no rounded shapes. Do not make charts from text.
- Use real `<button>`, `<input>`, `<table>` and `<label>` elements. Add `aria-hidden="true"` to decorative characters.
- Right-align numbers and money.
- Never cut money or numbers. Long names can end in `...`.
- Show focus clearly: inverted colors or a `>` mark.

## Motion

The caret blink, the spinner (`| / - \`) and the glow must stop when the user sets `prefers-reduced-motion: reduce`.

## Tone

Plain business English. Short labels. No jargon, no exclamation marks. Show money with its currency, for example `USD 48,000`. Use US dollars only. Do not use LLM phrases like "It's not X. It's Y."

## Check

After UI changes, open the app in a browser in light and dark mode. Make sure that:

- DevTools (Computed > Rendered Fonts) shows JetBrains Mono.
- Text is readable and lines are straight at all window sizes.
- No emoji, icons or box-drawing characters are in the UI.
