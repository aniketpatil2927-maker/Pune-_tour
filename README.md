# Pune Tourism Website

A complete, production-ready static tourism website showcasing Pune's rich heritage, attractions, and travel information. Built with vanilla HTML, CSS, and JavaScript for optimal performance and easy deployment.

![Pune Tourism](./assets/images/hero-shaniwar-wada.jpg)

## 🌟 Features

### Core Functionality
- **Responsive Design**: Seamlessly adapts to desktop, tablet, and mobile devices
- **Hero Slider**: Auto-playing carousel with parallax effects and manual controls
- **Interactive Filters**: Dynamic attraction filtering by category, distance, and popularity
- **Gallery Lightbox**: Full-screen image viewer with keyboard and touch support
- **Animated Counters**: Engaging statistics with scroll-triggered animations
- **Accessible FAQ**: Keyboard-navigable accordion with ARIA attributes
- **Mobile Action Bar**: Persistent bottom navigation for mobile users

### Pages
1. **Home (index.html)**: Hero slider, featured attractions, itineraries preview, map, testimonials
2. **Attraction Detail (attraction-shaniwar-wada.html)**: Template for individual attractions with gallery, facts, map
3. **Itineraries (itineraries.html)**: Curated 1-day, 2-day, and 3-day travel plans
4. **FAQ (faq.html)**: Comprehensive practical information and frequently asked questions

### Technical Highlights
- ✅ Semantic HTML5 markup
- ✅ CSS Grid and Flexbox layouts
- ✅ CSS Custom Properties (variables) for theming
- ✅ Vanilla JavaScript (no frameworks required)
- ✅ Intersection Observer for lazy loading and animations
- ✅ WCAG AA accessible (keyboard navigation, ARIA labels, focus states)
- ✅ SEO optimized (meta tags, JSON-LD schema, semantic structure)
- ✅ Performance optimized (lazy loading, debouncing, will-change)
- ✅ Print-friendly styles
- ✅ Reduced motion support for accessibility

## 📁 Project Structure

```
pune-tourism/
├── index.html                          # Home page
├── attraction-shaniwar-wada.html       # Attraction detail template
├── itineraries.html                    # Itineraries page
├── faq.html                            # FAQ/Practical info page
├── README.md                           # This file
│
├── css/
│   ├── styles.css                      # Main stylesheet
│   ├── attraction-detail.css           # Attraction page styles
│   ├── itineraries.css                 # Itineraries page styles
│   └── faq.css                         # FAQ page styles
│
├── js/
│   ├── main.js                         # Core functionality
│   ├── attraction-detail.js            # Gallery lightbox
│   └── faq.js                          # FAQ accordion
│
└── assets/
    └── images/
        ├── placeholder-info.txt        # Image requirements guide
        └── [image files]               # Website images
```

## 🚀 Quick Start

### Option 1: Direct Open
1. Download/clone this repository
2. Open `index.html` in any modern web browser
3. That's it! No build process required.

### Option 2: Local Server (Recommended)
For better development experience with live reload:

```bash
# Using Python 3
python -m http.server 8000

# Using Node.js (http-server)
npx http-server -p 8000

# Using PHP
php -S localhost:8000
```

Then open `http://localhost:8000` in your browser.

## 📸 Adding Images

The website is fully functional without images, but adding real photos enhances the experience.

### Required Images
See `assets/images/placeholder-info.txt` for complete list. Key images needed:

**Hero Slider** (1920x1080):
- `hero-shaniwar-wada.jpg`
- `hero-sinhagad-fort.jpg`
- `hero-lonavala.jpg`

**Attraction Cards** (800x600):
- `shaniwar-wada.jpg`
- `aga-khan-palace.jpg`
- `sinhagad-fort.jpg`
- `pataleshwar-caves.jpg`
- `lonavala.jpg`
- `dagdusheth-ganapati.jpg`

### Image Sources
- **Unsplash**: https://unsplash.com/s/photos/pune
- **Pexels**: https://www.pexels.com/search/indian%20fort/
- **Pixabay**: https://pixabay.com/images/search/temple/

