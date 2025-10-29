# Barcode Café - Design System

## Overview

This design system defines the visual language, components, and patterns for the Barcode Café website. It ensures consistency, accessibility, and maintainability across all pages and features.

---

## 1. Color Palette

### Primary Colors

#### Espresso Black
```css
--color-primary-900: #1a0f0a;  /* Deep espresso */
--color-primary-800: #2d1810;  /* Dark roast */
--color-primary-700: #3d2218;  /* Coffee bean */
--color-primary-600: #4d2b20;  /* Rich brown */
--color-primary-500: #5d3428;  /* Primary brown */
```

**Usage**: Headers, primary text, navigation background, footer

#### Cream Latte
```css
--color-secondary-100: #f9f6f2;  /* Light cream */
--color-secondary-200: #f3ede4;  /* Cream */
--color-secondary-300: #ebe1d2;  /* Warm cream */
--color-secondary-400: #dfd1b8;  /* Latte */
--color-secondary-500: #d4c3a6;  /* Cappuccino */
```

**Usage**: Backgrounds, cards, section backgrounds

#### Caramel Accent
```css
--color-accent-500: #c67c3f;  /* Caramel */
--color-accent-600: #b36b2e;  /* Dark caramel */
--color-accent-700: #9f5a1f;  /* Burnt caramel */
```

**Usage**: CTAs, links, highlights, hover states

### Semantic Colors

#### Success (Green Tea)
```css
--color-success-light: #d4edda;
--color-success: #28a745;
--color-success-dark: #1e7e34;
```

**Usage**: Success messages, valid form fields

#### Error (Cherry Red)
```css
--color-error-light: #f8d7da;
--color-error: #dc3545;
--color-error-dark: #bd2130;
```

**Usage**: Error messages, invalid form fields

#### Warning (Golden Honey)
```css
--color-warning-light: #fff3cd;
--color-warning: #ffc107;
--color-warning-dark: #e0a800;
```

**Usage**: Warning messages, important notices

#### Info (Berlin Blue)
```css
--color-info-light: #d1ecf1;
--color-info: #17a2b8;
--color-info-dark: #117a8b;
```

**Usage**: Information messages, tooltips

### Neutral Colors

```css
--color-neutral-100: #ffffff;  /* White */
--color-neutral-200: #f8f9fa;  /* Light gray */
--color-neutral-300: #e9ecef;  /* Gray 100 */
--color-neutral-400: #dee2e6;  /* Gray 200 */
--color-neutral-500: #ced4da;  /* Gray 300 */
--color-neutral-600: #adb5bd;  /* Gray 400 */
--color-neutral-700: #6c757d;  /* Gray 500 */
--color-neutral-800: #495057;  /* Gray 600 */
--color-neutral-900: #212529;  /* Almost black */
```

**Usage**: Text, borders, backgrounds, shadows

### Overlay Colors

```css
--color-overlay-light: rgba(26, 15, 10, 0.3);   /* 30% espresso */
--color-overlay-medium: rgba(26, 15, 10, 0.6);  /* 60% espresso */
--color-overlay-dark: rgba(26, 15, 10, 0.8);    /* 80% espresso */
```

**Usage**: Hero overlays, modal backgrounds, image overlays

---

## 2. Typography

### Font Families

#### Display Font: Playfair Display
```css
--font-display: 'Playfair Display', Georgia, serif;
```

**Usage**: Hero titles, section headings, emphasis text
**Weights**: 400 (Regular), 700 (Bold)
**Characteristics**: Elegant, sophisticated, high-contrast serif

#### Body Font: Inter
```css
--font-body: 'Inter', -apple-system, BlinkMacSystemFont, 'Segoe UI', Roboto, sans-serif;
```

**Usage**: Body text, navigation, buttons, forms
**Weights**: 400 (Regular), 500 (Medium), 700 (Bold)
**Characteristics**: Clean, readable, modern sans-serif

### Type Scale

