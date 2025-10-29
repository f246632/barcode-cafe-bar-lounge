# Component Breakdown & Interaction Patterns

## Component Hierarchy

```
Application
├── Global Components
│   ├── Navigation
│   └── Footer
├── Section Components
│   ├── Hero
│   ├── About
│   ├── Menu
│   ├── Gallery
│   ├── Location
│   ├── Reviews
│   └── Contact
└── UI Components
    ├── Button
    ├── Card
    ├── Form
    ├── Tabs
    ├── Lightbox
    ├── Carousel
    └── Modal
```

---

## 1. Navigation Component

### Purpose
Sticky header navigation with smooth scrolling to sections, mobile hamburger menu, and active state indication.

### Structure
```html
<header class="navigation" role="banner">
  <div class="navigation__container">
    <a href="#home" class="navigation__logo">
      <img src="assets/icons/logo.svg" alt="Barcode Café Bar Lounge">
    </a>

    <button class="navigation__toggle"
            aria-label="Toggle menu"
            aria-expanded="false">
      <span class="navigation__toggle-icon"></span>
    </button>

    <nav class="navigation__menu" role="navigation">
      <ul class="navigation__list">
        <li><a href="#home" class="navigation__link">Home</a></li>
        <li><a href="#about" class="navigation__link">About</a></li>
        <li><a href="#menu" class="navigation__link">Menu</a></li>
        <li><a href="#gallery" class="navigation__link">Gallery</a></li>
        <li><a href="#location" class="navigation__link">Location</a></li>
        <li><a href="#contact" class="navigation__link navigation__link--cta">Contact</a></li>
      </ul>
    </nav>
  </div>
</header>
```

### Behavior
- **Sticky**: Remains visible on scroll
- **Active State**: Highlights current section
- **Smooth Scroll**: Animated scrolling to sections
- **Mobile Menu**: Hamburger toggle for small screens
- **Scroll Spy**: Updates active link based on viewport

### States
- `navigation--scrolled`: Applied when page scrolled >50px
- `navigation--open`: Mobile menu open state
- `navigation__link--active`: Current section indicator

### CSS Classes (BEM)
```css
.navigation
.navigation__container
.navigation__logo
.navigation__toggle
.navigation__toggle-icon
.navigation__menu
.navigation__list
.navigation__link
.navigation__link--active
.navigation__link--cta
.navigation--scrolled
.navigation--open
```

### JavaScript Module
```javascript
class Navigation {
  // Toggle mobile menu
  toggleMenu()

  // Update active link on scroll
  updateActiveLink()

  // Smooth scroll to section
  scrollToSection(target)

  // Add scroll class to header
  handleScroll()

  // Close menu on link click (mobile)
  closeOnClick()
}
```

---

## 2. Hero Component

### Purpose
Full-viewport hero section with background image/video, main heading, tagline, and call-to-action button.

### Structure
```html
<section class="hero" id="home">
  <div class="hero__background">
    <picture>
      <source media="(min-width: 1024px)"
              srcset="assets/images/hero/hero-bg-desktop.webp"
              type="image/webp">
      <source media="(min-width: 768px)"
              srcset="assets/images/hero/hero-bg-tablet.webp"
              type="image/webp">
      <source srcset="assets/images/hero/hero-bg-mobile.webp"
              type="image/webp">
      <img src="assets/images/hero/hero-bg-desktop.jpg"
           alt="Barcode Café interior"
           class="hero__image">
    </picture>
    <div class="hero__overlay"></div>
  </div>

  <div class="hero__content">
    <h1 class="hero__title">Barcode Café Bar Lounge</h1>
    <p class="hero__subtitle">Berlin's Finest Coffee Experience</p>
    <a href="#menu" class="button button--primary hero__cta">
      Explore Menu
    </a>
  </div>

  <div class="hero__scroll-indicator">
    <span class="hero__scroll-text">Scroll to explore</span>
    <svg class="hero__scroll-icon" aria-hidden="true">
      <!-- Arrow down icon -->
    </svg>
  </div>
</section>
```

### Behavior
- **Parallax Effect**: Background moves slower than scroll (optional)
- **Fade-in Animation**: Content fades in on load
- **Auto-play Video**: If video background used (optional)
- **Scroll Indicator**: Bouncing arrow animation

