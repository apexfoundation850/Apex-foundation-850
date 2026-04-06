# CLAUDE.md

## Project Overview

**Apex Foundation Specialists** — Customer Reference Book web application. This is a single-page HTML kiosk app used by sales teams to showcase completed foundation repair projects to prospective customers. It serves the Florida Panhandle and South Alabama regions.

The entire application lives in one file: `apex_referral_book v 5.html` (~800 lines, ~7 MB due to embedded base64 images).

## Architecture

### Single-File Structure

The app is a self-contained HTML file with no external dependencies, no build tools, and no framework. Everything is inline:

- **Lines 1–240**: CSS (custom properties, component styles, responsive layout)
- **Lines 242–535**: HTML (cover screen, idle overlay, app shell with 6 page sections, modal, footer)
- **Lines 536–801**: JavaScript (data, rendering, navigation, financing calculator, kiosk idle logic)

### CSS Design System

Uses CSS custom properties defined in `:root`:
- Colors: `--red`, `--dark`, `--gray`, `--white`, `--gold` and tag-specific colors
- Layout: `--radius: 14px`, `--ease` cubic-bezier for transitions
- Dark theme throughout (background `#0C0C0C`)

### Application Pages

Six navigation tabs rendered as `<div class="pg">` sections:

| Page | ID | Purpose |
|---|---|---|
| About | `pg-about` | Company story, services offered |
| Our Mission | `pg-mission` | Mission, vision, core values, creed |
| Our Process | `pg-process` | 4-step process (Inspect → Solution → Install → Warranty) |
| Projects | `pg-projects` | Filterable grid of completed customer projects |
| Warranty | `pg-warranty` | Warranty coverage details (lifetime + 5-year) |
| Financing | `pg-financing` | Payment estimator with Upgrade and GoodLeap lenders |

### JavaScript Sections

| Section | Lines | Purpose |
|---|---|---|
| DATA | 537–628 | `PROJECTS` array — each entry has name, location, phone, category, service, investment amount, inspector, crew, problem/solution text, and base64 photo data |
| HELPERS | 629–647 | Tag/class mappings, card graphic configs, currency formatting, PMT calculator |
| RENDER PROJECTS | 649–674 | Builds project card grid with category filtering |
| MODAL | 676–714 | Project detail modal with before/after photos |
| NAVIGATION | 716–736 | Tab switching, filter buttons, mission strip link |
| ENTER | 738–747 | Cover screen entry animation |
| FINANCING CALC | 749–761 | Slider-driven payment estimator for two lenders |
| KIOSK: IDLE RESET | 763–791 | 2-minute idle timer → 30s grace period → auto-return to cover |
| KIOSK: BLOCK NAVIGATION | 793+ | Prevents browser back/refresh in kiosk mode |

### Project Data Schema

Each object in the `PROJECTS` array:
```
{
  id: number,
  name: string,         // Customer first name + last initial
  loc: string,          // City, State
  phone: string,        // Contact number
  cat: string,          // Category for filtering
  svc: string,          // Specific service performed
  inv: number,          // Investment amount in dollars
  inspector: string,    // Inspector name
  crew: string,         // Crew lead name
  prob: string,         // Problem description
  sol: string,          // Solution description
  photos: [{lbl, src}]  // Before/during/after photos (base64 embedded)
}
```

Filter categories: `Foundation Repair`, `Encapsulation`, `PolyLevel`, `Floor Supports`, `Waterproofing`

## Key Conventions

- **No build system** — edit the HTML file directly, open in browser to test
- **No external assets** — all images are base64-encoded inline
- **Kiosk-first design** — built for tablet/display use with idle timeout and navigation blocking
- **Mobile-optimized** — viewport meta tags, touch action handling, `-webkit-overflow-scrolling`
- **CSS class naming** — short abbreviated prefixes (`pg-`, `mv-`, `proc-`, `pcard`, `wcard`, etc.)
- **No semicolons in arrow functions** — JS uses concise style with `const` arrow helpers
- **Versioned filename** — the file is versioned in its name (`v 5`); increment when making major revisions

## Development Workflow

1. Edit `apex_referral_book v 5.html` directly
2. Open in a browser to preview (no server needed — it's a static file)
3. To add a new project: append an object to the `PROJECTS` array (line ~538) following the existing schema
4. To add photos: convert images to base64 data URIs and include in the `photos` array
5. Commit changes to git

## Common Tasks

### Adding a new customer project
Add a new entry to the `PROJECTS` array with all required fields. Photos should be base64-encoded JPEGs embedded as data URIs.

### Modifying financing terms
Update the `updateCalc()` function (line ~750) and the corresponding HTML in the financing section.

### Changing styles
All CSS is in the `<style>` block (lines 11–240). Follow the existing custom property system.

### Updating company info
Company details appear in the About section HTML (~line 296) and the cover screen (~line 244).

## Important Notes

- The file is very large (~7 MB) primarily due to embedded base64 images. When reading, use line ranges rather than loading the entire file.
- The app blocks browser navigation (history pushState loop) for kiosk use — be aware of this when testing.
- The idle timer resets on any touch/click/scroll/mousemove/keydown event.