```css
/* Font Sizes - Fluid Typography */
--font-size-xs: clamp(0.75rem, 0.7rem + 0.25vw, 0.875rem);      /* 12-14px */
--font-size-sm: clamp(0.875rem, 0.825rem + 0.25vw, 1rem);       /* 14-16px */
--font-size-base: clamp(1rem, 0.95rem + 0.25vw, 1.125rem);      /* 16-18px */
--font-size-md: clamp(1.125rem, 1.05rem + 0.375vw, 1.25rem);    /* 18-20px */
--font-size-lg: clamp(1.25rem, 1.15rem + 0.5vw, 1.5rem);        /* 20-24px */
--font-size-xl: clamp(1.5rem, 1.35rem + 0.75vw, 2rem);          /* 24-32px */
--font-size-2xl: clamp(2rem, 1.75rem + 1.25vw, 3rem);           /* 32-48px */
--font-size-3xl: clamp(2.5rem, 2rem + 2.5vw, 4rem);             /* 40-64px */
--font-size-4xl: clamp(3rem, 2.5rem + 2.5vw, 5rem);             /* 48-80px */
```

### Font Weights

```css
--font-weight-regular: 400;
--font-weight-medium: 500;
--font-weight-bold: 700;
```

### Line Heights

```css
--line-height-tight: 1.2;    /* Headings */
--line-height-snug: 1.4;     /* Subheadings */
--line-height-normal: 1.6;   /* Body text */
--line-height-relaxed: 1.8;  /* Long-form content */
```

### Letter Spacing

```css
--letter-spacing-tight: -0.02em;   /* Large headings */
--letter-spacing-normal: 0;        /* Body text */
--letter-spacing-wide: 0.02em;     /* Buttons, labels */
--letter-spacing-wider: 0.05em;    /* All caps text */
```

### Typography Classes

```css
/* Headings */
.heading-1 {
  font-family: var(--font-display);
  font-size: var(--font-size-4xl);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-tight);
  letter-spacing: var(--letter-spacing-tight);
  color: var(--color-primary-900);
}

.heading-2 {
  font-family: var(--font-display);
  font-size: var(--font-size-3xl);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-tight);
  color: var(--color-primary-800);
}

.heading-3 {
  font-family: var(--font-display);
  font-size: var(--font-size-2xl);
  font-weight: var(--font-weight-bold);
  line-height: var(--line-height-snug);
  color: var(--color-primary-700);
}

/* Body Text */
.body-large {
  font-family: var(--font-body);
  font-size: var(--font-size-lg);
  line-height: var(--line-height-relaxed);
  color: var(--color-neutral-700);
}

.body-regular {
  font-family: var(--font-body);
  font-size: var(--font-size-base);
  line-height: var(--line-height-normal);
  color: var(--color-neutral-800);
}

.body-small {
  font-family: var(--font-body);
  font-size: var(--font-size-sm);
  line-height: var(--line-height-normal);
  color: var(--color-neutral-700);
}

/* Special Text */
.text-accent {
  color: var(--color-accent-500);
  font-weight: var(--font-weight-medium);
}

.text-uppercase {
  text-transform: uppercase;
  letter-spacing: var(--letter-spacing-wider);
  font-weight: var(--font-weight-medium);
  font-size: var(--font-size-sm);
}
```

---

## 3. Spacing System

### Spacing Scale (8px base)

```css
--space-1: 0.25rem;    /* 4px */
--space-2: 0.5rem;     /* 8px */
--space-3: 0.75rem;    /* 12px */
--space-4: 1rem;       /* 16px */
--space-5: 1.25rem;    /* 20px */
--space-6: 1.5rem;     /* 24px */
--space-8: 2rem;       /* 32px */
--space-10: 2.5rem;    /* 40px */
--space-12: 3rem;      /* 48px */
--space-16: 4rem;      /* 64px */
--space-20: 5rem;      /* 80px */
--space-24: 6rem;      /* 96px */
--space-32: 8rem;      /* 128px */
```

### Section Spacing

```css
--section-padding-mobile: var(--space-16);    /* 64px */
--section-padding-tablet: var(--space-20);    /* 80px */
--section-padding-desktop: var(--space-24);   /* 96px */
```

### Container Widths

```css
--container-sm: 640px;
--container-md: 768px;
--container-lg: 1024px;
--container-xl: 1280px;
--container-2xl: 1536px;
```

