# UI/UX Designer Portfolio

A simple and minimalist single-page portfolio website for UI/UX designers with smooth scroll animations.

## Features

### 📱 Sections
- **Hero** - Eye-catching introduction with gradient background
- **Services** - Showcase of design services with hover effects
- **Work** - Portfolio gallery with image overlays
- **About Me** - Personal introduction with skills and statistics
- **Contact** - Contact form and social links

### ✨ Animations
- Smooth scroll animations using Intersection Observer API
- Fade-in and slide-up effects on scroll
- Parallax effect on hero section
- Animated statistics counter
- Hover effects on cards and images
- Scroll progress indicator

### 🎨 Design Features
- Modern minimalist design
- Gradient color scheme (purple/blue)
- Clean typography using Inter font
- Responsive layout for all devices
- Smooth scrolling navigation
- Fixed navigation bar with scroll effects

### 🛠️ Technologies
- HTML5
- CSS3 (Custom Properties, Flexbox, Grid)
- Vanilla JavaScript (ES6+)
- Google Fonts (Inter)

## File Structure

```
/vercel/sandbox/
├── index.html          # Main HTML structure
├── style.css           # Styles and responsive design
├── script.js           # JavaScript animations and interactions
├── images/             # Portfolio images
│   ├── 1.png
│   ├── 2.png
│   ├── 3.png
│   ├── 4.png
│   └── 5.jpg
└── README.md           # Documentation
```

## Usage

Simply open `index.html` in a web browser to view the portfolio. No build process or dependencies required!

### Customization

1. **Personal Information**: Edit the text content in `index.html`
2. **Colors**: Modify CSS custom properties in `:root` selector in `style.css`
3. **Images**: Replace images in the `images/` folder
4. **Sections**: Add or remove sections as needed

### CSS Custom Properties

```css
--primary-color: #2563eb;
--secondary-color: #1e40af;
--text-dark: #1f2937;
--text-light: #6b7280;
--bg-light: #f9fafb;
```

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)

## Responsive Breakpoints

- Desktop: 1200px+
- Tablet: 768px - 1199px
- Mobile: < 768px

## Performance Features

- Lazy loading images
- Optimized animations
- Minimal JavaScript
- No external dependencies (except Google Fonts)

## Credits

Design and Development: UI/UX Designer Portfolio Template
Font: Inter by Google Fonts

---

**Note**: This is a static portfolio template. For form submissions to work, you'll need to integrate with a backend service or form handling API.
