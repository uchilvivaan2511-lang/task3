# Hearth Coffee components

A button, a text input and a card. Every colour, space and font size comes from one file, `tokens.css`, so the look can be changed in one place.

## Use it

Link tokens first, then components:

```html
<link rel="stylesheet" href="tokens.css">
<link rel="stylesheet" href="components.css">
```

Open `index.html` to see every component in every state.

## Components

**Button** is for the one action you want someone to take.
```html
<button class="btn" type="button">Order now</button>
```
States: normal, hover, active, `disabled`, and a focus ring you see when you press Tab.

**Text input** is a label and a field. Add `field--error` and a `field-message` to show a problem.
```html
<label class="label" for="email">Email</label>
<input class="field field--error" id="email" type="email" placeholder="you@example.com"
       aria-invalid="true" aria-describedby="email-msg">
<p class="field-message" id="email-msg">Email needs to look like name@example.com</p>
```
Keep a `placeholder` on every field, because the "filled" look depends on it. The message stays hidden until the field has `field--error`.

**Card** holds an image area, a heading, a line of text and a button. The button is the normal `.btn`.
```html
<article class="card">
  <div class="card__image" role="img" aria-label="Describe the photo"></div>
  <div class="card__body">
    <h3 class="card__title">House Blend</h3>
    <p class="card__text">Medium roast, toasted nut and cocoa.</p>
    <button class="btn" type="button">Add to order</button>
  </div>
</article>
```

## Tokens

| Group | Names |
|---|---|
| Core colours | `--ink`, `--paper`, `--brand`, `--error` |
| Worked out from those | `--brand-hover`, `--brand-active`, `--brand-tint`, `--brand-wash`, `--error-tint`, `--surface`, `--line`, `--muted`, `--disabled-bg`, `--disabled-text`, `--on-brand`, `--focus` |
| Depth | `--shadow-sm`, `--shadow-md` |
| Spacing | `--space-1` to `--space-5` |
| Type | `--font`, `--font-display`, `--text-sm`, `--text-md`, `--text-lg`, `--text-xl`, `--weight-bold`, `--leading` |
| Shape | `--radius`, `--border-width`, `--ring-width`, `--ring-offset`, `--lift`, `--speed` |

## Re-brand it

Open `tokens.css`, change one line, save and reload:

```css
--brand: #2e7d4f;
```

The button, the focus colour on inputs, and the card image tint all follow, because the hover, pressed and tint colours are worked out from `--brand`. No component file needs to change. The demo page also has four brand-colour swatches in the header that do this live.

## Notes

- The `.is-hover`, `.is-active` and `.is-focus` classes exist only so the demo page can show those states without a mouse. Real pages don't need them.
- The fonts load from Google Fonts, so you need to be online to see them. Offline it falls back to Georgia and Arial.
- Hover and tint colours use `color-mix()`, which works in current Chrome, Edge, Firefox and Safari.

## Check it yourself

1. Search `components.css` for `#`, `rgb` and `px`. You should find none.
2. Change `--brand` to a green. Everything brand-coloured should follow.
3. Press Tab through the demo page. You should always see where you are.
