# ◈ Form Validator

A sleek, dark-themed registration form with real-time client-side validation. Built with pure HTML, CSS, and vanilla JavaScript — no dependencies.

---

## Features

- **Live validation** — each field is validated as you type and on blur
- **Visual feedback** — green ✓ / red ✕ status icons, colored borders, and glow effects
- **Password strength meter** — 4-segment bar (Weak → Fair → Strong)
- **Confirm password check** — updates dynamically as either password field changes
- **Submit guard** — the button stays disabled until every field passes validation
- **Success screen** — animated confirmation panel after successful submission
- **Reset flow** — "Start over" returns to the blank form with full animation

---

## Fields & Validation Rules

| Field            | Rule |
|------------------|------|
| Full Name        | At least 2 characters |
| Email Address    | Valid `you@domain.com` format |
| Phone Number     | 7–15 digits, optional `+` prefix |
| Role             | Must select an option |
| Password         | 8+ characters, must include letters AND numbers |
| Confirm Password | Must exactly match the Password field |

---

## Password Strength Scoring

The strength bar fills 1–4 segments based on:

| Criterion                        | Segments |
|----------------------------------|----------|
| Length ≥ 8                       | +1 |
| Length ≥ 12                      | +1 |
| Mixed case (upper + lower)       | +1 |
| Contains a number                | +1 |
| Contains a special character     | +1 (capped at 4 total) |

Colors: 🔴 Weak (1) → 🟠 Fair (2) → 🟢 Strong (3–4)

---

## File Structure

```
form-validator/
│
├── form-validator.html   ← Single-file app (HTML + CSS + JS)
└── README.md             ← You are here
```

---

## Usage

Just open `form-validator.html` in any modern browser — no build step, no server, no dependencies.

```bash
# Option 1: Double-click the file in your file explorer

# Option 2: Serve locally with Python
python -m http.server 8080
# Then visit http://localhost:8080/form-validator.html
```

---

## Tech Stack

| Layer      | Details |
|------------|---------|
| HTML       | Semantic structure, accessible labels |
| CSS        | CSS Variables, keyframe animations, grid & flex layout |
| JavaScript | Vanilla ES6+, event-driven validation, no frameworks |
| Fonts      | Google Fonts — DM Serif Display + DM Mono |

---

## Customization

All design tokens live at the top of the `<style>` block as CSS variables:

```css
:root {
  --accent:  #7c6dfa;   /* Primary color (purple) */
  --success: #3dd68c;   /* Valid state (green) */
  --error:   #f05d5e;   /* Invalid state (red) */
  --bg:      #0d0d0f;   /* Page background */
  --surface: #16161a;   /* Card background */
}
```

Change them to instantly retheme the entire form.

To add a new field:
1. Add the HTML field block with a matching `id`
2. Add a validator function in the `validators` object
3. Add hint strings in the `hints` object
4. Register it in the `fields` map

---

## Browser Support

Works in all modern browsers (Chrome, Firefox, Safari, Edge). No polyfills needed.

---

*Built with pure HTML · CSS · JavaScript*