### Quick Placeholders
Use placeholder services temporarily:
```
https://placehold.co/1920x1080/8B2635/FFFFFF?text=Pune+Tourism
```

## 🌐 Deployment

### GitHub Pages
1. Push code to GitHub repository
2. Go to Settings > Pages
3. Select branch (main) and folder (root)
4. Your site will be live at `https://username.github.io/repo-name/`

### Netlify
1. Drag and drop the project folder to Netlify
2. Or connect your Git repository
3. Build settings: None required (static site)
4. Deploy!

**Netlify Configuration** (optional `netlify.toml`):
```toml
[build]
  publish = "."

[[redirects]]
  from = "/*"
  to = "/index.html"
  status = 200
```

### Vercel
```bash
npm i -g vercel
vercel
```

### Traditional Web Hosting
1. Upload all files via FTP/SFTP
2. Ensure `index.html` is in the root directory
3. Set proper file permissions (644 for files, 755 for directories)

## 🎨 Customization

### Colors
Edit CSS variables in `css/styles.css`:
```css
:root {
    --color-primary: #8B2635;      /* Deep maroon */
    --color-accent: #D4734A;       /* Terracotta */
    --color-bg: #F5F1E8;           /* Cream */
    /* ... more variables */
}
```

### Fonts
Current: Poppins (headings) + Inter (body) from Google Fonts.
To change, update the `<link>` in HTML and CSS variables.

### Content
- **Attractions**: Edit cards in `index.html` and create detail pages
- **Itineraries**: Modify timeline items in `itineraries.html`
- **FAQ**: Add/edit accordion items in `faq.html`

### Adding New Attractions
1. Duplicate `attraction-shaniwar-wada.html`
2. Rename to `attraction-[name].html`
3. Update content, images, and metadata
4. Add link from home page attraction card

## 🔧 Browser Support

- ✅ Chrome/Edge (latest)
- ✅ Firefox (latest)
- ✅ Safari (latest)
- ✅ Mobile browsers (iOS Safari, Chrome Mobile)
- ⚠️ IE11 (mostly works, some CSS features degraded)

## ♿ Accessibility

- **Keyboard Navigation**: All interactive elements accessible via keyboard
- **Screen Readers**: ARIA labels and semantic HTML
- **Focus Indicators**: Visible focus outlines
- **Color Contrast**: WCAG AA compliant
- **Reduced Motion**: Respects `prefers-reduced-motion`
- **Alt Text**: All images have descriptive alt attributes

## 📱 Mobile Features

- Responsive grid layouts (3-col → 2-col → 1-col)
- Touch-friendly tap targets (min 44x44px)
- Swipe gestures in gallery lightbox
- Mobile-optimized hero (70vh height)
- Persistent bottom action bar (Call, Directions, Plan)
- Hamburger menu navigation

## ⚡ Performance

- Lazy loading images (`loading="lazy"`)
- Debounced scroll events
- CSS `will-change` for animations
- Minimal JavaScript (< 10KB gzipped)
- No external dependencies
- Optimized for Core Web Vitals

## 🔍 SEO

- **Meta Tags**: Title, description, keywords
- **Open Graph**: Social media sharing
- **JSON-LD Schema**: Structured data for search engines
- **Semantic HTML**: Proper heading hierarchy
- **Sitemap**: Create `sitemap.xml` for production
- **Robots.txt**: Add for production

### Sample sitemap.xml
```xml
<?xml version="1.0" encoding="UTF-8"?>
<urlset xmlns="http://www.sitemaps.org/schemas/sitemap/0.9">
  <url>
    <loc>https://yourdomain.com/</loc>
    <priority>1.0</priority>
  </url>
  <url>
    <loc>https://yourdomain.com/itineraries.html</loc>
    <priority>0.8</priority>
  </url>
  <url>
    <loc>https://yourdomain.com/faq.html</loc>
    <priority>0.8</priority>
  </url>
</urlset>
```

## 🛠️ Development Tips

### Live Reload
Use VS Code extension "Live Server" for auto-refresh during development.

