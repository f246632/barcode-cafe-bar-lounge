# Barcode Café - Folder Structure & File Organization

## Complete Folder Structure

```
barcode-cafe/
├── src/
│   ├── index.html                 # Main HTML file
│   ├── css/
│   │   ├── main.css              # Compiled/main CSS (if using preprocessor)
│   │   ├── critical.css          # Critical above-fold styles (inline)
│   │   ├── base/
│   │   │   ├── reset.css         # CSS reset/normalize
│   │   │   ├── variables.css     # CSS custom properties
│   │   │   ├── typography.css    # Font and text styles
│   │   │   └── utilities.css     # Utility classes
│   │   ├── components/
│   │   │   ├── navigation.css    # Header and navigation
│   │   │   ├── hero.css          # Hero section
│   │   │   ├── about.css         # About section
│   │   │   ├── menu.css          # Menu section
│   │   │   ├── gallery.css       # Gallery section
│   │   │   ├── location.css      # Location section
│   │   │   ├── reviews.css       # Reviews section
│   │   │   ├── contact.css       # Contact section
│   │   │   ├── footer.css        # Footer
│   │   │   ├── buttons.css       # Button styles
│   │   │   ├── cards.css         # Card components
│   │   │   ├── forms.css         # Form elements
│   │   │   ├── lightbox.css      # Lightbox modal
│   │   │   └── tabs.css          # Tab navigation
│   │   └── layouts/
│   │       ├── grid.css          # Grid system
│   │       ├── flexbox.css       # Flexbox utilities
│   │       └── responsive.css    # Media queries
│   ├── js/
│   │   ├── main.js               # Main entry point
│   │   ├── config.js             # Configuration constants
│   │   ├── modules/
│   │   │   ├── navigation.js     # Navigation functionality
│   │   │   ├── smoothScroll.js   # Smooth scrolling
│   │   │   ├── lazyLoad.js       # Lazy loading images
│   │   │   ├── gallery.js        # Gallery and lightbox
│   │   │   ├── menu.js           # Menu filtering/tabs
│   │   │   ├── contact.js        # Contact form handling
│   │   │   ├── reviews.js        # Reviews carousel
│   │   │   ├── map.js            # Google Maps integration
│   │   │   └── animations.js     # Scroll animations
│   │   └── utils/
│   │       ├── helpers.js        # Utility functions
│   │       ├── validators.js     # Form validation
│   │       └── analytics.js      # Analytics tracking
│   ├── assets/
│   │   ├── images/
│   │   │   ├── hero/
│   │   │   │   ├── hero-bg-desktop.webp
│   │   │   │   ├── hero-bg-desktop.jpg
│   │   │   │   ├── hero-bg-tablet.webp
│   │   │   │   ├── hero-bg-tablet.jpg
│   │   │   │   ├── hero-bg-mobile.webp
│   │   │   │   └── hero-bg-mobile.jpg
│   │   │   ├── about/
│   │   │   │   ├── cafe-interior-1.webp
│   │   │   │   ├── cafe-interior-1.jpg
│   │   │   │   ├── barista.webp
│   │   │   │   └── barista.jpg
│   │   │   ├── menu/
│   │   │   │   ├── coffee-placeholder.webp
│   │   │   │   ├── food-placeholder.webp
│   │   │   │   └── drinks-placeholder.webp
│   │   │   ├── gallery/
│   │   │   │   ├── thumbs/          # Thumbnail images
│   │   │   │   │   ├── img-1-thumb.webp
│   │   │   │   │   └── img-1-thumb.jpg
│   │   │   │   └── full/            # Full-size images
│   │   │   │       ├── img-1-full.webp
│   │   │   │       └── img-1-full.jpg
│   │   │   ├── icons/
│   │   │   │   ├── logo.svg
│   │   │   │   ├── coffee-icon.svg
│   │   │   │   ├── food-icon.svg
│   │   │   │   ├── location-icon.svg
│   │   │   │   ├── phone-icon.svg
│   │   │   │   ├── email-icon.svg
│   │   │   │   └── social/
│   │   │   │       ├── instagram.svg
│   │   │   │       ├── facebook.svg
│   │   │   │       └── tripadvisor.svg
│   │   │   └── placeholder/
│   │   │       └── placeholder-1x1.svg
│   │   ├── fonts/
│   │   │   ├── inter/
│   │   │   │   ├── inter-regular.woff2
│   │   │   │   ├── inter-medium.woff2
│   │   │   │   └── inter-bold.woff2
│   │   │   └── playfair/
│   │   │       ├── playfair-regular.woff2
│   │   │       └── playfair-bold.woff2
│   │   └── video/
│   │       ├── hero-video.mp4      # Optional hero video
│   │       └── hero-video-poster.jpg
│   └── data/
│       ├── menu.json               # Menu items data
│       ├── reviews.json            # Customer reviews data
│       └── hours.json              # Opening hours data
├── dist/                           # Production build output
│   ├── index.html
│   ├── css/
│   │   └── main.min.css
│   ├── js/
│   │   └── main.min.js
│   └── assets/
│       └── [optimized assets]
├── docs/
│   ├── architecture/               # Architecture documentation
│   │   ├── system-architecture.md
│   │   ├── component-architecture.md
│   │   └── data-flow.md
│   ├── design/                     # Design documentation
│   │   ├── design-system.md
│   │   ├── color-palette.md
│   │   └── typography.md
│   ├── guides/
│   │   ├── content-update.md
│   │   ├── image-optimization.md
│   │   └── deployment.md
│   └── adr/                        # Architecture Decision Records
│       ├── 001-no-frameworks.md
│       ├── 002-css-architecture.md
│       ├── 003-image-strategy.md
│       ├── 004-javascript-modules.md
│       └── 005-hosting-choice.md
├── tests/
│   ├── accessibility/
│   │   ├── axe-tests.js
│   │   └── keyboard-nav.test.js
│   ├── performance/
│   │   ├── lighthouse-tests.js
│   │   └── load-time.test.js
│   └── unit/
│       ├── validators.test.js
│       └── helpers.test.js
├── scripts/
│   ├── build.js                    # Build script
│   ├── optimize-images.js          # Image optimization
│   ├── generate-sitemap.js         # Sitemap generation
│   └── deploy.js                   # Deployment script
├── .github/
│   └── workflows/
│       ├── deploy.yml              # CI/CD workflow
│       └── lighthouse.yml          # Performance checks
├── .gitignore
├── .editorconfig
├── .prettierrc
├── .eslintrc.json
├── package.json
├── README.md
├── LICENSE
└── netlify.toml                    # Netlify configuration
```