### States
- `hero--loaded`: Fade-in complete
- `hero--video`: Video background variant

### CSS Classes
```css
.hero
.hero__background
.hero__image
.hero__overlay
.hero__content
.hero__title
.hero__subtitle
.hero__cta
.hero__scroll-indicator
.hero__scroll-text
.hero__scroll-icon
.hero--loaded
```

### Animations
```css
@keyframes fadeInUp {
  from {
    opacity: 0;
    transform: translateY(30px);
  }
  to {
    opacity: 1;
    transform: translateY(0);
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
```

---

## 3. About Component

### Purpose
Tell the café's story with text content and supporting images showcasing atmosphere.

### Structure
```html
<section class="about" id="about">
  <div class="about__container">
    <div class="about__content">
      <h2 class="about__title section-title">Our Story</h2>
      <p class="about__text">
        Welcome to Barcode Café Bar Lounge, Berlin's hidden gem...
      </p>
      <p class="about__text">
        Since 2018, we've been serving...
      </p>
    </div>

    <div class="about__image">
      <picture>
        <source srcset="assets/images/about/cafe-interior.webp"
                type="image/webp">
        <img src="assets/images/about/cafe-interior.jpg"
             alt="Cozy interior of Barcode Café"
             loading="lazy">
      </picture>
    </div>
  </div>

  <div class="about__features">
    <div class="feature-card">
      <svg class="feature-card__icon"><!-- Coffee icon --></svg>
      <h3 class="feature-card__title">Specialty Coffee</h3>
      <p class="feature-card__text">Premium beans roasted locally</p>
    </div>

    <div class="feature-card">
      <svg class="feature-card__icon"><!-- Food icon --></svg>
      <h3 class="feature-card__title">Fresh Food</h3>
      <p class="feature-card__text">Homemade pastries daily</p>
    </div>

    <div class="feature-card">
      <svg class="feature-card__icon"><!-- Atmosphere icon --></svg>
      <h3 class="feature-card__title">Cozy Atmosphere</h3>
      <p class="feature-card__text">Perfect for work or relaxation</p>
    </div>
  </div>
</section>
```

### Behavior
- **Scroll Animation**: Content fades in when visible
- **Image Lazy Loading**: Loads when scrolled into view

### CSS Classes
```css
.about
.about__container
.about__content
.about__title
.about__text
.about__image
.about__features
.feature-card
.feature-card__icon
.feature-card__title
.feature-card__text
```

---

## 4. Menu Component

### Purpose
Display café offerings with tabbed navigation (Coffee, Food, Drinks) and filtering options.

### Structure
```html
<section class="menu" id="menu">
  <div class="menu__container">
    <h2 class="menu__title section-title">Our Menu</h2>

    <div class="tabs" role="tablist">
      <button class="tabs__button tabs__button--active"
              role="tab"
              aria-selected="true"
              data-tab="coffee">
        Coffee
      </button>
      <button class="tabs__button"
              role="tab"
              aria-selected="false"
              data-tab="food">
        Food
      </button>
      <button class="tabs__button"
              role="tab"
              aria-selected="false"
              data-tab="drinks">
        Drinks
      </button>
    </div>

    <div class="tabs__content">
      <div class="tabs__panel tabs__panel--active"
           role="tabpanel"
           id="coffee">
        <div class="menu__grid">

          <article class="menu-item">
            <div class="menu-item__image">
              <img src="assets/images/menu/espresso.webp"
                   alt="Espresso"
                   loading="lazy">
            </div>
            <div class="menu-item__content">
              <h3 class="menu-item__name">Espresso</h3>
              <p class="menu-item__description">
                Rich, bold shot of Italian perfection
              </p>
              <span class="menu-item__price">€2.50</span>
            </div>
          </article>

          <!-- More menu items... -->

        </div>
      </div>

      <div class="tabs__panel" role="tabpanel" id="food">
        <!-- Food items -->
      </div>

      <div class="tabs__panel" role="tabpanel" id="drinks">
        <!-- Drink items -->
      </div>
    </div>
  </div>
</section>
```

### Behavior
- **Tab Switching**: Show/hide content panels
- **Fade Transition**: Smooth animation between tabs
- **Keyboard Navigation**: Arrow keys navigate tabs
- **Lazy Load Images**: Load menu item images on demand
- **Dynamic Loading**: Load menu data from JSON

