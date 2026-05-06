# Mechtech Juniors - ROS & Robotics Training Website

🚀 **Official landing page for Mechtech Juniors robotics training programs**

**Live at:** https://mechtech-juniors.github.io/

## About

Mechtech Juniors provides industry-grade robotics and automation training for diploma and B.Tech students in Pune. We offer three structured course levels:

- **Basic Level:** Arduino + ROS + Industry Software (₹9,999 early bird)
- **Intermediate Level:** Real Systems Engineering with ROS2 (₹16,999 early bird)
- **Advanced Level:** Production-Grade Robotics Development (₹27,999 early bird)

## Key Features

✅ **Responsive Design** - Works perfectly on desktop, tablet, and mobile
✅ **Modern Dark Theme** - Professional cyberpunk aesthetic with cyan/purple accents
✅ **Smooth Animations** - Fade-up effects and interactive hover states
✅ **Comprehensive Content** - Courses, syllabus, skills, pricing, and enrollment steps
✅ **SEO Optimized** - Proper meta tags and semantic HTML
✅ **Fast Performance** - Minimal external dependencies, optimized assets

## Sections

1. **Hero** - Eye-catching headline with stats
2. **Courses** - Three course tiers with detailed features
3. **Syllabus** - 8-week timeline with weekly breakdowns
4. **Skills** - Core competencies taught
5. **Pricing** - Transparent tiers with EMI options
6. **Next Steps** - Enrollment pathway
7. **CTA** - Final conversion call-to-action

## Technical Stack

- **HTML5** - Semantic structure
- **CSS3** - Custom properties, flexbox, grid, animations
- **Google Fonts** - Rajdhani, Space Mono, Syne typefaces
- **GitHub Pages** - Free hosting

## Local Development

```bash
# Clone the repository
git clone https://github.com/Mechtech-Juniors/mechtech-juniors.github.io.git
cd mechtech-juniors.github.io

# Open in browser (no build step needed)
open index.html
```

## Customization

### Change Colors
Edit CSS variables in the `:root` block:
```css
:root {
  --accent: #00d4ff;      /* Primary accent color */
  --accent2: #ff6b35;     /* Secondary accent */
  --accent3: #7c3aed;     /* Tertiary accent */
  --bg: #0a0b0f;          /* Background */
  /* ... */
}
```

### Update Contact Info
Replace:
- `mechtechjuniors@gmail.com` → your email
- `91XXXXXXXXXX` → your WhatsApp number (with country code)
- Address in footer

### Update Pricing
Find the `#pricing` section and modify course cards:
```html
<div class="price-amount">₹9,999</div>
<div class="price-old">₹12,999</div>
```

## Deployment

This site is deployed on **GitHub Pages** automatically. Any push to the `main` branch updates the live website.

### To update:
1. Make changes locally
2. Commit and push: `git push origin main`
3. Visit https://mechtech-juniors.github.io/ (deployed in ~1 minute)

## SEO Meta Tags

```html
<title>Mechtech Juniors — ROS & Robotics Training</title>
<meta name="description" content="Industry-grade ROS, Arduino, and AI robotics training for diploma and B.Tech students in Pune. 3 course levels, 10+ projects, 100% job-ready.">
```

## Accessibility

- Semantic HTML (`<section>`, `<nav>`, `<footer>`)
- Proper heading hierarchy
- Color contrast meets WCAG AA standards
- Mobile-responsive design

## License

MIT License - Feel free to adapt for your organization

## Contact

📧 Email: mechtechjuniors@gmail.com
📱 WhatsApp: Contact via website
📍 Pimpri-Chinchwad, Pune, Maharashtra

---

**Built with ❤️ for aspiring roboticists**