---

## 4. Layout & Grid

### Grid System

```css
.grid {
  display: grid;
  gap: var(--space-6);
}

.grid-2 {
  grid-template-columns: repeat(auto-fit, minmax(300px, 1fr));
}

.grid-3 {
  grid-template-columns: repeat(auto-fit, minmax(250px, 1fr));
}

.grid-4 {
  grid-template-columns: repeat(auto-fit, minmax(200px, 1fr));
}
```

### Container

```css
.container {
  width: 100%;
  max-width: var(--container-xl);
  margin: 0 auto;
  padding: 0 var(--space-4);
}

@media (min-width: 768px) {
  .container {
    padding: 0 var(--space-6);
  }
}

@media (min-width: 1024px) {
  .container {
    padding: 0 var(--space-8);
  }
}
```

### Flexbox Utilities

```css
.flex { display: flex; }
.flex-col { flex-direction: column; }
.flex-wrap { flex-wrap: wrap; }
.items-center { align-items: center; }
.items-start { align-items: flex-start; }
.items-end { align-items: flex-end; }
.justify-center { justify-content: center; }
.justify-between { justify-content: space-between; }
.justify-around { justify-content: space-around; }
.gap-4 { gap: var(--space-4); }
.gap-6 { gap: var(--space-6); }
.gap-8 { gap: var(--space-8); }
```

---

## 5. Breakpoints

```css
/* Mobile First Approach */
--breakpoint-sm: 640px;   /* Small tablets */
--breakpoint-md: 768px;   /* Tablets */
--breakpoint-lg: 1024px;  /* Small desktops */
--breakpoint-xl: 1280px;  /* Desktops */
--breakpoint-2xl: 1536px; /* Large desktops */
```

### Media Query Mixins (for reference)

```css
/* Mobile: 320px - 639px (default) */
/* Tablet: 640px - 1023px */
@media (min-width: 640px) { ... }

/* Desktop: 1024px+ */
@media (min-width: 1024px) { ... }

/* Large Desktop: 1280px+ */
@media (min-width: 1280px) { ... }
```

---

## 6. Shadows & Depth

```css
--shadow-xs: 0 1px 2px 0 rgba(26, 15, 10, 0.05);
--shadow-sm: 0 2px 4px 0 rgba(26, 15, 10, 0.08);
--shadow-md: 0 4px 6px -1px rgba(26, 15, 10, 0.1),
             0 2px 4px -1px rgba(26, 15, 10, 0.06);
--shadow-lg: 0 10px 15px -3px rgba(26, 15, 10, 0.1),
             0 4px 6px -2px rgba(26, 15, 10, 0.05);
--shadow-xl: 0 20px 25px -5px rgba(26, 15, 10, 0.1),
             0 10px 10px -5px rgba(26, 15, 10, 0.04);
--shadow-2xl: 0 25px 50px -12px rgba(26, 15, 10, 0.25);
```

### Usage

```css
.card { box-shadow: var(--shadow-md); }
.modal { box-shadow: var(--shadow-2xl); }
.button:hover { box-shadow: var(--shadow-lg); }
```

---

## 7. Border Radius

```css
--radius-sm: 0.25rem;   /* 4px */
--radius-md: 0.5rem;    /* 8px */
--radius-lg: 0.75rem;   /* 12px */
--radius-xl: 1rem;      /* 16px */
--radius-2xl: 1.5rem;   /* 24px */
--radius-full: 9999px;  /* Pill shape */
```

---

## 8. Transitions & Animations

### Transition Durations

```css
--duration-fast: 150ms;
--duration-normal: 250ms;
--duration-slow: 400ms;
```

### Easing Functions

```css
--ease-in: cubic-bezier(0.4, 0, 1, 1);
--ease-out: cubic-bezier(0, 0, 0.2, 1);
--ease-in-out: cubic-bezier(0.4, 0, 0.2, 1);
--ease-bounce: cubic-bezier(0.68, -0.55, 0.265, 1.55);
```

### Standard Transitions