### States
- `tabs__button--active`: Currently selected tab
- `tabs__panel--active`: Currently visible panel
- `menu-item--highlighted`: Special/featured items

### CSS Classes
```css
.menu
.menu__container
.menu__title
.menu__grid
.tabs
.tabs__button
.tabs__button--active
.tabs__content
.tabs__panel
.tabs__panel--active
.menu-item
.menu-item__image
.menu-item__content
.menu-item__name
.menu-item__description
.menu-item__price
.menu-item--featured
```

### JavaScript Module
```javascript
class Menu {
  constructor() {
    this.currentTab = 'coffee';
    this.menuData = null;
  }

  // Load menu data from JSON
  async loadMenuData()

  // Switch between tabs
  switchTab(tabName)

  // Render menu items for category
  renderMenuItems(category)

  // Handle keyboard navigation
  handleKeyboard(event)

  // Lazy load menu item images
  lazyLoadImages()
}
```

---

## 5. Gallery Component

### Purpose
Showcase café photos in a masonry grid with lightbox functionality for full-size viewing.

### Structure
```html
<section class="gallery" id="gallery">
  <div class="gallery__container">
    <h2 class="gallery__title section-title">Gallery</h2>

    <div class="gallery__grid">

      <figure class="gallery__item">
        <a href="assets/images/gallery/full/img-1.webp"
           class="gallery__link"
           data-lightbox="gallery">
          <img src="assets/images/gallery/thumbs/img-1-thumb.webp"
               alt="Beautifully crafted latte art"
               loading="lazy"
               class="gallery__image">
          <span class="gallery__overlay">
            <svg class="gallery__zoom-icon"><!-- Zoom icon --></svg>
          </span>
        </a>
      </figure>

      <!-- More gallery items... -->

    </div>
  </div>
</section>
```

### Lightbox Modal
```html
<div class="lightbox" role="dialog" aria-modal="true" aria-hidden="true">
  <div class="lightbox__overlay"></div>
  <div class="lightbox__container">
    <button class="lightbox__close" aria-label="Close lightbox">
      <svg><!-- Close icon --></svg>
    </button>

    <button class="lightbox__prev" aria-label="Previous image">
      <svg><!-- Arrow left icon --></svg>
    </button>

    <img src="" alt="" class="lightbox__image">

    <button class="lightbox__next" aria-label="Next image">
      <svg><!-- Arrow right icon --></svg>
    </button>

    <div class="lightbox__caption"></div>
  </div>
</div>
```

### Behavior
- **Masonry Layout**: CSS Grid-based responsive layout
- **Lazy Loading**: Load images as they enter viewport
- **Lightbox**: Click to open full-size image
- **Navigation**: Previous/next buttons, keyboard arrows
- **Zoom**: Pinch to zoom on mobile
- **Close**: Click outside, Esc key, close button

### States
- `lightbox--open`: Lightbox visible
- `lightbox--loading`: Image loading state
- `gallery__item--loaded`: Image fully loaded

### CSS Classes
```css
.gallery
.gallery__container
.gallery__title
.gallery__grid
.gallery__item
.gallery__link
.gallery__image
.gallery__overlay
.gallery__zoom-icon
.lightbox
.lightbox--open
.lightbox__overlay
.lightbox__container
.lightbox__close
.lightbox__prev
.lightbox__next
.lightbox__image
.lightbox__caption
```

### JavaScript Module
```javascript
class Gallery {
  constructor() {
    this.currentIndex = 0;
    this.images = [];
  }

  // Initialize lightbox
  initLightbox()

  // Open lightbox with image
  openLightbox(index)

  // Close lightbox
  closeLightbox()

  // Navigate to next image
  nextImage()

  // Navigate to previous image
  prevImage()

  // Handle keyboard navigation
  handleKeyboard(event)

  // Lazy load gallery images
  lazyLoadImages()

  // Masonry layout calculation
  layoutMasonry()
}
```

---

## 6. Location Component

### Purpose
Show café location with embedded Google Maps, address, directions, and opening hours.

