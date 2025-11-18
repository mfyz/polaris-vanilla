# Polaris Vanilla CSS

A lightweight, zero-dependency implementation of Shopify's Polaris design system using pure HTML and CSS.

## Features

- **Zero dependencies** - No frameworks, no build tools, just HTML and CSS
- **~8KB CSS** - Minimal footprint
- **Polaris-inspired** - Matches Shopify's Polaris design language
- **Modern CSS** - Uses CSS custom properties, flexbox, and grid
- **Fully responsive** - Works on all screen sizes
- **Cross-browser compatible** - Chrome, Safari, Firefox

## Components

- **Typography** - Headings, body text, links
- **Buttons** - Primary, secondary, destructive, plain, and disabled states
- **Forms** - Inputs, textareas, selects, checkboxes, radios
- **Cards** - Standard and horizontal layout cards
- **Banners** - Success, info, warning, and critical feedback messages
- **Badges** - Status indicators
- **Modal Dialogs** - Native `<dialog>` with smooth animations
- **Tooltips** - CSS-only tooltips
- **Layout Helpers** - Stacks (vertical/horizontal), grids (2-col, 3-col)
- **Loading States** - CSS-only spinner

## Usage

Simply open `index.html` in a browser or host it on any web server.

```html
<!-- Link the stylesheet -->
<link rel="stylesheet" href="styles.css">

<!-- Use Polaris components -->
<button>Primary Button</button>
<button class="secondary">Secondary Button</button>

<article>
  <header>Card Title</header>
  <p>Card content goes here.</p>
</article>
```

## Design Tokens

All colors and styles are defined as CSS custom properties:

```css
--polaris-brand: #303030        /* Primary black */
--polaris-blue: #006fbb         /* Links */
--polaris-red: #d72c0d          /* Destructive actions */
--polaris-yellow: #f1c21b       /* Warnings */
--polaris-green: #008060        /* Success */

--polaris-text: #202223
--polaris-text-secondary: #6d7175
--polaris-surface: #ffffff
--polaris-background: rgba(246, 246, 247, 1)
--border-radius: 0.5rem
```

## License

MIT - Feel free to use in your projects!