## File Naming Conventions

### General Rules
- Use kebab-case for all files: `file-name.ext`
- Be descriptive but concise: `hero-bg-mobile.webp` not `img1.webp`
- Include dimension/size indicators where relevant
- Use consistent prefixes for related files

### HTML Files
```
index.html                          # Main page (only one needed)
```

### CSS Files
```
[category]/[component-name].css     # Component styles
[category]/[utility-name].css       # Utility styles
main.css                            # Compiled output
critical.css                        # Critical path CSS
```

### JavaScript Files
```
[module-name].js                    # Feature modules
[component-name].js                 # Component logic
main.js                             # Entry point
config.js                           # Configuration
```

### Image Files
```
[section]-[description]-[size].webp # Example: hero-bg-desktop.webp
[section]-[description]-[size].jpg  # Fallback: hero-bg-desktop.jpg
[name]-thumb.webp                   # Thumbnail images
[name]-full.webp                    # Full-size images
```

### Icon Files
```
[icon-name].svg                     # SVG icons
logo.svg                            # Main logo
favicon.ico                         # Browser favicon
apple-touch-icon.png                # iOS icon
```

## File Size Guidelines

| File Type | Target Size | Maximum Size |
|-----------|-------------|--------------|
| HTML | < 15KB | 25KB |
| Critical CSS | < 14KB | 20KB |
| Full CSS | < 50KB | 75KB |
| JavaScript (per module) | < 20KB | 30KB |
| Hero Image (WebP) | < 100KB | 150KB |
| Gallery Images (WebP) | < 80KB | 120KB |
| Thumbnails | < 15KB | 25KB |
| Icons (SVG) | < 5KB | 10KB |
| Fonts (WOFF2) | < 30KB | 50KB |

## File Organization Principles

### 1. Separation of Concerns
- HTML: Structure and content
- CSS: Presentation and layout
- JavaScript: Behavior and interaction
- Assets: Media and resources
- Data: Content stored as JSON

### 2. Modularity
- Each component has its own CSS file
- Each feature has its own JS module
- Related assets grouped by section
- Easy to find and update specific parts

### 3. Scalability
- Clear folder hierarchy
- Consistent naming conventions
- Room for growth without restructuring
- Easy to add new sections/features

### 4. Performance
- Critical CSS separate for inline inclusion
- JavaScript modules for code splitting
- Image assets organized by usage
- Easy to identify optimization opportunities

## CSS Architecture (ITCSS-inspired)

### Layer Order (Specificity increases)
```
1. Settings      → variables.css       (Custom properties)
2. Tools         → (mixins if using preprocessor)
3. Generic       → reset.css          (Normalize/reset)
4. Elements      → typography.css      (Base element styles)
5. Objects       → layouts/            (Layout patterns)
6. Components    → components/         (UI components)
7. Utilities     → utilities.css       (Helper classes)
```

