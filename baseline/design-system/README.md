# internal-intelligence-agent design system
level: guidelines

Calm and neutral, in black, white and grey, so nothing competes with the answers and the documents. Every system uses this design, and only its name differs.

## Foundation

- **Angular Material**, adjusted through its theme and its supported settings.
- **Light or dark** follows the person's computer.

## Colour

Colour appears only when it means something. These values belong in the theme and nowhere else: components use the theme's names for them, such as `--mat-sys-on-surface`.

| | Light | Dark |
|---|---|---|
| Background | `#ffffff` | `#15181b` |
| Text | `#15181b` | `#e8ebee` |
| Quieter text | `#4a525b` | `#aeb6bf` |
| Borders of controls | `#737c86` | `#87919c` |
| Lines | `#dce0e4` | `#343b42` |
| Main button, with the background colour as its text | `#15181b` | `#e8ebee` |

| Colour | Means | Light | Dark |
|---|---|---|---|
| Blue | a source or a link | `#0a58a6` | `#8cc4ff` |
| Amber | waiting | `#7a4a00` on `#fff0d2` | `#ffd38a` on `#3d2c0b` |
| Green | active | `#0e5a33` on `#ddf3e5` | `#93e0b3` on `#123523` |
| Red | sent back | `#9c1f1a` on `#fce6e4` | `#ffb8b1` on `#481917` |

## Type

- **Public Sans** for all text. Capital I, small l and 1 look clearly different in it, which matters for form numbers.
- **Noto Sans Kannada** for Kannada. Its letters reach deeper, so Kannada gets taller lines: 28 px for text, 24 px for small text and labels, 32 px for titles and 28 px in drop-downs.
- **Fonts come from our own server**, so no employee's browser contacts Google.

## Shape

- Corners: 8 px for buttons and fields, 10 px for cards, 12 px for chat messages, 6 px for status labels.
- Spacing is normal, not dense.

## Voice

Plain and short, for our own texts and for the LLM's answers. A text says what the app knows, what it doesn't know and what to do next. No praise, no jokes, no exclamation marks.

| Situation | What the app says |
|---|---|
| Nothing found, or not allowed | "I couldn't find this in the documents you can read. Try other words, or ask the department that handles it." |
| Two documents disagree | "I'm not sure. The travel policy says 75 euros a night, the sales handbook says 90. Ask Finance which one applies." |
| Something broke | "The answer stopped halfway. Your question is saved, so you can try again." |

## Accessibility

- WCAG 2.2 AA.
- Everything works with the keyboard alone.
- Colour never carries a meaning alone. A word says it too.
- A screen reader reads a reply once it's complete, not word by word.
- Every page is checked at phone width in the longest language.
