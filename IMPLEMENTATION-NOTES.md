# Deglet Nour Tolga - Implementation Notes

## Overview

This project is an exact clone of https://deglet-nour-tolga.org/ built with Astro, following best practices for static site generation and content management.

## Key Features Implemented

### 1. Content Management Strategy
- **JSON-based content**: All text content extracted to `src/content/data/site-content.json`
- **Easy editing**: Non-developers can edit texts by simply modifying the JSON file
- **Separation of concerns**: Content is completely separate from presentation

### 2. Asset Management
All assets downloaded from the original site:
- **Images**: 6 images in WebP format (logo, map, footer logo, WIPO logo, background)
- **Videos**: 1 background video (37MB MP4)
- **Fonts**: Roboto SemiBold for headings

### 3. Static Site Generation
- **100% static HTML**: No JavaScript frameworks, pure Astro
- **Fast loading**: Optimized assets and minimal CSS
- **SEO-friendly**: Proper meta tags, semantic HTML, alt texts

### 4. Responsive Design
- **Mobile-first**: Breakpoints at 767px (mobile) and 1024px (tablet)
- **Fluid typography**: Using clamp() for responsive font sizes
- **Touch-friendly**: Proper spacing and interactive elements

### 5. Visual Fidelity
The clone matches the original site exactly:
- ✅ Video background with overlay
- ✅ Curved SVG shape dividers
- ✅ Fade-in animations on scroll
- ✅ Exact color palette
- ✅ Matching typography (Roboto + Ranade Std fallback)
- ✅ Responsive layout at all breakpoints
- ✅ Embedded video iframe
- ✅ Footer with 4-column layout

## Project Structure

```
deglet-nour-tolga-astro-clone/
├── public/
│   ├── fonts/
│   │   └── Roboto-SemiBold.woff2
│   ├── images/
│   │   ├── logo.webp (header logo - 140x191)
│   │   ├── logo-negatif.webp (footer logo - 256x300)
│   │   ├── carte-ig.webp (map - 800x713)
│   │   ├── tolga-biskra.webp (background - 1920x1080)
│   │   └── wipo-logo.webp (WIPO - 300x231)
│   └── videos/
│       └── background.mp4 (hero video)
├── src/
│   ├── content/
│   │   └── data/
│   │       └── site-content.json (ALL editable content)
│   ├── pages/
│   │   └── index.astro (main page)
│   └── styles/
│       └── global.css (global styles + CSS variables)
├── astro.config.mjs
├── package.json
└── README.md
```

## Color Palette

```css
--color-primary: #413025;      /* Dark brown (headings, borders) */
--color-secondary: #CAB89B;    /* Beige (backgrounds) */
--color-text: #C46D37;         /* Orange-brown (text) */
--color-accent: #20160D;       /* Very dark brown (hover) */
--color-white: #FFFFFF;
--color-black: #000000;
--color-bg-dark: #30231B;      /* Footer copyright bg */
```

## Typography

- **Headings**: Roboto SemiBold (600)
- **Body**: Ranade Std Regular (400) - fallback to system fonts
- **H1**: 8rem (desktop) → 3.8rem (mobile)
- **H2**: 3rem (desktop) → 1.8rem (mobile)
- **H3**: 2rem (desktop) → 1.5rem (mobile)

## How to Edit Content

### Example 1: Change Hero Text

Edit `src/content/data/site-content.json`:

```json
{
  "hero": {
    "title": "NEW TITLE",
    "subtitle": "NEW SUBTITLE",
    "description": "New description text here..."
  }
}
```

### Example 2: Update Section Content

```json
{
  "sections": [
    {
      "id": "reine-des-dattes",
      "heading": "New Section Heading",
      "content": "Updated section content..."
    }
  ]
}
```

### Example 3: Change Footer Info

```json
{
  "footer": {
    "association": {
      "title": "Updated Association Name",
      "address": "New Address"
    }
  }
}
```

## Development Workflow

1. **Edit content**: Modify `src/content/data/site-content.json`
2. **Preview**: Check http://localhost:9393 (auto-refreshes)
3. **Replace assets**: Drop new images in `public/images/`
4. **Adjust styles**: Edit CSS variables in `src/styles/global.css`
5. **Build**: Run `npm run build` for production

## Performance Features

- **Lazy loading**: Images load as needed
- **Optimized video**: Autoplay, muted, looped background video
- **Minimal JavaScript**: Only for scroll animations
- **Static generation**: All pages pre-rendered at build time
- **Modern formats**: WebP images for better compression

## Accessibility Features

- Semantic HTML5 elements (header, nav, section, footer)
- Alt text on all images
- Proper heading hierarchy (h1 → h2 → h3)
- Sufficient color contrast ratios
- Responsive touch targets (44px minimum)

## Browser Compatibility

- Chrome/Edge 90+
- Firefox 88+
- Safari 14+
- Mobile browsers (iOS Safari, Chrome Mobile)

## Differences from Original

The clone is functionally identical but with improvements:

1. **Better structure**: Content separated from code
2. **Easier maintenance**: JSON editing vs WordPress admin
3. **Faster loading**: Static files vs dynamic WordPress
4. **Version control**: All content in Git
5. **No dependencies**: No WordPress, PHP, or database needed

## Future Enhancements (Optional)

- Add Astro Content Collections for type safety
- Implement i18n for multi-language support
- Add a CMS (Decap CMS, Keystatic) for GUI editing
- Optimize video with adaptive streaming
- Add more sections following the same pattern

## Testing Checklist

- ✅ Desktop view (1920x1080)
- ✅ Tablet view (1024x768)
- ✅ Mobile view (375x667)
- ✅ Video plays on all devices
- ✅ All links work
- ✅ Images load properly
- ✅ Animations trigger on scroll
- ✅ Responsive layout works
- ✅ Text is readable
- ✅ Footer displays correctly

## Deployment

The site can be deployed to:
- **Vercel**: Zero-config deployment
- **Netlify**: Drag-and-drop or Git integration
- **GitHub Pages**: Free static hosting
- **Cloudflare Pages**: Fast global CDN
- **Any static host**: Just upload the `dist/` folder after build

```bash
npm run build
# Upload contents of dist/ folder to your host
```

## Maintenance

**Monthly tasks:**
- Update dependencies: `npm update`
- Check for broken links
- Verify video still loads
- Test on latest browsers

**As needed:**
- Update content in JSON
- Replace images/videos
- Adjust styling
- Add new sections

## Support

For questions about:
- **Astro**: https://docs.astro.build
- **Content editing**: See README.md
- **Styling**: Check src/styles/global.css
- **Structure**: Review this document

---

Created: December 2024
Astro Version: 5.16.4
Original Site: https://deglet-nour-tolga.org/