### Structure
```html
<section class="location" id="location">
  <div class="location__container">
    <div class="location__info">
      <h2 class="location__title section-title">Visit Us</h2>

      <div class="location__details">
        <div class="location__detail">
          <svg class="location__icon"><!-- Location pin icon --></svg>
          <div>
            <h3 class="location__label">Address</h3>
            <p class="location__text">
              Bergmannstraße 88<br>
              10961 Berlin, Germany
            </p>
          </div>
        </div>

        <div class="location__detail">
          <svg class="location__icon"><!-- Clock icon --></svg>
          <div>
            <h3 class="location__label">Opening Hours</h3>
            <ul class="location__hours">
              <li>Mon-Fri: 08:00 - 22:00</li>
              <li>Sat-Sun: 09:00 - 23:00</li>
            </ul>
          </div>
        </div>

        <div class="location__detail">
          <svg class="location__icon"><!-- Phone icon --></svg>
          <div>
            <h3 class="location__label">Phone</h3>
            <a href="tel:+493012345678" class="location__link">
              +49 30 1234 5678
            </a>
          </div>
        </div>

        <div class="location__detail">
          <svg class="location__icon"><!-- Metro icon --></svg>
          <div>
            <h3 class="location__label">Getting Here</h3>
            <p class="location__text">
              U7 Gneisenaustraße (5 min walk)
            </p>
          </div>
        </div>
      </div>

      <a href="https://maps.google.com/?q=Barcode+Cafe+Berlin"
         target="_blank"
         rel="noopener noreferrer"
         class="button button--secondary">
        Get Directions
      </a>
    </div>

    <div class="location__map">
      <div id="map-embed" class="location__map-container" data-lat="52.4874" data-lng="13.3936">
        <!-- Google Maps will be embedded here -->
      </div>
    </div>
  </div>
</section>
```

### Behavior
- **Lazy Load Map**: Load Google Maps API when section visible
- **Custom Marker**: Branded map marker
- **Responsive**: Map height adjusts to screen size
- **Interactive**: Click to open in Google Maps app

### CSS Classes
```css
.location
.location__container
.location__info
.location__title
.location__details
.location__detail
.location__icon
.location__label
.location__text
.location__hours
.location__link
.location__map
.location__map-container
.location__map--loaded
```

### JavaScript Module
```javascript
class LocationMap {
  constructor() {
    this.map = null;
    this.marker = null;
  }

  // Load Google Maps API
  async loadMapAPI()

  // Initialize map
  initMap()

  // Add custom marker
  addMarker()

  // Set map styles (optional custom styling)
  setMapStyles()
}
```

---

## 7. Reviews Component

### Purpose
Display customer testimonials in a carousel/slider format with star ratings.

### Structure
```html
<section class="reviews" id="reviews">
  <div class="reviews__container">
    <h2 class="reviews__title section-title">What Our Guests Say</h2>

    <div class="reviews__carousel">
      <div class="reviews__track">

        <article class="review-card">
          <div class="review-card__rating" aria-label="5 out of 5 stars">
            <svg class="review-card__star review-card__star--filled">
              <!-- Star icon -->
            </svg>
            <!-- Repeat for 5 stars -->
          </div>

          <blockquote class="review-card__text">
            "Best coffee in Berlin! The atmosphere is cozy and perfect
            for working. The baristas really know their craft."
          </blockquote>

          <div class="review-card__author">
            <img src="assets/images/reviews/avatar-1.jpg"
                 alt="Sarah M."
                 class="review-card__avatar"
                 loading="lazy">
            <div>
              <cite class="review-card__name">Sarah M.</cite>
              <span class="review-card__source">Google Reviews</span>
            </div>
          </div>
        </article>

        <!-- More review cards... -->

      </div>

      <button class="reviews__nav reviews__nav--prev"
              aria-label="Previous review">
        <svg><!-- Arrow left --></svg>
      </button>

      <button class="reviews__nav reviews__nav--next"
              aria-label="Next review">
        <svg><!-- Arrow right --></svg>
      </button>

      <div class="reviews__dots" role="tablist">
        <button class="reviews__dot reviews__dot--active"
                aria-label="Review 1"></button>
        <button class="reviews__dot"
                aria-label="Review 2"></button>
        <button class="reviews__dot"
                aria-label="Review 3"></button>
      </div>
    </div>
  </div>
</section>
```

