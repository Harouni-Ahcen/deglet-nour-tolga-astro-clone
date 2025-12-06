# Deglet Nour Tolga - Astro Clone

This is an exact clone of the Deglet Nour Tolga website (https://deglet-nour-tolga.org/) built with Astro for optimal performance and easy content management.

## Project Structure

```
/
├── public/
│   ├── fonts/          # Web fonts
│   ├── images/         # All website images
│   └── videos/         # Background video
├── src/
│   ├── content/
│   │   └── data/
│   │       └── site-content.json  # All editable text content
│   ├── pages/
│   │   └── index.astro            # Main homepage
│   └── styles/
│       └── global.css             # Global styles
└── package.json
```

## Features

- **Static HTML Generation**: Fully static site for optimal performance
- **Easy Content Editing**: All text content is centralized in `src/content/data/site-content.json`
- **Responsive Design**: Mobile-first approach with breakpoints at 767px and 1024px
- **Optimized Assets**: All images and videos downloaded and optimized
- **SEO Friendly**: Proper meta tags and semantic HTML

## Editing Content

### Text Content

All website text is stored in `src/content/data/site-content.json`. Simply edit the JSON file to update:

- Header navigation links
- Hero section (title, subtitle, description)
- Section headings and content
- Footer information

Example:
```json
{
  "hero": {
    "title": "DEGLET NOUR",
    "subtitle": "DE TOLGA",
    "description": "Your description here..."
  }
}
```

### Images

Replace images in the `public/images/` directory:
- `logo.webp` - Header logo
- `logo-negatif.webp` - Footer logo
- `carte-ig.webp` - Geographic indication map
- `tolga-biskra.webp` - Background image for "Le secret du Ziban" section
- `wipo-logo.webp` - WIPO logo

### Videos

Replace `public/videos/background.mp4` with your own background video.

### Styling

Global styles are in `src/styles/global.css`. Key CSS variables:

```css
:root {
  --color-primary: #413025;      /* Main brown color */
  --color-secondary: #CAB89B;    /* Beige background */
  --color-text: #C46D37;         /* Text color */
  --color-accent: #20160D;       /* Accent color */
  --color-white: #FFFFFF;
  --color-black: #000000;
}
```

## Development

```bash
# Install dependencies
npm install

# Start dev server (http://localhost:9393)
npm run dev

# Build for production
npm run build

# Preview production build
npm run preview
```

## Adding New Sections

To add a new section to the homepage:

1. Add the section data to `src/content/data/site-content.json`:
```json
{
  "sections": [
    {
      "id": "new-section",
      "heading": "New Section Title",
      "content": "Section content..."
    }
  ]
}
```

2. Add the HTML in `src/pages/index.astro`:
```astro
<section class="section section-beige">
  <div class="section-content">
    <h2 class="section-heading fade-in-up">{sections[3].heading}</h2>
    <div class="section-text fade-in-up">
      <p>{sections[3].content}</p>
    </div>
  </div>
</section>
```

## Best Practices

- **Always edit content in JSON files** - Never hardcode text in `.astro` files
- **Use WebP format** for images for better compression
- **Test on mobile** - The site is fully responsive
- **Keep videos short** - Background videos should be optimized for web
- **Run `npm run build`** before deploying to ensure everything works

## Technologies Used

- **Astro 5.16+** - Static site generator
- **Vanilla CSS** - No framework dependencies
- **JSON** - Content management
- **WebP** - Optimized image format
- **MP4** - Video format

## Browser Support

- Chrome/Edge (latest)
- Firefox (latest)
- Safari (latest)
- Mobile browsers

## License

This project structure is open source. Content belongs to the Association for the Enhancement and Protection of the Deglet Nour Date Denomination.
