# Digi-T-Kanta Website

A professional static website for Digi-T-Kanta Oy, showcasing Enterprise IT Solutions and Cybersecurity Services.

## Features

- 📱 Fully responsive design
- 🎨 Modern, professional UI
- ⚡ Fast loading static site
- 🔒 ISO 27001 certification highlight
- 📧 Contact form with validation
- 🎯 Smooth scrolling and animations
- 📊 Service showcases for Enterprise IT and Cybersecurity

## Technologies

- HTML5
- CSS3 (Custom properties, Grid, Flexbox)
- Vanilla JavaScript (ES6+)
- No frameworks or build tools required

## Deployment to Cloudflare Pages

### Method 1: Direct Upload (Fastest)

1. Go to [Cloudflare Pages](https://pages.cloudflare.com/)
2. Click "Create a project"
3. Select "Direct Upload"
4. Upload all files:
   - index.html
   - styles.css
   - script.js
5. Click "Deploy site"

### Method 2: Git Integration (Recommended)

1. Create a Git repository and push these files
2. Connect your Cloudflare account to your Git provider (GitHub, GitLab, etc.)
3. In Cloudflare Pages:
   - Click "Create a project"
   - Select "Connect to Git"
   - Choose your repository
   - Configure build settings:
     - **Build command**: (leave empty - no build needed)
     - **Build output directory**: `/` (root directory)
4. Click "Save and Deploy"

### Custom Domain Setup

After deployment, to use digi-t-kanta.fi:

1. Go to your Cloudflare Pages project
2. Click "Custom domains"
3. Add "digi-t-kanta.fi" and "www.digi-t-kanta.fi"
4. Update your domain's DNS settings:
   - Add CNAME record pointing to your Cloudflare Pages URL
   - Cloudflare will provide the exact DNS records

## File Structure

```
/
├── index.html          # Main HTML file
├── styles.css          # All styling
├── script.js           # JavaScript functionality
└── README.md          # This file
```

## Features Breakdown

### Sections

1. **Hero Section** - Eye-catching introduction with call-to-action buttons
2. **ISO Badge** - Highlights ISO 27001 certification
3. **Services** - Four main service offerings:
   - Enterprise IT
   - FinTech Solutions
   - Custom Solutions
   - Business Intelligence
4. **Cybersecurity** - Three specialized security services:
   - Penetration Testing
   - Red Team / Blue Team Exercises
   - Social Engineering Testing
5. **Why Choose Us** - Six key differentiators
6. **Contact** - Contact information and form
7. **Footer** - Site navigation and company info

### Interactive Elements

- Mobile-responsive hamburger menu
- Smooth scroll navigation
- Form validation
- Hover effects and animations
- Fade-in animations on scroll
- Active navigation highlighting

## Browser Support

- Chrome (latest)
- Firefox (latest)
- Safari (latest)
- Edge (latest)
- Mobile browsers (iOS Safari, Chrome Mobile)

## Customization

### Colors

Edit CSS variables in `styles.css`:

```css
:root {
    --primary-color: #1B4F72;
    --secondary-color: #2874A6;
    --accent-color: #3498DB;
    /* ... more colors */
}
```

### Content

Edit `index.html` to update:
- Company information
- Service descriptions
- Contact details

### Styling

All styles are in `styles.css` with clear section comments.

## Performance

- No external dependencies
- Minimal HTTP requests
- Optimized CSS and JavaScript
- Fast loading times
- Perfect for Cloudflare CDN

## SEO

- Semantic HTML5
- Meta descriptions
- Proper heading hierarchy
- Alt text ready for images (when added)
- Clean URLs

## Contact Form

The contact form currently uses client-side validation. For production:

1. Connect to a backend service (e.g., Formspree, Basin, or custom API)
2. Add email notification system
3. Consider adding reCAPTCHA for spam protection

## License

© 2025 Digi-T-Kanta Oy. All rights reserved.

## Support

For questions or issues, contact: info@digi-t-kanta.fi