### Behavior
- **Auto-play**: Rotates through reviews (optional)
- **Swipe Support**: Touch/swipe on mobile
- **Navigation**: Previous/next buttons, dots
- **Pause on Hover**: Stop auto-play when hovering
- **Keyboard Support**: Arrow keys navigate
- **Load from JSON**: Reviews loaded dynamically

### States
- `reviews__dot--active`: Current review indicator
- `review-card--active`: Currently visible review

### CSS Classes
```css
.reviews
.reviews__container
.reviews__title
.reviews__carousel
.reviews__track
.reviews__nav
.reviews__nav--prev
.reviews__nav--next
.reviews__dots
.reviews__dot
.reviews__dot--active
.review-card
.review-card__rating
.review-card__star
.review-card__star--filled
.review-card__text
.review-card__author
.review-card__avatar
.review-card__name
.review-card__source
```

### JavaScript Module
```javascript
class Reviews {
  constructor() {
    this.currentIndex = 0;
    this.reviewsData = null;
    this.autoPlayInterval = null;
  }

  // Load reviews from JSON
  async loadReviews()

  // Navigate to specific review
  goToReview(index)

  // Next review
  nextReview()

  // Previous review
  prevReview()

  // Start auto-play
  startAutoPlay()

  // Stop auto-play
  stopAutoPlay()

  // Handle swipe gestures
  handleSwipe(direction)

  // Update dots indicator
  updateDots()
}
```

---

## 8. Contact Component

### Purpose
Contact form with validation, social media links, and newsletter signup.

### Structure
```html
<section class="contact" id="contact">
  <div class="contact__container">
    <div class="contact__content">
      <h2 class="contact__title section-title">Get in Touch</h2>
      <p class="contact__text">
        Have a question or want to book a table? We'd love to hear from you!
      </p>

      <div class="contact__social">
        <a href="https://instagram.com/barcodecafe"
           target="_blank"
           rel="noopener noreferrer"
           class="contact__social-link"
           aria-label="Follow us on Instagram">
          <svg><!-- Instagram icon --></svg>
        </a>
        <a href="https://facebook.com/barcodecafe"
           target="_blank"
           rel="noopener noreferrer"
           class="contact__social-link"
           aria-label="Like us on Facebook">
          <svg><!-- Facebook icon --></svg>
        </a>
        <!-- More social links... -->
      </div>
    </div>

    <form class="contact__form" id="contact-form" novalidate>
      <div class="form-group">
        <label for="name" class="form-group__label">Name *</label>
        <input type="text"
               id="name"
               name="name"
               class="form-group__input"
               required
               aria-required="true">
        <span class="form-group__error" role="alert"></span>
      </div>

      <div class="form-group">
        <label for="email" class="form-group__label">Email *</label>
        <input type="email"
               id="email"
               name="email"
               class="form-group__input"
               required
               aria-required="true">
        <span class="form-group__error" role="alert"></span>
      </div>

      <div class="form-group">
        <label for="phone" class="form-group__label">Phone</label>
        <input type="tel"
               id="phone"
               name="phone"
               class="form-group__input">
        <span class="form-group__error" role="alert"></span>
      </div>

      <div class="form-group">
        <label for="message" class="form-group__label">Message *</label>
        <textarea id="message"
                  name="message"
                  class="form-group__textarea"
                  rows="5"
                  required
                  aria-required="true"></textarea>
        <span class="form-group__error" role="alert"></span>
      </div>

      <button type="submit" class="button button--primary">
        Send Message
      </button>

      <div class="contact__form-status" role="status" aria-live="polite"></div>
    </form>
  </div>
</section>
```

### Behavior
- **Real-time Validation**: Validate on blur
- **Submit Handling**: Prevent default, validate, submit
- **Success/Error Messages**: Show feedback
- **Loading State**: Disable button during submit
- **Clear Form**: Reset after successful submission
- **Accessibility**: ARIA attributes, error announcements

### States
- `form-group--error`: Field has validation error
- `form-group--success`: Field validated successfully
- `button--loading`: Submit button loading state

### CSS Classes
```css
.contact
.contact__container
.contact__content
.contact__title
.contact__text
.contact__social
.contact__social-link
.contact__form
.contact__form-status
.form-group
.form-group--error
.form-group--success
.form-group__label
.form-group__input
.form-group__textarea
.form-group__error
.button--loading
```

