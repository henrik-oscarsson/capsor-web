# Navy palette

Chosen by Henrik on 2026-12-19 from three mockups. The orange and black palette felt too "in your face"; the aim is a more professional look that still makes a statement. Layout, fonts, copy and logo are unchanged, and so are the CV PDFs.

| Token | Value | Use |
|---|---|---|
| `--navy` | `#16263d` | Hero panel, CTA band, text, header button |
| `--navy-deep` | `#0f1b2c` | Footer, so it stays distinct from the CTA band |
| `--navy-hover` | `#263c5c` | Header button hover |
| `--orange` | `rgb(230, 139, 20)` | Accent only: hero label, rules above the results, underlines, focus outline on navy |
| `--white` | `#fff` | Page background, text and buttons on navy |
| `--cool` | `#f1f4f8` | "How I work" and "Track record" bands |
| `--muted` | `#4d5b6e` | Secondary text on light backgrounds |
| `--rule` | `#d3dbe5` | Rules, header border and card borders |

Footer text is `#a9b5c6`.

Rules:

- Orange never fills an area, and is never a text colour on a light background.
- Every text/background pair meets WCAG AA. Check with `python3 scripts/contrast.py`.
- "days, not weeks." and "Faster teams." are marked with an orange underline.
