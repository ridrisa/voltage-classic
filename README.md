# VOLTAGE BRIGHT - CLASSIC THEME

A clean, minimal website design with neon yellow accents for VOLTAGE BRIGHT exhibition and events company.

## Theme Characteristics

- **Design Style**: Classic Dark with Minimal Design
- **Primary Color**: Neon Yellow (#E8FF00)
- **Background**: Dark (#0a0a0a)
- **Typography**: Bebas Neue (headings) + Outfit (body)
- **Aesthetic**: Professional, Clean, High-contrast

## Features

### Design
- Clean, minimal interface with subtle neon yellow accents
- Dark background with noise texture overlay
- Animated grid background in hero section
- Smooth transitions and hover effects
- Professional card-based layouts

### Sections
1. **Hero** - Eye-catching introduction with animated badge
2. **Stats** - 4 key statistics with counter animations
3. **Main Products** - 2 primary service offerings
4. **About** - Company introduction with features
5. **Clients** - Trusted partner logos (Aramex, Snapchat, SAB, Salla, MISK, NEOM)
6. **Services** - 6 comprehensive service cards
7. **Portfolio** - 6 featured projects with overlays
8. **Process** - 5-step timeline visualization
9. **Capabilities** - 4 technical capability cards
10. **Values** - 4 core company values
11. **Vision** - Company vision statement
12. **Contact** - Contact form + multiple contact methods

### Functionality
- Fixed navigation with scroll effect
- Mobile-responsive hamburger menu
- Language toggle (AR/EN) with RTL support
- Smooth scrolling to sections
- Scroll-triggered animations
- Animated statistics counter
- Contact form validation
- Parallax effects
- Lazy loading for images
- Touch device detection
- Keyboard accessibility

## File Structure

```
version-classic/
├── index.html          # Main HTML file
├── css/
│   └── style.css       # All styles (CLASSIC theme)
├── js/
│   └── main.js         # All JavaScript functionality
├── images/
│   ├── clients/        # Client logos (6 images)
│   ├── portfolio/      # Portfolio images (6 images)
│   └── site/           # Site assets
└── README.md           # This file
```

## Color Palette

```css
--neon-yellow: #E8FF00      /* Primary accent */
--neon-glow: rgba(232, 255, 0, 0.6)  /* Glow effect */
--dark-bg: #0a0a0a          /* Main background */
--darker-bg: #050505        /* Alternate background */
--card-bg: #111111          /* Card backgrounds */
--text-primary: #ffffff     /* Primary text */
--text-secondary: #888888   /* Secondary text */
--border-subtle: rgba(255, 255, 255, 0.08)  /* Borders */
```

## Typography

- **Display Font**: Bebas Neue (Google Fonts)
- **Body Font**: Outfit (Google Fonts)
- **Weights Used**: 300, 400, 500, 600, 700

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Performance Features

- Intersection Observer for scroll animations
- Debounced scroll events
- Throttled event handlers
- Lazy image loading
- CSS transitions over JavaScript animations
- Minimal external dependencies

## Responsive Breakpoints

- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 767px

## Customization

### Changing Colors
Edit the CSS variables in `css/style.css`:
```css
:root {
    --neon-yellow: #E8FF00;
    --dark-bg: #0a0a0a;
    /* ... other variables */
}
```

### Changing Content
All content is in `index.html` with clear section comments.

### Adding Sections
1. Add HTML in `index.html`
2. Add corresponding styles in `css/style.css`
3. Add JavaScript functionality in `js/main.js` if needed

## Contact Information

- **Phone**: +966 505 518 104
- **WhatsApp**: +966 559 459 443
- **Email**: voltag.bright.v@gmail.com
- **Instagram**: @voltage.bright.v
- **Location**: Riyadh, Saudi Arabia

## License

© 2025 VOLTAGE BRIGHT - All Rights Reserved

---

**Built with**: HTML5, CSS3, Vanilla JavaScript
**Theme**: CLASSIC - Clean, Minimal, Professional