### JavaScript Module
```javascript
class ContactForm {
  constructor(formElement) {
    this.form = formElement;
    this.validators = {
      name: this.validateName,
      email: this.validateEmail,
      phone: this.validatePhone,
      message: this.validateMessage
    };
  }

  // Validate individual field
  validateField(field)

  // Validate entire form
  validateForm()

  // Handle form submission
  async handleSubmit(event)

  // Show error message
  showError(field, message)

  // Show success message
  showSuccess(message)

  // Clear form
  resetForm()

  // Validation methods
  validateName(value)
  validateEmail(value)
  validatePhone(value)
  validateMessage(value)
}
```

---

## 9. Footer Component

### Purpose
Site footer with copyright, quick links, legal links, and social media.

### Structure
```html
<footer class="footer" role="contentinfo">
  <div class="footer__container">
    <div class="footer__brand">
      <img src="assets/icons/logo.svg"
           alt="Barcode Café"
           class="footer__logo">
      <p class="footer__tagline">
        Berlin's Finest Coffee Experience
      </p>
    </div>

    <nav class="footer__nav" aria-label="Footer navigation">
      <h3 class="footer__nav-title">Quick Links</h3>
      <ul class="footer__nav-list">
        <li><a href="#about" class="footer__link">About</a></li>
        <li><a href="#menu" class="footer__link">Menu</a></li>
        <li><a href="#gallery" class="footer__link">Gallery</a></li>
        <li><a href="#contact" class="footer__link">Contact</a></li>
      </ul>
    </nav>

    <div class="footer__legal">
      <h3 class="footer__nav-title">Legal</h3>
      <ul class="footer__nav-list">
        <li><a href="/privacy" class="footer__link">Privacy Policy</a></li>
        <li><a href="/terms" class="footer__link">Terms of Service</a></li>
        <li><a href="/imprint" class="footer__link">Imprint</a></li>
      </ul>
    </div>

    <div class="footer__social">
      <h3 class="footer__nav-title">Follow Us</h3>
      <div class="footer__social-links">
        <!-- Social icons -->
      </div>
    </div>
  </div>

  <div class="footer__bottom">
    <p class="footer__copyright">
      © 2024 Barcode Café Bar Lounge. All rights reserved.
    </p>
  </div>
</footer>
```

### CSS Classes
```css
.footer
.footer__container
.footer__brand
.footer__logo
.footer__tagline
.footer__nav
.footer__nav-title
.footer__nav-list
.footer__link
.footer__legal
.footer__social
.footer__social-links
.footer__bottom
.footer__copyright
```

---

## Shared UI Components

### Button Component
```html
<button class="button button--primary">Primary Button</button>
<button class="button button--secondary">Secondary Button</button>
<button class="button button--outline">Outline Button</button>
<button class="button button--text">Text Button</button>
```

### Card Component
```html
<div class="card">
  <div class="card__image">
    <img src="..." alt="...">
  </div>
  <div class="card__content">
    <h3 class="card__title">Title</h3>
    <p class="card__text">Description</p>
  </div>
</div>
```

---

## Component Interaction Patterns

### 1. Scroll-Based Interactions
- **Intersection Observer**: Trigger animations when elements enter viewport
- **Scroll Spy**: Update navigation based on current section
- **Lazy Loading**: Load images/content as needed
- **Parallax**: Background moves at different speed (optional)

### 2. User Input Interactions
- **Form Validation**: Real-time feedback
- **Tab Navigation**: Keyboard and mouse support
- **Modal Dialogs**: Lightbox, confirmations
- **Hover Effects**: Visual feedback on interactive elements

### 3. State Management
- **Active States**: Track current tab, section, etc.
- **Loading States**: Visual feedback during async operations
- **Error States**: Show validation errors, failed operations
- **Success States**: Confirm successful actions

### 4. Accessibility Interactions
- **Keyboard Navigation**: Full site functionality
- **Screen Reader Support**: ARIA labels, roles
- **Focus Management**: Visible focus indicators
- **Skip Links**: Jump to main content

---

**Summary**: Each component is designed to be modular, accessible, performant, and maintainable. The BEM naming convention ensures consistency, and JavaScript modules provide clean separation of concerns.