```css
.transition-all {
  transition: all var(--duration-normal) var(--ease-in-out);
}

.transition-colors {
  transition: color var(--duration-normal) var(--ease-in-out),
              background-color var(--duration-normal) var(--ease-in-out),
              border-color var(--duration-normal) var(--ease-in-out);
}

.transition-transform {
  transition: transform var(--duration-normal) var(--ease-out);
}
```

### Animation Keyframes

```css
@keyframes fadeIn {
  from { opacity: 0; }
  to { opacity: 1; }
}

@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes fadeInDown {
  from {
    opacity: 0;
    transform: translateY(-20px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
  }
}

@keyframes slideInLeft {
  from {
    opacity: 0;
    transform: translateX(-30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes slideInRight {
  from {
    opacity: 0;
    transform: translateX(30px);
  }
  to {
    opacity: 1;
    transform: translateX(0);
  }
}

@keyframes scaleIn {
  from {
    opacity: 0;
    transform: scale(0.9);
  }
  to {
    opacity: 1;
    transform: scale(1);
  }
}

@keyframes bounce {
  0%, 20%, 50%, 80%, 100% {
    transform: translateY(0);
  }
  40% {
    transform: translateY(-10px);
  }
  60% {
    transform: translateY(-5px);
  }
}

@keyframes spin {
  from { transform: rotate(0deg); }
  to { transform: rotate(360deg); }
}
```

---

## 9. Component Styles

### Buttons

```css
.button {
  display: inline-flex;
  align-items: center;
  justify-content: center;
  padding: var(--space-3) var(--space-6);
  font-family: var(--font-body);
  font-size: var(--font-size-base);
  font-weight: var(--font-weight-medium);
  line-height: 1;
  text-decoration: none;
  border: 2px solid transparent;
  border-radius: var(--radius-lg);
  cursor: pointer;
  transition: var(--transition-colors);
  white-space: nowrap;
}

.button--primary {
  background-color: var(--color-accent-500);
  color: var(--color-neutral-100);
  border-color: var(--color-accent-500);
}

.button--primary:hover {
  background-color: var(--color-accent-600);
  border-color: var(--color-accent-600);
  box-shadow: var(--shadow-md);
}

.button--secondary {
  background-color: var(--color-secondary-100);
  color: var(--color-primary-700);
  border-color: var(--color-secondary-300);
}

.button--secondary:hover {
  background-color: var(--color-secondary-200);
  border-color: var(--color-secondary-400);
}

.button--outline {
  background-color: transparent;
  color: var(--color-accent-500);
  border-color: var(--color-accent-500);
}

.button--outline:hover {
  background-color: var(--color-accent-500);
  color: var(--color-neutral-100);
}

.button--large {
  padding: var(--space-4) var(--space-8);
  font-size: var(--font-size-lg);
}

.button--small {
  padding: var(--space-2) var(--space-4);
  font-size: var(--font-size-sm);
}
```

### Cards

```css
.card {
  background-color: var(--color-neutral-100);
  border-radius: var(--radius-xl);
  box-shadow: var(--shadow-md);
  overflow: hidden;
  transition: var(--transition-all);
}

.card:hover {
  box-shadow: var(--shadow-lg);
  transform: translateY(-4px);
}

.card__image {
  width: 100%;
  aspect-ratio: 16 / 9;
  overflow: hidden;
}

.card__image img {
  width: 100%;
  height: 100%;
  object-fit: cover;
  transition: transform var(--duration-slow) var(--ease-out);
}

.card:hover .card__image img {
  transform: scale(1.05);
}

.card__content {
  padding: var(--space-6);
}

.card__title {
  font-size: var(--font-size-xl);
  font-weight: var(--font-weight-bold);
  margin-bottom: var(--space-3);
}

.card__text {
  color: var(--color-neutral-700);
  line-height: var(--line-height-relaxed);
}
```

### Forms

