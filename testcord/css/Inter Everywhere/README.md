# Inter Everywhere

Forces the Inter typeface on the whole client — messages, inputs, code blocks and pseudo-elements.

<img src="https://github.com/rainmuststay/The-Rain-Repo/raw/main/media/preview/inter-everywhere-preview.png" width="640" alt="Inter Everywhere preview">

---

## What the CSS does

- **Loads Inter** — imports the variable font (weights 100–900, regular + italic) from Google Fonts.
- **Overrides Discord's font variables** — `--font`, `--font-primary`, `--font-display`, `--font-headline` and `--font-code` all point to Inter.
- **Covers everything** — `font-family: 'Inter'` is applied to every element, `::before` and `::after`, so nothing falls back to the default font.

---

## Import

```text
@import url("https://raw.githubusercontent.com/rainmuststay/The-Rain-Repo/main/testcord/css/Inter%20Everywhere/Inter%20Everywhere.css");
```

---

**Author:** RainMuSt8 (`rainmuststay`) — `v1.0.1`  
Built with help from OpenCode AI.

---

**Release:** [v1.0.1](https://github.com/rainmuststay/The-Rain-Repo/releases/tag/inter-everywhere-v1.0.1)