### Import Order in main.css
```css
/* Settings */
@import 'base/variables.css';

/* Generic */
@import 'base/reset.css';

/* Elements */
@import 'base/typography.css';

/* Objects/Layouts */
@import 'layouts/grid.css';
@import 'layouts/flexbox.css';

/* Components */
@import 'components/navigation.css';
@import 'components/hero.css';
@import 'components/about.css';
@import 'components/menu.css';
@import 'components/gallery.css';
@import 'components/location.css';
@import 'components/reviews.css';
@import 'components/contact.css';
@import 'components/footer.css';
@import 'components/buttons.css';
@import 'components/cards.css';
@import 'components/forms.css';
@import 'components/lightbox.css';
@import 'components/tabs.css';

/* Layouts/Responsive */
@import 'layouts/responsive.css';

/* Utilities */
@import 'base/utilities.css';
```

## JavaScript Module Structure

### Module Pattern
```javascript
// Each module exports its functionality
export default class ModuleName {
  constructor(options) {
    this.options = options;
    this.init();
  }

  init() {
    // Initialization logic
  }

  // Public methods
}
```

### Import Order in main.js
```javascript
// Configuration
import config from './config.js';

// Utilities
import * as helpers from './utils/helpers.js';
import * as validators from './utils/validators.js';

// Core modules (always loaded)
import Navigation from './modules/navigation.js';
import SmoothScroll from './modules/smoothScroll.js';
import LazyLoad from './modules/lazyLoad.js';

// Feature modules (conditionally loaded)
const Gallery = () => import('./modules/gallery.js');
const Menu = () => import('./modules/menu.js');
const Contact = () => import('./modules/contact.js');
const Reviews = () => import('./modules/reviews.js');
const Map = () => import('./modules/map.js');

// Initialize
document.addEventListener('DOMContentLoaded', () => {
  // Core features
  new Navigation();
  new SmoothScroll();
  new LazyLoad();

  // Lazy load features
  // (loaded when section is visible)
});
```

## Asset Organization Strategy

### Images
- **Hero Section**: Largest images, need responsive sizes
- **About Section**: Medium-quality, 2-3 images
- **Menu Section**: Small placeholders or item photos
- **Gallery**: Thumbnails + full-size pairs
- **Icons**: SVG format, optimized, reusable

### Responsive Image Sets
```
hero-bg-mobile.webp     → 375px width, ~60KB
hero-bg-tablet.webp     → 768px width, ~80KB
hero-bg-desktop.webp    → 1920px width, ~120KB

Each with .jpg fallback (+30% file size)
```

### Icon Strategy
- Use SVG for all icons (scalable, small file size)
- Inline critical icons in HTML
- Sprite sheet for repeated icons (optional)
- Icon font as fallback (optional)

## Data File Structure

### menu.json
```json
{
  "categories": [
    {
      "id": "coffee",
      "name": "Coffee",
      "items": [...]
    }
  ]
}
```

### reviews.json
```json
{
  "reviews": [
    {
      "id": 1,
      "name": "Customer Name",
      "rating": 5,
      "text": "Review text",
      "date": "2024-10-01"
    }
  ]
}
```

### hours.json
```json
{
  "regular": {
    "monday": "08:00-22:00",
    "tuesday": "08:00-22:00",
    ...
  },
  "special": [
    {
      "date": "2024-12-25",
      "hours": "Closed",
      "note": "Christmas Day"
    }
  ]
}
```

## Build Output Structure (dist/)

### Production Files
```
dist/
├── index.html                      # Minified HTML
├── css/
│   └── main.min.css               # Concatenated + minified CSS
├── js/
│   └── main.min.js                # Bundled + minified JS
├── assets/
│   ├── images/                    # Optimized images only
│   ├── fonts/                     # Font files
│   └── icons/                     # SVG icons
├── sitemap.xml                    # Generated sitemap
├── robots.txt                     # SEO configuration
└── manifest.json                  # PWA manifest (future)
```

## Version Control (.gitignore)

```gitignore
# Dependencies
node_modules/

# Build output
dist/
.cache/

# OS files
.DS_Store
Thumbs.db

# Editor files
.vscode/
.idea/
*.sublime-*

# Temporary files
*.log
*.tmp
.env

# Source images (keep originals outside repo)
src/assets/images/originals/
```

## Documentation Organization

### docs/ Structure
- **architecture/**: Technical architecture documents
- **design/**: Design system and guidelines
- **guides/**: How-to guides for maintenance
- **adr/**: Architecture Decision Records (numbered)

### README.md Structure
```markdown
# Barcode Café Website

## Overview
Brief description

## Features
Key features list

## Quick Start
How to run locally

## Deployment
How to deploy

## Documentation
Links to detailed docs

## License
```

---

**Key Benefits of This Structure:**

1. **Clear Separation**: Easy to find any file
2. **Scalable**: Can grow without reorganization
3. **Maintainable**: Modular approach
4. **Performance**: Optimized for loading strategies
5. **Team-Friendly**: Clear conventions
6. **Build-Ready**: Organized for automated builds
7. **Git-Friendly**: Sensible version control
8. **Documentation**: Well-documented structure

**Next Steps:**
1. Set up folder structure
2. Create base files
3. Implement components systematically
4. Test and optimize
5. Deploy to production
