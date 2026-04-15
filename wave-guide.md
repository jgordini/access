# Using WAVE Results to Fix Accessibility Errors

## The CSV

`wave-results.csv` contains one row per UAB IT page with counts from the [WAVE accessibility checker](https://wave.webaim.org). Each column:

| Column | What it means |
| :--- | :--- |
| **AIM Score** | 0–10 overall accessibility score. Below 9 needs attention. |
| **Errors** | Hard failures — must fix. Broken for assistive technology users. |
| **Contrast Errors** | Text/background color combinations that fail WCAG contrast ratios. |
| **Alerts** | Likely problems — review and fix if applicable. |
| **Features** | Positive accessibility elements already in place. |
| **Structural Elements** | Headings, lists, landmarks — more is generally better. |
| **ARIA** | ARIA roles and attributes in use. |

## Priority Order

Sort the CSV by these columns in order:

1. **Contrast Errors** (descending) — hardest to miss, easiest to verify
2. **Errors** (descending) — must-fix WCAG failures
3. **AIM Score** (ascending) — lowest score = most work needed

Current pages that need the most attention:

| Page | AIM Score | Errors | Contrast Errors |
| :--- | :--- | :--- | :--- |
| remote-work | 7.5 | 15 | 0 |
| microsoft | 7.2 | 14 | 1 |
| tech-solutions | 7.5 | 12 | 0 |
| esignature | 8.2 | 4 | 3 |
| adobe | 8.2 | 4 | 1 |

## Fixing Errors

### 1. Open the WAVE report for the page

Paste the URL from the CSV into `https://wave.webaim.org/report#PAGE_URL` or visit:

```
https://wave.webaim.org/report#https://www.uab.edu/it/home/tech-solutions/microsoft
```

### 2. Common error types and fixes

**Empty form label** (`label_empty`)
- Find `<label>` tags with no text content
- Add descriptive text or use `aria-label` on the input instead

**Empty heading** (`heading_empty`)
- Find `<h1>`–`<h6>` tags with no text content
- Add text or remove the tag entirely

**Empty button** (`button_empty`)
- Buttons with no label (often icon-only buttons)
- Add `aria-label="Description"` or visible text inside the button

**Empty link** (`link_empty`)
- `<a>` tags with no text and no `aria-label`
- Add descriptive `aria-label` or inner text

**Missing alt text** (`img_alt_missing`)
- `<img>` tags without `alt` attribute
- Add `alt="description"` or `alt=""` for decorative images

### 3. Fixing contrast errors

Use the WAVE contrast checker or a tool like [Colour Contrast Analyser](https://www.tpgi.com/color-contrast-checker/) to identify failing text/background pairs. Target:

- **4.5:1** minimum for normal text (WCAG AA)
- **3:1** minimum for large text (18pt+ or 14pt bold)

### 4. Reviewing alerts

Alerts are not automatic failures but should be reviewed:

| Alert | What to check |
| :--- | :--- |
| `h1_missing` | Every page should have exactly one `<h1>` |
| `heading_skipped` | Don't jump from `<h2>` to `<h4>` — keep heading levels sequential |
| `link_redundant` | Multiple adjacent links going to the same URL — consolidate |
| `text_small` | Text under 10px — increase font size |
| `table_layout` | Tables used for layout instead of data — refactor to CSS |

## Re-running WAVE

After making fixes, re-run the API to update the CSV:

```
https://wave.webaim.org/api/request?key=API_KEY&url=PAGE_URL&reporttype=2
```

Each API call costs 1 credit. The current key has credits tracked in the `Credits Remaining` column of the last row.

## WCAG Reference

- [WCAG 2.1 Quick Reference](https://www.w3.org/WAI/WCAG21/quickref/)
- [WAVE Documentation](https://wave.webaim.org/help)