```css
.form-group {
  margin-bottom: var(--space-6);
}

.form-group__label {
  display: block;
  font-size: var(--font-size-sm);
  font-weight: var(--font-weight-medium);
  margin-bottom: var(--space-2);
  color: var(--color-neutral-800);
}

.form-group__input,
.form-group__textarea {
  width: 100%;
  padding: var(--space-3) var(--space-4);
  font-family: var(--font-body);
  font-size: var(--font-size-base);
  color: var(--color-neutral-900);
  background-color: var(--color-neutral-100);
  border: 2px solid var(--color-neutral-400);
  border-radius: var(--radius-md);
  transition: var(--transition-colors);
}

.form-group__input:focus,
.form-group__textarea:focus {
  outline: none;
  border-color: var(--color-accent-500);
  box-shadow: 0 0 0 3px rgba(198, 124, 63, 0.1);
}

.form-group--error .form-group__input,
.form-group--error .form-group__textarea {
  border-color: var(--color-error);
}

.form-group__error {
  display: none;
  margin-top: var(--space-2);
  font-size: var(--font-size-sm);
  color: var(--color-error);
}

.form-group--error .form-group__error {
  display: block;
}
```

---

## 10. Iconography

### Icon Sizes

```css
--icon-xs: 1rem;    /* 16px */
--icon-sm: 1.25rem; /* 20px */
--icon-md: 1.5rem;  /* 24px */
--icon-lg: 2rem;    /* 32px */
--icon-xl: 3rem;    /* 48px */
```

### Icon Styles

```css
.icon {
  width: var(--icon-md);
  height: var(--icon-md);
  fill: currentColor;
}

.icon--small { width: var(--icon-sm); height: var(--icon-sm); }
.icon--large { width: var(--icon-lg); height: var(--icon-lg); }
```

---

## 11. Accessibility

### Focus States

```css
:focus-visible {
  outline: 3px solid var(--color-accent-500);
  outline-offset: 2px;
}

.button:focus-visible {
  outline-offset: 4px;
}
```

### Skip Link

```css
.skip-link {
  position: absolute;
  top: -40px;
  left: 0;
  background: var(--color-accent-500);
  color: var(--color-neutral-100);
  padding: var(--space-2) var(--space-4);
  text-decoration: none;
  border-radius: var(--radius-md);
  z-index: 1000;
}

.skip-link:focus {
  top: var(--space-2);
}
```

### Screen Reader Only

```css
.sr-only {
  position: absolute;
  width: 1px;
  height: 1px;
  padding: 0;
  margin: -1px;
  overflow: hidden;
  clip: rect(0, 0, 0, 0);
  white-space: nowrap;
  border-width: 0;
}
```

---

## 12. Responsive Images

```css
img {
  max-width: 100%;
  height: auto;
  display: block;
}

.img-cover {
  object-fit: cover;
  width: 100%;
  height: 100%;
}

.img-contain {
  object-fit: contain;
}
```

---

## 13. Utility Classes

### Text Utilities

```css
.text-left { text-align: left; }
.text-center { text-align: center; }
.text-right { text-align: right; }
.text-uppercase { text-transform: uppercase; }
.text-lowercase { text-transform: lowercase; }
.text-capitalize { text-transform: capitalize; }
.font-bold { font-weight: var(--font-weight-bold); }
.font-medium { font-weight: var(--font-weight-medium); }
```

### Display Utilities

```css
.block { display: block; }
.inline-block { display: inline-block; }
.hidden { display: none; }

@media (min-width: 768px) {
  .md\:block { display: block; }
  .md\:hidden { display: none; }
}
```

### Spacing Utilities

```css
.m-0 { margin: 0; }
.mt-4 { margin-top: var(--space-4); }
.mb-6 { margin-bottom: var(--space-6); }
.p-4 { padding: var(--space-4); }
.px-6 { padding-left: var(--space-6); padding-right: var(--space-6); }
.py-8 { padding-top: var(--space-8); padding-bottom: var(--space-8); }
```

---

## Design Principles

1. **Consistency**: Use design tokens for all values
2. **Accessibility**: WCAG 2.1 AA compliance minimum
3. **Performance**: Optimize for fast loading
4. **Responsiveness**: Mobile-first, fluid design
5. **Simplicity**: Clean, uncluttered interface
6. **Clarity**: Clear visual hierarchy
7. **Warmth**: Inviting, cozy aesthetic
8. **Professionalism**: Modern, trustworthy appearance

---

**This design system serves as the single source of truth for all visual and interactive decisions on the Barcode Café website.**
