# ibl.ai SDK Styles

This folder contains the ibl.ai brand identity and base styles for SDK components.

## Files

| File | Description |
|------|-------------|
| `base.css` | Complete base styles including iblai identity + component styles |
| `iblai.css` | ibl.ai brand identity only (colors, gradients, utilities) |

## Usage

### Import Complete Base Styles (Recommended)

```typescript
// In your app's entry point (e.g., app/layout.tsx for Next.js)
import '@iblai/iblai-js/styles/base.css';
```

Or in CSS:
```css
@import '@iblai/iblai-js/styles/base.css';
```

### Import Only Brand Identity

If you only need the CSS variables and utility classes:

```typescript
import '@iblai/iblai-js/styles/iblai.css';
```

## Available CSS Variables

### Primary Colors
```css
--primary-color: #0058cc;
--accent-color: #f6f8fe;
--primary-light: #00b0ef;
--primary-dark: #004499;
```

### Gradient
```css
--gradient-start: #00b0ef;
--gradient-end: #0058cc;
--gradient-bg: linear-gradient(135deg, var(--gradient-start), var(--gradient-end));
```

### UI Colors
```css
--background: #ffffff;
--sidebar-bg: #fafbfc;
--border-color: #e5e7eb;
--text-primary: #616a76;
--text-secondary: #717985;
--text-muted: #9ca3af;
```

### Status Colors
```css
--success-color: #10b981;
--warning-color: #f59e0b;
--error-color: #ef4444;
```

### Chat Colors
```css
--chat-primary: #3b82f6;
--chat-primary-hover: #2563eb;
--chat-secondary: #6b7280;
--chat-input-bg: #f9fafb;
```

## Utility Classes

### Background Classes
- `.bg-accent-blue` - Accent blue background
- `.bg-brand-gradient` - Brand gradient background
- `.bg-gradient-brand` - Same as above
- `.bg-avatar` - Avatar background color
- `.bg-stroke` - Border/stroke color as background

### Text Classes
- `.text-text-primary` - Primary text color
- `.text-text-secondary` - Secondary text color
- `.text-brand-primary` - Brand primary color
- `.text-brand-gradient` - Gradient text effect

### Border Classes
- `.border-stroke` - Standard border color

### Hover Classes
- `.hover:bg-accent-blue:hover` - Accent blue on hover

## Component Classes (from base.css)

### Container
```html
<div class="iblai-sdk">
  <div class="iblai-container">
    <!-- Your content -->
  </div>
</div>
```

### Buttons
```html
<button class="iblai-btn iblai-btn-primary">Primary Button</button>
<button class="iblai-btn iblai-btn-secondary">Secondary Button</button>
```

### Cards
```html
<div class="iblai-card">
  Card content
</div>
```

### Inputs
```html
<input type="text" class="iblai-input" placeholder="Enter text..." />
```

### Avatar
```html
<div class="iblai-avatar">JD</div>
```

### Loading Spinner
```html
<div class="iblai-spinner"></div>
```

### Status Indicators
```html
<span class="iblai-status iblai-status-success">
  <span class="iblai-status-dot"></span>
  Online
</span>

<span class="iblai-status iblai-status-warning">
  <span class="iblai-status-dot"></span>
  Away
</span>

<span class="iblai-status iblai-status-error">
  <span class="iblai-status-dot"></span>
  Offline
</span>
```

## Customization

You can override CSS variables in your own styles:

```css
:root {
  /* Override primary color */
  --primary-color: #your-brand-color;
  
  /* Override gradient */
  --gradient-start: #your-gradient-start;
  --gradient-end: #your-gradient-end;
}
```

## With Tailwind CSS

These styles work alongside Tailwind CSS. The utility classes use CSS variables that can be referenced in your Tailwind config if needed.
