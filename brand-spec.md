# Toxica Brand Spec

Source assets inspected:
- `mpji1d8y-Toxica-Full-Logo-Black.png`
- `mpji1d91-Toxica-Full-Logo-No-Background.png`
- `mpji1d93-Toxica-Logo-2.png`

Observed source colors:
- Black: `#000000`
- White: `#FFFFFF`
- Logo wear/noise greys: `#101010`, `#202020`, `#909090`, `#C0C0C0`, `#F0F0F0`

The supplied brand assets are monochrome. The UI keeps the logo system black/white and adds one acid club accent only for calls to action, focus states, and form progress.

```css
:root {
  --bg:      oklch(6% 0 0);
  --surface: oklch(12% 0 0);
  --fg:      oklch(98% 0 0);
  --muted:   oklch(72% 0 0);
  --border:  oklch(28% 0 0);
  --accent:  oklch(82% 0.24 142);

  --font-display: Impact, Haettenschweiler, 'Arial Black', 'Compacta', sans-serif;
  --font-body:    'Arial Narrow', 'Roboto Condensed', 'Helvetica Neue', Arial, sans-serif;
  --font-mono:    'JetBrains Mono', 'IBM Plex Mono', ui-monospace, Menlo, monospace;
}
```

Layout posture:
- Use black as the product canvas and white as the core mark/content color.
- Keep logo treatment large, stark, and imperfect; pair with compressed uppercase type.
- Use thick white/grey rules, stencil-like blocks, and hard rectangular modules.
- Keep radius low: 0-6px for most components; no soft lifestyle cards.
- Use the acid accent sparingly: primary buttons, upload progress, hover/focus, price highlights.
