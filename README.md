# Farrukh Ali Qazi - Microsoft Technology Specialist Portfolio

A modern, responsive portfolio website built with Microsoft Fluent UI design principles, showcasing 16+ years of expertise in SharePoint, SPFx, Power Platform, .NET, Azure, and React.

## 🚀 Features

- **Microsoft Fluent UI Design** - Clean, professional aesthetic inspired by Microsoft's design language
- **Fully Responsive** - Optimized for desktop, tablet, and mobile devices
- **Dark/Light Mode Support** - Automatic detection with manual toggle
- **Smooth Animations** - CSS transitions and JavaScript-powered interactions
- **Accessibility First** - WCAG 2.1 compliant, keyboard navigable, screen reader friendly
- **Performance Optimized** - Minimal dependencies, efficient animations, lazy loading ready
- **SEO Ready** - Semantic HTML, meta tags, Open Graph support

## 📁 Project Structure

```
portfolio/
├── index.html          # Main HTML file
├── style.css           # Complete stylesheet
├── script.js           # Interactions & animations
├── assets/             # Static assets (images, CV, etc.)
│   ├── og-image.png    # Social sharing image (1200x630)
│   └── Farrukh_Ali_Qazi_CV.pdf
└── README.md           # This file
```

## 🛠️ Customization

### Contact Information
Update your contact details in `index.html`:

```html
<!-- Email -->
<a href="mailto:farrukhqazi80@hotmail.com" class="contact-item">...</a>

<!-- Phone -->
<a href="tel:+923343073855" class="contact-item">...</a>

<!-- LinkedIn -->
<a href="https://linkedin.com/in/farrukhali" class="contact-item">...</a>
```

### Profile Information
Edit the following sections in `index.html`:
- **Hero Section** - Name, title, description
- **Expertise Cards** - Technology categories and tags
- **Projects** - Project cards with categories, descriptions, tech stacks
- **Experience Timeline** - Career history with roles, companies, highlights
- **Certifications** - Microsoft certifications and education
- **Skills** - Technical skill categories and tags

### Colors & Branding
Modify CSS custom properties in `style.css`:

```css
:root {
    --color-primary: #0078d4;        /* Microsoft Blue */
    --color-m365: #d83b01;           /* SharePoint Red */
    --color-powerplatform: #742774;  /* Power Platform Purple */
    --color-dotnet: #512bd4;         /* .NET Purple */
    /* ... more color variables */
}
```

### CV/Resume
Replace `assets/Farrukh_Ali_Qazi_CV.pdf` with your actual CV file.

### Social Sharing Image
Replace `assets/og-image.png` with a 1200x630px image for social media previews.

## 🌐 Deployment

### GitHub Pages (Recommended)

1. **Create a new repository** on GitHub (e.g., `username.github.io` or any repo name)

2. **Upload files** to the repository:
   ```bash
   git init
   git add .
   git commit -m "Initial portfolio commit"
   git branch -M main
   git remote add origin https://github.com/USERNAME/REPO_NAME.git
   git push -u origin main
   ```

3. **Enable GitHub Pages**:
   - Go to repository Settings → Pages
   - Source: Deploy from a branch
   - Branch: `main` / `(root)`
   - Save

4. **Access your site** at `https://USERNAME.github.io/REPO_NAME/`

### Custom Domain (Optional)
1. Add a `CNAME` file to the root with your domain
2. Configure DNS records with your domain provider
3. Enable "Enforce HTTPS" in GitHub Pages settings

### Netlify / Vercel / Cloudflare Pages
Simply connect your GitHub repository - automatic deployment on push.

### Traditional Web Hosting
Upload all files via FTP/SFTP to your web server's public directory.

## 📱 Browser Support

- Chrome 90+
- Firefox 88+
- Safari 14+
- Edge 90+
- Mobile browsers (iOS Safari, Chrome for Android)

## ♿ Accessibility

- Semantic HTML5 elements
- ARIA labels and roles
- Focus indicators
- Color contrast ratios (WCAG AA)
- Keyboard navigation
- Reduced motion support
- Screen reader optimized

## ⚡ Performance

- No external JavaScript frameworks
- Minimal CSS (single file)
- Font display swap for web fonts
- Optimized animations (transform/opacity only)
- Passive event listeners
- IntersectionObserver for lazy animations

## 🔧 Development

### Local Preview
Open `index.html` directly in a browser, or use a local server:

```bash
# Python 3
python -m http.server 8000

# Node.js (npx)
npx serve

# PHP
php -S localhost:8000
```

Then visit `http://localhost:8000`

### Making Changes
1. Edit `index.html` for content/structure
2. Edit `style.css` for styling
3. Edit `script.js` for interactions
4. Test locally
5. Commit and push to deploy

## 📄 License

This portfolio template is free to use and customize for personal use.

## 🙏 Credits

- **Fonts**: Inter (Google Fonts)
- **Icons**: Font Awesome 6.5.1
- **Design Inspiration**: Microsoft Fluent Design System
- **Original Concept**: ChatGPT portfolio design consultation

## 📞 Contact

**Farrukh Ali Qazi**
- Email: farrukhqazi80@hotmail.com
- Phone: +92 334 3073855
- LinkedIn: [linkedin.com/in/farrukhali](https://linkedin.com/in/farrukhali)
- Location: Muscat, Oman

---

*Built with ❤️ using vanilla HTML, CSS & JavaScript*