### Code Formatting
```bash
# Using Prettier
npx prettier --write "**/*.{html,css,js}"
```

### Image Optimization
```bash
# Using ImageMagick
mogrify -resize 1920x1080 -quality 85 *.jpg

# Using online tools
# TinyPNG: https://tinypng.com/
# Squoosh: https://squoosh.app/
```

### Testing
- **Lighthouse**: Run in Chrome DevTools for performance audit
- **WAVE**: Browser extension for accessibility testing
- **Mobile Testing**: Chrome DevTools device emulation
- **Cross-browser**: BrowserStack or LambdaTest

## 📝 Content Guidelines

### Writing Style
- Clear, concise, and friendly tone
- Use active voice
- Include practical information (timings, fees, directions)
- Add local tips and insider knowledge

### Image Guidelines
- High quality (min 1920px width for hero)
- Optimized file size (< 500KB per image)
- Descriptive filenames (shaniwar-wada-entrance.jpg)
- Always include alt text

### Accessibility Content
- Descriptive link text (avoid "click here")
- Meaningful headings hierarchy
- Captions for images when needed
- Transcripts for video content

## 🐛 Troubleshooting

### Images Not Loading
- Check file paths are correct (case-sensitive on Linux servers)
- Ensure images are in `assets/images/` folder
- Verify file extensions match HTML references

### JavaScript Not Working
- Check browser console for errors (F12)
- Ensure all JS files are linked correctly
- Clear browser cache

### Styles Not Applying
- Verify CSS file paths in HTML
- Check for CSS syntax errors
- Clear browser cache
- Check browser DevTools for loaded stylesheets

### Mobile Menu Not Opening
- Ensure `main.js` is loaded
- Check for JavaScript errors in console
- Verify mobile-menu-toggle ID matches

## 📄 License

This project is provided as-is for educational and commercial use. Feel free to modify and distribute.

### Credits
- Design & Development: [Your Name/Team]
- Fonts: Google Fonts (Poppins, Inter)
- Icons: Inline SVG (custom)
- Images: [Your image sources]

## 🤝 Contributing

To contribute or customize:
1. Fork the repository
2. Create a feature branch
3. Make your changes
4. Test thoroughly
5. Submit a pull request

## 📞 Support

For questions or issues:
- Email: info@punetourism.com
- GitHub Issues: [Your repo URL]

## 🗺️ Roadmap

Future enhancements:
- [ ] Multi-language support (Marathi, Hindi)
- [ ] Interactive map with markers
- [ ] Booking integration
- [ ] User reviews and ratings
- [ ] Blog section
- [ ] Weather widget
- [ ] Currency converter
- [ ] Downloadable PDF guides

## 📊 Analytics

To add Google Analytics:
```html
<!-- Add before </head> -->
<script async src="https://www.googletagmanager.com/gtag/js?id=GA_MEASUREMENT_ID"></script>
<script>
  window.dataLayer = window.dataLayer || [];
  function gtag(){dataLayer.push(arguments);}
  gtag('js', new Date());
  gtag('config', 'GA_MEASUREMENT_ID');
</script>
```

## 🔐 Security

For production:
- Use HTTPS (free with Let's Encrypt)
- Add Content Security Policy headers
- Implement rate limiting on forms
- Sanitize user inputs if adding backend
- Keep dependencies updated

## 💡 Tips for Success

1. **Content is King**: Add authentic, helpful information
2. **Real Photos**: Use high-quality, real images of Pune
3. **Keep Updated**: Regularly update timings, fees, and info
4. **User Feedback**: Add contact form to gather visitor feedback
5. **Social Proof**: Add real testimonials and reviews
6. **Call to Action**: Clear CTAs for bookings/inquiries
7. **Mobile First**: Test extensively on mobile devices
8. **Load Speed**: Keep total page size under 2MB
9. **Local SEO**: Add location-specific keywords
10. **Social Media**: Share on platforms, add social links

---

**Built with ❤️ for Pune Tourism**

*Last Updated: December 2024*

